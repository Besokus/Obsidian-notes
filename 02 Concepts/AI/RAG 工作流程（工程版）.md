---
type: note
domain: ai
topic: rag, retrieval, embedding, rerank, evals, observability, security
status: active
created: 2026-05-21
updated: 2026-05-21
aliases:
  - RAG 工作流程
  - RAG 工程版
---

# RAG 工作流程（工程版）：从用户问题到可控回答的工程系统

RAG（Retrieval-Augmented Generation）是一种把“外部知识检索”接到大模型生成流程前面的系统架构：模型不只依赖参数记忆，而是在回答前先从知识库中找相关资料，再基于资料生成答案。

它解决的核心问题是：**大模型知识会过期、容易幻觉、不能天然知道企业私有数据，而 RAG 通过检索让模型在生成时引用最新、可控、可追溯的上下文。**

典型流程：

```text
用户问题
  -> 查询理解
  -> 检索召回
  -> 重排序
  -> 上下文组装
  -> LLM 生成
  -> 后处理与引用
  -> 反馈与评估
```

## 目录
- [[#1 一句话理解]]
- [[#2 RAG 的整体架构]]
- [[#3 在线链路：端到端流程与工程挑战]]
- [[#4 离线链路：构建知识库与工程挑战]]
- [[#5 工程挑战速查表（按模块）]]
- [[#6 生产级推荐架构（离线 + 在线）]]
- [[#7 实战排查思路（按链路定位）]]
- [[#8 最重要的工程原则]]

## 相关入口
- `[[01 MOC/AI|AI]]`
- `[[02 Concepts/AI/Vibe Coding 实战最佳实践|Vibe Coding 实战最佳实践]]`（把 AI 工程化的通用方法）
- `[[00 Inbox/减少AI输出生产环境不可用代码|减少 AI 输出生产环境不可用代码]]`（“先风险建模再实现”的通用方法）

---

## 1 一句话理解

RAG = **用检索把“可控证据”塞进 LLM 上下文**，让回答更“新、更准、更可追溯”，并在证据不足时敢于拒答。

---

## 2 RAG 的整体架构

生产级 RAG 一般分两条链路：

### 2.1 离线链路：构建知识库

```text
原始文档
  -> 文档解析
  -> 清洗规范化
  -> 切分 chunk
  -> 元数据抽取
  -> embedding 向量化
  -> 写入向量库 / 检索库
```

离线链路负责把知识材料变成可检索资产。

### 2.2 在线链路：回答用户问题

```text
用户 query
  -> query 改写 / 意图识别
  -> 检索相关 chunk
  -> rerank 排序
  -> 构造 prompt
  -> LLM 生成答案
  -> 引用 / 校验 / 安全过滤
```

在线链路负责根据用户问题找到合适证据，并让模型基于证据回答。

---

## 3 在线链路：端到端流程与工程挑战

本节按“用户问题到最终答案”链路组织，每个环节强调工程挑战与对应方案（保留必要细节，便于复盘）。

### 3.1 Query 理解（改写 / 意图识别 / 必要时追问）

工程挑战：
- 问题含糊、术语不一致、输入噪声多
- 多轮对话有指代（“它/那个/上面提到的”）
- 用户问法与文档表述差异大，导致召回失败

常见解决方案：
- Query rewrite（同义词扩展、补全关键限定条件）
- Slot filling（把问题结构化成“对象/动作/约束”）
- 对高风险或低置信度 query 触发追问（先澄清再检索）

### 3.2 检索召回（向量 / 关键词 / 混合检索）

工程挑战：
- 向量检索对精确名词、版本号、代码符号、错误码不友好
- 关键词检索对语义改写不友好
- top_k 过小容易漏召回，过大又会拖慢后续 rerank 与上下文组装

常见解决方案：
- Hybrid search：BM25（或等价关键词检索）+ 向量召回并融合
- metadata filter：时间、产品线、tenant、ACL 等前置过滤
- 多路召回：不同 embedding、不同 query rewrite、不同字段权重并行召回

### 3.3 Rerank（排序与去重）

工程挑战：
- rerank 成本高、延迟高（尤其在线）
- “相关但重复”的 chunk 占满上下文
- 只追求相关性会牺牲多样性，导致覆盖不足

常见解决方案：
- Top-N rerank：只对候选集合做重排
- MMR / diversity：对相似 chunk 降权，保留多样性
- 去重：按 source_id、chunk hash、heading path 去重

### 3.4 上下文组装（Context Builder）

工程挑战：
- token 限制导致证据被截断
- chunk 单独看相关，但拼起来冲突或语义断裂
- 版本冲突：旧文档与新文档冲突，模型容易混用

常见解决方案：
- 结构化上下文：保留标题路径、来源、时间、版本信息
- Parent-child retrieval：先检索子块，再回拉父块（或相邻块）补上下文
- 新鲜度优先：freshness boost / 优先选择最新版本
- 压缩与摘要：对“长但关键”的证据做可追溯压缩（保留引用指针）

### 3.5 LLM 生成（Grounded Generation）

工程挑战：
- 幻觉：检索到了证据但模型仍编造
- 忽略证据：模型用“自带知识”回答，偏离资料
- 过度自信：证据不足时仍给答案

常见解决方案：
- Grounded prompt：要求逐条引用证据、限定只能基于证据回答
- Refusal gate：检索/重排分数低于阈值时拒答或转追问
- Claim check：生成后对关键断言做 evidence support 检查

### 3.6 后处理（引用校验 / 安全过滤 / 输出结构化）

工程挑战：
- 引用不准确（引用到相似段落而非支持该断言的段落）
- Prompt injection（检索内容里带指令）
- 权限泄露（越权检索、越权输出）

常见解决方案：
- Citation verification：引用粒度尽量落到 span/段落，做可验证映射
- 指令隔离：把检索结果作为“不可执行文本”，与系统指令严格分层
- ACL 强制：索引时写 ACL，查询时做 permission filtering（尽量前置）

### 3.7 反馈与评估（Evals / Observability）

工程挑战：
- 线上错了很难定位：是解析问题、召回问题、排序问题还是生成问题
- 没有黄金集就无法衡量检索与回答质量

常见解决方案：
- 分层日志：记录 query rewrite、召回候选、rerank 前后、context 组成、最终引用
- 黄金集与回放：维护 query->答案->证据 的数据集，定期回放
- 指标化：召回率、nDCG、答案支持率、拒答率、延迟与成本

---

## 4 离线链路：构建知识库与工程挑战

### 4.1 数据源接入（Connector）

常见数据源：
- PDF、Word、Markdown、HTML
- 数据库表
- Notion、Confluence、Google Drive、SharePoint
- GitHub 代码仓库
- Slack / 飞书 / 邮件
- API 返回的数据

工程挑战与解决方案：

**挑战 1：数据源格式复杂**
- PDF 可能有表格、图片、脚注、双栏排版；网页有导航、广告、模板；代码库内容类型更复杂。

解决方案：
- 不同源用专门 parser（PDF 版面感知、HTML 去 boilerplate、代码结构化解析）
- 表格尽量保留行列结构（Markdown table 或 key-value）

**挑战 2：权限控制复杂**
- 企业 RAG 不能把用户无权访问的文档检索出来。

解决方案：
- 索引时保留 ACL（用户/组/部门/角色/tenant）
- 查询时 permission filtering（尽量前置，不靠 LLM 自觉）
- 敏感数据加审计日志

**挑战 3：数据更新频繁**
- 文档每天变化，旧内容删除或迁移。

解决方案：
- 增量同步（记录 version、modified_at、source_id）
- 支持删除传播（源文档删了索引也删）
- freshness 策略（优先检索最近更新）

### 4.2 文档解析与清洗（Parser/Cleaner）

目标：把原始数据变成干净、可切分、可检索的文本，同时尽量保留结构。

工程挑战与解决方案：

**挑战 1：解析结果丢失结构**
- 只抽纯文本会丢标题层级、表格关系、列表结构。

解决方案：
- 结构化解析（Markdown/HTML AST/JSON block）
- 保留 heading path（文档名 > 章节路径 > 内容）
- 表格转 Markdown table 或 key-value
- 代码保留文件路径/函数名/类名/注释

**挑战 2：噪声污染检索**
- 页眉页脚、目录、版权声明、导航栏重复出现。

解决方案：
- boilerplate removal / readability extraction
- 统计高频段落过滤
- chunk 质量分，低质量不入库或降权

**挑战 3：OCR 错误**
- 扫描件和图片文字 OCR 易错。

解决方案：
- 更强 OCR，引入纠错
- 对低置信度区域标注 warning metadata
- 关键场景做人工校验或专门抽取

### 4.3 Chunk 切分（Chunker）

Chunk 是 RAG 的基本检索单位。切得太大召回不准；太小语义断裂。

工程挑战与解决方案：

**挑战：chunk 边界切错导致语义断裂**

解决方案：
- 语义切分（按标题、段落、代码块）
- overlap（少量重叠缓解边界断裂）
- parent-child（索引子块，回拉父块）

### 4.4 Embedding 向量化（Embedding）

工程挑战：
- 领域不适配导致相似度不可靠
- 成本高（大规模文档向量化）
- 向量漂移（模型升级后需要重建）

常见解决方案：
- 领域 embedding 或多 embedding 并存
- 缓存与增量 embedding（只对变更部分重算）
- 版本化索引（embedding_model_version 入元数据）

### 4.5 写入索引（Vector DB / Search Index）

工程挑战：
- 召回质量、延迟、成本难三角
- metadata filter 与 ANN 索引配合不好会影响性能

常见解决方案：
- ANN 参数调优（ef/ivf 等）
- 分片（按 tenant/业务域/时间）
- metadata 前置过滤 + 候选集上限控制

---

## 5 工程挑战速查表（按模块）

| 模块 | 工程挑战 | 常见解决方案 |
|---|---|---|
| 数据接入 | 多源异构、权限复杂、更新频繁 | connector、ACL metadata、增量同步 |
| 文档解析 | 结构丢失、OCR 错误、噪声多 | 结构化 parser、OCR 校验、去噪 |
| Chunk 切分 | 太大不准、太小断裂 | 语义切分、overlap、parent-child retrieval |
| Embedding | 领域不适配、成本高 | 领域模型、缓存、增量 embedding、版本化 |
| 索引 | 召回、延迟、成本权衡 | ANN 调优、sharding、metadata filter |
| Query 理解 | 问题含糊、多轮指代 | query rewrite、slot filling、必要时追问 |
| 检索 | 语义与关键词各有盲区 | hybrid search、多路召回、字段权重 |
| Rerank | 慢、覆盖不足 | top-N rerank、MMR、多样性约束、去重 |
| 上下文组装 | token 限制、冲突证据 | 压缩、排序、去重、版本优先级 |
| 生成 | 幻觉、忽略资料 | grounded prompt、拒答阈值、claim check |
| 引用 | 引用不准确 | citation verification、span-level citation |
| 安全 | 权限泄露、prompt injection | ACL、DLP、指令隔离、安全过滤 |
| 评估 | 难定位错误 | 分层评估、日志、黄金集、回放 |

---

## 6 生产级推荐架构（离线 + 在线）

```text
                离线链路
           ┌────────────────┐
           │ Data Connectors │
           └───────┬────────┘
                   ↓
           ┌────────────────┐
           │ Parser/Cleaner  │
           └───────┬────────┘
                   ↓
           ┌────────────────┐
           │ Chunker         │
           └───────┬────────┘
                   ↓
           ┌────────────────┐
           │ Embedding       │
           └───────┬────────┘
                   ↓
           ┌────────────────┐
           │ Vector + Search │
           └────────────────┘


                在线链路
用户问题
  ↓
Query Rewrite / Intent Detection
  ↓
Hybrid Retrieval
  ↓
Permission Filter
  ↓
Rerank
  ↓
Context Builder
  ↓
LLM Answer Generation
  ↓
Citation Verification / Safety Check
  ↓
最终答案
```

---

## 7 实战排查思路（按链路定位）

当 RAG 答错时，不要直接改 prompt。按链路排查：

### 第一步：正确资料是否存在？
- 原文里有没有答案？
- 文档是否被成功解析？
- 文档是否入库？
- 版本是否正确？

### 第二步：正确资料是否被召回？
- top_k 里有没有正确 chunk？
- query rewrite 是否改错？
- metadata filter 是否过滤掉了？
- keyword search 是否能搜到？

### 第三步：正确资料是否排在前面？
- rerank 分数是否合理？
- 是否被旧文档压过？
- 是否需要 freshness boost？

### 第四步：上下文是否正确传给模型？
- chunk 是否太长？
- 是否有冲突资料？
- 是否缺少标题和来源？
- 是否超过上下文窗口被截断？

### 第五步：模型是否忠于证据？
- 答案中的 claim 是否都有证据？
- 是否引用错误？
- 是否混入模型自带知识？
- 是否需要更严格 prompt 或 verification？

---

## 8 最重要的工程原则

### 8.1 RAG 的核心不是“接一个向量库”
生产级 RAG 真正难的是：

```text
数据质量
权限控制
检索质量
上下文选择
答案可信度
评估体系
可观测性
可持续更新
```

### 8.2 检索质量决定上限，生成质量决定体验
检索不到正确证据，LLM 再强也只能猜；检索到了证据但生成控制不好，仍可能幻觉或引用错误。

### 8.3 不确定时要让系统敢于说不知道
可信 RAG 不是每次都答，而是在证据不足时能正确拒答或追问。

### 8.4 RAG 是系统工程，不是单点模型能力
优化要看整条链路：

```text
数据 -> 索引 -> 检索 -> 排序 -> 上下文 -> 生成 -> 校验 -> 反馈
```

每个环节都可能成为瓶颈。生产系统的关键能力不是“能跑 demo”，而是**可评估、可调试、可回滚、可审计、可持续更新**。
