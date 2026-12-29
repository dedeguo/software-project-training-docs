# 4.1 启动项目：跑通课程脚手架

这一节先不写业务代码：把选好的脚手架拉到本地，建库、启动、用管理员登录一次，确认增删改查确实落到了 MySQL 里。工具安装步骤见 [1.2 节](../chapter01/02-ai-tools.md)。

## 克隆仓库并绑定自己的远程地址

只克隆你选的那一套。克隆后 `origin` 仍指向老师的仓库，你没有推送权限，先在 Gitee 建一个自己的空仓库，再把远程地址换过去：

=== "Spring Boot + Vue"

    ```bash
    git clone https://gitee.com/javaweb-dev-tech/scaffold-springboot.git
    cd scaffold-springboot
    git remote set-url origin <你的仓库地址>
    ```

    根目录包含 `backend/`（Spring Boot）、`frontend/`（Vue 3）、`sql/`、`api/`、`deploy/`、`docs/`。

=== "Servlet + 原生前端"

    ```bash
    git clone https://gitee.com/javaweb-dev-tech/scaffold-servlet.git
    cd scaffold-servlet
    git remote set-url origin <你的仓库地址>
    ```

    根目录包含 `pom.xml`、`mvnw` / `mvnw.cmd`、`sql/`、`api/`、`deploy/`、`docs/`、`src/`。

进仓库后先浏览 `README.md`、`AGENTS.md`、`sql/init.sql` 和 `api/` 下的 Postman 集合，了解已有的目录和配置。

## 默认配置一览

| 配置项 | Spring Boot + Vue | Servlet + 原生前端 |
| --- | --- | --- |
| 数据库名 | `scaffold` | `scaffold_servlet` |
| 数据库账号 / 密码 | `root` / `root` | `root` / `root` |
| 配置文件 | `backend/src/main/resources/application-dev.yml` | `src/main/resources/druid.properties` |
| 默认管理员 | `admin` / `admin123` | `admin` / `admin123` |
| 访问地址 | 前端 `http://localhost:5173`，后端 `http://localhost:8080` | `http://localhost:8080/scaffold-servlet/` |

## 初始化数据库并启动

Windows 自带的 PowerShell 不支持 `<` 重定向，下面的导入命令统一用 `-e "source ..."` 写法，在 cmd、PowerShell 和终端里都能跑。

=== "Spring Boot + Vue"

    **1. 建空库。** `sql/init.sql` 没写 `CREATE DATABASE` 和 `USE`，直接导入会报 `No database selected`。先连上 MySQL 建库：

    ```sql
    CREATE DATABASE IF NOT EXISTS scaffold DEFAULT CHARACTER SET utf8mb4;
    ```

    推荐交给 Flyway：`application-dev.yml` 已开启 `spring.flyway.enabled: true`，后端启动时会自动执行 `V1__init_schema.sql` 建表并写入示例数据。不用 Flyway 就指定库名手动导入：

    ```bash
    mysql -uroot -p --default-character-set=utf8mb4 scaffold -e "source sql/init.sql"
    ```

    **2. 起后端。** 端口或密码不是默认值时先改 `application-dev.yml`，然后启动：

    ```bash
    cd backend
    mvn spring-boot:run
    ```

    看到 `Started ScaffoldApplication` 就说明起来了，监听 `8080`。

    **3. 修复响应解包并起前端。** 启动前端前先修一处脚手架问题：后端遇到 `BusinessException` 返回的是 HTTP `200` 加 `code: 400`，而 `frontend/src/api/request.js` 现在直接返回 `response.data`（外层包装），会导致密码错误也被当成功，而且 `userStore.js`、`DemoItemList.vue`、`DemoItemForm.vue` 直接读 `res.token`、`res.list`、`res.title` 时取不到值。只改 `frontend/src/api/request.js` 一处，把响应拦截器的成功回调 `(response) => response.data` 换成：

    ```javascript
    (response) => {
      const body = response.data
      if (body.code !== 200) {
        ElMessage.error(body.message)
        return Promise.reject(new Error(body.message))
      }
      return body.data
    }
    ```

    这样 `userStore`、`DemoItemList.vue`、`DemoItemForm.vue` 都不用动。改完另开终端起前端：

    ```bash
    cd frontend
    npm install
    npm run dev
    ```

    访问 `http://localhost:5173`。`frontend/vite.config.js` 已把 `/api` 代理到 `http://localhost:8080`。

=== "Servlet + 原生前端"

    **1. 初始化数据库。** `sql/init.sql` 自带建库和 `USE scaffold_servlet`（端口或密码不同先改 `druid.properties`）：

    ```bash
    mysql -uroot -p --default-character-set=utf8mb4 -e "source sql/init.sql"
    ```

    **2. SmartTomcat 运行。** IDEA 打开仓库根目录，等 Maven 依赖下载完成，新建 `Smart Tomcat` 运行配置：

    | 配置项 | 填写 |
    | --- | --- |
    | Tomcat Server | 本机 Tomcat 11 目录 |
    | Deployment Directory | `src/main/webapp` |
    | Context Path | `/scaffold-servlet` |
    | Server Port | `8080` |

    启动后访问 `http://localhost:8080/scaffold-servlet/`。命令行打包用 `./mvnw clean package`（Windows 用 `mvnw.cmd`），产物是 `target/scaffold-servlet.war`。

两套脚手架也可通过 `deploy/docker-compose.yml` 容器启动，Nginx 入口为 `http://localhost`（80 端口）。`scaffold-springboot/deploy/docker-compose.yml` 里的 `build: ./backend` 和 `build: ./frontend` 路径有误，要先改成 `../backend` 和 `../frontend` 才能构建。

## 验证并保存初始状态

只看到首页能打开还不够，按下面四步确认确实连上了数据库：

1. 用 `admin` / `admin123` 登录，再试一次错误密码，确认有错误提示。
2. 打开示例条目列表（Spring Boot 为 `/demo-items`，Servlet 为 `/scaffold-servlet/admin/demo-items.html`），应看到 3 条示例数据。
3. 新增或编辑一条数据，刷新页面仍在，并在 MySQL 里 `SELECT * FROM demo_item;` 确认。
4. 退出登录后确认受限接口返回 `401`。

## 常见启动失败

- **端口占用（8080 或 5173）**：Windows 下用 `netstat -ano | findstr :8080` 找 PID，再 `taskkill /PID <PID> /F`。也可以改端口：Spring Boot 改 `application.yml` 的 `server.port` 并同步改 `vite.config.js` 的代理目标；Servlet 改 SmartTomcat 的 Server Port（如 8081），访问地址跟着改。
- **数据库连不上或密码不对**：`Access denied` 是密码不对；`Communications link failure` 先查 MySQL 服务是否启动、端口是不是 3307（机房常用 3307）。改完 `application-dev.yml` 或 `druid.properties` 重启。
- **`npm install` 慢或失败**：确认 `node -v` ≥ 18，切镜像重试：`npm install --registry=https://registry.npmmirror.com`。装一半出错就先删 `frontend/node_modules` 再重装。

## 提交基线

先执行 `git status` 检查，确认没有把本地真实密码、`node_modules/` 或 `target/` 混进来。Spring Boot 路线把刚才修的 `request.js` 提交一次：

```bash
git add frontend/src/api/request.js
git commit -m "fix: 统一解包后端响应并处理业务错误码"
```

Servlet 路线如果只改了本地 `druid.properties`、没有代码改动，就不用空提交，直接进入下一节。

[下一节：4.2 改造工程与划分里程碑](02-project-customization.md){ .md-button .md-button--primary }
