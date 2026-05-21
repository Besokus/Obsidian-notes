场景一：新功能开发（中等复杂度）

  这是最常用的场景，一个功能 >1 个文件且有测试。

  我需要实现 [功能描述]。

  请严格按以下流程执行，不要跳过任何步骤：

  **Phase 1: 规划**
  1. 使用 `brainstorming` skill 明确需求边界、约束条件、技术方案取舍
  2. 使用 `planning-with-files` 创建 task_plan.md、findings.md、progress.md
  3. 使用 `karpathy-guidelines` 检查：这个需求是否可以用最简单的方式实现

  **Phase 2: 实现**
  对 task_plan.md 中的每个 task：
  4. 遵循 TDD（先写测试→确认失败→实现→确认通过→重构）
  5. 每个 task 完成后立即运行 [type-check/test/lint 命令]
  6. 更新 progress.md 记录进度

  **Phase 3: 验证**
  7. 使用 `verification-before-completion` — 所有验证命令必须实际运行并贴输出
  8. 使用 `code-reviewer` agent 审查完整 diff
  9. 使用 `karpathy-guidelines` 检查：有没有写了不该写的代码？

  **Phase 4: 收尾**
  10. 更新 task_plan.md 标记所有 phase 完成
  11. 使用 /save-session
  12. 给出最终总结：改了什么文件、测试覆盖率、已知问题

  ---
  场景二：复杂 Bug 修复

  修复以下 bug：[错误描述 / 复现步骤 / 错误日志]

  请严格按以下流程执行：

  **Phase 1: 诊断（上下文隔离）**
  13. 启动一个子代理（Agent tool）去分析这个 bug
     - 给它：错误信息、相关文件路径、复现步骤
     - 要求它：提出最多 3 个根因假设，验证最可能的一个
     - 主会话不参与 debug 过程，只等结论

  **Phase 2: 修复**
  14. 子代理返回根因后，评估修复方案
  15. 先写复现测试，确认测试 RED
  16. 最小修改实现修复，确认测试 GREEN
  17. 使用 `karpathy-guidelines` 检查：只改了必须改的代码？没有"顺手"重构？

  **Phase 3: 回归验证**
  18. 运行完整测试套件，确认没有破坏现有功能
  19. 使用 `verification-before-completion` 验证修复
  20. `Save-session` 并给出修复总结

  ---
  场景三：代码审查（别人的 PR 或自己的 commit）

  审查以下代码变更：[粘贴 diff / PR 链接 / 文件列表]

  请使用 code-reviewer agent 进行审查，使用以下 checklist：

  | 类别 | 检查项 |
  |------|--------|
  | 正确性 | 逻辑完整？边界情况覆盖？并发安全？ |
  | 安全性 | 硬编码密钥？SQL注入？XSS？认证缺失？ |
  | 健壮性 | 超时处理？优雅降级？N+1？资源泄漏？ |
  | 质量 | 不可变？<50行/<800行？<4层嵌套？ |
  | Karpathy | 过度抽象？未要求的功能？顺手修改？ |
  | 测试 | 新功能有测试？边界测试？异常路径？ |

  输出格式：
  - 每个问题标注：文件:行号 | 类别 | 严重级别(CRITICAL/HIGH/MEDIUM/LOW) | 修复建议
  - 最终裁决：APPROVED / WARN / BLOCKED

  ---
  场景四：重构既有代码

  重构 [文件夹/文件/模块名]。

  目标：[具体说明要改善什么，如"消除重复逻辑"、"提取共享工具类"等]

  约束：
  - 不改变外部行为（测试不应修改）
  - 不改变 API 签名（除非有意为之）
  - 不"顺手"修复不相关的问题

  流程：
  1. 使用 `code-explorer` agent 分析当前代码结构和依赖关系
  2. 使用 `karpathy-guidelines` — 手术式修改，只动必须动的
  3. 重构前先跑一遍现有测试，确认全部通过
  4. 逐步重构，每次修改后立即跑测试
  5. 重构后使用 `code-reviewer` agent 审查
  6. 使用 `verification-before-completion` 验证所有测试通过

  ---
  场景五：快速启动新会话（恢复上下文）

  在你清空上下文后恢复开发：

  恢复之前的开发工作。

  请执行：
  1. 读取 `planning-with-files` 的文件：task_plan.md、progress.md、findings.md
  2. 告诉我当前在哪个 phase、已完成什么、下一步是什么
  3. 从下一步继续执行

  之前的成果：[粘贴关键结论，比如"已完成用户认证模块的 CRUD，下一步是添加角色权限中间件"]

  ---
  场景六："我卡住了"——上下文腐化恢复流程

  当你已经在一个会话里 debug 了太多轮，感觉 AI 越来越笨：

  /clear

  我正在恢复开发上下文，原因是之前的会话已经腐化。

  请执行：
  4. 读取 task_plan.md、findings.md、progress.md
  5. 总结当前状态：已完成 / 当前阻塞 / 下一步
  6. 从下一步继续
  7. 本次开发请严格遵守上下文纪律：
     - 遇到任何 bug → 启动子代理去修，不在主会话里 debug
     - 每个 phase 完成后提醒我 /save-session + /clear
     - 所有关键信息写 findings.md，不依赖上下文记忆

  ---
![[Pasted image 20260521002648.png]]