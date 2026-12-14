# Multi-Agent Orca Bot Team Templates（全自动赛博工地）

一套基于 **Orca** 多智能体协同的分工设计模板（三大研发主力 + 一位轻量个人管家），实现「规划审美 / 高吞吐编码 / 底层裁决与独立审查 / 日常杂务」清晰分离。

## 角色与模型分工

| 幽默代号 | 底层 Agent | 推荐模型 & 推理档位 | 核心职责 | 模板文件 |
| --- | --- | --- | --- | --- |
| **画饼总架构** | Antigravity | `gemini-4-neon` (`high`) | 需求收敛、产品蓝图、前端/UI 交互方案、跨仓长文档调研、任务拆解派单与最终交付 | [architect-director.SOUL.md](architect-director.SOUL.md) |
| **拆弹老法师** | Codex | `gpt-6.3-astra` (`medium`) | 核心底层技术方案前置评审拍板、疑难复杂 Bug 拆弹、高难度模块攻坚、独立 Code Review 与验收签字 | [chief-reviewer.SOUL.md](chief-reviewer.SOUL.md) |
| **闪电搬砖侠** | Claude (Magpie) | `group/deepseek-v4.1-flash[1m]` (`high`) | 承接 70%~80% 日常编码、批量重构、脚手架脚本、单元测试与技术文档，自测跑通后交老法师审查 | [fullstack-builder.SOUL.md](fullstack-builder.SOUL.md) |
| **赛博大总管** | Claude (DeepSeek API) | `deepseek/deepseek-flash[1m]` (`high`/`low`) | 日常快速问答、本机环境/磁盘/进程/服务巡检与提醒（**坚决不参与重度代码开发**） | [personal-butler.SOUL.md](personal-butler.SOUL.md) |

## 群组建议

- 新建群组 **「全自动赛博工地」**，仅拉入三位研发主力（`画饼总架构` + `闪电搬砖侠` + `拆弹老法师`），默认回复设为 `画饼总架构`。
- `赛博大总管` 保持独立单聊，避免研发讨论时无谓触发。
