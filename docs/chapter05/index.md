# 第五篇：测试、部署与交付

第四篇做完后，你的项目在 IDEA 或 VS Code 里已经能跑、能演示。这一篇把它整理成可以提交的 `v1.0`：按用例测一遍主要流程和权限，修掉关键问题并做回归，理清配置和数据库，脱离 IDE 用本机 Docker 或 Tomcat 跑起来，最后打标签交付。

本篇面向你自己的项目。Postman、IDEA 的 `.http` 文件、`agent-browser` 安装以及独立 Tomcat WAR 部署，在 [1.5 节](../chapter01/05-deployment.md) 已经演示过，这里直接沿用。AI 协作和提交规范见[学习与 AI 协作规范](../guide/learning-method.md)。

## 本篇路线

| 小节 | 要做的事 | 留下的文件 |
| --- | --- | --- |
| [5.1 制定测试计划](01-test-plan.md) | 确认基线版本，定测试范围、环境、数据和优先级 | `doc/测试计划.md` |
| [5.2 编写并执行测试](02-test-cases.md) | 拆出可执行用例，跑接口和页面，存截图 | 用例记录、`doc/test/阶段名/` |
| [5.3 缺陷管理与回归测试](03-defect-regression.md) | 记录失败现象，查根因、做最小修复并回归 | `doc/缺陷清单.md`、回归结果 |
| [5.4 部署准备](04-deployment-preparation.md) | 核对配置、环境变量、数据库初始化和构建产物 | 可复现的配置与构建脚本 |
| [5.5 部署验证](05-deployment-verification.md) | 脱离 IDE 用 Docker 或 Tomcat 启动并重走流程 | `doc/部署验证记录.md` |
| [5.6 整理交付与 v1.0](06-project-delivery.md) | 冻结版本，完善 README 和测试报告，清理并打标签 | `README.md`、`doc/测试报告.md`、`v1.0` 标签 |

## 四类测试场景

随机点几下页面不算测试。每个主要功能至少从下面四个角度过一遍：

| 场景 | 要检查什么 | 图书系统里的例子 |
| --- | --- | --- |
| 正常场景 | 按正常步骤操作，提示、接口、数据库都正确 | 借阅后 `available_copies` 减 1，应还日期为 30 天后 |
| 业务失败 | 条件不满足时能拒绝，不产生脏数据 | 借满 5 本再借第 6 本被拒绝，库存不变 |
| 权限控制 | 未登录或越权时由后端拒绝 | 普通用户调 `/api/admin/books?action=list` 返回 403 |
| 边界与重复 | 空值、连点、重复操作、历史数据是否正常 | 连点 3 次借阅只多 1 条记录；删除有历史借阅的书不报 500 |

## 两条路线的部署要求

不要求买云服务器。关掉 IDEA 里运行的服务后，浏览器仍能访问、主要流程仍能走通，即达到本篇要求。

| 技术路线 | 本地开发 | 最低部署要求 |
| --- | --- | --- |
| Spring Boot 3 + Vue 3 | `mvn spring-boot:run` + `npm run dev` | 本机 Docker Compose 启动 MySQL、后端、前端、Nginx（入口 `http://localhost`） |
| Servlet + HTML/CSS/JS | IDEA + SmartTomcat | 本机 Docker Compose，或打 WAR 包部署到独立 Tomcat 11 |
| 自选技术栈 | 按项目实际 | 等价的可复现启动说明、数据库初始化脚本和访问验证 |

## 文档目录

本篇材料统一放在项目 `doc/` 下：

```text
project/
├── README.md
├── sql/init.sql                  # 或 backend/src/main/resources/db/migration/
├── deploy/                       # docker-compose.yml、nginx/default.conf
├── api/                          # Postman 集合或 API-Test.http
└── doc/
    ├── 测试计划.md
    ├── 缺陷清单.md
    ├── 测试报告.md
    ├── 部署验证记录.md
    └── test/
        └── 阶段名/               # 页面验证截图，按阶段分目录
```

开始 5.1 前先确认三件事：第四篇的主要功能已能连起来运行，当前代码已提交到 Git，数据库建表脚本和测试账号都已备好。

[下一节：5.1 制定测试计划](01-test-plan.md){ .md-button .md-button--primary }
