# 4.5 特色功能：以封面上传与超期缴费为例

主流程跑稳之前，先不做特色功能。主流程验收通过、没有阻断问题后，再挑一个解决业务问题的亮点，控制好范围，确保能完整演示。

## 怎么挑特色功能

先看用户走完主流程后哪里还缺一环或操作麻烦。常见的方向有几类：业务需要图片或材料时做文件上传（报修故障照、图书封面）；规则能继续延伸时做计费或提醒（超期缴费、临期预警）；数据多了可以加统计图表。如果要做大模型问答、内容生成或简历诊断这类 AI 能力，直接看[AI 扩展篇](../extension-ai/index.md)。

一次只挑一个，别为了凑工作量硬接好几个与主流程无关的外部服务。

## 真实案例一：图书封面上传

图书管理系统 M8 给管理员加了封面上传。上传功能平时最容易出两类问题：有人把可执行文件或文本改个后缀传上来，或者重新部署 WAR 包以后图片全没了。

所以校验不能只看 `.jpg / .png / .webp / .gif` 扩展名，还要读文件头魔数。把 `.txt` 改名成 `.jpg` 一样要返回 `400`，单张限制在 `2MB` 以内，超限就直接拒绝，不在磁盘上留文件。文件保存前由服务端用 UUID 重新命名，避免路径穿越和同名覆盖。

存放位置要放到 Tomcat 或 WAR 目录之外，在 `upload.properties` 里配置 `upload.dir`、`upload.url-prefix` 和 `upload.max-size`，这样重新部署时旧封面不会丢。对外访问不直接暴露物理目录，而是通过 `CoverServlet` 映射 `/uploads/covers/*`，按扩展名设置 `Content-Type`，并加上响应头 `X-Content-Type-Options: nosniff` 防止浏览器把图片误当脚本执行。上传接口 `/api/admin/upload` 仅管理员可调用（普通用户返回 `403`），数据库里原有的 `/images/book01.png` 也继续兼容显示。

## 真实案例二：超期计费与支付宝沙箱缴费

M8 的另一个功能是把“超期只显示红色天数”升级成：归还自动计费 → 欠费禁借 → 支付宝沙箱缴费 → 恢复借阅资格。涉及金额和外部支付，实现上有五处关键设计。

金额一律用“分”存整数，不用 `float` 或 `double` 算钱，避免小数精度误差。图书系统约定每本每天 0.10 元、不足一天按一天（`OVERDUE_FEE_CENTS_PER_DAY = 10`），超期 11 天存 `amount_cents = 110`，页面展示时再除以 100 显示成 `¥1.10`。

归还、恢复库存和生成费用要放在同一个事务里，新增 `overdue_charges`（`borrow_record_id` 建唯一索引，防止重复归还多生费用）和 `payment_orders`（`order_no` 唯一）。老库升级执行增量脚本 `doc/sql/migration_overdue_fees.sql`，不要重跑会删表的 `book.sql`。同时 `BorrowService.borrow` 增加未缴费用拦截，`canBorrow` 返回 `unpaidCount` 和 `unpaidCents`。

支付金额必须由服务端汇总。前端点“立即支付”时不传总金额，由后端从 `overdue_charges` 里算出应付总额并生成订单号。付款后浏览器回跳结果页，URL 上的参数可以被用户随意修改，不能当作入账依据；必须由后端主动调支付宝查单接口确认已付款，再更新数据库。

订单从 `pending` 改 `paid`、费用从 `unpaid` 改 `paid` 都用带状态条件的 `UPDATE`（写法见上一节），这样重复点击查单或收到重复通知都不会重复入账。图书系统联调时连调两次查单接口，订单保持 `paid`，累计已缴仍是 `¥1.10`。本地开发阶段 `localhost` 收不到支付宝异步回调，先设 `notify-enabled=false` 走同步回跳主动查单，部署到公网域名后再打开验签通知。

配置文件里的密钥用占位符提交到仓库，真实沙箱私钥只留在本地：

```properties
alipay.enabled=false
alipay.gateway=https://openapi-sandbox.dl.alipaydev.com/gateway.do
alipay.app-id=<你的沙箱APPID>
alipay.app-private-key=<你的应用私钥_勿提交真实值>
alipay.alipay-public-key=<支付宝公钥_勿提交真实值>
alipay.notify-enabled=false
```

未配置或 `alipay.enabled=false` 时，页面要给出明确的配置提示并禁用支付按钮，不能直接跳 500 错误页，也不影响正常的查书和借还。

!!! warning "支付宝沙箱联调踩过的两个真实坑"
    1. 跳转网关返回 `404`：SDK 的电脑网站支付默认用 GET 提交，改成 `pageExecute(request, "POST")` 后正常打开收银台。
    2. 收银台报 `invalid-signature`：沙箱控制台填的应用公钥和本地配置的应用私钥不是一对。用私钥重新推导公钥，更新到沙箱控制台后解决。

## 特色功能验证要点

除了正常走通，至少补三类验证：上传 `.txt`、伪装成 `.jpg` 的文本或超过 2MB 的图片，确认提示清楚且目录里没有残留文件；打开收银台不付款直接关闭，确认订单保持 `pending`、费用仍为 `unpaid`、借书依然被拒，付款后连点两次“重新查询”，确认金额不会翻倍；清空沙箱 `app-id` 或模拟外部接口超时，确认给出可读提示且主流程照常可用。

图书系统 M8 把 15 个场景逐个跑完并截图存进 `doc/test/M8-封面上传与超期缴费/`，同时核对了 `overdue_charges`、`payment_orders` 两张表和库存一致性 SQL。你做自己的特色功能也照这样留存记录，答辩时可以直接展示。

[下一节：4.6 联调与阶段验收](06-integration-review.md){ .md-button .md-button--primary }
