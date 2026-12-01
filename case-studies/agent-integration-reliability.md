# Preserving state across AI integrations and data pipelines

Independent open-source contributions by Linxiushen. Each upstream PR records the implementation, review and merge. The validation below refers to the scope reported in the PRs.

| Upstream fix | Reproduced behavior | Change and validation |
| --- | --- | --- |
| [WeKnora #5194](https://github.com/Tencent/WeKnora/pull/5194) | An expired MCP transport could disconnect while its cached wrapper retained a manager context. | Retire the wrapper through the existing cleanup worker, detach it under the lock and disconnect outside the lock. Local cases exercised expiration and concurrent client replacement. |
| [WeKnora #5207](https://github.com/Tencent/WeKnora/pull/5207) | A model-only knowledge-base update could rewrite existing storage configuration. | Preserve storage settings when the field is omitted and keep validation for explicit changes. Six handler cases reproduced the issue on the baseline and passed with the patch. |
| [AgentScope #2712](https://github.com/agentscope-ai/agentscope/pull/2712) | Repairing tool arguments could silently discard nested fields. | Keep the original arguments when repair deletes data so validation receives the input. Regressions cover nested objects, list elements and coercion that preserves fields. |
| [Hugging Face Datasets #8855](https://github.com/huggingface/datasets/pull/8855) | Reconfiguring decoding could cancel queued examples on an active iterator. | Keep the source worker pool alive when creating the new view. Two synchronized regressions reproduced the error, and 82 selected tests passed after the fix. |

The cases cover concrete failure modes and upstream acceptance of the patches. The public PRs report test evidence. Production impact and customer acceptance would require measurements and sign-off tied to a deployed version.

[Case index](README.md) · [Workflow acceptance worksheet](../templates/workflow-acceptance-plan.md) · [Discuss a project](https://leon-ai-workflows.pages.dev/start-project)
