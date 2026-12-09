# 陈旭林 · Linxiushen

**AI 技术顾问，专注 AI 系统集成、智能体可靠性和训练数据基础设施。**

我帮助团队把 AI 工具接入现有系统，验证依赖失败时流程如何恢复，再把可运行的流程交给实际使用的人。远程以英文交付。

**可承接独立 AI 咨询，也对 AI 实验室和产品工程团队的全职 FDE 或 AI 基础设施岗位开放。**

[讨论咨询或岗位机会](https://leon-ai-workflows.pages.dev/zh/project-diagnosis) · [工程案例](case-studies/README.md) · [Hugging Face](https://huggingface.co/Linxiushen) · [English](README.md)

## AI 开源贡献

我在 **38 个外部仓库有 72 条已合并 PR**，包括 **OpenAI、微软、腾讯、Hugging Face 和 IBM** 维护的项目。截至 2026 年 12 月 9 日，下表 9 个仓库的 GitHub 星标合计超过 **10 万**。 [合并贡献索引](contributions/README.md#merged-contribution-index) · [AI 开源贡献精选](contributions/ai-pr-portfolio.md)

| 上游项目 | 已合并的改动 | PR |
| --- | --- | --- |
| **OpenAI Codex Security** | 从扫描清单排除嵌套 Git 元数据，修正源码摘录的行号。 | [扫描清单 #1099](https://github.com/openai/codex-security/pull/1099) · [源码行号 #1098](https://github.com/openai/codex-security/pull/1098) |
| **Hugging Face Datasets、DataTrove、Accelerate** | 切换解码配置时保留活跃迭代器，处理训练语料中的空文档，修复并行训练配置的序列化。 | [Datasets #8855](https://github.com/huggingface/datasets/pull/8855) · [DataTrove #528](https://github.com/huggingface/datatrove/pull/528) · [Accelerate #4326](https://github.com/huggingface/accelerate/pull/4326) |
| **微软 FLAML、SAMMO** | 纠正时间序列 R² 评分，防止交错写入缓存时覆盖已有条目。 | [FLAML #1654](https://github.com/microsoft/FLAML/pull/1654) · [SAMMO #80](https://github.com/microsoft/sammo/pull/80) |
| **腾讯 WeKnora、AngelSlim** | 保留知识库存储绑定，隔离 MCP 断线清理，修正 token 打包后的样本计数。 | [WeKnora #5207](https://github.com/Tencent/WeKnora/pull/5207) · [WeKnora #5194](https://github.com/Tencent/WeKnora/pull/5194) · [AngelSlim #387](https://github.com/Tencent/AngelSlim/pull/387) |
| **IBM MCP Context Forge** | OAuth 重新发现返回空结果时，保留已有网关目录。 | [MCP Context Forge #6049](https://github.com/IBM/mcp-context-forge/pull/6049) · [工程案例](case-studies/ibm-mcp-catalog.md) |

还有三条开放的 Codex PR，分别将审查固定到具体提交、修复 Windows 上的 Codex 启动问题，以及保留状态表格内转义的竖线。 [Codex Plugin #840](https://github.com/openai/codex-plugin-cc/pull/840) · [Codex Action #190](https://github.com/openai/codex-action/pull/190) · [Codex Plugin #831](https://github.com/openai/codex-plugin-cc/pull/831)

AgentScope 的合并修复在参数修复可能丢失嵌套字段时保留原始参数，供调用方校验。 [AgentScope #2712](https://github.com/agentscope-ai/agentscope/pull/2712) · [集成和数据可靠性案例](case-studies/agent-integration-reliability.md)

## 咨询与全职机会

独立咨询可以从评估现有工作流、交付一个接入真实系统的试点，或诊断 MCP 与智能体的可靠性问题开始。上线前一起确认预期结果、验收方式和后续运营责任。 [咨询服务](https://leon-ai-workflows.pages.dev/zh/) · [交付验收表](templates/workflow-acceptance-plan.md) · [提交项目需求](https://leon-ai-workflows.pages.dev/zh/project-diagnosis)

全职方向包括 AI 应用落地、智能体运行时与评测，以及模型训练的数据基础设施。 [联系我](https://leon-ai-workflows.pages.dev/contact)

## 可运行的项目

- **HarnessLab** 回放智能体执行轨迹，查看工具调用、审批和异常恢复。[源码](https://github.com/Linxiushen/harnesslab) · [样例演示](https://linxiushen.github.io/harnesslab/)
- **Industry Agent Studio** 通过公开数据和模拟样例试跑临床运营、制造巡检和用电预测场景。[演示](https://linxiushen.github.io/industry-ai-harnesses/) · [中文导览](https://github.com/Linxiushen/industry-ai-harnesses/blob/main/README.zh-CN.md)
- **DeepSeek Harness Reproduction Kit** 从会话导出生成可复跑的最小复现材料，发布前由人工复核。[源码与用法](https://github.com/Linxiushen/dsh-repro-kit)
- **Grasp Recovery Bench** 在仿真环境对照抓取失误与物体掉落后的恢复结果。[源码](https://github.com/Linxiushen/grasp-recovery-bench) · [演示](https://linxiushen.github.io/grasp-recovery-bench/)

## 工作流交付

已有一份获准公开的匿名项目概述，记录了如何通过 Codex 把设计与办公流程接到同一个入口，并把重复操作整理为可复用的公司 Skills。 [匿名项目概述](case-studies/codex-business-workflows.md)

以上上游修复为独立开源贡献，开发过程使用了 AI 辅助。案例页写明各项验证的范围。公开工作流演示使用测试样例，机器人评测结果来自仿真。
