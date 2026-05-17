---
type: concept
domain: database
topic:
  - mysql
  - sql
status: learning
difficulty: easy
mastery: seen
source: "[[MySQL学习笔记]]"
created: 2026-05-17
reviewed:
next_review:
---

# MySQL 基础篇

## 一句话解释
这是 MySQL 基础 SQL 的使用速查：重点只保留 DDL、DML、DQL、DCL 的常用写法和注意事项，便于快速上手和回顾。

## 它回答的核心问题
- 怎么建库、建表、改表、删表。
- 怎么增删改查数据。
- 常用查询语法怎么写、哪些地方最容易出错。
- 事务基础如何入口，详细原理看 [[MySQL 事务]]。

## 重点部分详解
- 基础篇的目标不是背语法全集，而是先会写、再会避坑。
- DDL 重点记结构变更，DML 重点记数据写入，DQL 重点记查询模板和条件顺序，DCL 重点记权限操作。
- 事务部分不在这里展开，直接交给 [[MySQL 事务]]、[[MySQL 事务隔离级别]] 和 [[ACID]]。

## DDL

### 数据库
```sql
SHOW DATABASES;
SELECT DATABASE();
CREATE DATABASE [IF NOT EXISTS] db_name DEFAULT CHARSET utf8mb4;
DROP DATABASE [IF EXISTS] db_name;
USE db_name;
```

### 表
```sql
SHOW TABLES;
DESC table_name;
SHOW CREATE TABLE table_name;

CREATE TABLE table_name (
  col1 type [COMMENT '注释'],
  col2 type [COMMENT '注释']
) COMMENT '表注释';

ALTER TABLE table_name ADD col_name type;
ALTER TABLE table_name MODIFY col_name new_type;
ALTER TABLE table_name CHANGE old_col new_col type;
ALTER TABLE table_name DROP col_name;
ALTER TABLE table_name RENAME TO new_table_name;

DROP TABLE [IF EXISTS] table_name;
TRUNCATE TABLE table_name;
```

### 注意事项
- `utf8mb4` 比 `utf8` 更稳妥，能覆盖更多字符和表情。
- 建表最后一个字段后面不要多写逗号。
- `DROP` 是删结构，`TRUNCATE` 是清空整表数据后重建。

## DML

### 插入
```sql
INSERT INTO table_name (col1, col2) VALUES (v1, v2);
INSERT INTO table_name VALUES (v1, v2);
INSERT INTO table_name (col1, col2) VALUES (v1, v2), (v3, v4);
```

### 更新和删除
```sql
UPDATE table_name SET col1 = v1, col2 = v2 WHERE condition;
DELETE FROM table_name WHERE condition;
```

### 注意事项
- 字符串、日期通常要加引号。
- 插入值要和字段类型、顺序匹配。
- `UPDATE` 和 `DELETE` 尽量带 `WHERE`，否则影响整表。

## DQL

### 查询模板
```sql
SELECT
  columns
FROM
  table_name
WHERE
  condition
GROUP BY
  group_columns
HAVING
  group_condition
ORDER BY
  order_columns
LIMIT
  offset, size;
```

### 常用写法
```sql
SELECT * FROM table_name;
SELECT col1, col2 FROM table_name;
SELECT DISTINCT col1 FROM table_name;
SELECT * FROM table_name WHERE col LIKE '%xx%';
SELECT * FROM table_name ORDER BY col DESC;
SELECT * FROM table_name LIMIT 0, 10;
```

### 聚合与分组
```sql
SELECT COUNT(*), MAX(col), MIN(col), AVG(col), SUM(col) FROM table_name;
SELECT group_col, COUNT(*) FROM table_name GROUP BY group_col HAVING COUNT(*) >= 3;
```

### 连接查询
```sql
SELECT ...
FROM a
INNER JOIN b ON a.id = b.a_id;
```

### 注意事项
- `WHERE` 是分组前过滤，`HAVING` 是分组后过滤。
- `ORDER BY` 放在最后，`LIMIT` 用于分页。
- `LIKE`、`IN`、`BETWEEN` 是最常用的条件写法。
- 多表查询先明确关联条件，避免笛卡尔积。

## DCL

```sql
CREATE USER 'user'@'host' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON db_name.* TO 'user'@'host';
REVOKE ALL PRIVILEGES ON db_name.* FROM 'user'@'host';
DROP USER 'user'@'host';
```

### 注意事项
- 这类语句通常需要较高权限。
- 授权范围尽量收敛到库或表级，不要默认给全局权限。

## 事务入口
- 事务的详细整理见 [[MySQL 事务]]。
- 隔离级别见 [[MySQL 事务隔离级别]]。
- 事务目标和实现依赖见 [[ACID]]、[[Redo Log]]、[[Undo Log]]、[[MVCC]]。

## 相关笔记
- [[MySQL 事务]]
- [[MySQL 事务隔离级别]]
- [[ACID]]

## 我的理解
基础篇真正要记住的是“语法模板 + 注意事项”，不是把每个命令背成字典。能快速写对、知道哪些操作危险，就足够支撑日常开发和回顾。
