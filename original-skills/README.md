# 原创 Skill：后端交付中的五项结构化评审

这 5 个 Skill 由本仓库原创，放在 `original-skills/`，不与 `skills/` 下收录的第三方卡片混排，也不进入 `catalog.json` 的索引与生成流程。每个目录含一个 `SKILL.md`，可整体复制到任意客户端（Codex、OpenCode、Claude Code、Cursor、Kimi、Qoder）的项目级技能目录，如 `.agents/skills/api-contract-review/`。

## 为什么这 5 个算高质量

**1. 边界清晰，不重叠。** 五项分别对应交付链路上五个互斥的决策点：接口契约变没变、迁移能否安全执行、故障怎么复盘、发版说明怎么写、依赖怎么升。每项都写明「不适用」的情况，避免和相邻 Skill 抢活。与现有 20 项也互补：`trailofbits--differential-review` 看安全，`variant-analysis` 找同类缺陷，`systematic-debugging` 定位单个 bug——都不覆盖契约兼容性、迁移锁表、复盘行动项和依赖升级路径。

**2. 可执行，而非口号。** 每项给出固定输入清单、分步骤动作、结构化输出模板和明确约束。例如迁移评审直接给出「并发建索引不能进事务」「先可空再回填再加约束」的具体改写方向；依赖升级要求「一个提交一个依赖，便于二分」。AI 拿到就能产出可复核的表格，而不是泛泛建议。

**3. 复用性高、不绑定技术栈。** 维度表、时间线、分类词都是跨语言跨框架通用的；只在必要处举 PostgreSQL/MySQL、Express 这类具体例子，并把版本相关结论标为「需按目标版本核对」。

**4. 对「不要编」有硬约束。** 五项都要求区分事实与推测、标注「未验证」、不把测试通过当上线安全证明、不虚构性能收益。这与本仓库「不把能添加写成已运行成功」的编辑原则一致，减少 AI 生成看似完整的错误结论。

**5. 输出可直接交接。** 每项的结论都是可分派的表格（负责人、截止、验收方式），能直接进 PR 评论或工单，而不止是一段聊天记录。

## 文件清单

- `original-skills/api-contract-review/SKILL.md`
- `original-skills/sql-migration-safety/SKILL.md`
- `original-skills/incident-postmortem/SKILL.md`
- `original-skills/changelog-release-notes/SKILL.md`
- `original-skills/dependency-upgrade-plan/SKILL.md`
