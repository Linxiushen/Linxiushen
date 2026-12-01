# Engineering case studies

Independent open-source work by Linxiushen. Each article links to the merged PR, explains the engineering decision and separates historical validation from production impact.

- [IBM MCP Context Forge: Preserve saved MCP catalogs after empty OAuth discovery; check retained tool aliases.](ibm-mcp-catalog.md) — [merged PR #6049](https://github.com/IBM/mcp-context-forge/pull/6049), 2026-10-02.
- [OpenAI Codex Security: Exclude nested Git metadata and linked-worktree pointers from scan inventories.](codex-security-inventory.md) — [merged PR #1099](https://github.com/openai/codex-security/pull/1099), 2026-09-30.
- [Semantica: Add an optional embedded RDF/SPARQL store with memory and local persistence.](embedded-rdf-store.md) — [merged PR #838](https://github.com/semantica-agi/semantica/pull/838), 2026-08-06.
- [Hugging Face Accelerate: Return the serialized parallelism configuration instead of None.](parallelism-config-serialization.md) — [merged PR #4326](https://github.com/huggingface/accelerate/pull/4326), 2026-09-25.
- [Tencent AI-Infra-Guard: Keep remediation text while emitting schema-valid SARIF.](sarif-compatibility.md) — [merged PR #680](https://github.com/Tencent/AI-Infra-Guard/pull/680), 2026-10-03.
- [ByteDance FlowGram: Serialize moved-node parents from the authoritative document tree.](workflow-serialization.md) — [merged PR #1200](https://github.com/bytedance/flowgram.ai/pull/1200), 2026-09-29.

- [Agent integration and data pipeline reliability](agent-integration-reliability.md) — four merged fixes covering client lifetime, configuration, tool arguments and active data iterators.

## Applied workflow example

[Connecting design and office workflows through Codex](codex-business-workflows.md) — an anonymized delivered project overview, with client identity and unverified outcome figures withheld.

[Full contribution index](../contributions/README.md) · [Profile](../README.md)

[Technical note: why remediation advice is not an executable SARIF fix](../engineering-notes/sarif-remediation.md).

[Production case evidence worksheet](../templates/production-case-evidence.md)
