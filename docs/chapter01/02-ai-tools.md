# 1.2 准备环境和工具

这一节把后面要用的东西一次装好：Java 开发环境、Trae、课程插件和几个技能包。机房电脑大多已经装了一部分，先检查，缺什么补什么。

## 检查开发环境

打开 Trae，新建一个对话，直接问它：

```text
检查一下本地电脑是否安装了 java、git、maven、nodejs、python，列出版本和安装位置。
缺什么先告诉我，不要直接安装。
```

对照下表看结果：

| 软件 | 版本 | 说明 |
| --- | --- | --- |
| JDK | 17 或以上 | `JAVA_HOME` 也要指到这个版本，光改 `Path` 不够 |
| Maven | 3.8 或以上 | 课堂用的是 3.9.11 |
| MySQL | 8.0 | 5.5 跑不了课程案例，机房旧机器要重装 |
| Tomcat | 11 | 代码里的包名是 `jakarta.servlet.*`，用 Tomcat 9 会报找不到类 |
| Node.js | 18 或以上 | 安装技能包要用 `npx` |
| Git | 任意较新版本 | |
| IDEA | 任意较新版本 | 装 SmartTomcat 插件 |
| Postman | 最新版 | 接口测试 |

Node.js 和 MySQL 双击安装包一路下一步即可。Maven 是压缩包，要自己配环境变量，这种活可以交给 AI：

```text
Maven 压缩包在 D:\软件包\maven-3.9.11.rar，帮我解压安装并配置好环境变量。
再检查一下 JAVA_HOME，要指向 JDK 17。
```

改完环境变量要重新打开终端才生效。最后自己敲一遍确认：

```bash
java -version
mvn -version
node -v
```

`mvn -version` 的输出里有一行 Java version，它必须也是 17。如果显示的是 1.8，说明 `JAVA_HOME` 还指着旧 JDK。

## Trae

课程以 Trae 为主（课堂上用的是 TraeCode），你习惯用 Claude Code、Codex 也可以。它和网页版聊天工具的区别在于能直接读你的工程、改文件、跑命令、看报错。

![Trae 界面](../assets/imgs/ai-tools/trae_preview2.png){ width="100%" .shadow }

刚开始用，记住三个操作就够了：

- 输入 `@` 或把文件拖进对话框，指定它要读的文件。
- 选中看不懂的代码，“添加到对话”，让它逐行解释。
- 内置浏览器可以直接预览页面，也能让 AI 自己点页面做测试。

写一个小程序试试手，看它能不能完成生成、编译、运行整个过程：

```text
帮我写一个 java 的 helloworld 程序，并打印 jdk 版本，编译运行。
```

!!! tip "积分不够用时"
    Trae 的免费额度用完后，可以接校内的共享平台，或者自己申请 DeepSeek、魔搭等平台的 API。配置方法见扩展篇[接入大模型 API](../extension-ai/01-llm-api.md)。

## CourseMind 插件

AI 使用情况会计入课程成绩，由 Trae 里的 CourseMind 插件统计，所以要在开始做项目之前装好，不要拖到期末。

1. 在 Trae 的扩展面板里选择从 VSIX 安装，选课程软件包里的 `chende.coursemind-0.9.2.vsix`。
2. 用老师给的账号登录。
3. 按[课堂笔记](https://www.kdocs.cn/l/ccEucbAbzvMP)里的截图配置 Hook，插件靠它记录你和 AI 的对话。

机房和自己的电脑都要装。换电脑做项目时，先确认插件是登录状态。

## 课程技能包

技能（Skill）是写给 AI 看的操作说明，装好以后，AI 会按说明里的步骤带你做，而不是凭感觉直接给一份成品。课程准备了一套，覆盖选题到写报告。

在**你的项目根目录**打开终端执行：

```bash
npx @dedeguo/software-project-training-skills --tool trae
```

技能会装进 `.trae/skills/`。重新打开项目，或者新建一个对话，问一句：

```text
现在安装了哪些技能？
```

能列出下面这些就装好了：

| 技能 | 什么时候用 |
| --- | --- |
| `topic-selection` | 选题、写立项书 |
| `requirements-analysis` | 写需求分析说明书 |
| `requirements-review` | 交需求文档之前自查 |
| `system-design` | 写系统设计说明书 |
| `system-design-review` | 开始写代码前检查设计 |
| `course-report` | 期末写课程报告 |

技能是跟着项目走的，换一个项目目录要重新装一次。

## Superpowers-zh

[superpowers-zh](https://github.com/jnMetaCode/superpowers-zh) 是一套通用的编程技能，管的是写代码的习惯：需求不清楚时先提问，动手前先列计划，报错时先定位再改。同样在项目根目录安装：

```bash
npx superpowers-zh --tool trae
```

装完可以拿这句话试一下：

```text
给用户模块增加批量导出功能。
```

没装的时候，AI 多半直接开写。装好以后，它通常会先问你导出什么格式、数据有多少、哪些人能导出。这几个问题确实应该先想好再动手。

不想要了就执行 `npx superpowers-zh@latest --uninstall`。

## 选装：用 AI 学 JDBC

如果 JDBC、连接池这些内容已经忘得差不多，先别急着做图书系统。仓库里的 `lab2_2/vibe_learning` 是一个练习工程，自带 `ai-assisted-jdbc-learning` 技能，会按讲概念、写最小示例、带你改、布置练习、批改的顺序来教。用 Trae 单独打开这个目录，告诉它你想学什么就行。

[下一节：给 AI 立规则](03-ai-rules.md){ .md-button .md-button--primary }
