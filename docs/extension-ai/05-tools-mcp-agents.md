# AI-05 工具调用与 MCP

普通对话只能用提示词里已有的内容。用户问“北京今天的天气怎么样？”或“我那条申请审核到哪一步了？”，模型自己查不到最新数据。工具调用（Tool Calling）解决的就是这件事：模型先提出一个结构化请求，你的程序去查真实数据，再把结果放回对话里，让模型组织回答。

这一节先区分 Tool Calling、MCP 和智能体三个概念，用课堂上的 `get_weather` 例子和三个 MCP 案例（MySQL、高德地图、Blender）把原理看懂，再给出一个能放进 `scaffold` 脚手架的只读工具示例。想亲手从零写一个命令行智能体，看 [AI-07 从零写一个迷你编程智能体](07-mini-coding-agent.md)。

## 三个概念的区别

| 概念 | 解决什么问题 | 必须依赖另外两个吗 |
| --- | --- | --- |
| Tool Calling | 让模型用固定 JSON 格式提出想调用的工具和参数 | 不需要 MCP，也不一定是智能体 |
| MCP（模型上下文协议） | 用统一协议连接 AI 应用和外部工具、资料、提示模板 | 不等于智能体 |
| 智能体（Agent） | 围绕一个目标循环执行“调模型 → 调工具 → 看结果 → 再调模型”，直到完成或达到上限 | 可以用原生 Tool Calling、MCP，也可以用纯文本协议 |

实际项目里，查一条业务状态往往只需要一轮工具调用，不用强行搭成多步智能体。

## 工具调用过程（`get_weather` 例子）

课堂上用硅基流动的接口演示过 `get_weather`。下面是一次请求体（把 `<你的 API Key>` 换成自己的）：

```http
POST https://api.siliconflow.cn/v1/chat/completions
Authorization: Bearer <你的 API Key>
Content-Type: application/json

{
  "model": "deepseek-ai/DeepSeek-V4-Flash",
  "messages": [
    {
      "role": "user",
      "content": "北京今天的天气怎么样？"
    }
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "查询指定城市的天气",
        "parameters": {
          "type": "object",
          "properties": {
            "city": {
              "type": "string",
              "description": "城市名"
            }
          },
          "required": ["city"]
        }
      }
    }
  ],
  "tool_choice": "auto"
}
```

模型在 `choices[0].message` 里不会直接报气温，课堂记录里返回的结果结构如下（请求 ID 和调用 ID 已脱敏）：

```json
{
  "id": "<请求ID>",
  "object": "chat.completion",
  "model": "deepseek-ai/DeepSeek-V4-Flash",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "",
        "reasoning_content": "The user asks about Beijing's weather today. I should query the weather tool.",
        "tool_calls": [
          {
            "index": 0,
            "id": "<调用ID>",
            "type": "function",
            "function": {
              "name": "get_weather",
              "arguments": "{\"city\": \"北京\"}"
            }
          }
        ]
      },
      "finish_reason": "tool_calls"
    }
  ],
  "usage": {
    "prompt_tokens": 289,
    "completion_tokens": 61,
    "total_tokens": 350,
    "completion_tokens_details": {
      "reasoning_tokens": 17
    }
  }
}
```

看三个字段就能明白流程：`finish_reason` 是 `"tool_calls"` 而不是 `"stop"`，说明模型在等你帮它调工具；`function.name` 是 `"get_weather"`，`function.arguments` 是转义后的 JSON 字符串 `"{\"city\": \"北京\"}"`，需要再解析一次。**模型只是提出调用，并没有去查天气。** 实际发 HTTP 请求、查数据库、读文件的都是你自己的程序。

整个来回是这样的：

```mermaid
sequenceDiagram
    participant U as 用户
    participant A as 你的程序
    participant M as 大模型 API
    participant T as 天气接口/数据库
    U->>A: 北京今天的天气怎么样？
    A->>M: messages + tools 声明
    M-->>A: finish_reason=tool_calls, get_weather({"city":"北京"})
    A->>T: 程序实际执行查询
    T-->>A: 晴，22°C（示例数据）
    A->>M: 追加 assistant 消息和 role=tool 结果
    M-->>A: 今天北京晴，22°C（示例回答）
    A-->>U: 展示最终回答
```

第二次请求时，把上一轮模型返回的 `assistant` 消息放进 `messages`，再追加一条 `role: "tool"`、`tool_call_id` 对应的结果消息。模型拿到结果后，才会给出最终回答。

除了 API 原生的 `tools` 和 `tool_calls`，课堂上也见过约定式文本协议：在 system 提示词里让模型输出 `<tool_call>{...}</tool_call>` 或单行 `tool: read_file({"filename":"HelloWorld.java"})`，由本地代码逐行解析。[AI-07 从零写一个迷你编程智能体](07-mini-coding-agent.md) 用的就是文本协议，调试时方便肉眼查看；正式项目接入支持原生 `tool_calls` 的模型时，优先用原生字段。

## 放进项目里怎么用

在 Spring Boot 项目里接入工具，先写一个只读工具和一个允许列表注册表就行。下面是适配 `com.course.scaffold` 脚手架的示例，用来查询当前登录用户在 `demo_item` 表里的条目（`DemoItem` 和 `DemoItemMapper` 都是脚手架现成的类）：

```java
package com.course.scaffold.module.ai;

import com.baomidou.mybatisplus.core.conditions.query.LambdaQueryWrapper;
import com.course.scaffold.common.exception.BusinessException;
import com.course.scaffold.module.demo.entity.DemoItem;
import com.course.scaffold.module.demo.mapper.DemoItemMapper;
import com.fasterxml.jackson.databind.JsonNode;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Component;

import java.util.List;
import java.util.Map;
import java.util.function.BiFunction;

@Component
@RequiredArgsConstructor
public class ProjectToolRegistry {

    private final DemoItemMapper demoItemMapper;

    public record ToolItemView(Long id, String title, String status) {
    }

    /** 只读工具允许列表：工具名 -> (参数 JSON, 当前登录用户 ID) -> 返回给模型的最小结果 */
    private Map<String, BiFunction<JsonNode, Long, Object>> handlers() {
        return Map.of(
                "list_my_demo_items", this::listMyDemoItems,
                "get_my_demo_item", this::getMyDemoItem
        );
    }

    public Object execute(String toolName, JsonNode args, Long currentUserId) {
        if (currentUserId == null) {
            throw new BusinessException(401, "未登录");
        }
        BiFunction<JsonNode, Long, Object> handler = handlers().get(toolName);
        if (handler == null) {
            throw new BusinessException(400, "不允许调用的工具: " + toolName);
        }
        return handler.apply(args, currentUserId);
    }

    private List<ToolItemView> listMyDemoItems(JsonNode args, Long currentUserId) {
        int limit = args == null ? 10 : Math.min(Math.max(args.path("limit").asInt(10), 1), 20);
        return demoItemMapper.selectList(
                        new LambdaQueryWrapper<DemoItem>()
                                .eq(DemoItem::getUserId, currentUserId)
                                .orderByDesc(DemoItem::getId)
                                .last("LIMIT " + limit))
                .stream()
                .map(it -> new ToolItemView(it.getId(), it.getTitle(), it.getStatus()))
                .toList();
    }

    private ToolItemView getMyDemoItem(JsonNode args, Long currentUserId) {
        if (args == null || !args.path("id").canConvertToLong()) {
            throw new BusinessException(400, "参数 id 必须为整数");
        }
        long id = args.path("id").asLong();
        DemoItem item = demoItemMapper.selectOne(
                new LambdaQueryWrapper<DemoItem>()
                        .eq(DemoItem::getId, id)
                        .eq(DemoItem::getUserId, currentUserId));
        if (item == null) {
            throw new BusinessException(404, "条目不存在或无权查看");
        }
        return new ToolItemView(item.getId(), item.getTitle(), item.getStatus());
    }
}
```

写这类工具时留意四件事。身份不从模型参数里取，`currentUserId` 来自 Controller 的 `@CurrentUser User`，SQL 里带上 `eq(DemoItem::getUserId, currentUserId)`，模型即使伪造了 `userId` 也不会生效。注册表就是白名单，`handlers().get(toolName)` 找不到就直接拒绝。返回字段保持最少，只给 `id`、`title`、`status`，不把整个用户实体序列化给模型。第一次先做只读工具，写操作需要用户确认后再执行，并且限制单次任务的最大调用轮数（例如 3～5 轮）和超时时间。

!!! warning "不要把万能工具交给模型"
    不要给在线 Web 用户开放 `execute_sql(sql)`、`run_shell(command)` 或无限制的文件读写工具。用户输入和工具返回值里都可能夹带提示注入指令，给了万能工具就很难控制权限边界。

## MCP：把工具和资料接成统一接口

如果每个 AI 应用都要自己对接 MySQL、高德地图、Blender，重复工作会很多。MCP（Model Context Protocol，模型上下文协议）定义了通用协议，把提供能力的一方叫做 MCP Server，把使用能力的 AI 应用叫做 MCP Host（如 Trae），Host 里为每个连接维护一个 MCP Client。

一个 MCP Server 通常提供三类能力：

| 能力 | 作用 | 例子 |
| --- | --- | --- |
| Tools | 可执行的动作或查询 | 查当前数据库有哪些表、规划步行路线 |
| Resources | 只读的上下文资料 | 办事指南、项目文档 |
| Prompts | 预先写好的提示模板 | 固定的代码审查或材料整理问法 |

传输方式主要有两种：`stdio`（本地起子进程，用标准输入输出通信）和 HTTP 传输（课堂高德示例用的是 `sse`，新版本协议也定义了 Streamable HTTP，接入时按服务端文档填写）。

## 课堂见过的三个 MCP 案例

下面三个案例都是课堂演示过的，可以在 Trae 里配一个体验一下 MCP 的效果。

### 1. MySQL MCP

接好后直接问：`MySQL mcp 查询一下当前数据库有哪些表`，省去了切到数据库客户端执行 `SHOW TABLES` 的步骤。连接时使用测试库或只读账号，不要连有重要数据的正式库。

### 2. 高德地图 MCP

课堂用的是魔搭托管的 SSE 服务，配置大致如下（把 `<你的实例ID>` 换成自己申请的地址）：

```json
{
  "mcpServers": {
    "amap-maps": {
      "type": "sse",
      "url": "https://mcp.api-inference.modelscope.net/<你的实例ID>/sse"
    }
  }
}
```

课堂里用它把导览页改成了美食路线，提示词大概是：

```text
搜集一下粮道街的一些美食店，找到它们的坐标。
将 amap-demo.html 改成粮道街美食旅游路线
```

同理也可以改成自己学校的校园导览地图。

### 3. Blender MCP

用来让 AI 直接操作 Blender 建 3D 模型。先装好 `uv`，再执行：

```bash
uvx blender-mcp install-addon
```

在 Blender 的 `Edit → Preferences → Add-ons` 里勾选启用 `MCP for Blender`，在 3D 视图按 `N` 打开侧栏 `MCP for Blender`，点 `Start MCP Server`。Trae 配置如下（用到第三方生成服务时再自行通过环境变量补密钥）：

```json
{
  "mcpServers": {
    "Blender": {
      "command": "uvx",
      "args": ["blender-mcp"]
    }
  }
}
```

连上以后就可以发：`使用blender 创建一个银色金属小机器人、蓝色发光眼睛、挥手姿势、展示台和摄影棚灯光`。

接入任何第三方 MCP Server 之前，先看清楚它能访问哪些本地文件、数据库和账号凭据，来源不明的不要装。

## 项目里要不要上 MCP

| 情况 | 建议 |
| --- | --- |
| 只有你自己项目里的一个页面在用 | 直接用前面那种普通 Java 白名单类，简单好维护 |
| 同一套工具要给多个 AI 工具复用，或要接现成的地图、数据库、文档能力 | 再考虑用 MCP Server |

协议细节和各语言 SDK 见 [MCP 官方文档](https://modelcontextprotocol.io/docs/getting-started/intro)。

## 观察智能体是怎么跑的

动手写智能体前，如果想看模型每一步发了什么、调了什么工具、用了多少 token，可以启动课堂演示过的 DeepSeek Harness：

```bash
npx --registry=https://registry.npmmirror.com @deepseek-ai/dsh web
```

打开网页配好模型 API，发一个多步任务，在轨迹界面里就能看到完整的思考与工具调用过程。

这一节你应该分清了三件事：模型只提出调用意图而实际执行的是你的程序、怎么用白名单和 `@CurrentUser` 约束项目里的只读工具、MCP 在 AI 工具和外部能力之间起什么作用。想亲手写一个循环，可以接着看 [AI-07 从零写一个迷你编程智能体](07-mini-coding-agent.md)。

[下一节：AI-06 测试与演示](06-testing-delivery.md){ .md-button .md-button--primary }
