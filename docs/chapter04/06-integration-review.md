# 4.6 联调与阶段验收

各里程碑分开做的时候看着都正常，合在一起跑一遍，小问题往往就会冒出来。这一节暂停加新功能，排查常见联调问题、在干净的库上重跑一遍、把截图和文档对齐，然后打一个阶段标签（如 `v0.5`）。

## 最常遇到的五个联调问题

| 现象 | 常见原因 | 怎么改 |
| --- | --- | --- |
| 控制台报 CORS 错误、请求被拦 | 前后端端口不同（5173 调 8080），或没走 Vite 代理 | 开发期请求走相对路径 `/api` 让 `vite.config.js` 代理；直连时检查 `WebConfig.addCorsMappings` 或 `CorsFilter` 的允许来源和方法（带 Cookie 时来源不能写 `*`） |
| 图片或接口全 404（如封面图 `naturalWidth=0`） | 路径以 `/` 开头，漏掉了应用上下文（如 `/book` 或 `/scaffold-servlet`） | 图书系统的 `cover_url` 是 `/images/book01.png`，浏览器当成站点根路径去找；统一用公共方法（如 `App.asset(path)`）或 `BASE_URL` 拼上下文前缀 |
| 归还时间比借阅时间早 8 小时，或日期变成一串毫秒数字 | 数据库服务器时区是 UTC，或 Jackson 没配日期格式 | JDBC 连接串加 `connectionTimeZone=Asia/Shanghai&forceConnectionTimeZoneToSession=true`；Spring Boot 在 `application.yml` 配 `date-format` 和 `time-zone`，Servlet 脚手架的 `JsonUtils` 默认没配日期格式，需要给 `ObjectMapper` 加上 |
| 页面表格空白、或字段一直是 `undefined` | 前后端字段名大小写、下划线与驼峰对不上，或 `request.js` 没解包 `ApiResponse` | Spring Boot 配了 `map-underscore-to-camel-case: true`，返回给前端的是驼峰；同时确认 `request.js` 已按 4.1 节改为判断 `body.code` 并返回 `body.data` |
| 登录后没反应、又跳回登录页（401） | 请求没带凭证、Token 过期，或像图书系统那样把 `action` 放进了 JSON 请求体 | 按 F12 看 Network：图书系统的 `BaseServlet` 和 `LoginFilter` 用 `getParameter("action")` 读不到 JSON 请求体，必须改成 `POST /api/auth?action=login`；JWT 路线检查请求头有没有 `Authorization: Bearer ...` |

改完前端 JS 或 HTML 刷新还是旧现象时，勾上 F12 Network 里的 `Disable cache` 再强刷，排除浏览器缓存。

## 在干净的库上重跑一遍

开发期间用了好几天的库里，常有手动补过的字段或改过的数据，拿它验收容易漏掉脚本问题。冻结代码后，按 README 在干净环境重跑一遍：

1. 新建空库（或备份旧库再重建）。图书系统的 `doc/sql/book.sql` 和 Servlet 脚手架的 `sql/init.sql` 开头带 `DROP TABLE`，只在空库或测试库上执行；有数据的库升级必须走增量脚本（如 `V2__...` 或 `migration_overdue_fees.sql`）。
2. 跑构建和单测：Spring Boot 进 `backend/` 执行 `mvn test` 和 `mvn clean package`，进 `frontend/` 执行 `npm run build`；Servlet 在根目录执行 `mvnw.cmd clean package`（macOS/Linux 用 `./mvnw`）。构建失败先看原因，不靠加 `-DskipTests` 跳过。
3. 按 README 重新启动，确认测试账号能登录、脚本没有缺表缺字段。
4. 用 `.http` 文件或 Postman 跑接口冒烟，重点看未登录 `401`、普通用户越权 `403`、业务规则拒绝 `400`、数据不存在 `404`。
5. 用 `agent-browser` 或浏览器把主流程从头点到尾，安装和离线 Chrome 包的配置见 [1.5 节](../chapter01/05-deployment.md)。跑完后把截图归档到 `doc/test/` 对应目录：

```bash
agent-browser --headed open http://localhost:8080/book/user/login.html
agent-browser screenshot login.png
agent-browser close
```

## 清理与文档核对

验收时再扫一遍仓库：去掉写死的模拟数据、临时 `console.log` 和调试文件；确认 `.env`、真实数据库密码和 `alipay.properties` 里的真实私钥没有进 Git 历史，`node_modules/`、`target/` 已被 `.gitignore` 忽略；对照代码核实 `README.md`、`doc/` 下的需求设计说明书和 Postman 集合，接口路径、字段或状态改过的同步更新。

没解决的问题记到缺陷清单里（位置、复现步骤、等级、状态）。阻断启动和主流程的、会导致越权或数据算错的，修完再打标签；界面小问题可以记下来留到下一轮。

## 准备短演示并打阶段标签

准备一个 5～8 分钟的演示顺序，不依赖现场改库：先说项目解决什么问题、用什么技术栈，再按角色连续演示主流程，同时故意触发一两个失败或越权场景（如普通用户调管理接口报 `403`、满 5 本再借被拒、连点三次库存只减 1），有特色功能就展示它和降级提示，最后说明已知限制。

确认 `git status` 干净、阻断和重要问题都已关闭并回归通过后，打上标签：

```bash
git status
git log --oneline -8
git tag -a v0.5 -m "阶段验收版本"
git tag
```

验收完成后，留好 `doc/开发里程碑.md`、`doc/test/` 下的截图和 `doc/测试报告.md`；后面写报告时可以用 `course-report` 技能直接引用这些记录和截图。答辩和提交时间以老师当期通知为准。

[进入第五篇：测试、部署与交付](../chapter05/index.md){ .md-button .md-button--primary }
