# 5.5 部署验证

这一节把项目脱离 IDE 跑起来，在浏览器里重走一遍登录和主要业务流程，并留下验证记录。两套脚手架都可以用本机 Docker Compose 部署；Servlet 路线也可以直接把 WAR 包放到独立 Tomcat 11 上（步骤见 [1.5 节](../chapter01/05-deployment.md)）。不要求云服务器。

下面的修改是对照脚手架源码整理的，还没有实际构建验证过。照着改完在自己的电脑上跑一遍，结果和这里写的不一样时，以实际输出为准，并保存输出和截图。

## 请求链路与环境检查

以 `scaffold-springboot` 为例，浏览器访问 `http://localhost` 时，请求链路如下：

```mermaid
flowchart LR
    Browser["浏览器"] -->|"http://localhost (80)"| Nginx["nginx 容器"]
    Nginx -->|"/api/*"| Backend["backend:8080"]
    Nginx -->|"/"| Frontend["frontend:80"]
    Backend -->|"mysql:3306"| MySQL["mysql 容器"]
    MySQL --> Vol[("mysql-data 卷")]
```

先在终端确认 Docker 可用：

```bash
docker --version
docker compose version
```

如果 `80`、`3306` 或 `8080` 已被本机程序（如本地 MySQL 或未停掉的 SmartTomcat）占用，先查出来：

=== "Windows PowerShell"

    ```powershell
    netstat -ano | findstr ":80 "
    netstat -ano | findstr ":3306 "
    netstat -ano | findstr ":8080 "
    ```

=== "macOS / Linux"

    ```bash
    lsof -i :80
    lsof -i :3306
    lsof -i :8080
    ```

## 启动前先修改脚手架部署文件

直接拿两套脚手架原文件跑 `docker compose up -d --build` 会碰到几处必现问题，先按你的路线修改后再启动：

=== "Spring Boot 3 + Vue 3（`scaffold-springboot`）"

    **1. 修正 `deploy/docker-compose.yml` 的构建路径。** 该文件在 `deploy/` 下，但原文件写的是 `build: ./backend` 和 `build: ./frontend`，而两个目录在上一级，直接构建会找不到源码和 `Dockerfile`。改为 `../backend` 和 `../frontend`。

    **2. 给 MySQL 加健康检查和时区。** 原文件只有 `depends_on: - mysql`，只等容器启动，不等 MySQL 初始化完成；后端开了 Flyway，抢先启动会连不上库并直接退出（也没有 `restart` 策略）。healthcheck 里必须用 `-h 127.0.0.1`：MySQL 镜像初始化时会先起一个只听 socket 的临时服务，用 `localhost` 会走 socket，初始化还没完成就被判为健康。

    ```yaml
    services:
      mysql:
        image: mysql:8.0
        container_name: scaffold-mysql
        environment:
          MYSQL_ROOT_PASSWORD: root
          MYSQL_DATABASE: scaffold
          TZ: Asia/Shanghai
        ports:
          - "3306:3306"
        volumes:
          - mysql-data:/var/lib/mysql
        healthcheck:
          test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1", "-proot"]
          interval: 5s
          timeout: 5s
          retries: 10
        networks:
          - scaffold-net

      backend:
        build: ../backend
        container_name: scaffold-backend
        ports:
          - "8080:8080"
        depends_on:
          mysql:
            condition: service_healthy
        environment:
          - DB_HOST=mysql
          - DB_PORT=3306
          - DB_NAME=scaffold
          - DB_USER=root
          - DB_PASSWORD=root
          - SPRING_PROFILES_ACTIVE=prod
        networks:
          - scaffold-net

      frontend:
        build: ../frontend
        container_name: scaffold-frontend
        networks:
          - scaffold-net
    ```

    `nginx` 服务、`volumes` 和 `networks` 保持原样；若 Compose 提示 `version: '3.8'` 已过时，删掉第一行即可。

    **3. 解决前端路由刷新 404。** `frontend/src/router/index.js` 使用 `createWebHistory()`，但 `frontend/Dockerfile` 把 `dist/` 放进 `nginx:stable-alpine` 后没配回退规则，直接刷新 `/login` 或 `/demo-items` 会返回 404。新建 `frontend/nginx.conf`：

    ```nginx
    server {
        listen 80;
        root /usr/share/nginx/html;
        index index.html;

        location / {
            try_files $uri $uri/ /index.html;
        }
    }
    ```

    在 `frontend/Dockerfile` 第二阶段加上：

    ```dockerfile
    COPY nginx.conf /etc/nginx/conf.d/default.conf
    ```

    外层 `deploy/nginx/default.conf` 只是把 `/` 反代给 `frontend` 容器，所以 `try_files` 要配在 `frontend` 容器自己的 Nginx 里。

    **4. 启动并访问。** 进 `deploy/` 执行：

    ```bash
    cd deploy
    docker compose up -d --build
    ```

    启动后访问 <http://localhost>（80 端口），管理员账号 `admin / admin123`。`backend/Dockerfile` 用了 `mvn -B clean package -DskipTests`，打包时不跑单测，所以要提前在本机跑一次 `mvn test`；两份 `Dockerfile` 也没配国内镜像源，首次构建可能偏慢。

=== "Servlet + HTML/CSS/JS（`scaffold-servlet`）"

    **1. 确认 `JDBCUtils.java` 已按 5.4 改造。** 否则 `tomcat` 容器不会读取 `DB_HOST=mysql`，会去连容器内的 `localhost:3306` 导致失败。

    **2. 先在宿主机打 WAR 包。** 这个脚手架的 `deploy/Dockerfile` 不是多阶段构建，直接执行 `COPY target/scaffold-servlet.war /usr/local/tomcat/webapps/scaffold-servlet.war`。在项目根目录先打包再起容器：

    ```bash
    mvn clean package
    cd deploy
    docker compose up -d --build
    ```

    `deploy/docker-compose.yml` 使用了 `context: ..` 和 `dockerfile: deploy/Dockerfile`，路径本身正确。

    **3. 访问地址带上下文路径。** `deploy/Dockerfile` 删掉了 Tomcat 默认的 `webapps/*`，只部署了 `scaffold-servlet.war`，前端 `common.js` 也写死了 `BASE_URL = '/scaffold-servlet'`。`deploy/nginx/default.conf` 把 `/` 直接转给 `http://tomcat`，所以访问 `http://localhost/` 会返回 404，入口是 <http://localhost/scaffold-servlet/>（或直连 Tomcat <http://localhost:8080/scaffold-servlet/>）。管理员账号 `admin / admin123`。

    如果担心 MySQL 启动慢，也可以参照左边标签给 `mysql` 补上 `healthcheck`（同样用 `-h 127.0.0.1`）。

## 查看状态和日志

服务启动后检查容器状态和日志：

```bash
docker compose ps
docker compose logs -f backend    # Servlet 路线把 backend 换成 tomcat
docker compose logs -f mysql
docker compose logs -f nginx
```

除了确认状态是 `running`（或 `Up`），还要看日志里有没有连接失败、表不存在或反复重启（`restarting`）。常用启停命令：

```bash
docker compose restart backend    # 改完代码重打镜像用 up -d --build backend
docker compose down               # 停掉并删除容器和网络，保留 mysql 数据卷
```

!!! warning "慎用 `docker compose down -v`"
    加 `-v` 会删除 MySQL 数据卷并清空测试数据。除非确定要从空库重新初始化，否则停服务只用 `docker compose down`。

## 在部署环境重跑主要流程

关闭 IDEA 里运行着的服务后，打开部署地址（`http://localhost` 或 `http://localhost/scaffold-servlet/`），按 F12 打开 Network 和 Console 逐项验证：

- 首页或登录页能打开，CSS、JS、图片正常加载。
- 正确密码能登录，错误密码被拒绝；Spring Boot 路线刷新 `/demo-items` 不报 404。
- 普通用户直接调管理员接口仍被拒绝（401 或 403）。
- 完整走一次主要业务流程，新增或修改一条数据，刷新后仍在。
- 执行 `docker compose restart backend`（或 `tomcat`），再 `docker compose down` 然后 `docker compose up -d`，确认重启后刚才那条数据依然存在。

## 常见报错排查

| 现象 | 常见原因 | 先查哪里 |
| --- | --- | --- |
| `docker compose up` 找不到 `./backend` 或 `Dockerfile` | `scaffold-springboot/deploy/docker-compose.yml` 路径没改 | 把 `./backend`、`./frontend` 改为 `../backend`、`../frontend` |
| `COPY target/scaffold-servlet.war` 失败 | 没在宿主机先打包 | 回项目根目录跑 `mvn clean package` |
| `backend` 启动几秒就退出 | MySQL 还没初始化完，Flyway 连不上 | 看 `logs backend`，给 `mysql` 加用 `127.0.0.1` 的 `healthcheck` |
| 报错 `Public Key Retrieval is not allowed` | 连接串带 `useSSL=false`，连 MySQL 8 `root` 被拒 | 在 `JDBCUtils.java` 或 `druid.properties` 的 URL 后加 `&allowPublicKeyRetrieval=true` |
| Servlet 页面能开，登录或列表报数据库异常 | `JDBCUtils.java` 没读环境变量，连了容器自己的 `localhost:3306` | 检查 5.4 的 `JDBCUtils.java` 改造 |
| 访问 `http://localhost/` 返回 404（Servlet） | 应用上下文是 `/scaffold-servlet` | 改用 `http://localhost/scaffold-servlet/` |
| Vue 页面点跳转正常，刷新就 404 | `frontend` 容器 Nginx 没配 `try_files` | 补 `frontend/nginx.conf` 并重建 `frontend` |
| 页面返回 502 Bad Gateway | Nginx 连不上后端或后端没起来 | 看 `docker compose ps` 和后端日志，核对 `upstream` 端口 |
| 80 或 3306 端口被占用 | 本机 MySQL、IIS 或 SmartTomcat 还在跑 | 用 `netstat` 或 `lsof` 找进程，停掉或改宿主机映射端口 |

想让同一局域网的同学试一下的话，查本机局域网 IP 发给对方访问，同时确认防火墙放行了对应端口。局域网和云服务器都不是必需项。

## 留一份部署验证记录

新建 `doc/部署验证记录.md`，把实际跑过的版本、命令、入口和结果记下来，答辩和写报告时直接引用：

| 项目 | 填写示例（换成你的实际结果） |
| --- | --- |
| 部署版本与方式 | `v0.5` 提交号 / 本机 Docker Compose（或 Tomcat 11 WAR） |
| 环境版本 | 操作系统、Docker Desktop 和 Compose 的实际版本输出 |
| 启动命令 | `cd deploy && docker compose up -d --build` |
| 访问地址与账号 | `http://localhost`（或 `/scaffold-servlet/`），`admin / admin123` |
| 服务状态 | 各容器均为 running（附截图） |
| 主要流程与重启验证 | 登录、权限 403、新增数据并 `down` / `up` 后数据仍在（附截图） |
| 遇到并解决的问题 | 例如修改了 `build: ../backend`、加了 `healthcheck` |

确认以上验证都在本机跑完并留存截图后，进入最后一节整理交付。

[下一节：5.6 整理交付与 v1.0](06-project-delivery.md){ .md-button .md-button--primary }
