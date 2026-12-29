# AI-07 从零写一个迷你编程智能体

前面在 [AI-05 工具调用与 MCP](05-tools-mcp-agents.md) 看过工具调用是怎么回事，这一节亲手做一个命令行迷你编程智能体：能和你多轮对话，还能在指定目录里列文件、读文件、改文件，完成创建并修改 `HelloWorld.java` 的小任务。

不用 Spring Boot 或智能体框架，只需要 JDK 17、Maven、JDK 自带的 `HttpClient` 和 Jackson。新建一个空目录，用 Trae 或其他 AI 编程工具打开，按顺序发送下面三轮提示词，每完成一轮先运行检查，再发下一轮。

## 准备环境

在终端确认本机有 JDK 17 及以上和 Maven 3.9 及以上：

```bash
java -version
mvn -version
```

另外准备一套兼容 OpenAI Chat Completions API 的配置：向老师或平台申请的 `OPENAI_API_KEY`；接口基础地址 `BASE_URL`（如 DeepSeek 官方 `https://api.deepseek.com`，或校园网内可用的 WorkBuddy Manager `http://10.50.79.225:7864/v1`）；以及当前可用的模型名 `MODEL`（课堂用过 `deepseek-flash`、`deepseek-v4.1-flash`、`space-bunny`，以平台当前列表为准）。

## 第 1 轮：实现命令行聊天

把下面这段提示词原样发给 AI 编程工具：

```text
请帮我从零开发一个迷你的 Java 命令行编程智能体，分阶段完成，现在只实现聊天。
使用 Java 17、Maven、JDK HttpClient 和 Jackson，不用 Spring Boot 或智能体框架。
调用 OpenAI 兼容的 Chat Completions API，从 .env 读取 OPENAI_API_KEY、BASE_URL、MODEL。
提供 .env.example，把真实 .env 加入 .gitignore，不输出密钥。
支持终端输入、模型回复、多轮对话和 /exit 退出，并处理常见请求错误。
直接在当前空目录创建项目，不下载或读取其他现成项目。
完成后给我配置方法、编译和启动命令，简要解释核心代码。
后续每轮只完成我当前要求的功能，不自行扩展。
```

做完后检查项目里有没有 `.env.example`，以及 `.gitignore` 是否排除了 `.env`。然后复制一份 `.env` 填好真实配置，按 AI 给的命令编译启动（没有可用配置先找老师确认，不把密钥贴进 AI 对话框）。在终端先输入 `我叫小明`，再问 `我叫什么`，能答出“小明”说明多轮上下文是通的；最后输入 `/exit` 确认能正常退出。

## 第 2 轮：增加文件工具

第一轮跑通后，再发第二轮提示词：

```text
给当前程序增加三个本地工具，先单独验证，不接入模型调用：
1. list_files(path)：列出目录中的文件。
2. read_file(filename)：读取文本文件。
3. edit_file(path, old_str, new_str)：old_str为空时创建新文件，否则替换唯一匹配的旧文本。
所有操作只允许在项目的 workspace 目录内，阻止绝对路径、..和符号链接越界。
不读取 .env 和 .git；创建时不覆盖已有文件，修改前显示内容并让我确认。
参数错误、文件不存在或匹配失败时返回明确错误，不导致程序退出。
提供简单的离线验证方法，并解释三个工具的作用。
```

按 AI 给的离线验证方法，在 `workspace` 里依次创建、读取、替换一个测试文件，再打开磁盘上的文件看内容是否真的变了。顺手试一下 `../pom.xml` 和 `.env`，应该被拒绝并给出提示，程序不退出；再传入不存在的文件名或找不到匹配项的 `old_str`，确认返回了明确错误信息。

## 第 3 轮：接通智能体循环

前两轮确认没问题后，发第三轮把聊天和工具接起来：

```text
把聊天和文件工具接起来，实现迷你编程智能体。
在 system 提示词中说明三个工具的名称、作用和参数。
约定模型需要工具时只输出一行，例如：
tool: read_file({"filename":"HelloWorld.java"})
程序识别整条回复中的合法工具调用，执行后把真实结果包装为 tool_result(JSON)，
作为 user 消息加入历史，再请求模型；模型普通回复时结束本次任务。
这轮使用文本协议，不使用 API 原生 tool_calls。
格式错误不执行，回填错误；修改已有文件前先读取；拒绝写入后不再继续写入。
每次任务最多请求模型10次。显示工具执行日志，不泄露密钥。
没有实际编译运行时，不得声称代码运行成功。
完成后让我运行验证，并简要解释“调用模型→执行工具→回填结果”的循环。
```

这一轮故意用文本协议而不是 API 原生的 `tool_calls`，在控制台上能直接看到模型输出的 `tool: ...` 和程序回填的 `tool_result(...)`，更容易看懂执行过程。

这个循环其实就是一个嵌套的 `while`：外层读用户输入，内层不断调模型、执行工具、回填结果：

```mermaid
flowchart TD
    A["把 system 提示词和完整对话发给模型"] --> B{"回复里有 tool: NAME(JSON) ?"}
    B -- "有" --> C["校验路径与参数，必要时让用户确认"]
    C --> D["执行工具，把 tool_result(JSON) 追加进对话"]
    D --> E{"达到 10 次上限?"}
    E -- "否" --> A
    E -- "是" --> F["停止并提示上限"]
    B -- "没有" --> G["打印普通回复，回到等待用户输入"]
```

启动程序后，先后输入下面两条任务，出现写入确认时先核对内容再确认：

```text
在工作区创建 HelloWorld.java，使用不带 package 声明的 HelloWorld 类，输出 Hello Mini Agent。
```

```text
读取刚才的文件，把输出改成“你好，编程智能体”。
```

完成后打开 `workspace/HelloWorld.java`，确认文件已经创建并改好。想验证代码能不能跑，自己用 `javac` 和 `java` 编译运行一次。

## 参考实现与差异说明

老师在 Gitee 放了一个单类参考实现：[CodingAgent](https://gitee.com/javaweb-dev-tech/CodingAgent)。

它只有一个类 `src/main/java/edu/wtbu/codeagent/CodingAgent.java`，依赖 `jackson-databind` 2.18.2 和 `java-dotenv` 5.2.2，请求里把 `max_tokens` 设成了 5000。在项目根目录配好 `.env` 后这样编译运行：

```bash
mvn -q -DskipTests compile
mvn -q exec:java
```

参考实现比上面三轮提示词简化了不少，对照代码时留意这些差异：

| 对比项 | 上面三轮课堂提示词 | 参考仓库 `CodingAgent.java` |
| --- | --- | --- |
| 目录限制 | 只允许操作 `workspace` 内，阻止绝对路径、`..` 和符号链接越界，禁读 `.env`/`.git` | 没有限制，`resolveAbsPath` 支持 `~` 展开和任意路径 |
| 写入保护 | 创建不覆盖已有文件，修改前显示内容并让用户确认 | 没有确认，`old_str` 为空时直接覆盖文件 |
| `old_str` 替换规则 | 替换唯一匹配的旧文本 | 只替换首个匹配（`original.indexOf(oldStr)`） |
| 退出方式 | 输入 `/exit` | `Ctrl+C` 或 `Ctrl+D`（输入流结束） |
| 格式错误 | 不执行并回填错误给模型 | `extractToolInvocations` 遇到解析异常静默忽略；只有未知工具名会回填 `unknown tool` |
| 工具抛异常 | 返回明确错误，不退出程序 | 方法直接 `throws Exception`，抛异常会导致程序退出 |
| 循环上限 | 每次任务最多请求模型 10 次 | 内层 `while (true)` 没有次数上限 |

另外，`list_files` 在参考实现里只列出直接子条目（不递归）。

!!! warning "运行参考仓库前先建空目录"
    `CodingAgent.java` 没有 `workspace` 限制也没有写入确认，克隆下来试跑时放在专门的测试空目录里，不要在重要项目目录下执行。

## 常见报错排查

| 现象 | 原因和解决办法 |
| --- | --- |
| `IllegalStateException: Missing environment variable: XXX` | 当前工作目录下缺少 `.env`，或变量名拼错，对照 `.env.example` 检查 |
| HTTP 401 | `OPENAI_API_KEY` 填错、过期或已失效 |
| HTTP 404 | `BASE_URL` 路径不对，一般应指向兼容服务的 `/v1` 根路径（代码会自动拼 `/chat/completions`） |
| HTTP 400 `请求体不是合法 JSON`（但请求体明明合法） | Java `HttpClient` 在明文连接上默认会带 `Upgrade: h2c` 等 HTTP/2 升级头，部分网关遇到这些头会解析不出请求体，加 `.version(HttpClient.Version.HTTP_1_1)` 强制 HTTP/1.1 |
| 模型一直不调用工具 | 检查模型是否支持 Chat Completions API，以及回复是不是严格单行 `tool: NAME(JSON)`；有些模型喜欢在前面加解释文字或包代码围栏 |
| `mvn: command not found` / `invalid source release` | Maven 没装或没加进 `PATH`；JDK 低于 17，把 `JAVA_HOME` 切到 17 及以上 |

参考仓库里避开 HTTP 400 升级头问题的写法如下（加在 `HttpRequest.newBuilder()` 上）：

```java
HttpRequest request = HttpRequest.newBuilder()
        .uri(URI.create(url))
        .version(HttpClient.Version.HTTP_1_1)
        .timeout(Duration.ofMinutes(5))
        .header("Authorization", "Bearer " + API_KEY)
        .header("Content-Type", "application/json")
        .POST(HttpRequest.BodyPublishers.ofString(MAPPER.writeValueAsString(body), StandardCharsets.UTF_8))
        .build();
```

做完这一节，你手里会有一个能独立运行、带 `workspace` 限制和写入确认的迷你编程智能体，以及在 `workspace/HelloWorld.java` 里生成并修改过的代码。如果写进课程报告或答辩演示，记得说明协议是文本约定而不是原生 `tool_calls`，并如实贴出自己测过的运行过程。

[返回扩展篇导读](index.md){ .md-button .md-button--primary }
