# 3.4 设计数据：E-R 图与数据表

这一节把需求里需要长期保存的数据落成表结构：找出实体、画出 E-R 图、写建表 SQL、加上约束和索引。做完以后，你的 `doc/系统设计说明书.md` 第 5 章和能直接执行的建表脚本就齐了。

放在写代码之前做，是因为表结构动一下，后面的 DAO、Service、接口和页面都要跟着改。以全班都做过的校园图书管理系统为例，看看一张张表是怎么定下来的。

## 从需求里找要存的数据

从需求里找数据，看的是哪些业务事实需要长期保存，不是把页面上的输入框一个个搬进表里。页面上的内容分两类：一类是需要长期保存的业务事实，比如借阅记录；另一类是临时输入或算出来的结果，比如搜索关键词、超期天数、能不能借。

分析需求时，可以对着主要业务流程问四句：谁在操作，操作了什么对象，做了什么动作，事后要查什么记录。图书管理系统里：

| 问题 | 答案 | 对应实体 |
| --- | --- | --- |
| 谁操作 | 学生、教师、管理员 | 用户 `users` |
| 操作什么 | 图书馆里的书 | 图书 `books` |
| 做了什么 | 借书、还书 | 借阅记录 `borrow_records` |
| 产生什么延伸记录（M8 扩展） | 归还超期产生待缴费用、合并在线支付 | 超期费用 `overdue_charges`、支付订单 `payment_orders` |

再把“是否长期保存”筛一遍：

- 图书的书名、作者、ISBN、总复本数、可借复本数需要保存。
- “能否借阅”不单独存一列文字状态，直接用 `available_copies > 0` 判断。多存一列，就多一个可能和库存打架的值。
- 搜索框里的关键词、提示弹窗里的文字、页面上显示的“剩余 N 天”都不建字段。

## 画 E-R 图确定关系

实体之间的常见关系只有三种：一对一、一对多、多对多。图书管理系统包含 5 个实体：

- 一个用户有多条借阅记录，一本书也有多条借阅记录；用户和图书之间是多对多，拆成中间实体 `borrow_records`。
- 一条借阅记录最多产生一条超期费用（一对零或一），用 `borrow_record_id` 唯一约束保证。
- 一笔支付订单可以合并多条待缴的超期费用，两者通过 `order_no` 关联。

```mermaid
erDiagram
    USERS ||--o{ BORROW_RECORDS : "借阅"
    BOOKS ||--o{ BORROW_RECORDS : "被借"
    USERS ||--o{ OVERDUE_CHARGES : "欠费"
    BORROW_RECORDS ||--o| OVERDUE_CHARGES : "结算"
    USERS ||--o{ PAYMENT_ORDERS : "支付"
    PAYMENT_ORDERS ||--o{ OVERDUE_CHARGES : "合并"

    USERS {
        int id PK
        varchar username UK
        varchar name
        varchar role
        varchar user_type
    }

    BOOKS {
        int id PK
        varchar title
        varchar isbn UK
        int total_copies
        int available_copies
    }

    BORROW_RECORDS {
        int id PK
        int user_id FK
        int book_id FK
        datetime borrow_date
        datetime due_date
        datetime return_date
        varchar status
    }

    OVERDUE_CHARGES {
        int id PK
        int user_id FK
        int borrow_record_id FK
        int book_id FK
        int overdue_days
        int amount_cents
        varchar status
        varchar order_no
    }

    PAYMENT_ORDERS {
        int id PK
        varchar order_no UK
        int user_id FK
        int amount_cents
        varchar status
        varchar trade_no
    }
```

多对多关系拆成中间表。如果把借阅人 ID 逗号拼接成 `"2,5,8"` 塞在 `books` 表里，既没法建外键，查“某个用户借了哪些书”和核对库存也很麻烦。

图只能表达关系和基数，“借满 5 本不能再借”“欠费不能借书”这类规则还要配合约束和 Service 层的判断一起写进文档。

## 表清单、约束与索引

把 E-R 图转成表时，命名全项目保持一致：表名和字段名小写加下划线，主键统一叫 `id`，外键叫 `实体_id`，时间字段用 `_date` 或 `_at`。

| 表名 | 用途 | 主键与关键约束 | 主要索引 |
| --- | --- | --- | --- |
| `users` | 账号、姓名、密码散列、角色和类型 | `id`；`username` 唯一 | `uk_users_username` |
| `books` | 图书信息、复本数 | `id`；`isbn` 唯一；`CHECK` 约束可借数范围 | `uk_books_isbn`、`idx_books_category`、`idx_books_title` |
| `borrow_records` | 借还记录 | `id`；外键指向 `users`、`books`（`ON DELETE RESTRICT`） | `idx_borrows_user`、`idx_borrows_book`、`idx_borrows_status` |
| `payment_orders` | 支付宝合并支付订单（M8） | `id`；`order_no` 唯一；外键指向 `users` | `uk_orders_no`、`idx_orders_user` |
| `overdue_charges` | 超期费用明细（M8） | `id`；`borrow_record_id` 唯一；三个外键均为 `RESTRICT` | `uk_charges_record`、`idx_charges_user`、`idx_charges_order` |

约束用来防止无效数据写入数据库：

- 唯一约束：`username`、`isbn`、`order_no`、`borrow_record_id` 不能重复。最后这个唯一键可以在数据库层避免同一条借阅记录归还两次、生成两笔费用。
- 检查约束：`ck_books_copies` 保证 `available_copies` 始终在 `0` 和 `total_copies` 之间。
- 外键约束：保证借阅记录里的 `user_id`、`book_id` 真实存在。选了 `ON DELETE RESTRICT` 就意味着删除前必须先查关联记录。

索引按真实查询条件加：登录按 `username` 查，首页按 `category` 筛选、按 `title` 搜，查欠费和订单常按 `(user_id, status)` 一起查。课程项目数据量不大，主键、唯一键外加这几个高频查询索引就够用。

数据类型有两处最容易写错。第一是金额，用 `FLOAT` 或 `DOUBLE` 会有精度误差；图书系统的超期费按每本每天 0.10 元计，数据库里直接用整数“分”存（`amount_cents INT`），11 天就是 `110`，页面展示时再除以 100 格式化成 `¥1.10`。第二是密码，数据库里不能存明文；图书系统表字段叫 `password`，存的是散列后的 32 位字符串（新项目建议字段叫 `password_hash`，优先用 BCrypt 等加盐哈希）。

## 可执行的 MySQL 8 建表 SQL

下面脚本与带练仓库 `M8-m8-done` 的 `doc/sql/book.sql` 及设计说明书保持一致，在 MySQL 8.0 空库中可以直接执行：

```sql
CREATE DATABASE IF NOT EXISTS library_db
    DEFAULT CHARACTER SET utf8mb4
    DEFAULT COLLATE utf8mb4_general_ci;

USE library_db;

CREATE TABLE users (
    id INT NOT NULL AUTO_INCREMENT COMMENT '用户主键',
    username VARCHAR(30) NOT NULL COMMENT '学号或工号，不能重复',
    name VARCHAR(50) NOT NULL COMMENT '用户姓名',
    password VARCHAR(64) NOT NULL COMMENT '散列后的密码，禁止明文',
    email VARCHAR(100) NOT NULL DEFAULT '' COMMENT '邮箱',
    role VARCHAR(10) NOT NULL DEFAULT 'user' COMMENT 'user 或 admin',
    user_type VARCHAR(10) NOT NULL DEFAULT 'student' COMMENT 'student、teacher 或 admin',
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '注册时间',
    PRIMARY KEY (id),
    UNIQUE KEY uk_users_username (username)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='用户表';

CREATE TABLE books (
    id INT NOT NULL AUTO_INCREMENT COMMENT '图书主键',
    title VARCHAR(200) NOT NULL COMMENT '书名',
    author VARCHAR(100) NOT NULL DEFAULT '' COMMENT '作者',
    publisher VARCHAR(100) NOT NULL DEFAULT '' COMMENT '出版社',
    isbn VARCHAR(20) NOT NULL COMMENT 'ISBN，唯一',
    description VARCHAR(1000) NOT NULL DEFAULT '' COMMENT '图书简介',
    cover_url VARCHAR(500) NOT NULL DEFAULT '' COMMENT '封面图片地址',
    category VARCHAR(50) NOT NULL DEFAULT '' COMMENT '图书分类',
    total_copies INT NOT NULL DEFAULT 1 COMMENT '总复本数',
    available_copies INT NOT NULL DEFAULT 1 COMMENT '当前可借复本数',
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '添加时间',
    PRIMARY KEY (id),
    UNIQUE KEY uk_books_isbn (isbn),
    KEY idx_books_category (category),
    KEY idx_books_title (title),
    CONSTRAINT ck_books_copies CHECK (available_copies >= 0 AND available_copies <= total_copies)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='图书表';

CREATE TABLE borrow_records (
    id INT NOT NULL AUTO_INCREMENT COMMENT '借阅记录主键',
    user_id INT NOT NULL COMMENT '借阅用户',
    book_id INT NOT NULL COMMENT '被借图书',
    borrow_date DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '借阅日期',
    due_date DATETIME NOT NULL COMMENT '应还日期，借阅日期后 30 天',
    return_date DATETIME NULL DEFAULT NULL COMMENT '实际归还日期，未归还时为空',
    status VARCHAR(20) NOT NULL DEFAULT 'borrowing' COMMENT 'borrowing 或 returned',
    PRIMARY KEY (id),
    KEY idx_borrows_user (user_id),
    KEY idx_borrows_book (book_id),
    KEY idx_borrows_status (status),
    CONSTRAINT fk_borrows_user FOREIGN KEY (user_id) REFERENCES users (id) ON DELETE RESTRICT,
    CONSTRAINT fk_borrows_book FOREIGN KEY (book_id) REFERENCES books (id) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='借阅记录表';

CREATE TABLE payment_orders (
    id INT NOT NULL AUTO_INCREMENT COMMENT '订单主键',
    order_no VARCHAR(64) NOT NULL COMMENT '订单号，同时作为 out_trade_no',
    user_id INT NOT NULL COMMENT '下单用户',
    amount_cents INT NOT NULL COMMENT '订单金额，单位：分',
    status VARCHAR(20) NOT NULL DEFAULT 'pending' COMMENT 'pending、paid 或 closed',
    trade_no VARCHAR(64) NOT NULL DEFAULT '' COMMENT '支付宝交易号',
    pay_time DATETIME NULL DEFAULT NULL COMMENT '支付成功时间',
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    PRIMARY KEY (id),
    UNIQUE KEY uk_orders_no (order_no),
    KEY idx_orders_user (user_id, status),
    CONSTRAINT fk_orders_user FOREIGN KEY (user_id) REFERENCES users (id) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='超期费用支付订单';

CREATE TABLE overdue_charges (
    id INT NOT NULL AUTO_INCREMENT COMMENT '费用主键',
    user_id INT NOT NULL COMMENT '欠费用户',
    borrow_record_id INT NOT NULL COMMENT '对应借阅记录',
    book_id INT NOT NULL COMMENT '欠费图书',
    overdue_days INT NOT NULL COMMENT '超期天数，向上取整',
    amount_cents INT NOT NULL COMMENT '费用金额，单位：分',
    status VARCHAR(20) NOT NULL DEFAULT 'unpaid' COMMENT 'unpaid 或 paid',
    order_no VARCHAR(64) NULL DEFAULT NULL COMMENT '关联支付订单号',
    pay_time DATETIME NULL DEFAULT NULL COMMENT '缴费成功时间',
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '生成时间',
    PRIMARY KEY (id),
    UNIQUE KEY uk_charges_record (borrow_record_id),
    KEY idx_charges_user (user_id, status),
    KEY idx_charges_order (order_no),
    CONSTRAINT fk_charges_user FOREIGN KEY (user_id) REFERENCES users (id) ON DELETE RESTRICT,
    CONSTRAINT fk_charges_record FOREIGN KEY (borrow_record_id) REFERENCES borrow_records (id) ON DELETE RESTRICT,
    CONSTRAINT fk_charges_book FOREIGN KEY (book_id) REFERENCES books (id) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='图书超期费用';
```

注意建表顺序：先建被引用的 `users`、`books`，再建 `borrow_records`、`payment_orders`，最后建 `overdue_charges`。带 17 本测试图书、6 个测试账号和超期借阅数据的完整脚本，在带练仓库的 `doc/sql/book.sql` 里。

写完脚本一定要在本地 MySQL 8.0 里跑一遍，并故意插几条违规数据（重复 ISBN、`available_copies = -1`、不存在的 `book_id`），确认数据库真的拦住了。开发借还功能后，可以用一条一致性 SQL 核对“可借复本数 + 在借数 = 总复本数”，具体语句见 [4.4 节](../chapter04/04-core-workflow.md)。已有数据的库不要直接重跑带 `DROP TABLE` 的初始化脚本，增量加表单独写迁移文件，比如 `doc/sql/migration_overdue_fees.sql`。

## 两个常见数据库问题

!!! warning "删除图书报 500：外键 ON DELETE RESTRICT"
    管理后台做到 M7 时，一本已经全部还清的书（`available_copies = total_copies`），点删除却返回 500。原因是业务层只查了“有没有复本在借”，没查历史借阅记录；而 `borrow_records.book_id` 设了 `ON DELETE RESTRICT`，数据库直接拒绝删除。用户删除也踩了同样的坑。处理办法是保留外键，在删除前先查 `countRecordsByBook` / `countRecordsByUser`，存在记录就返回明确提示“为保留借阅历史暂不能删除”，并把列表里的 `deletable` 字段一并改掉。

!!! warning "归还时间比借阅时间早 8 小时：数据库时区不一致"
    案例过程见 [1.4 节](../chapter01/04-development.md)。排查先执行 `SELECT NOW(), @@system_time_zone;` 确认数据库时区，再在 JDBC 连接串里加上 `connectionTimeZone=Asia/Shanghai&forceConnectionTimeZoneToSession=true`，不要只在 Java 里硬加 8 小时。

## 让 AI 帮你做自己项目的表结构

技能安装见 [1.2 节](../chapter01/02-ai-tools.md)。确认需求说明书定稿后，新建对话：

```text
读一下 doc/需求分析说明书.md 和 doc/系统设计说明书.md 前三章，使用 system-design 技能做数据库设计。
先列出要长期保存的实体、关系和 Mermaid E-R 图，标出可能派生不需落库的字段。
我确认后再生成表清单、数据字典和适配 MySQL 8.0 的建表 SQL，不要加需求里没有的表。
```

拿到 SQL 后重点看三件事：金额是不是存了整数分或 `DECIMAL` 而不是浮点；外键 `ON DELETE` 策略和你的删除规则对不对得上；有没有多存一套容易打架的状态字段。

做完把 E-R 图、数据字典（含字段类型、可空、默认值和含义）写进 `doc/系统设计说明书.md` 的数据库章节，脚本存进 `doc/sql/`，并在空库里实际执行验证一遍。

[下一节：完善规则](05-api-permission-state.md){ .md-button .md-button--primary }
