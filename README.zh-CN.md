# 陈旭林 · Linxiushen

**独立 FDE 工程师，专注企业 AI 工作流集成和智能体运行可靠性。**

我帮助团队把 AI 工具接入现有系统，验证依赖失败时流程如何恢复，再把可运行的流程交给实际使用的人。远程以英文交付。

[讨论项目](https://leon-ai-workflows.pages.dev/start-project) · [工程案例](case-studies/README.md) · [已合并贡献](contributions/README.md#merged-contribution-index) · [Hugging Face](https://huggingface.co/Linxiushen) · [English](README.md)

## 已合并的代表作

- **IBM MCP Context Forge**。OAuth 发现返回空目录时保留已有工具、资源和提示词，并校验保留的工具别名。[合并记录](https://github.com/IBM/mcp-context-forge/pull/6049) · [案例](case-studies/ibm-mcp-catalog.md)
- **腾讯 WeKnora**。更新模型时保留已有知识库存储配置，并回收断开连接的 MCP 客户端资源。[配置修复](https://github.com/Tencent/WeKnora/pull/5207) · [连接修复](https://github.com/Tencent/WeKnora/pull/5194)
- **AgentScope**。参数修复会丢失嵌套字段时，保留原始工具参数供后续校验。[合并记录](https://github.com/agentscope-ai/agentscope/pull/2712)
- **Hugging Face Datasets**。切换线程解码设置时，保留仍在读取样本的迭代器。[合并记录](https://github.com/huggingface/datasets/pull/8855)

## 可运行的项目

- **HarnessLab** 回放智能体执行轨迹，查看工具调用、审批和异常恢复。[源码](https://github.com/Linxiushen/harnesslab) · [样例演示](https://linxiushen.github.io/harnesslab/)
- **Industry Agent Studio** 通过公开数据和模拟样例试跑临床运营、制造巡检和用电预测场景。[演示](https://linxiushen.github.io/industry-ai-harnesses/) · [中文导览](https://github.com/Linxiushen/industry-ai-harnesses/blob/main/README.zh-CN.md)
- **DeepSeek Harness Reproduction Kit** 从会话导出生成可复跑的最小复现材料，发布前由人工复核。[源码与用法](https://github.com/Linxiushen/dsh-repro-kit)
- **Grasp Recovery Bench** 在仿真环境对照抓取失误与物体掉落后的恢复结果。[源码](https://github.com/Linxiushen/grasp-recovery-bench) · [演示](https://linxiushen.github.io/grasp-recovery-bench/)

## 工作流交付

已有一份获准公开的匿名项目概述，记录了如何通过 Codex 把设计与办公流程接到同一个入口，并把重复操作整理为可复用的公司 Skills。新项目从一个具体流程、涉及的系统和验收方式开始。[匿名项目概述](case-studies/codex-business-workflows.md) · [交付验收表](templates/workflow-acceptance-plan.md) · [项目询盘](https://leon-ai-workflows.pages.dev/start-project)

以上上游修复为独立开源贡献，开发过程使用了 AI 辅助。案例页写明各项验证的范围。公开工作流演示使用测试样例，机器人评测结果来自仿真。
