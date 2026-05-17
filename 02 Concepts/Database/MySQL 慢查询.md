---
type: concept
domain: database
topic:
  - mysql
  - performance
  - query-optimization
status: learning
difficulty: medium
mastery: seen
source: "[[MySQL学习笔记]]"
created: 2026-05-17
reviewed:
next_review:
---

# MySQL 慢查询

## 一句话解释
慢查询是用来发现“哪条 SQL 慢、慢在哪、值不值得优化”的排查入口。它本身不是优化手段，而是定位问题的证据来源。

## 它回答的核心问题
- 哪些 SQL 执行时间最长。
- 慢在扫描、排序、回表、锁等待，还是客户端/网络。
- 这条 SQL 是偶发慢，还是稳定慢。
- 是否值得继续做索引或 SQL 改写。

## 它解决什么问题
- 先把“感觉慢”变成“有证据的慢”。
- 帮助判断优化顺序，避免盲目重写 SQL。
- 为 `EXPLAIN` 和索引设计提供目标。

## 重点部分详解
- 机制细节：慢查询记录的是“执行超时的语句”，不是“业务一定慢”的全部原因。
- 常见故障：只看 SQL 文本，不看执行频次、返回行数和锁等待时间。
- 典型代价：不先定位慢因就改索引，往往会引入新的写入成本或误判。
- 实战判断：先确认是查询本身慢，还是等待锁、等待 IO、等待客户端导致的慢。

## 常用工具
```sql
SHOW VARIABLES LIKE 'slow_query_log';
SHOW VARIABLES LIKE 'long_query_time';
SHOW STATUS LIKE 'Slow_queries';
```

- 慢查询日志适合看“哪些语句经常超时”。
- `EXPLAIN` 适合看“为什么这条语句慢”。
- `profile` 更适合拆阶段耗时，但在很多场景下已经不是首选。

## 开发者视角
- 优先关注慢查询日志里的高频 SQL，而不是单次极端 SQL。
- 慢查询和锁等待常常同时出现，要结合 `InnoDB 锁` 一起看。
- 发现慢 SQL 后，下一步通常是 `EXPLAIN`、索引检查和分页/排序改写。

## 工程判断
遇到真实问题时，如何判断是否该用它？需要看哪些证据？

- 判断信号：
- 关键权衡：
- 常见替代方案：

## 易混概念
- [[EXPLAIN]]：EXPLAIN 分析执行计划，慢查询负责发现问题。
- [[SQL 优化]]：慢查询通常是优化的起点。
- [[InnoDB 锁]]：很多慢查询其实是锁等待。

## 相关笔记
- [[EXPLAIN]]
- [[SQL 优化]]
- [[MySQL 索引]]

## 我的理解
慢查询不是“日志工具”，而是工程排障的入口。先找到慢的 SQL，再决定是改索引、改写语句，还是调整锁和事务边界。
