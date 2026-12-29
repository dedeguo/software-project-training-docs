# 1.3 给 AI 立规则：AGENTS.md

每次新建对话，AI 都不记得上次说过什么。你昨天告诉它“这个项目用 Tomcat 11，不要写 `javax.servlet`”，今天它照样可能写错。把这类要求写进项目根目录的 `AGENTS.md`，AI 每次开工前都会先读，就不用你一遍遍重复。

这一节给图书管理系统写一份 `AGENTS.md`，然后做个小测试，确认它真的生效。

## 几个容易混的名字

| 名称 | 是什么 | 例子 |
| --- | --- | --- |
| `AGENTS.md` | 项目根目录的说明文件，多数 AI 编程工具都认 | “数据库访问必须经过 DAO” |
| Rules | Trae 自己的规则，放在 `.trae/rules/` 下 | “回答用中文” |
| Skill | 一类任务的操作步骤，用到时才加载 | `system-design`、`agent-browser` |
| MCP | 让 AI 连接外部工具 | 连上 MySQL，直接问它库里有哪些表 |

课程项目用 `AGENTS.md` 就够了，换工具也不用重写。MCP 等需要时再配，每多接一个，AI 能动的东西就多一样，尤其是能写数据库的那种，接之前要想清楚。

在 Trae 里要确认一下设置：打开“设置 → 规则”，把“将 `AGENTS.md` 包含在上下文中”打开。不同版本的菜单位置会变，找不到就查 [Trae 的规则文档](https://docs.trae.cn/solo/rules?_lang=zh)。

## 写什么

只写两类内容：AI 自己看不出来的，和它犯过的错。“代码要规范”“注意质量”这种话写了也没用，AI 不知道该怎么执行。

下面这份可以直接放进 `book_template` 根目录，再按自己的情况改：

```markdown
# 校园图书管理系统开发约定

## 项目
- Java 17 + Jakarta Servlet（Tomcat 11）+ JDBC/Druid + MySQL 8 + 原生 HTML/CSS/JS，Maven 打 WAR 包。
- 分层：controller → service → dao → entity，公共代码放 common / util，过滤器放 filter。
- 应用上下文 `/book`，本机端口 8080。

## 改代码前
- 先读 `doc/需求分析说明书.md` 和 `doc/系统设计说明书.md`。`doc/archive/` 是旧文档，不要参考。
- 说明准备改哪些文件、为什么改，等我确认后再动手。
- 文档和代码对不上时先告诉我，不要自己选一个。

## 约定
- 接口统一返回 `{"code":200,"message":"...","data":...}`。
- `action` 放在查询参数里（如 `/api/auth?action=login`），业务字段放 JSON 请求体。
- 当前用户从 Session 里取，不接受前端传来的 userId。
- Controller 里不写 SQL；SQL 一律用 PreparedStatement。
- 借书、还书的多条写操作放在同一个事务里。

## 不要做
- 不改表结构、不加新依赖，除非我同意。
- 不把数据库密码写进会提交的文件。
- 不改和当前任务无关的代码。

## 做完以后
- 执行 `mvn clean package`，确认能通过。
- 告诉我改了什么、怎么验证的、还有什么没做。
```

“`action` 放在查询参数里”这条看着奇怪，它来自一次真实的返工：前端把 `action` 写进了 JSON 请求体，后端用 `getParameter("action")` 读不到，过滤器以为是没登录的请求，返回 401，页面又跳回登录页。看上去就是点了登录没反应，查了半天。把这条写进规则之后，AI 就不会再犯。

你的规则也应该这样长出来。开始时有十来条就行，每发现 AI 犯一次错，就补一条。带练仓库的 `M8-m8-done` 标签里有一份做到后期的 [AGENTS.md](https://gitee.com/javaweb-dev-tech/lab2_2/blob/M8-m8-done/book_template/AGENTS.md)，可以看看它最后长成什么样。

!!! warning "规则要和项目对得上"
    不要从网上抄一份 Spring Boot 的规则放进 Servlet 项目。规则里提到的文件、框架、类名在项目里找不到，AI 反而会照着它去造一个出来。

## 试一下有没有生效

新建对话，发一个小任务：

```text
我想给图书列表加一个按作者搜索的功能，先说说你打算怎么做，不要改代码。
```

看它的回答里有没有这几点：提到读了哪两份说明书，列出了要改的文件，查询用的是 `PreparedStatement`，最后停下来等你确认。如果它上来就贴一大段代码，多半是 `AGENTS.md` 没被读到，回去检查设置，或者在对话里用 `@AGENTS.md` 指给它。

[下一节：按里程碑开发](04-development.md){ .md-button .md-button--primary }
