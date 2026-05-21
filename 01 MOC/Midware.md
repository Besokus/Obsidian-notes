---
type: moc
domain: middleware
aliases:
  - 中间件
status: active
created: 2026-05-17
updated: 2026-05-17
current_focus:
---

# Midware

## 学习目标
建立中间件的统一入口：Redis 负责高性能辅助存储，Kafka 负责事件流和异步解耦，RabbitMQ 负责消息路由和可靠投递。

## 核心问题
```text
1. 中间件如何降低系统耦合？
2. Redis、Kafka、RabbitMQ 分别解决什么问题？
3. 各组件在工程上最容易踩什么坑？
```

## 学习路径
1. 先看 [[Redis 实战指南]]，理解缓存、锁、限流和计数。
2. 再看 [[Kafka]]，理解事件流、分区、offset、消费组和可靠性。
3. 后续补充 [[RabbitMQ]]，形成完整消息中间件视角。

## 当前内容
- [[Redis 实战指南]] — 缓存、锁、限流、计数
- [[Kafka]] — 事件流、异步解耦、削峰填谷
- RabbitMQ — 待补充

## 重点主题
- 缓存一致性
- 消息可靠性
- 重试与幂等
- 积压与削峰
- 监控与告警

## 相关笔记
- [[数据库]]
- [[分布式系统]]
- [[消息队列]]
- [[知识库维护]]
