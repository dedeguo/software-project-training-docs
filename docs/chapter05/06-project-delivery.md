# 5.6 整理交付与 v1.0

测试通过、也能脱离 IDE 运行后，这一节做收尾：冻结版本，补齐 `README.md` 和 `doc/测试报告.md`，清理无关文件和敏感信息，然后给最终提交打 `v1.0` 标签。

## 冻结版本

交付前停止加新功能，也不在没有时间回归的情况下做大改动。遇到小问题时先判断它影不影响启动、登录、主要流程、数据或权限：影响就修完、回归、提交；不影响的排版问题记进 README 的“已知限制”。

先检查仓库当前状态：

```bash
git status
git log --oneline -10
git diff --check
```

确认没有漏提交的代码，也没有把临时文件混进工作区。

## 写好 README

README 面向第一次打开你项目的人，模板见[文档与任务模板](../doc-templates/index.md)。填写时重点核对这几处：

- 项目简介写清给谁用、解决什么问题，不只罗列框架名。
- 环境要求写明实际测过的 JDK、Node、Tomcat、MySQL 和 Docker 版本。
- 启动命令必须在本机实际跑通。用 `scaffold-springboot` 且开启 Flyway 时，提醒读者空库启动会自动建表；用 `sql/init.sql` 导入时，按 [5.4 节](04-deployment-preparation.md) 用 PowerShell 兼容的 `-e "source ..."` 写法，并带上库名 `scaffold`。
- 写清实际访问地址（Spring Boot 是 `http://localhost`，Servlet 是 `http://localhost/scaffold-servlet/`）和仅限本地演示的测试账号。
- 放 3～6 张最终版本的运行截图，每张下面用一句话说明是什么页面。
- 已知限制如实写明，例如仅完成本机部署验证、未接入真实支付或未修的 P2 问题。

## 整理测试报告

测试报告模板同样在[文档与任务模板](../doc-templates/index.md)。写的时候不用把几十条用例全贴进正文，把前面记录的内容汇总清楚：

- 基本信息写清对应的版本或标签、测试日期、运行环境和部署方式。
- 测试范围里明确列出未测项（如高并发压测、真实支付、旧版浏览器）。
- 执行结果按类别统计实际跑过的用例数、通过数、失败数和阻塞数，不要填没执行过的数字。
- 缺陷与回归挑关键问题写清现象、原因、修复提交和回归结果（参考 [5.3 节](03-defect-regression.md) 的 `BUG-002` 写法）。
- 结论写明边界，例如“当前 `v1.0` 已通过启动、登录、权限、主要流程和本机 Docker 验证；P0 缺陷已修复并回归，遗留的窄屏排版问题不影响主要功能”，不写“系统没有任何问题”。

## 清理无关文件和密钥

提交和打包前确认仓库里不含这些内容：`node_modules/`、`target/`、`dist/`、`*.war`、`*.jar`（除非老师另外要求）、`logs/`、数据库备份、`uploads/` 里的临时文件、`.env`、`application-local.yml`、`.idea/`，以及真实密码、API Key 或支付私钥。

用 [5.4 节](04-deployment-preparation.md) 的搜索命令再扫一遍项目目录。如果发现真实密码或密钥已经推到了远程仓库，单删文件没用，历史记录里还在，去对应平台作废重换，详见[学习与 AI 协作规范](../guide/learning-method.md)。

## 打 `v1.0` 标签

工作区干净、README 和测试报告都已更新并提交后，给最终提交打附注标签：

```bash
git tag -a v1.0 -m "课程项目最终交付版本"
git tag
git show v1.0
```

有远程仓库（Gitee 或 GitHub）的话，把分支和标签一起推上去：

```bash
git push origin main     # 分支名按你实际的改
git push origin v1.0
```

答辩后再改代码，不要覆盖 `v1.0` 标签；修小问题打 `v1.0.1`，加新功能打 `v1.1`。

## 学习通提交

学习通交两个附件（实训报告 Word 文档和包含需求、设计、UI 原型、测试报告及源码的压缩包），具体用 `git archive` 打包排除 `node_modules` 和 `target` 的方法以及提交前核对项，见 [6.5 节](../chapter06/05-project-retrospective.md)。截止和答辩时间以老师当期通知为准。

[进入第六篇：答辩与课程报告](../chapter06/index.md){ .md-button .md-button--primary }
