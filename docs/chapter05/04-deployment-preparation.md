# 5.4 部署准备

开发时数据库地址、密码、端口、上传目录都在你本机配好了，换台电脑或者放进容器就容易报错。这一节先把代码里的硬编码、配置文件、数据库初始化、端口和构建产物理一遍。不要求云服务器，本机 Docker Compose 或独立 Tomcat WAR 部署都可以。

## 先搜一遍硬编码和敏感信息

在项目根目录搜一下 `localhost`、`127.0.0.1`、本机盘符、密码和密钥，确认哪些写死的值在换环境后会出错：

=== "Windows PowerShell"

    ```powershell
    Get-ChildItem -Recurse -File -Exclude *.png,*.jpg,*.class |
      Where-Object { $_.FullName -notmatch '\\(\.git|node_modules|target|dist)\\' } |
      Select-String -Pattern 'localhost|127\.0\.0\.1|C:\\|password|secret|apiKey'
    ```

=== "macOS / Linux"

    ```bash
    grep -rnE 'localhost|127\.0\.0\.1|/Users/|/root/|password|secret|apiKey' . \
      --exclude-dir=.git --exclude-dir=node_modules --exclude-dir=target --exclude-dir=dist
    ```

对照 `.gitignore`，确认 `.env`、本地私有配置、日志、上传目录、`target/`、`dist/`、`node_modules/` 都被忽略了。

## 核对两条脚手架的配置

两套脚手架的配置默认面向本地开发，还有几处直接会影响 Docker 启动。下面按实际仓库文件分成“不改就启动不了”和“建议改”两部分：

=== "Spring Boot 3 + Vue 3（`scaffold-springboot`）"

    涉及文件：后端 `backend/src/main/resources/application.yml`、`application-dev.yml`、`application-prod.yml`；数据库 `backend/src/main/resources/db/migration/V1__init_schema.sql`、`sql/init.sql`；前端 `frontend/.env.development`、`frontend/.env.production`（均为 `VITE_API_BASE_URL=/api`）；部署 `deploy/docker-compose.yml`、`deploy/nginx/default.conf`、`backend/Dockerfile`、`frontend/Dockerfile`。

    **不改就启动不了（或会出错）：**

    - `application-prod.yml` 读取 `${DB_HOST:localhost}`、`${DB_PORT:3306}`、`${DB_NAME:scaffold}`、`${DB_USER:root}`，但 `DB_PASSWORD` 的默认值是空串（`password: ${DB_PASSWORD:}`），启动时必须传入正确密码（默认库名 `scaffold`，账号 `root / root`，管理员 `admin / admin123`）。
    - `deploy/docker-compose.yml` 没有挂载 `sql/init.sql`，建表靠 Flyway 自动跑 `V1__init_schema.sql`（开启了 `baseline-on-migrate: true`）。如果先手动导了 `sql/init.sql` 再开 Flyway，当前库会被记为基线版本，V1 不会再执行。
    - `deploy/docker-compose.yml` 里的构建路径、MySQL 健康检查和前端路由回退问题，见 [5.5 节](05-deployment-verification.md)。

    **建议改：**

    - `application.yml` 的 `jwt.secret` 是写死的占位串，传 `JWT_SECRET` 环境变量目前不会生效；`mybatis-plus.configuration.log-impl` 也全局开启了 `StdOutImpl`。可以在 `application-prod.yml` 补上环境变量读取并关闭 SQL 打印：

        ```yaml
        jwt:
          secret: ${JWT_SECRET:请替换为至少32位随机字符串}
          expiration: ${JWT_EXPIRE_MS:86400000}

        mybatis-plus:
          configuration:
            log-impl: org.apache.ibatis.logging.nologging.NoLoggingImpl
        ```

        如果以后想通过环境变量改端口，再补 `server.port: ${SERVER_PORT:8080}`。
    - `mysql` 服务建议加上 `TZ: Asia/Shanghai`，避免数据库时间与 Java 不一致（原因见 [5.3 节](03-defect-regression.md) 的 `BUG-002`）。
    - 仓库里没有 `deploy/.env.example`，密码目前直接写在 `docker-compose.yml` 里；想抽成环境变量文件可参考下面模板（根目录 `.gitignore` 已忽略 `.env`）。

=== "Servlet + HTML/CSS/JS（`scaffold-servlet`）"

    涉及文件：`src/main/resources/druid.properties`、`src/main/java/edu/course/scaffold/util/JDBCUtils.java`、`sql/init.sql`、`src/main/webapp/js/common.js`（写死 `var BASE_URL = '/scaffold-servlet';`），以及 `deploy/` 下的 `Dockerfile`、`docker-compose.yml`、`nginx/default.conf`。默认库名 `scaffold_servlet`，账号 `root / root`，管理员 `admin / admin123`。

    **不改就启动不了（或会出错）：**

    - `deploy/docker-compose.yml` 给 `tomcat` 传了 `DB_HOST=mysql` 等环境变量，但 `JDBCUtils.java` 只读 `druid.properties`（写死 `localhost:3306`），容器里连的是 Tomcat 自己，必然连不上 MySQL。另外连接地址带了 `useSSL=false`，连 MySQL 8 的 `root` 时容易报 `Public Key Retrieval is not allowed`，需要补上 `&allowPublicKeyRetrieval=true`。把 `JDBCUtils.java` 静态块改成环境变量优先、没有再回退文件：

        ```java
        Properties props = new Properties();
        props.load(in);
        String host = System.getenv("DB_HOST");
        if (host != null && !host.isBlank()) {
            String port = System.getenv().getOrDefault("DB_PORT", "3306");
            String db = System.getenv().getOrDefault("DB_NAME", "scaffold_servlet");
            props.setProperty("url", "jdbc:mysql://" + host + ":" + port + "/" + db
                + "?useUnicode=true&characterEncoding=utf8&serverTimezone=Asia/Shanghai&useSSL=false&allowPublicKeyRetrieval=true");
        }
        String user = System.getenv("DB_USER");
        String pwd = System.getenv("DB_PASSWORD");
        if (user != null && !user.isBlank()) props.setProperty("username", user);
        if (pwd != null) props.setProperty("password", pwd);
        DATA_SOURCE = DruidDataSourceFactory.createDataSource(props);
        ```

        本机运行 SmartTomcat 时若也遇到 `Public Key Retrieval is not allowed`，在 `druid.properties` 的 `url` 后面加同一个 `&allowPublicKeyRetrieval=true`。

    **建议改：**

    - `deploy/docker-compose.yml` 已挂载 `../sql/init.sql:/docker-entrypoint-initdb.d/init.sql:ro` 并设了 `TZ: Asia/Shanghai`，但 MySQL 镜像只在数据卷 `mysql_data` 为空（首次启动）时执行一次。
    - 根目录 `.gitignore` 没忽略 `.env`，如果打算在 `deploy/` 下放 `.env`，先把 `.env` 和 `*.local` 加进 `.gitignore`。

!!! warning "容器里的 `localhost` 指容器自己"
    在 Docker Compose 网络里，后端或 Tomcat 连数据库要用 MySQL 的服务名（两套脚手架里都叫 `mysql`），不要填 `localhost` 或 `127.0.0.1`。

### 可选：自建 `deploy/.env.example`

两套脚手架仓库本身都没有 `deploy/.env.example`。如果要把 `docker-compose.yml` 里的密码抽出来，可在 `deploy/` 下新建模板（只提交 `.env.example`，不提交填了真密码的 `.env`）：

```text
# deploy/.env.example（复制为 deploy/.env 后按本机修改）
MYSQL_ROOT_PASSWORD=root
DB_HOST=mysql
DB_PORT=3306
DB_NAME=scaffold
DB_USER=root
DB_PASSWORD=root
JWT_SECRET=请替换为至少32位随机字符串
```

然后在 `docker-compose.yml` 里把固定值改成 `${MYSQL_ROOT_PASSWORD}`、`${DB_PASSWORD}` 这类引用。

## 数据库备份与导入

Windows 自带的 PowerShell 不支持 `<` 重定向，`>` 还会把文件导出成 UTF-16，所以建议用 `--result-file` 和 `-e "source ..."` 写法（cmd、PowerShell、bash 都能跑）：

```bash
# 导出当前库
mysqldump -uroot -p --result-file=backup_scaffold.sql scaffold

# 导入脚本（scaffold-springboot 的 sql/init.sql 没有 USE 语句，要带上库名 scaffold）
mysql -uroot -p --default-character-set=utf8mb4 scaffold -e "source sql/init.sql"
```

如果是 `scaffold-servlet`，它的 `sql/init.sql` 开头带了 `CREATE DATABASE` 和 `USE`，命令里可以省略库名，但注意它带了 `DROP TABLE IF EXISTS`，只在空库或测试库上执行。图形化工具（Navicat、MySQL Workbench）也可以完成导出和导入。

## 端口与访问路径

| 脚手架 / 路线 | 容器或服务 | 宿主机端口 | 浏览器入口 |
| --- | --- | --- | --- |
| `scaffold-springboot` | `nginx`（`/api/` → `backend:8080`，`/` → `frontend:80`） | `80` | `http://localhost` |
| `scaffold-springboot` | `backend` / `mysql` | `8080` / `3306` | 调试用 |
| `scaffold-servlet` | `nginx`（`/` 与 `/api/` → `tomcat:8080`） | `80` | `http://localhost/scaffold-servlet/` |
| `scaffold-servlet` | `tomcat` / `mysql` | `8080` / `3306` | 直连 `http://localhost:8080/scaffold-servlet/` |
| 独立 Tomcat WAR | 本机 Tomcat 11 | `8080`（冲突可改 `8081`） | `http://localhost:8080/你的上下文/` |

有文件上传功能时，上传目录要放到 WAR 或容器临时目录外面。图书系统 M8 把 `upload.dir` 指到了 Tomcat 外的目录，重新部署 WAR 时封面才不会丢；Docker 里用 `volumes` 挂到宿主机或命名卷即可。

## 先在本机跑一遍构建

进 Docker 之前，先确认代码本身能打成包：

=== "Spring Boot 3 + Vue 3"

    ```bash
    cd backend
    mvn test
    mvn clean package

    cd ../frontend
    npm install
    npm run build
    ```

    确认 `backend/target/*.jar` 和 `frontend/dist/` 正常生成。

=== "Servlet + HTML/CSS/JS"

    ```bash
    mvn test
    mvn clean package
    ```

    确认 `target/scaffold-servlet.war`（或你改过的 `finalName`）正常生成。不走 Docker 的话，把这个 WAR 放进独立 Tomcat 的 `webapps/` 就能部署，步骤和常见报错见 [1.5 节](../chapter01/05-deployment.md)。

确认硬编码和敏感信息已排查、数据库连接和环境变量已核对、本机打包通过且改动已提交 Git，就可以进入下一节脱离 IDE 启动验证。

[下一节：5.5 部署验证](05-deployment-verification.md){ .md-button .md-button--primary }
