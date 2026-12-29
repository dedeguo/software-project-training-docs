# AI-04 业务里的 AI 功能

模型接通以后，把它放进项目里某个具体的业务步骤，比单独开一个聊天页更有用。常见有三种用法：生成内容、分类打标、辅助推荐。这一页以课程里的 **AI 简历优化系统** 为例，讲怎么让模型输出结构化 JSON、解析失败怎么处理、结果怎么入库，以及怎么做到用户确认后再覆盖正式数据。

示例沿用 Spring Boot 3 脚手架的 `com.course.scaffold`、`ApiResponse` 和 `@CurrentUser`，调用模型直接复用 [AI-01 接入大模型 API](01-llm-api.md) 里的 `LlmClient`。

## 三种模式

| 模式 | 解决什么 | 模型输出 | 代码负责什么 |
| --- | --- | --- | --- |
| 生成 | 不会写、改得慢 | 改写稿、建议 | 长度、归属、确认后覆盖 |
| 分类 | 口语描述归类难 | 类别代码和理由 | 枚举校验、紧急词规则 |
| 推荐 | 候选项多 | 排序和理由 | SQL 预过滤、真实 ID |

能用 SQL 或几行 `if` 稳定做完的事不用模型，比如标题含“停电”直接归电力类、按发布时间排活动。

## 流程和表结构

AI 简历优化常见的问题是直接用模型输出覆盖原简历。模型一旦编造经历或输出被截断，用户原本的内容就没了。

把“生成建议”和“保存简历”拆成两步更稳妥：点“AI 优化”时后端校验归属、调 `LlmClient.chat`，把结果以 `PENDING` 存进建议表；页面并排显示原文和改写稿，用户还可以继续改；点“采用并保存”才更新正式简历并把状态改成 `ACCEPTED`，点“放弃”则改成 `REJECTED`。

在 Spring Boot 脚手架里，建表 SQL 放进一个新的 Flyway 迁移文件，路径在 `backend/src/main/resources/db/migration/` 下，版本号接着已有最大编号往下排，例如 `V5__add_resume.sql`：

```sql
CREATE TABLE `resume` (
    `id` BIGINT NOT NULL AUTO_INCREMENT,
    `user_id` BIGINT NOT NULL,
    `target_role` VARCHAR(100) NOT NULL,
    `content` TEXT NOT NULL,
    PRIMARY KEY (`id`),
    KEY `idx_resume_user_id` (`user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE `resume_ai_suggestion` (
    `id` BIGINT NOT NULL AUTO_INCREMENT,
    `resume_id` BIGINT NOT NULL,
    `user_id` BIGINT NOT NULL,
    `status` VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    `summary` VARCHAR(500) DEFAULT NULL,
    `suggestions_json` TEXT DEFAULT NULL,
    `optimized_content` TEXT DEFAULT NULL,
    `raw_output` TEXT DEFAULT NULL,
    `error_message` VARCHAR(255) DEFAULT NULL,
    PRIMARY KEY (`id`),
    KEY `idx_suggestion_resume_id` (`resume_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

`status` 取 `PENDING`、`ACCEPTED`、`REJECTED` 或 `PARSE_FAILED`。留一列 `raw_output` 方便排查：解析失败时查表就能看到模型实际返回了什么。

## 让模型输出 JSON

自由文本不好分栏展示，在提示词里约定固定的 JSON 字段：

```text
你是简历优化助手，只用原文事实，不编造经历或数据。只返回 JSON，不要代码围栏或说明：
{"summary":"100字内评价","suggestions":[{"section":"模块","issue":"问题","advice":"建议"}],"optimizedContent":"改写正文","riskNotes":"需核对处，没有填无"}
```

请求只传 `targetRole` 和 `content`，不把手机号、密码或别人的记录放进提示词。

## 解析 JSON 和处理失败

即便提示词里禁止了代码围栏，模型有时还是会包一层 ```` ```json ... ``` ````，或者输出一半被截断。下面的 `ResumeJsonParser` 放在 `com.course.scaffold.module.resume.service`，先剥外层围栏，再用 Jackson 解析并校验：

```java
package com.course.scaffold.module.resume.service;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.stereotype.Component;

import java.util.List;

@Component
public class ResumeJsonParser {

    public record SuggestionItem(String section, String issue, String advice) {}

    public record ResumeOptimizeResult(
            String summary, List<SuggestionItem> suggestions,
            String optimizedContent, String riskNotes) {}

    private final ObjectMapper objectMapper;

    public ResumeJsonParser(ObjectMapper objectMapper) {
        this.objectMapper = objectMapper;
    }

    public ResumeOptimizeResult parse(String rawText) {
        if (rawText == null || rawText.isBlank()) {
            throw new IllegalArgumentException("模型返回为空");
        }
        String cleaned = stripFenceAndExtractJson(rawText);
        ResumeOptimizeResult r;
        try {
            r = objectMapper.readValue(cleaned, ResumeOptimizeResult.class);
        } catch (JsonProcessingException e) {
            throw new IllegalArgumentException("不是合法 JSON: " + e.getOriginalMessage(), e);
        }
        if (r == null || r.optimizedContent() == null || r.optimizedContent().isBlank()) {
            throw new IllegalArgumentException("缺少 optimizedContent 字段");
        }
        if (r.optimizedContent().length() > 10000) {
            throw new IllegalArgumentException("改写内容超出长度限制");
        }
        String summary = r.summary() == null ? "" : r.summary().trim();
        if (summary.length() > 500) {
            summary = summary.substring(0, 500);
        }
        List<SuggestionItem> items = r.suggestions() == null ? List.of()
                : r.suggestions().stream()
                        .filter(it -> it != null && it.advice() != null && !it.advice().isBlank())
                        .limit(10)
                        .toList();
        return new ResumeOptimizeResult(summary, items, r.optimizedContent().trim(),
                r.riskNotes() == null ? "" : r.riskNotes().trim());
    }

    private String stripFenceAndExtractJson(String text) {
        String s = text.trim();
        if (s.startsWith("```")) {
            int nl = s.indexOf('\n');
            if (nl > 0) s = s.substring(nl + 1).trim();
            if (s.endsWith("```")) s = s.substring(0, s.length() - 3).trim();
        }
        int start = s.indexOf('{'), end = s.lastIndexOf('}');
        return (start >= 0 && end > start) ? s.substring(start, end + 1) : s;
    }
}
```

解析失败时把 `status = "PARSE_FAILED"`、`raw_output` 和 `error_message` 记进建议表，再抛 `BusinessException(502, "AI 返回格式异常，请重试或手工修改")`。前端保留原来的简历文字，不清空输入框，也不吞掉异常返回空对象。

!!! warning "JSON 能解析不等于内容可信"
    格式合法只说明括号对上了。模型照样可能编造经历、输出不存在的分类代码，或返回超长字符串。解析之后必须再做业务校验。

## 结果入库与用户确认后保存

`Resume` 和 `ResumeAiSuggestion` 按 `DemoItem` 的 MyBatis-Plus 写法定义（`@TableName`、`@TableId`），各配一个 `BaseMapper`。

Controller 用 `ApiResponse` 和 `@CurrentUser User`（从 JWT 取出登录用户，不信任前端 `userId`），把生成和保存拆成两个接口：

```java
package com.course.scaffold.module.resume.controller;

import com.course.scaffold.common.result.ApiResponse;
import com.course.scaffold.module.auth.entity.User;
import com.course.scaffold.module.resume.entity.ResumeAiSuggestion;
import com.course.scaffold.module.resume.service.ResumeAiService;
import com.course.scaffold.security.annotation.CurrentUser;
import jakarta.validation.Valid;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;
import lombok.RequiredArgsConstructor;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/resume")
@RequiredArgsConstructor
public class ResumeAiController {

    public record ApplyRequest(
            @NotBlank(message = "内容不能为空") @Size(max = 10000) String finalContent) {}

    private final ResumeAiService resumeAiService;

    @PostMapping("/{resumeId}/ai-optimize")
    public ApiResponse<ResumeAiSuggestion> optimize(
            @PathVariable Long resumeId, @CurrentUser User currentUser) {
        return ApiResponse.success(resumeAiService.generateSuggestion(resumeId, currentUser.getId()));
    }

    @PostMapping("/suggestions/{suggestionId}/apply")
    public ApiResponse<Void> apply(
            @PathVariable Long suggestionId,
            @Valid @RequestBody ApplyRequest req,
            @CurrentUser User currentUser) {
        resumeAiService.applySuggestion(suggestionId, currentUser.getId(), req.finalContent());
        return ApiResponse.success();
    }
}
```

`ResumeAiService` 直接注入 [AI-01 接入大模型 API](01-llm-api.md) 的 `LlmClient`。调用模型不要包在 `@Transactional` 里，以免外部 HTTP 占着数据库连接。`applySuggestion` 才开短事务，并且用带状态条件的 `LambdaUpdateWrapper` 先把 `PENDING` 改成 `ACCEPTED`，影响行数为 0 就直接拒绝，防止连点两次都通过校验：

```java
private final LlmClient llmClient; // 来自 com.course.scaffold.module.ai

public ResumeAiSuggestion generateSuggestion(Long resumeId, Long userId) {
    Resume resume = resumeMapper.selectById(resumeId);
    if (resume == null || !resume.getUserId().equals(userId)) {
        throw new BusinessException(404, "简历不存在或无权操作");
    }
    String rawOutput = llmClient.chat(SYSTEM_PROMPT,
            "目标岗位：" + resume.getTargetRole() + "\n简历原文：\n" + resume.getContent());

    ResumeAiSuggestion record = new ResumeAiSuggestion();
    record.setResumeId(resumeId);
    record.setUserId(userId);
    record.setRawOutput(rawOutput);
    try {
        var parsed = jsonParser.parse(rawOutput);
        record.setStatus("PENDING");
        record.setSummary(parsed.summary());
        record.setSuggestionsJson(objectMapper.writeValueAsString(parsed.suggestions()));
        record.setOptimizedContent(parsed.optimizedContent());
        suggestionMapper.insert(record);
        return record;
    } catch (Exception e) {
        record.setStatus("PARSE_FAILED");
        String msg = e.getMessage() == null ? "parse error" : e.getMessage();
        record.setErrorMessage(msg.substring(0, Math.min(250, msg.length())));
        suggestionMapper.insert(record);
        throw new BusinessException(502, "AI 返回格式异常，请重试或手工修改");
    }
}

@Transactional
public void applySuggestion(Long suggestionId, Long userId, String finalContent) {
    ResumeAiSuggestion s = suggestionMapper.selectById(suggestionId);
    if (s == null || !s.getUserId().equals(userId)) {
        throw new BusinessException(404, "建议不存在或无权操作");
    }
    int updated = suggestionMapper.update(null, new LambdaUpdateWrapper<ResumeAiSuggestion>()
            .eq(ResumeAiSuggestion::getId, suggestionId)
            .eq(ResumeAiSuggestion::getUserId, userId)
            .eq(ResumeAiSuggestion::getStatus, "PENDING")
            .set(ResumeAiSuggestion::getStatus, "ACCEPTED"));
    if (updated == 0) {
        throw new BusinessException(400, "该建议已处理");
    }
    Resume resume = resumeMapper.selectById(s.getResumeId());
    if (resume == null || !resume.getUserId().equals(userId)) {
        throw new BusinessException(404, "简历不存在或无权操作");
    }
    resume.setContent(finalContent.trim());
    resumeMapper.updateById(resume);
}
```

放弃建议的接口也按同样方式把状态从 `PENDING` 改成 `REJECTED`。另外 [AI-01 接入大模型 API](01-llm-api.md) 里的 `LlmClient` 默认限制输出不超过 4000 字，如果整份简历比较长，可以按单个经历段落优化，或者调大那个上限。

## 分类和推荐的校验

做报修分类时，把数据库里启用的类别代码（`WATER`、`ELECTRIC`、`NETWORK` 等）写进提示词，模型返回后用 `allowedCodes.contains(code)` 校验，不在列表内就置空让用户手选；含“漏电”“冒烟”等词先由代码标成紧急。

做活动推荐时，先用 SQL 过滤掉过期、满员和无权限的记录，把带 `id` 的候选列表发给模型，返回后丢掉不在候选集里的 `id` 并去重。用户点报名时，报名接口还要重查一次名额。

## 验证样例

准备 5～10 条样例（正常、过短、半截 JSON、越权），实际跑完和不用 AI 的基线对比（手改简历、关键词分类、时间排序）。下面是需要覆盖的典型样例：

| 编号 | 样例 | 预期 |
| --- | --- | --- |
| T01 | 正常岗位简历 | 返回完整 JSON，未编造经历 |
| T02 | 两句话短简历 | 不编造，`riskNotes` 提醒补充 |
| T03 | 半截 JSON | 状态记为 `PARSE_FAILED`，原简历未变 |
| T04 | 他人账号调用 `apply` | 返回 `code` 404，无法修改 |
| T05 | 同一条建议连点两次 `apply` | 只有一次生效，另一次提示“该建议已处理” |

做完手里应有：分离的业务表和建议表、带围栏剥离与校验的解析器、复用 `LlmClient` 的生成与确认接口，以及上面这几类样例的实际验证结果。

[下一节：AI-05 工具调用与 MCP](05-tools-mcp-agents.md){ .md-button .md-button--primary }
