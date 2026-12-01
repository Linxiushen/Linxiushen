# Chen Xulin · Linxiushen

**Independent Forward Deployed Engineer (FDE) for enterprise AI workflows and agent reliability.**

I help teams connect AI tools to the systems they already use, test what happens when a dependency fails, and hand over workflows their operators can run. My open-source work covers MCP integrations, agent execution and data pipelines. I work remotely in English.

[Discuss a project](https://leon-ai-workflows.pages.dev/start-project) · [Engineering case studies](case-studies/README.md) · [Merged contributions](contributions/README.md#merged-contribution-index) · [Hugging Face](https://huggingface.co/Linxiushen) · [简体中文](README.zh-CN.md)

## Selected upstream fixes

**72 merged PRs across 38 external repositories** in the GitHub inventory checked on December 1, 2026.

| Engineering problem | What changed | Evidence |
| --- | --- | --- |
| An empty OAuth discovery response can leave an MCP gateway without its saved catalog. | IBM MCP Context Forge preserves tools, resources and prompts and continues checking retained aliases. | [Merged PR #6049](https://github.com/IBM/mcp-context-forge/pull/6049) · [Case study](case-studies/ibm-mcp-catalog.md) |
| A model-only configuration edit can change a knowledge base's storage settings. Expired MCP clients can retain resources. | WeKnora preserves unspecified storage settings and retires disconnected clients through its existing cleanup path. | [Merged PR #5207](https://github.com/Tencent/WeKnora/pull/5207) · [Merged PR #5194](https://github.com/Tencent/WeKnora/pull/5194) |
| Schema-guided repair can drop nested tool arguments. | AgentScope preserves the original arguments for validation when a proposed repair would remove nested fields. | [Merged PR #2712](https://github.com/agentscope-ai/agentscope/pull/2712) |
| Reconfiguring threaded decoding can cancel work on an active dataset iterator. | Hugging Face Datasets keeps the source iterator's worker pool active when creating a new view. | [Merged PR #8855](https://github.com/huggingface/datasets/pull/8855) |

[Integration and data reliability case notes](case-studies/agent-integration-reliability.md) · [More engineering cases](case-studies/README.md)

## Projects you can run

| Project | What to try |
| --- | --- |
| **HarnessLab** | Replay a fixture, inspect the agent trace and compare tool calls, approval handling and lifecycle events. [Source and offline quickstart](https://github.com/Linxiushen/harnesslab#30-second-quickstart) · [Fixture demo](https://linxiushen.github.io/harnesslab/) |
| **Industry Agent Studio** | Explore public-data and simulated scenarios in clinical operations, manufacturing inspections and electricity demand. [Browser demo](https://linxiushen.github.io/industry-ai-harnesses/) · [Source](https://github.com/Linxiushen/industry-ai-harnesses) |
| **DeepSeek Harness Reproduction Kit** | Build a deterministic, privacy-aware reproduction bundle from an agent-session export, then review the bundle before sharing. [Source and quickstart](https://github.com/Linxiushen/dsh-repro-kit#quick-start) |
| **Grasp Recovery Bench** | Inspect paired-seed runs for missed grasps and object drops in a simulation. [Browser demo](https://linxiushen.github.io/grasp-recovery-bench/) · [Source](https://github.com/Linxiushen/grasp-recovery-bench) |

## Applied workflow work

An anonymized project account describes how Codex provided a shared entry point for design and office workflows, with reusable company procedures captured in Skills. The public account covers the project-level workflow change. [Delivered workflow overview](case-studies/codex-business-workflows.md)

For a new project, I start with one recurring workflow, the systems it uses, and the result its owner needs. The acceptance worksheet records expected behavior, observed results, and who will operate the workflow after handover. [Workflow acceptance worksheet](templates/workflow-acceptance-plan.md) · [Project brief](https://leon-ai-workflows.pages.dev/start-project) · [Services and case library](https://leon-ai-workflows.pages.dev/)

The upstream fixes are independent, AI-assisted open-source contributions. The linked cases document the validation scope for each fix. The public workflow demos use synthetic examples, and the robotics bench runs in simulation.
