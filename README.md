# Chen Xulin · Linxiushen

**AI Technology Consultant focused on AI integrations, agent reliability, and training data systems.**

I help teams connect AI tools to the systems they already use, test how workflows handle failures, and hand over workflows their operators can run. I work remotely in English.

**Open to independent AI consulting and full-time FDE or AI infrastructure roles at AI labs and product engineering teams.**

[Discuss consulting or a role](https://leon-ai-workflows.pages.dev/start-project) · [Engineering case studies](case-studies/README.md) · [Hugging Face](https://huggingface.co/Linxiushen) · [简体中文](README.zh-CN.md)

## Open-source AI contributions

I have **72 merged PRs across 38 external repositories**, including projects maintained by **OpenAI, Microsoft, Tencent, Hugging Face, and IBM**. The nine repositories in the table below had **100,000+ combined GitHub stars** as of December 9, 2026, based on the sum of their repository star counts. [Merged contribution index](contributions/README.md#merged-contribution-index) · [Selected AI pull requests (中文)](contributions/ai-pr-portfolio.md)

| Upstream projects | What my merged fixes changed | Pull requests |
| --- | --- | --- |
| **OpenAI · Codex Security** | Excluded nested Git metadata from scan inventories and corrected line numbers in source excerpts. | [Inventory #1099](https://github.com/openai/codex-security/pull/1099) · [Line numbers #1098](https://github.com/openai/codex-security/pull/1098) |
| **Hugging Face · Datasets, DataTrove, Accelerate** | Kept active dataset iterators running during decoder reconfiguration, handled empty training documents, and fixed parallelism config serialization. | [Datasets #8855](https://github.com/huggingface/datasets/pull/8855) · [DataTrove #528](https://github.com/huggingface/datatrove/pull/528) · [Accelerate #4326](https://github.com/huggingface/accelerate/pull/4326) |
| **Microsoft · FLAML, SAMMO** | Corrected time-series R² scoring and prevented interleaved cache appends from overwriting existing entries. | [FLAML #1654](https://github.com/microsoft/FLAML/pull/1654) · [SAMMO #80](https://github.com/microsoft/sammo/pull/80) |
| **Tencent · WeKnora, AngelSlim** | Preserved knowledge-base storage bindings, isolated MCP disconnect cleanup, and corrected sample counts after token packing. | [WeKnora #5207](https://github.com/Tencent/WeKnora/pull/5207) · [WeKnora #5194](https://github.com/Tencent/WeKnora/pull/5194) · [AngelSlim #387](https://github.com/Tencent/AngelSlim/pull/387) |
| **IBM · MCP Context Forge** | Preserved the gateway catalog when OAuth rediscovery returned an empty result. | [MCP Context Forge #6049](https://github.com/IBM/mcp-context-forge/pull/6049) · [Case study](case-studies/ibm-mcp-catalog.md) |

Three open Codex PRs cover pinning branch reviews to specific commits, launching npm-installed Codex on Windows, and preserving escaped pipes in status tables. [Codex Plugin #840](https://github.com/openai/codex-plugin-cc/pull/840) · [Codex Action #190](https://github.com/openai/codex-action/pull/190) · [Codex Plugin #831](https://github.com/openai/codex-plugin-cc/pull/831)

My AgentScope fix preserves original tool arguments for validation when schema-guided repair drops nested fields. [Merged AgentScope PR #2712](https://github.com/agentscope-ai/agentscope/pull/2712) · [Agent integration and data reliability cases](case-studies/agent-integration-reliability.md)

## Consulting and roles

For a consulting engagement, I can assess an existing workflow, implement a focused pilot across the systems your team uses, or investigate MCP and agent reliability issues. We agree on what the workflow should do and how the team will verify it before rollout. [Consulting services](https://leon-ai-workflows.pages.dev/) · [Workflow acceptance worksheet](templates/workflow-acceptance-plan.md) · [Send a project brief](https://leon-ai-workflows.pages.dev/start-project)

For full-time roles, I’m interested in teams deploying AI workflows, building agent runtimes and evaluation, or improving the data pipelines behind model training. [Get in touch](https://leon-ai-workflows.pages.dev/contact)

## Projects you can run

| Project | What to try |
| --- | --- |
| **HarnessLab** | Replay a fixture, inspect the agent trace and compare tool calls, approval handling and lifecycle events. [Source and offline quickstart](https://github.com/Linxiushen/harnesslab#30-second-quickstart) · [Fixture demo](https://linxiushen.github.io/harnesslab/) |
| **Industry Agent Studio** | Explore public-data and simulated scenarios in clinical operations, manufacturing inspections and electricity demand. [Browser demo](https://linxiushen.github.io/industry-ai-harnesses/) · [Source](https://github.com/Linxiushen/industry-ai-harnesses) |
| **DeepSeek Harness Reproduction Kit** | Build a deterministic, privacy-aware reproduction bundle from an agent-session export, then review the bundle before sharing. [Source and quickstart](https://github.com/Linxiushen/dsh-repro-kit#quick-start) |
| **Grasp Recovery Bench** | Inspect paired-seed runs for missed grasps and object drops in a simulation. [Browser demo](https://linxiushen.github.io/grasp-recovery-bench/) · [Source](https://github.com/Linxiushen/grasp-recovery-bench) |

## Applied workflow work

An anonymized project account describes how Codex provided a shared entry point for design and office workflows, with reusable company procedures captured in Skills. The public account covers the project-level workflow change. [Delivered workflow overview](case-studies/codex-business-workflows.md)

The upstream fixes are independent, AI-assisted open-source contributions. The linked cases document the validation scope for each fix. The public workflow demos use synthetic examples, and the robotics bench runs in simulation.
