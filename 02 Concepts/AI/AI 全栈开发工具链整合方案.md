你的 AI 全栈开发工具链整合方案

  现状盘点

  你的环境已经安装了非常完整的工具链，分为三大体系：

  ┌─────────────┬────────────────────────────────────────────────────────┬───────────────────────────┐
  │    体系     │                        核心能力                        │           规模            │
  ├─────────────┼────────────────────────────────────────────────────────┼───────────────────────────┤
  │ Superpowers │ 技能调度、计划编写/执行、文件记忆、验证门禁            │ 60+ skills                │
  ├─────────────┼────────────────────────────────────────────────────────┼───────────────────────────┤
  │ ECC         │ Feature开发、多模型协作、Santa双审、PRP流程、质量门    │ 50+ agents + 50+ commands │
  ├─────────────┼────────────────────────────────────────────────────────┼───────────────────────────┤
  │ 规则层      │ 编码风格、测试、安全、Git、CR标准（common + zh + web） │ 3层规则                   │
  └─────────────┴────────────────────────────────────────────────────────┴───────────────────────────┘

  目前的问题是：工具多但没有形成统一的"何时用哪个"的决策框架。

  ---
  核心洞察：按任务复杂度分层

  不要试图把全部工具串成一条线，而是按任务复杂度选流程：

  复杂度 L1: 简单修改     → /code-review + verification-before-completion
  复杂度 L2: 单文件功能   → karpathy-guidelines + TDD + code-review
  复杂度 L3: 多文件功能   → /feature-dev (ECC)
  复杂度 L4: 中型特性     → /prp-plan → /prp-implement → /santa-loop
  复杂度 L5: 大型系统     → /multi-workflow (多模型协作)

  ---
  推荐工作流模板

  模板 A：日常开发流（最常用，覆盖 80% 场景）

  1. brainstorming        → 明确需求边界，避免"做了才发现理解错了"
  2. planning-with-files  → 创建 task_plan.md / findings.md / progress.md
  3. karpathy-guidelines  → 全程约束：简单优先、手术式修改、目标驱动
  4. TDD 红绿重构         → 先写测试→实现→重构
  5. code-review          → 编写代码后即时审查
  6. verification-before-completion → 禁止口头声称完成，必须跑验证
  7. finishing-a-development-branch → 分支完成决策

  触发条件：任何 >1 个文件修改或涉及新功能开发。

  Prompt 模板（直接复制使用）：
  我要实现 [功能描述]。
  请严格按照以下流程：
  8. 使用 planning-with-files 创建 task_plan.md
  9. 每个实现阶段遵循 karpathy-guidelines（简单优先、手术式修改）
  10. 使用 TDD：先写测试→确认失败→最小实现→确认通过→重构
  11. 每次文件修改后运行 [项目 type-check 命令] 和 [项目 test 命令]
  12. 完成后用 verification-before-completion 验证所有检查通过
  13. 不要写任何未要求的功能、抽象、或错误处理
  14. 不要"顺手"重构无关代码

  模板 B：高质量特性开发流（对外交付/上生产前用）

  15. brainstorming        → 需求头脑风暴
  16. using-git-worktrees  → 隔离工作空间
  17. /prp-prd             → 生成问题驱动的 PRD
  18. /prp-plan            → 生成包含 MIRROR 模式引用的详细计划
  19. /prp-implement       → 逐任务实现 + 5级验证（静态→单元→构建→集成→边界）
  20. /santa-loop          → 双模型对抗审查（Opus + Gemini/GPT），两者都 PASS 才能合并
  21. /quality-gate        → ECC 质量管道全面检查
  22. /prp-pr              → 创建 PR

  Prompt 模板：
  我要实现 [功能描述]，目标是生产级质量。
  请按以下流程执行：
  23. /prp-prd 生成需求文档
  24. /prp-plan 生成实现计划（含 MIRROR 模式引用、GOTCHA 警告、测试策略）
  25. /prp-implement 执行计划，每步验证
  26. 所有任务完成后运行 /santa-loop 进行双模型独立审查
  27. 运行 /quality-gate 进行全面质量检查
  28. 创建 PR

  关键约束：
  - 遵循 karpathy-guidelines：简单优先，不多写一行
  - 遵循 ECC 规则：不可变模式、显式错误处理、输入验证
  - 测试覆盖率 ≥80%
  - 所有验证命令必须实际运行并查看输出

  模板 C：大型系统重构/架构变更（最高质量要求）

  1. brainstorming        → 头脑风暴 + 决策树遍历
  2. using-git-worktrees  → 隔离工作空间
  3. planning-with-files  → 持久化计划到文件系统
  4. /multi-workflow      → 研究→构思→规划→执行→优化→审查 6阶段
                           ├─ Codex: 后端逻辑/算法
                           ├─ Gemini: 前端UI/UX
                           └─ Claude: 编排+文件写入
  5. /santa-loop          → 双模型审查
  6. finishing-a-development-branch → 完成分支

  ---
  关键 Skill 组合使用策略

  1. karpathy-guidelines + verification-before-completion（必装组合）

  这是质量底线组合。Karpathy 的 4 条规则防止写出过度工程化的代码，verification-before-completion
  防止声称完成但实际没跑验证。

  具体用法：
  - 每次写代码前回顾 karpathy 4 条规则
  - 每次说"完成了"之前运行验证命令并粘贴输出

  2. planning-with-files + using-git-worktrees（复杂任务隔离）

  planning-with-files 解决上下文窗口溢出问题（文件系统 = 磁盘，上下文窗口 = RAM）。配合 git worktree 实现物理隔离。

  具体用法：
  - 任务 >5 个 tool call 时立刻创建 task_plan.md
  - 每完成一个 phase 更新进度
  - 重要发现写入 findings.md
  - 外部内容只写入 findings.md，不写入 task_plan.md（安全边界）

  3. subagent-driven-development + 并行 Agent（多视角分析）

  根据你的 ECC agents.md 规则，对复杂问题应该使用分角色子代理并行分析。subagent-driven-development
  技能专门用于编排子代理。

  具体用法：
  # 好的做法：并行启动
  同时启动：
  - code-reviewer agent: 代码质量审查
  - security-reviewer agent: 安全漏洞扫描
  - python-reviewer agent: Python 特定问题

  4. setup-matt-pocock-skills + ECC 规则（工程化基础设施）

  Matt Pocock 的 engineering skills（to-issues, triage, diagnose, to-prd, tdd, improve-codebase-architecture）需要先运行
   setup-matt-pocock-skills 配置每个仓库的 issue tracker、triage labels、domain docs。

  但目前好像只安装了 setup 脚本，核心 engineering skills 可能未完全安装。建议检查：
  - 是否安装了 to-prd、triage、diagnose、tdd、improve-codebase-architecture 等技能
  - 如果没有，需要从 mattpocock/skills 仓库补充安装

  ---
  规则层正确使用方式

  你已安装 ECC 三层规则（common + zh + web），正确的优先级是：

  用户显式指令 > 语言特定规则 > 通用规则 > 系统默认

  实际开发建议：
  1. common 规则是底线（不可变、80%测试、安全检查清单）
  2. web 规则在前端项目时激活（设计质量标准、CSP、图像优化）
  3. zh 规则是中文翻译版，内容与 common 一致，帮助理解

  在 CLAUDE.md 中应该引用规则：
  # 本项目遵循的规则
  - ECC common: 编码风格、测试、安全、Git 工作流
  - ECC web: 设计质量、性能、前端安全
  - 语言特定: [根据项目添加]

  ---
  快速决策矩阵

  ┌────────────────┬────────────────────────────────┐
  │   我要做什么   │             用这个             │
  ├────────────────┼────────────────────────────────┤
  │ 开始任何开发前 │ brainstorming                  │
  ├────────────────┼────────────────────────────────┤
  │ 多步骤任务     │ planning-with-files 创建 plan  │
  ├────────────────┼────────────────────────────────┤
  │ 写新功能       │ TDD（tdd-guide agent）         │
  ├────────────────┼────────────────────────────────┤
  │ 改代码后       │ code-reviewer agent            │
  ├────────────────┼────────────────────────────────┤
  │ 安全相关代码   │ security-reviewer agent        │
  ├────────────────┼────────────────────────────────┤
  │ 声称完成前     │ verification-before-completion │
  ├────────────────┼────────────────────────────────┤
  │ 结束分支       │ finishing-a-development-branch │
  ├────────────────┼────────────────────────────────┤
  │ 创建 PR        │ /pr 或 /prp-pr                 │
  ├────────────────┼────────────────────────────────┤
  │ 需要双审       │ /santa-loop                    │
  ├────────────────┼────────────────────────────────┤
  │ 大规模重构     │ /multi-workflow                │
  ├────────────────┼────────────────────────────────┤
  │ 修复 bug       │ systematic-debugging           │
  ├────────────────┼────────────────────────────────┤
  │ 清理死代码     │ /refactor-clean                │
  ├────────────────┼────────────────────────────────┤
  │ 质量检查       │ /quality-gate                  │
  ├────────────────┼────────────────────────────────┤
  │ 上下文过长     │ context-compression            │
  ├────────────────┼────────────────────────────────┤
  │ 切换项目       │ resume-session                 │
  └────────────────┴────────────────────────────────┘

  ---
  三种典型 Prompt 模板

  模板 1：日常功能开发

  [粘贴需求描述]

  要求：
  - 使用 planning-with-files 组织任务
  - 遵循 karpathy-guidelines（简单优先、手术式修改、目标驱动）
  - TDD 方式实现
  - 完成后实际运行验证命令并报告结果
  - 不添加任何未要求的功能

  模板 2：生产级功能（需 PR）

  我要实现 [功能]。

  流程要求：
  1. 用 brainstorming 明确边界和取舍
  2. 用 /prp-plan 生成实现计划
  3. 用 /prp-implement 按计划执行（5级验证）
  4. 用 /santa-loop 双模型独立审查
  5. 用 /prp-pr 创建 PR

  质量标准：
  - 测试覆盖率 ≥80%
  - 错误显式处理，不沉默吞掉
  - 输入验证在系统边界
  - 无硬编码配置/凭据
  - 遵循项目现有代码风格

  模板 3：紧急 Bug 修复

  修复 [bug 描述]。

  要求：
  - 使用 systematic-debugging 定位根因
  - 先写复现测试，确认测试 RED
  - 最小修改修复，确认测试 GREEN
  - 手术式修改：只改必须改的，不顺手重构
  - 修复后用 verification-before-completion 验证
  - 检查是否引入了回归
  - 使用 systematic-debugging 定位根因
  - 先写复现测试，确认测试 RED
  - 最小修改修复，确认测试 GREEN
  - 手术式修改：只改必须改的，不顺手重构
  - 修复后用 verification-before-completion 验证
  - 检查是否引入了回归

 模板4：code review
你是一个极度严格的代码审查者。你的标准是生产环境级别的，不接受"还行"。

  ## 审查范围

  审查以下文件的完整差异：[粘贴 git diff 或指定文件列表]

  ## 审查标准

  ### 1. 正确性（必须全部通过）
  - [ ] 逻辑是否完整，有无遗漏的边界情况？
  - [ ] 并发/异步逻辑有无竞态、死锁、回调地狱？
  - [ ] 条件分支是否覆盖了所有可能路径？

  ### 2. 安全性（有一条不通过就 BLOCK）
  - [ ] 有无硬编码密钥、密码、token？
  - [ ] SQL 是否参数化，有无注入风险？
  - [ ] 用户输入是否在边界验证？
  - [ ] 错误信息是否泄露了内部实现细节？
  - [ ] 认证/授权检查有无缺失？

  ### 3. 生产健壮性
  - [ ] 外部调用（DB、API、文件系统）有无超时和重试？
  - [ ] 有无优雅降级而不是直接崩溃？
  - [ ] 有无 N+1 查询或其他性能隐患？
  - [ ] 有无内存泄漏风险（大对象、未关闭的连接）？
  - [ ] 日志是否记录了足够的上下文用于排查问题？

  ### 4. 代码质量
  - [ ] 是否遵循了不可变模式（不修改输入对象）？
  - [ ] 函数是否聚焦（< 50 行）？
  - [ ] 文件是否内聚（< 800 行）？
  - [ ] 有无深层嵌套（> 4 层）？
  - [ ] 有无死代码或注释掉的代码？
  - [ ] 命名是否清晰表达了意图？
  - [ ] 错误是否显式处理，没有被沉默吞掉？

  ### 5. Karpathy 原则
  - [ ] 是否保持了简单优先？没有过度抽象？
  - [ ] 是否加了未要求的"灵活性"或"可配置性"？
  - [ ] 是否有"顺手"修改了无关代码？
  - [ ] 每一行变更是否直接可追溯到需求？

  ### 6. 测试覆盖
  - [ ] 新功能有无对应测试？
  - [ ] 边界情况是否测试了？
  - [ ] 异常路径是否测试了？
  - [ ] 测试命名是否描述了行为而非实现？

  ## 输出格式

  对每个文件，输出以下格式：

  [文件路径]

  严重级别: CRITICAL / HIGH / MEDIUM / LOW

  问题 1: [简短标题]

  - 类型: 正确性 / 安全 / 健壮性 / 质量 / Karpathy / 测试
  - 位置: 行号
  - 为什么是问题: [具体解释]
  - 如何修复: [具体代码建议]
  - 严重级别: CRITICAL / HIGH / MEDIUM / LOW

  问题 2: [简短标题]

  ...

  ## 最终裁决

  - **APPROVED**: 无 CRITICAL 或 HIGH 问题
  - **WARN**: 有 HIGH 问题（合并需谨慎）
  - **BLOCKED**: 有 CRITICAL 问题（必须修复后才能合并）

  给出明确的 BLOCK / WARN / APPROVED 结论。

  ---
  建议补充的事项

  1. 每个项目创建 CLAUDE.md：在其中写入项目特定的技术栈、架构约定、以及需要应用哪些 ECC 规则层和 skills。
  2. 配置 setup-matt-pocock-skills：在每个仓库运行一次，配置 issue tracker 和 domain docs 路径，这样 engineering skills才能正常工作。
  3. Git Worktree 习惯化：涉及多文件修改时先用 using-git-worktrees 创建隔离环境，避免污染主工作区。