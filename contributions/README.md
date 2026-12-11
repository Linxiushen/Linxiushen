# Open-source contribution index

[Hugging Face 全部贡献：19 个 PR、7 个项目（2026-12-11 核对）](huggingface-prs.md)

Independent contributions by [Linxiushen](https://github.com/Linxiushen). This inventory was checked on December 1, 2026 using public GitHub records. The upstream PRs show each change, review and merge.

## Engineering case studies

- **[IBM MCP Context Forge #6049](https://github.com/IBM/mcp-context-forge/pull/6049)** — Preserve saved MCP catalogs after empty OAuth discovery; check retained tool aliases. [Problem, design and validation](../case-studies/ibm-mcp-catalog.md).
- **[OpenAI Codex Security #1099](https://github.com/openai/codex-security/pull/1099)** — Exclude nested Git metadata and linked-worktree pointers from scan inventories. [Problem, design and validation](../case-studies/codex-security-inventory.md).
- **[Semantica #838](https://github.com/semantica-agi/semantica/pull/838)** — Add an optional embedded RDF/SPARQL store with memory and local persistence. [Problem, design and validation](../case-studies/embedded-rdf-store.md).
- **[Hugging Face Accelerate #4326](https://github.com/huggingface/accelerate/pull/4326)** — Return the serialized parallelism configuration instead of None. [Problem, design and validation](../case-studies/parallelism-config-serialization.md).
- **[Tencent AI-Infra-Guard #680](https://github.com/Tencent/AI-Infra-Guard/pull/680)** — Keep remediation text while emitting schema-valid SARIF. [Problem, design and validation](../case-studies/sarif-compatibility.md).
- **[ByteDance FlowGram #1200](https://github.com/bytedance/flowgram.ai/pull/1200)** — Serialize moved-node parents from the authoritative document tree. [Problem, design and validation](../case-studies/workflow-serialization.md).

- [Agent integration and data pipeline reliability](../case-studies/agent-integration-reliability.md) covers client lifetime, configuration, tool arguments and threaded decoding.

## Merged contribution index

**72 merged PRs across 38 external repositories.** This snapshot counts the external merged PRs visible in the verified GitHub inventory at the time of the check.

| Repository | PR and change | Merged in UTC |
| --- | --- | --- |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | [#866 \[feat\] get_lr 增加可选 warmup_frac 参数（默认关闭，行为逐值不变）](https://github.com/jingyaogong/minimind/pull/866) | 2026-11-22 |
| [ByteDance-Seed/Triton-distributed](https://github.com/ByteDance-Seed/Triton-distributed) | [#211 fix(amd): honor the documented stream=None default in rocshmem_barrier_all_on_stream](https://github.com/ByteDance-Seed/Triton-distributed/pull/211) | 2026-11-19 |
| [microsoft/sammo](https://github.com/microsoft/sammo) | [#79 Fix DataTable slice normalization](https://github.com/microsoft/sammo/pull/79) | 2026-11-18 |
| [microsoft/sammo](https://github.com/microsoft/sammo) | [#80 Fix cache appends with interleaved file handles](https://github.com/microsoft/sammo/pull/80) | 2026-11-18 |
| [Tencent/LoopForge](https://github.com/Tencent/LoopForge) | [#36 fix(tcmcp): preserve node pool fallback errors](https://github.com/Tencent/LoopForge/pull/36) | 2026-11-12 |
| [agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope) | [#2712 fix(_utils): keep nested arguments that schema-guided repair drops](https://github.com/agentscope-ai/agentscope/pull/2712) | 2026-11-11 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | [#5207 fix: preserve storage bindings on model-only config updates](https://github.com/Tencent/WeKnora/pull/5207) | 2026-11-09 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | [#5194 fix(mcp): release lifetimes of disconnected cached clients](https://github.com/Tencent/WeKnora/pull/5194) | 2026-11-09 |
| [microsoft/FLAML](https://github.com/microsoft/FLAML) | [#1654 Fix reversed R² inputs in time-series estimator scores](https://github.com/microsoft/FLAML/pull/1654) | 2026-11-06 |
| [X-PLUG/MobileAgent](https://github.com/X-PLUG/MobileAgent) | [#294 Mobile-Agent-E: don't strip `//` and `# ` comments before trying to parse the action JSON](https://github.com/X-PLUG/MobileAgent/pull/294) | 2026-11-02 |
| [microsoft/FLAML](https://github.com/microsoft/FLAML) | [#1615 fix(automl): safely append training logs](https://github.com/microsoft/FLAML/pull/1615) | 2026-10-31 |
| [microsoft/FLAML](https://github.com/microsoft/FLAML) | [#1648 Avoid pandas 3.1 deprecations in tabular preprocessing](https://github.com/microsoft/FLAML/pull/1648) | 2026-10-31 |
| [microsoft/FLAML](https://github.com/microsoft/FLAML) | [#1650 Preserve missing datetimes for median imputation](https://github.com/microsoft/FLAML/pull/1650) | 2026-10-31 |
| [microsoft/FLAML](https://github.com/microsoft/FLAML) | [#1644 Fix normalization of singleton integer search spaces](https://github.com/microsoft/FLAML/pull/1644) | 2026-10-31 |
| [microsoft/TypeChat](https://github.com/microsoft/TypeChat) | [#437 Fix Python schema conversion for variadic tuples with union elements](https://github.com/microsoft/TypeChat/pull/437) | 2026-10-29 |
| [modelscope/FunASR](https://github.com/modelscope/FunASR) | [#3726 fix(cli): warn when jieba is unavailable for readable SRT splitting](https://github.com/modelscope/FunASR/pull/3726) | 2026-10-27 |
| [bytedance/Sa2VA](https://github.com/bytedance/Sa2VA) | [#171 Fix NaN IoU that zeroes the GCG mIoU of an entire image](https://github.com/bytedance/Sa2VA/pull/171) | 2026-10-27 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | [#4695 docs(api): document VLM setup when creating a knowledge base](https://github.com/Tencent/WeKnora/pull/4695) | 2026-10-26 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | [#4499 fix(mcp): offload chat metadata lookups from event loop](https://github.com/Tencent/WeKnora/pull/4499) | 2026-10-23 |
| [OpenHands/automation](https://github.com/OpenHands/automation) | [#305 fix: trust ingress forwarded headers](https://github.com/OpenHands/automation/pull/305) | 2026-10-23 |
| [OpenHands/automation](https://github.com/OpenHands/automation) | [#302 perf: cache SDK version metadata](https://github.com/OpenHands/automation/pull/302) | 2026-10-22 |
| [OpenHands/automation](https://github.com/OpenHands/automation) | [#304 perf: reuse telemetry HTTP client](https://github.com/OpenHands/automation/pull/304) | 2026-10-22 |
| [Tencent/wave-mcp](https://github.com/Tencent/wave-mcp) | [#2 fix: preserve exact FST query timestamps](https://github.com/Tencent/wave-mcp/pull/2) | 2026-10-20 |
| [huggingface/datasets](https://github.com/huggingface/datasets) | [#8855 Preserve active iterators when reconfiguring threaded decoding](https://github.com/huggingface/datasets/pull/8855) | 2026-10-19 |
| [microsoft/FLAML](https://github.com/microsoft/FLAML) | [#1616 fix(automl): include latest observation in time-series CV](https://github.com/microsoft/FLAML/pull/1616) | 2026-10-17 |
| [trpc-group/trpc-agent-go](https://github.com/trpc-group/trpc-agent-go) | [#2642 knowledge/document/reader/python: preserve complete callable signatures](https://github.com/trpc-group/trpc-agent-go/pull/2642) | 2026-10-12 |
| [TencentCloudADP/youtu-rag](https://github.com/TencentCloudADP/youtu-rag) | [#14 fix(storage): preserve NumPy embeddings in Chroma lookups](https://github.com/TencentCloudADP/youtu-rag/pull/14) | 2026-10-08 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | [#3802 fix(chat): clear stale file and tool selections on session restore](https://github.com/Tencent/WeKnora/pull/3802) | 2026-10-07 |
| [huggingface/datasets](https://github.com/huggingface/datasets) | [#8677 Fix inverted span for minus-strand multi-exon GenBank locations](https://github.com/huggingface/datasets/pull/8677) | 2026-10-05 |
| [Tencent/AI-Infra-Guard](https://github.com/Tencent/AI-Infra-Guard) | [#680 fix(sarif): preserve text remediation in valid results](https://github.com/Tencent/AI-Infra-Guard/pull/680) | 2026-10-03 |
| [Tencent/AI-Infra-Guard](https://github.com/Tencent/AI-Infra-Guard) | [#671 fix(deepteam): RailFence crashes with IndexError when rails &lt;= 1](https://github.com/Tencent/AI-Infra-Guard/pull/671) | 2026-10-03 |
| [IBM/mcp-context-forge](https://github.com/IBM/mcp-context-forge) | [#6049 fix(oauth): preserve gateway catalog on empty fetch](https://github.com/IBM/mcp-context-forge/pull/6049) | 2026-10-02 |
| [Tencent/AngelSlim](https://github.com/Tencent/AngelSlim) | [#387 fix(data): count Hugging Face samples after token packing](https://github.com/Tencent/AngelSlim/pull/387) | 2026-10-01 |
| [openai/codex-security](https://github.com/openai/codex-security) | [#1099 fix(plugin): exclude nested Git metadata from scan inventories](https://github.com/openai/codex-security/pull/1099) | 2026-09-30 |
| [openai/codex-security](https://github.com/openai/codex-security) | [#1098 fix(plugin): preserve source excerpt line numbering](https://github.com/openai/codex-security/pull/1098) | 2026-09-30 |
| [modelscope/evalscope](https://github.com/modelscope/evalscope) | [#1760 fix(perf): keep a rerank request successful when the top score is not a number](https://github.com/modelscope/evalscope/pull/1760) | 2026-09-29 |
| [Tencent/MemoryForge](https://github.com/Tencent/MemoryForge) | [#1 fix: preserve participant IDs when resuming mapping exports](https://github.com/Tencent/MemoryForge/pull/1) | 2026-09-29 |
| [bytedance/flowgram.ai](https://github.com/bytedance/flowgram.ai) | [#1200 fix(document): serialize parents from the origin tree](https://github.com/bytedance/flowgram.ai/pull/1200) | 2026-09-29 |
| [datajuicer/data-juicer](https://github.com/datajuicer/data-juicer) | [#1076 fix(filter): support unary operators in general_field_filter conditions](https://github.com/datajuicer/data-juicer/pull/1076) | 2026-09-28 |
| [huggingface/accelerate](https://github.com/huggingface/accelerate) | [#4326 Fix ParallelismConfig.to_json returning None instead of the config dict](https://github.com/huggingface/accelerate/pull/4326) | 2026-09-25 |
| [Tencent/AngelSlim](https://github.com/Tencent/AngelSlim) | [#384 fix: quant_analyse crashes on per-channel/group weight scales](https://github.com/Tencent/AngelSlim/pull/384) | 2026-09-25 |
| [Tencent/AngelSlim](https://github.com/Tencent/AngelSlim) | [#385 fix: import GLM5 fused experts under transformers&gt;=5.13](https://github.com/Tencent/AngelSlim/pull/385) | 2026-09-25 |
| [OpenHands/automation](https://github.com/OpenHands/automation) | [#306 fix: reconcile model index declarations](https://github.com/OpenHands/automation/pull/306) | 2026-09-25 |
| [bytedance/deer-flow](https://github.com/bytedance/deer-flow) | [#5640 fix(slack): log Socket Mode connect failures instead of dropping them](https://github.com/bytedance/deer-flow/pull/5640) | 2026-09-25 |
| [huggingface/datatrove](https://github.com/huggingface/datatrove) | [#528 fix(filters): GopherRepetitionFilter raises ZeroDivisionError on empty documents](https://github.com/huggingface/datatrove/pull/528) | 2026-09-24 |
| [Tencent-Hunyuan/HunyuanOCR](https://github.com/Tencent-Hunyuan/HunyuanOCR) | [#131 fix(train_verl): keep parenthesised text when parsing format3 spotting answers](https://github.com/Tencent-Hunyuan/HunyuanOCR/pull/131) | 2026-09-24 |
| [Tencent-Hunyuan/AuK](https://github.com/Tencent-Hunyuan/AuK) | [#24 fix(pe): remove the temp file left behind when torchaudio.save fails](https://github.com/Tencent-Hunyuan/AuK/pull/24) | 2026-09-22 |
| [datajuicer/data-juicer](https://github.com/datajuicer/data-juicer) | [#1073 fix(app): avoid KeyError when no filter OP provides tunable stats](https://github.com/datajuicer/data-juicer/pull/1073) | 2026-09-22 |
| [datajuicer/data-juicer](https://github.com/datajuicer/data-juicer) | [#1074 fix(analysis): refine overall stats columns by the first non-null value](https://github.com/datajuicer/data-juicer/pull/1074) | 2026-09-22 |
| [modelscope/modelscope-studio](https://github.com/modelscope/modelscope-studio) | [#128 fix(antdx): FileCard / FileCard.List.Item crash when `src` is a file dict without `url`](https://github.com/modelscope/modelscope-studio/pull/128) | 2026-09-22 |
| [modelscope/evalscope](https://github.com/modelscope/evalscope) | [#1757 fix: give logger calls a placeholder for their extra positional arguments](https://github.com/modelscope/evalscope/pull/1757) | 2026-09-21 |
| [modelscope/evalscope](https://github.com/modelscope/evalscope) | [#1758 fix(agent): remove the temporary HOME after codex/hermes/gemini-cli runs](https://github.com/modelscope/evalscope/pull/1758) | 2026-09-21 |
| [modelscope/ms-swift](https://github.com/modelscope/ms-swift) | [#10217 fix(ui): catch TypeError in the more_params handlers](https://github.com/modelscope/ms-swift/pull/10217) | 2026-09-21 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | [#3495 fix: remove temp file when TempFileContext write fails inside __enter__](https://github.com/Tencent/WeKnora/pull/3495) | 2026-09-21 |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | [#863 \[fix\] float16 下 attention mask 的 -1e9 溢出成 -inf，导致整条序列输出 NaN](https://github.com/jingyaogong/minimind/pull/863) | 2026-09-20 |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | [#860 \[fix\] train_tokenizer 读预训练语料时产出 0 条文本，静默训出空词表](https://github.com/jingyaogong/minimind/pull/860) | 2026-09-20 |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | [#865 \[fix\] requirements.txt 缺 fastapi/uvicorn，按 README 跑 serve_openai_api.py 直接崩](https://github.com/jingyaogong/minimind/pull/865) | 2026-09-20 |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | [#864 \[fix\] serve_openai_api 非流式端点的 max_tokens 不生效，与流式端点行为不一致](https://github.com/jingyaogong/minimind/pull/864) | 2026-09-20 |
| [OpenHands/automation](https://github.com/OpenHands/automation) | [#303 perf: remove redundant readiness query](https://github.com/OpenHands/automation/pull/303) | 2026-08-20 |
| [0xsline/awesome-deepseek-harness](https://github.com/0xsline/awesome-deepseek-harness) | [#378 docs: add dsh-workflow-isolate](https://github.com/0xsline/awesome-deepseek-harness/pull/378) | 2026-08-18 |
| [Anil-matcha/awesome-agent-apis](https://github.com/Anil-matcha/awesome-agent-apis) | [#27 docs: add dsh-workflow-isolate](https://github.com/Anil-matcha/awesome-agent-apis/pull/27) | 2026-08-18 |
| [imsai-sh/awesome-deepseek-harness-plugins](https://github.com/imsai-sh/awesome-deepseek-harness-plugins) | [#57 catalog: add dsh-workflow-isolate](https://github.com/imsai-sh/awesome-deepseek-harness-plugins/pull/57) | 2026-08-18 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | [#720 fix(updater): discard stale version hints](https://github.com/alibaba/open-code-review/pull/720) | 2026-08-17 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | [#717 fix(opencode): separate per-file and overall timeouts](https://github.com/alibaba/open-code-review/pull/717) | 2026-08-14 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | [#732 fix(agent): stabilize review item fingerprints](https://github.com/alibaba/open-code-review/pull/732) | 2026-08-14 |
| [a2aproject/a2a-go](https://github.com/a2aproject/a2a-go) | [#391 fix(tck): advertise extended agent card support](https://github.com/a2aproject/a2a-go/pull/391) | 2026-08-11 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | [#739 fix(viewer): stack suggested code panels](https://github.com/alibaba/open-code-review/pull/739) | 2026-08-10 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | [#716 feat(config): make per-file token limit configurable](https://github.com/alibaba/open-code-review/pull/716) | 2026-08-07 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | [#738 feat(viewer): collapse secondary session sections](https://github.com/alibaba/open-code-review/pull/738) | 2026-08-06 |
| [semantica-agi/semantica](https://github.com/semantica-agi/semantica) | [#838 feat(triplet-store): add embedded Oxigraph backend](https://github.com/semantica-agi/semantica/pull/838) | 2026-08-06 |
| [OpenHands/automation](https://github.com/OpenHands/automation) | [#301 fix: normalize SQLite telemetry timestamps](https://github.com/OpenHands/automation/pull/301) | 2026-08-06 |
| [mastra-ai/mastra](https://github.com/mastra-ai/mastra) | [#20736 fix(github-signals): suppress noisy activity notifications](https://github.com/mastra-ai/mastra/pull/20736) | 2026-08-05 |

[Back to the profile](../README.md) · [Engineering case studies](../case-studies/README.md)
