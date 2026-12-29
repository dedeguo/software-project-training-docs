# 4.4 业务主流程与异常：事务、防重和状态更新

把几个增删改查页面拼在一起，还算不上业务系统。验收时查得最严、平时也最容易出错的，是那条跨角色、改状态、动库存或名额的主流程。图书系统里，M6 借阅排了 3 人日，和整个管理后台一样重，踩的坑也最多。

## 用图书借阅看清事务和防重复提交

图书系统里点一下“借阅”，后端要按顺序查这五件事，任何一条不满足就直接拒绝：已登录且当前用户从 Session 里取（不接受前端传 `userId`）；当前在借数量 `< 5`；没有超期未还记录（做到 M8 后还要查没有未缴清的超期费用）；目标图书 `available_copies > 0`；同一个人没有重复借同一本书。

校验通过后，写库包含两步：往 `borrow_records` 插入借阅记录（应还日期 = 今天 + 30 天，`status='borrowing'`），同时把 `books.available_copies` 减 1。还书也一样，把记录改成 `returned` 写入 `return_date`，同时把 `available_copies` 加 1。

这两步要放进同一个事务。如果插入记录成功了，扣库存时数据库报错，没有事务就会出现“借阅表多了一条、库存没减”。Spring Boot 路线在 Service 方法上加 `@Transactional(rollbackFor = Exception.class)`；Servlet 路线用同一个 `Connection`，先 `conn.setAutoCommit(false)`，DAO 方法接收外部传入的 `Connection` 而不要自己另开连接，全部成功再 `commit()`，出异常 `rollback()`。

事务解决的是“一起成功或一起失败”，挡不住连点三次。测试借书时专门快速连点三次借阅请求，或者同时发两次还书请求：借阅这边库里只能出现 1 条在借记录、库存只减 1；归还这边第二次必须被拒绝，库存不能多加 1。按钮点击后禁用能减少误点，但防重最终要靠后端条件更新和数据库约束。

## 用库存核对 SQL 查一致性

功能写完、连点测完，直接进 MySQL 跑这两条核对 SQL：

```sql
-- 1. 每本书的“可借 + 在借”必须等于总复本数（查出 0 行才算对）
SELECT b.id, b.title, b.total_copies, b.available_copies, COUNT(r.id) AS borrowed
FROM books b
LEFT JOIN borrow_records r ON r.book_id = b.id AND r.status = 'borrowing'
GROUP BY b.id
HAVING b.available_copies + borrowed <> b.total_copies;

-- 2. 检查库存越界（查出 0 行才算对）
SELECT id, title, total_copies, available_copies
FROM books
WHERE available_copies < 0 OR available_copies > total_copies;
```

图书系统每次里程碑验收都会跑这两条。只要出现负库存，或者 `available_copies + borrowed != total_copies`，说明事务或条件更新还有问题。此外，M6 借还实测时还暴露过归还时间比借阅时间早 8 小时的时区问题，解决办法见 [1.4 节](../chapter01/04-development.md)。

## 带状态条件的更新：以宿舍报修为例

换一个**示例**来看多角色状态流转。假设你的项目是宿舍报修系统，状态按这个顺序走：待受理 `PENDING` → 处理中 `PROCESSING` → 待确认 `CONFIRMING` → 已完成 `DONE`；学生验收发现没修好时，从待确认 `CONFIRMING` 退回待受理 `PENDING`。

写接口时不要让前端传 `{"id": 10, "status": "DONE"}` 让后端直接覆盖数据库，那样谁都能跳过步骤，或者把已完成的单子改回去。应该给每个业务动作单独开一个接口，在 SQL 的 `WHERE` 里把前置状态写死，再检查影响行数：

```sql
-- 管理员派单：只有待受理的单子才能派单
UPDATE repair_order
SET status = 'PROCESSING', assignee_id = ?, assigned_at = NOW()
WHERE id = ? AND status = 'PENDING';
```

后端拿到受影响行数 `rows`：等于 `1` 说明状态确实从 `PENDING` 改到了 `PROCESSING`；等于 `0` 说明单子不存在，或者已经被派过单了，这时抛业务异常提示“当前状态不允许派单”。同理，维修人员提交结果时加 `AND status = 'PROCESSING'` 改为 `CONFIRMING`，学生确认修好时加 `AND status = 'CONFIRMING'` 改为 `DONE`，学生退回时加 `AND status = 'CONFIRMING'` 改回 `PENDING`。

扣库存也是同样的写法，并发下不会扣成负数：

```sql
UPDATE books
SET available_copies = available_copies - 1
WHERE id = ? AND available_copies > 0;
```

删除数据前还要检查外键引用。图书系统 M7 删除图书时，最初只查了“有没有复本借出”，忘了 `borrow_records.book_id` 设了 `ON DELETE RESTRICT`，导致已全部归还但留有历史记录的书一删就报 500。补上历史记录查询并给出明确提示后，用户管理那边也做了同样的处理。

## 一次只实现一个状态转换

跟 AI 协作时，把流程拆成一个个状态动作发给它：

```text
按 doc/开发里程碑.md 实现“管理员派单”这一步。
前置状态必须是 PENDING，派单后改为 PROCESSING，仅 admin 可调用；
SQL 用 WHERE id=? AND status='PENDING' 并检查影响行数。
先说清楚要改哪些文件、失败时返回什么，我确认后再写。
```

主流程跑完，用不同角色账号从头到尾点一遍（不靠手改数据库推进状态），同时测三类失败：业务失败（库存为 0 还借、满 5 本再借第 6 本、有超期记录还借、重复归还、处理中或已完成的报修再派单）；权限失败（普通用户调派单接口返 403、用户 A 归还用户 B 的记录被拒、未登录返 401）；重复操作（连点三次提交或归还，查库确认记录和数字没多算）。

把主流程的关键页面和失败提示截图存到 `doc/test/<里程碑>/`，提交并打标签再进入下一节。

[下一节：4.5 特色功能](05-feature.md){ .md-button .md-button--primary }
