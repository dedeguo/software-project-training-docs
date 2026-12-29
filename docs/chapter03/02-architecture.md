# 3.2 设计架构：系统架构与功能模块

这一节要回答两个问题：系统由哪几部分组成，一次点击要经过哪些代码；功能分成哪几块，每块归谁管。想清楚以后，代码放在哪个目录、出了错去哪里找，就都有了答案。做完有一张架构图、一张模块表和一张主流程的时序图。

## 架构图

图书管理系统的架构图只有五个框：

```mermaid
flowchart TB
    A["浏览器页面 HTML / CSS / JS"] --> B["过滤器 Filter"]
    B --> C["控制层 Servlet"]
    C --> D["业务层 Service"]
    D --> E["数据访问层 DAO"]
    E --> F[("MySQL")]
```

每一层只管自己的事：

| 层 | 负责什么 | 图书系统里的例子 | Spring Boot 脚手架里对应的 |
| --- | --- | --- | --- |
| 过滤器 | 有没有登录，是不是管理员 | `LoginFilter`、`AdminFilter` | `JwtInterceptor`、`@RequireRole` |
| 控制层 | 取参数，调用业务层，返回 JSON | `BorrowServlet` | `DemoItemController` |
| 业务层 | 判断规则，管理事务 | `BorrowService` | `DemoItemServiceImpl` |
| 数据访问层 | 只执行 SQL | `BorrowRecordDao` | `DemoItemMapper` |

“最多借 5 本”该写在哪？写在业务层。写在页面上，绕过页面直接调接口就能借第 6 本；写在 DAO 里，管理员代还这类操作复用同一段 SQL 时，会带上不该有的判断。

走 Spring Boot 路线的，把第一个框换成“Vue 3 前端”，过滤器换成“JWT 拦截器”，DAO 换成“Mapper”，其余一样。用到大模型、支付宝这类外部服务时，从业务层引一条线出去。没有用到的东西不要画，老师会照着图问你。

架构图可以用 Mermaid 写在文档里，改起来方便。课程报告里想要好看一些的，可以用豆包生成，但图上的名称要和代码一致，AI 生图常会写错字，或者多画出几个组件。

## 模块表

按业务分模块，每个模块围绕一类数据或一个流程。图书管理系统是这样分的：

| 模块 | 谁用 | 做什么 | 主要代码 |
| --- | --- | --- | --- |
| 用户认证 | 所有人 | 注册、登录、退出 | `AuthServlet` |
| 个人中心 | 登录用户 | 看资料，改邮箱和密码 | `UserServlet` |
| 图书查询 | 登录用户 | 列表、搜索、分类、详情 | `BookServlet` |
| 我的借阅 | 登录用户 | 借书、还书、查记录 | `BorrowServlet` |
| 图书管理 | 管理员 | 图书增删改查 | `AdminBookServlet` |
| 用户管理 | 管理员 | 查询和删除用户 | `AdminUserServlet` |
| 借阅管理 | 管理员 | 看全部记录，代还 | `AdminBorrowServlet` |
| 超期缴费 | 登录用户 | 结算费用，沙箱支付 | `PaymentServlet` |

图书查询和图书管理分成两个控制器，因为一个登录就能用，另一个只有管理员能用，路径分开后过滤器好拦。它们操作的是同一张表，所以共用一个 `BookDao`。

分模块时容易出两种问题。一种是只分成“学生端”和“管理端”两大块，里面什么都有；另一种是每个按钮算一个模块，登录、退出、改密码各占一个。拿不准就看数据：总是一起变化的放在一块。借阅记录和库存要在一个事务里改，就都归借阅模块，图书管理不去改可借复本数。

分完对着需求说明书过一遍，每个必做功能都要能在表里找到归属，表里也不要出现需求没提过的模块。

## 主流程的时序图

挑系统里最重要的一个流程，把它从点击按钮到写进数据库的过程画出来。图书系统选的是借书：

```mermaid
sequenceDiagram
    actor U as 用户
    participant P as 图书详情页
    participant F as LoginFilter
    participant C as BorrowServlet
    participant S as BorrowService
    participant D as DAO / MySQL

    U->>P: 点击借阅
    P->>F: POST /api/borrow?action=borrow，请求体带 bookId
    F->>C: 已登录，放行
    C->>S: borrow(userId, bookId)，userId 取自 Session
    S->>D: 查图书、在借数、超期记录、未缴费用
    D-->>S: 查询结果
    alt 有一条不满足
        S-->>P: 返回 code 400 和具体原因，数据不变
    else 都满足
        S->>D: 开启事务
        S->>D: 可借复本数减 1，条件是它大于 0
        S->>D: 新增借阅记录，应还日期为 30 天后
        S->>D: 提交事务
        S-->>P: 返回 code 200 和应还日期
    end
    P-->>U: 显示结果，刷新可借复本数
```

这张图里有三处是写代码时要照着做的：`userId` 从 Session 里取，页面不传；减库存和加记录在同一个事务里；库存够不够，最后由那条带条件的更新语句说了算，前面查一次只是为了给出提示。

画完自己讲一遍。讲到某一步不知道数据从哪来、失败了怎么办，那里就还没设计完。这张图答辩时也用得上，讲一个主要模块怎么实现，对着它说最省事。

简单的增删改查不用画时序图，整个系统画一到两张就够。

## 代码放哪里

目录跟着脚手架走，不要另起一套。

=== "Spring Boot"

    ```text
    backend/src/main/java/com/course/scaffold/
    ├── common/        统一返回、异常处理
    ├── config/        拦截器、分页配置
    ├── security/      JWT、权限注解
    └── module/
        ├── auth/      登录注册，已写好
        ├── demo/      增删改查示例，照着它写
        └── repair/    你的模块，里面再分 controller、service、mapper、entity、dto
    frontend/src/
    ├── api/           每个模块一个请求文件
    └── views/         页面
    ```

=== "Servlet"

    ```text
    src/main/java/edu/course/scaffold/
    ├── common/ exception/ filter/ util/    公共代码，已写好
    ├── controller/    每个模块一个 Servlet
    ├── service/
    ├── dao/
    ├── entity/ dto/
    src/main/webapp/
    ├── admin/ user/   页面
    └── css/ js/
    ```

`repair` 是报修系统的例子，换成你自己的模块名。Spring Boot 脚手架先按模块分包，再在模块里分层；Servlet 脚手架直接按层分包。现在只把目录写进文档，不用提前建一堆空文件夹。

## 让 AI 起草

```text
使用 system-design 技能，继续做 doc/系统设计说明书.md 的第 3 章。
技术路线按第 2 章，不要改。列出功能模块表，每个模块写清谁用、做什么、对应哪几条需求。
再用 Mermaid 画"提交简历分析"的时序图，要包含模型调用失败的分支。
```

拿到以后重点看失败分支。AI 画的时序图往往一路成功到底，没登录、规则不满足、中途出错这几种情况要自己补齐。

架构图、模块表和时序图写进设计说明书第 3 章。

[下一节：设计原型](03-prototype.md){ .md-button .md-button--primary }
