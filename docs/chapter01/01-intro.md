# 1.1 认识项目：体验系统与阅读文档

带练项目是一个校园图书管理系统，全班做同一个，后面讲开发、测试、部署时都拿它举例。这一节先不写代码：去线上把做好的系统用一遍，弄清楚借书有哪些规则，然后把模板工程拉到本地跑起来。

## 先用一遍做好的系统

- 地址：<http://tomcat.chende.top/stu_25204149_assign_1/>
- 管理员：`admin`，密码 `123456`
- 普通用户：在登录页点注册，自己建一个。账号要用 10 位学号，或者 `T` 开头的工号，其他格式会被拒绝。

线上地址打不开时，先看下面的截图，或者下载[做完的版本](https://gitee.com/javaweb-dev-tech/lab2_2/tags)（`M8-m8-done`），等环境装好后在本地运行。

两个账号都登录一次，借几本书再还掉。用普通用户登录时，顺便试两件事：

1. 在地址栏直接输入 `/admin/admin-index.html`，看能不能进管理后台。
2. 按 F12 打开 Network 面板，点一次借阅，看浏览器发了什么请求、返回了什么 JSON。

第一件事会被拦下来。拦它的是服务端的过滤器，跟页面上有没有显示“管理后台”按钮没有关系。后面让 AI 写接口时，你会反复用到这一点。

## 三种用户

| 角色 | 能做什么 |
| --- | --- |
| 未登录 | 只能注册、登录 |
| 普通用户（学生、教师） | 查书、借书、还书、看自己的借阅记录、改邮箱和密码 |
| 管理员 | 管理图书和用户，查看所有人的借阅记录，替人还书 |

用户首页左边是分类，右边是图书卡片，每张卡片上标着还能借几本：

![用户首页](../assets/imgs/intro/index-user.png){ width="100%" .shadow }

“我的借阅”分当前借阅和历史借阅，超期的记录用红色标出来：

![我的借阅](../assets/imgs/intro/my-borrowing.png){ width="100%" .shadow }

管理员看到的是另一套页面：

![管理员首页](../assets/imgs/intro/admin-index.png){ width="100%" .shadow }

![图书管理](../assets/imgs/intro/book-manage.png){ width="100%" .shadow }

??? note "其余页面截图"
    ![个人中心](../assets/imgs/intro/profile.png){ width="100%" .shadow }

    ![用户管理](../assets/imgs/intro/user-manage.png){ width="100%" .shadow }

    ![借阅管理](../assets/imgs/intro/borrow-records.png){ width="100%" .shadow }

## 借书的规则

页面都好做，难的是借书这一步。点一下“借阅”，后端要依次查四件事，任何一件不满足都不能借：

```mermaid
flowchart TD
    A["点击借阅"] --> B{"手上已有 5 本？"}
    B -- "是" --> X["拒绝，说明原因"]
    B -- "否" --> C{"有超期没还的？"}
    C -- "是" --> X
    C -- "否" --> D{"还有可借复本？"}
    D -- "否" --> X
    D -- "是" --> E["新增借阅记录，应还日期 = 今天 + 30 天"]
    E --> F["可借复本数减 1"]
```

其余规则：

- 只能还自己借的、还没还的书，还完可借复本数加 1。
- 还有复本在外面的图书不能删，还有书没还的用户不能删。
- 管理员账号不能删。

这些规则写在模板的 `doc/需求分析说明书.md` 里。验收时会专门去试它们，比如连点三次借阅，看库存是不是只减了 1。

## 把模板拉到本地

```bash
git clone https://gitee.com/javaweb-dev-tech/lab2_2.git
```

仓库里有两个工程，做图书系统用 `book_template`。用 Trae 打开时**只打开 `lab2_2/book_template` 这一层**，不要打开整个 `lab2_2`，否则 AI 会把另一个练习工程的文件也读进去。

```text
book_template/
├── doc/
│   ├── 需求分析说明书.md      要做什么、规则、验收标准
│   ├── 系统设计说明书.md      分层、数据库、接口、权限
│   ├── 测试报告.md            测试报告模板
│   ├── A-校园图书管理系统.postman_collection.json
│   ├── UI/                   页面原型，浏览器可以直接打开
│   ├── img/                  成品截图
│   └── archive/              旧版文档，不要照着它写
├── src/main/
│   ├── java/edu/wtbu/javaweb/book/    只有一个 HelloServlet
│   ├── resources/db.properties        数据库连接
│   └── webapp/                        只有 index.jsp 和 web.xml
└── pom.xml
```

模板基本是空的，后端和前端页面都要你来做。`doc/archive/` 里的旧文档和新文档接口路径、库名都不一样，AI 有时会自己翻到那里去，给它提要求时要指明只看哪两份说明书。

## 跑起来

需要 JDK 17、Maven、MySQL 8.0 和 Tomcat 11。还没装的话先看[下一节](02-ai-tools.md)，装完再回来。

1. 在 MySQL 里建库：

    ```sql
    CREATE DATABASE library_db CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
    ```

2. 改 `src/main/resources/db.properties` 里的地址和密码。模板默认写的库名是 `book_management`，要改成 `library_db`：

    ```properties
    jdbc.url=jdbc:mysql://localhost:3306/library_db?useSSL=false&serverTimezone=Asia/Shanghai&characterEncoding=utf8
    jdbc.username=root
    jdbc.password=你的密码
    jdbc.driver=com.mysql.cj.jdbc.Driver
    ```

3. 用 IDEA 打开 `book_template`，装 SmartTomcat 插件，选好本机的 Tomcat 11 目录，Context Path 填 `/book`，启动。

4. 浏览器打开 <http://localhost:8080/book/hello-servlet>，看到 Hello World 就说明 Maven、Tomcat 和工程都没问题。

这时访问 `/book/user/login.html` 会是 404，因为登录页还没做，不用排查。

!!! warning "端口不一定是默认值"
    机房电脑的 MySQL 端口是 3307，不是 3306；8080 也常被别的程序占用，需要把 Tomcat 改到 8081。连不上时先核对端口，再去怀疑代码。

    如果报的是 `Public Key Retrieval is not allowed`，在 `jdbc.url` 末尾加上 `&allowPublicKeyRetrieval=true`。

## 读文档

接下来读两份说明书。篇幅不短，可以先让 AI 讲一遍，自己再对着原文看：

```text
读一下当前项目 doc 目录下的 需求分析说明书.md 和 系统设计说明书.md，帮我讲一下系统功能。
doc/archive 是旧文档，不要读。
```

听完试着自己回答：借书失败有哪几种情况？借阅记录表里为什么要同时存应还日期和归还日期？普通用户调用管理员接口，应该返回什么？答不上来就回去翻文档，后面判断 AI 写得对不对，靠的就是这些。

[下一节：准备环境和工具](02-ai-tools.md){ .md-button .md-button--primary }
