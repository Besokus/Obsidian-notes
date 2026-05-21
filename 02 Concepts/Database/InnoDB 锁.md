---
type: concept
domain: database
topic:
  - mysql
  - innodb
  - lock
status: learning
difficulty: hard
mastery: seen
source: "[[MySQL学习笔记]]"
created: 2026-05-09
reviewed:
next_review:
---

# InnoDB 锁

## 一句话解释
InnoDB 锁用于协调并发事务对同一份数据的访问，核心目标是避免脏写、减少幻读，并保证事务隔离级别下的读写语义。

## 它回答的核心问题
- 为什么同一行被更新时，别的事务会等待
- 为什么范围查询会把“空隙”也锁住
- 为什么有的 SQL 锁行，有的锁范围，有的看起来锁得更大
- 为什么慢更新、死锁和锁等待经常和索引有关

## 前置知识
- [[MySQL 事务]]
- [[MVCC]]
- [[MySQL 事务隔离级别]]
- [[MySQL 索引]]

## 锁的层级
- 全局锁：锁整个实例，通常只用于全库逻辑备份等少数场景
- 表锁：锁整张表，粒度大，冲突也更大
- 元数据锁（MDL）：保护表结构，DDL 和 DML 之间会互相影响
- 行锁：锁具体记录或索引范围，是 InnoDB 并发控制的重点

## 行锁的三种重点类型

### Record Lock（记录锁）
Record Lock 锁的是**某一条索引记录本身**，不锁前后的空隙。

**常见场景**
- 主键或唯一索引的等值命中
- `SELECT ... FOR UPDATE`
- `UPDATE`、`DELETE` 命中单行时

**能解决什么**
- 防止别的事务修改或删除这条记录

**SQL 示例**

```sql
CREATE TABLE user_account (
  id BIGINT PRIMARY KEY,
  age INT NOT NULL,
  balance INT NOT NULL,
  KEY idx_age(age)
) ENGINE=InnoDB;

INSERT INTO user_account VALUES
(1, 18, 100),
(2, 20, 200),
(3, 30, 300);
```

Session A：

```sql
BEGIN;
SELECT * FROM user_account WHERE id = 2 FOR UPDATE;
```

Session B：

```sql
UPDATE user_account SET balance = 500 WHERE id = 2;
```

结果：Session B 会等待，因为 `id = 2` 这条记录被 Record Lock 锁住了。

---

### Gap Lock（间隙锁）
Gap Lock 锁的是**索引记录之间的空隙**，不锁已有记录本身。

**主要作用**
- 阻止别的事务向这个范围插入新记录
- 重点是减少幻读

**常见场景**
- `REPEATABLE READ` 下的范围查询
- 非唯一索引上的锁定读
- 某些“查不到记录但需要防止插入”的场景

**SQL 示例**

假设表里只有 `age = 18, 20, 30`，并且走的是 `idx_age`：

Session A：

```sql
BEGIN;
SELECT * FROM user_account WHERE age = 25 FOR UPDATE;
```

Session B：

```sql
INSERT INTO user_account VALUES (4, 25, 250);
```

结果：Session B 可能被阻塞，因为 `25` 落在 `(20, 30)` 这个索引空隙里，Gap Lock 会挡住插入。

**注意**
- Gap Lock 主要是“挡插入”，不是挡对已有行的更新
- 它通常和 `REPEATABLE READ` 更相关；在 `READ COMMITTED` 下会少很多

---

### Next-Key Lock（临键锁）
Next-Key Lock 可以理解成 **Record Lock + Gap Lock** 的组合。

它锁住的是**某个索引记录，以及它前面的那段范围**，所以既能防止当前行被改，也能防止范围内插入新记录。

**常见场景**
- `REPEATABLE READ` 下的范围查询
- `SELECT ... FOR UPDATE`
- `UPDATE`、`DELETE` 的范围扫描

**SQL 示例**

假设表中 `age` 索引值是 `18, 20, 30`：

Session A：

```sql
BEGIN;
SELECT * FROM user_account
WHERE age BETWEEN 18 AND 30
FOR UPDATE;
```

Session B：

```sql
INSERT INTO user_account VALUES (4, 19, 190);
```

结果：Session B 可能被阻塞，因为 `19` 落在被扫描到的范围里，而范围扫描通常会留下 Next-Key Lock。

**怎么理解它**
- `18` 这条记录会锁住它前面的 gap 和自己
- `20` 这条记录会锁住 `(18, 20]`
- `30` 这条记录会锁住 `(20, 30]`

这也是为什么 Next-Key Lock 是防幻读的关键机制之一。

## 三者区别

| 类型            | 锁住什么       | 主要阻止什么            | 典型场景        |
| ------------- | ---------- | ----------------- | ----------- |
| Record Lock   | 某一条索引记录    | 修改 / 删除这条记录       | 主键或唯一索引等值命中 |
| Gap Lock      | 索引记录之间的空隙  | 向空隙插入新记录          | 范围查询、防幻读    |
| Next-Key Lock | 记录 + 前面的空隙 | 修改当前记录 + 插入范围内新记录 | RR 下的范围锁定读  |

## 核心机制
```text
1. 普通 SELECT 通常是快照读，主要依赖 MVCC。
2. `SELECT ... FOR UPDATE` / `UPDATE` / `DELETE` 会触发行锁。
3. 锁通常加在索引上，不是“凭空加在整张表上”。
4. 命中唯一索引且精确定位时，锁可以很小，常见是 Record Lock。
5. 范围扫描、非唯一索引、未命中精确行时，锁范围会扩大到 Gap / Next-Key。
```

## 重点部分详解
- InnoDB 很多锁不是“锁整张表”，而是锁索引记录或索引范围。
- **走什么索引，决定锁什么范围**；不走索引时，锁的影响范围往往会明显扩大。
- `SELECT ... FOR UPDATE` 和 `UPDATE`、`DELETE` 都不是普通读，它们会把并发控制拉到锁层面。
- `REPEATABLE READ` 下更容易看到 Gap Lock 和 Next-Key Lock，因为它要更强地防幻读。
- `READ COMMITTED` 下 Gap Lock 会少很多，但相应地幻读防护也弱一些。
- 慢更新不一定是 SQL 语法慢，也可能是锁等待、锁范围过大、索引没命中。

## 开发者视角
- 更新条件尽量命中唯一索引，减少锁范围。
- 长事务会拉长锁持有时间，提升等待和死锁概率。
- 范围更新要特别小心，它比单行更新更容易扩散锁影响。
- 线上排障时要同时看 `EXPLAIN`、锁等待、以及是否存在长事务。

## 工程判断
遇到真实问题时，优先看这几个信号：

- SQL 是否命中了正确索引
- 是单行更新，还是范围更新
- 是否存在长事务
- 是否有大量等待同一索引范围的请求
- 是否是锁等待，而不是纯 CPU / IO 慢

常见替代方案：

- 改成主键或唯一索引精确更新
- 缩短事务
- 把大范围操作拆成小批次
- 降低热点行竞争

## 一个容易混淆的点：锁的是“索引”，不是抽象的数据范围

InnoDB 的行锁、间隙锁、临键锁都是基于**索引**实现的。

如果查询没有走索引，或者优化器选择了全表扫描，锁的范围可能会非常大，甚至接近锁全表。

例如：

```
SELECT * FROM user WHERE age = 20 FOR UPDATE;
```

如果 `age` 没有索引，InnoDB 不能精准地只锁 `age = 20`，它需要扫描更多记录，导致锁范围扩大。

所以在高并发业务里，**锁冲突很多时候不是因为事务逻辑复杂，而是因为索引设计不合适**。

---

## 唯一索引下的特殊情况

如果查询条件是唯一索引的等值查询，并且命中了记录：

```
SELECT * FROM user WHERE id = 20 FOR UPDATE;
```

因为 `id = 20` 只能有一条记录，不存在“再插入一个 id = 20”的幻读问题，所以通常只加**记录锁**，不加间隙锁。

但如果唯一索引等值查询没有命中：

```
SELECT * FROM user WHERE id = 25 FOR UPDATE;
```

假设已有：

```
10, 20, 30
```

那么 `25` 不存在，InnoDB 为了防止其他事务插入 `25`，会锁住它所在的间隙：

```
(20, 30)
```

---

## 常见坑

### 坑 1：以为只锁查询出来的行

范围查询可能锁住“没有查出来的间隙”。

```
SELECT * FROM user WHERE age > 20 FOR UPDATE;
```

不只是锁住 `age > 20` 的已有记录，还可能锁住相关间隙，阻止其他事务插入新的 `age > 20` 记录。

---

### 坑 2：以为间隙锁会阻止更新已有记录

间隙锁主要阻止插入，不直接锁已有记录。

如果只持有某个 gap lock，理论上它防止的是往 gap 中插入记录，而不是修改 gap 两端已经存在的记录。

---

### 坑 3：忽略隔离级别

InnoDB 默认隔离级别通常是 **REPEATABLE READ**，此时范围查询更容易出现 next-key lock。

在 **READ COMMITTED** 下，InnoDB 通常会减少 gap lock 的使用，范围锁行为会不一样。

## 容易混淆
- [[MVCC]]：快照读减少读写冲突，但不能替代锁定读
- [[MySQL 事务隔离级别]]：决定 Gap Lock / Next-Key Lock 更常出现在哪个隔离级别
- [[MySQL 慢查询]]：慢不一定是执行慢，也可能是锁等待
- [[MySQL 索引]]：锁范围通常依赖索引扫描路径

## 相关笔记
- [[MySQL 事务]]
- [[MVCC]]
- [[MySQL 事务隔离级别]]
- [[MySQL 索引]]
- [[MySQL 慢查询]]
- [[SQL 优化]]

## 我的理解
InnoDB 锁的关键不是死记名词，而是先判断“锁的是哪棵索引、哪段范围、能不能插入新记录”。只要条件命中了合适的索引，锁就可能很精细；一旦没命中，锁的影响范围就会明显变大。
