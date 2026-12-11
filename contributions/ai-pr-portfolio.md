# AI 开源贡献精选

[Hugging Face 全部贡献：19 个 PR、7 个项目（2026-12-11 核对）](huggingface-prs.md)

**陈旭林（Linxiushen） · AI 技术顾问**

我在训练数据、模型评测和智能体运行时做过一系列上游修复。这里选出 **27 项有代表性的 PR**，其中 **17 项已合并，9 项开放，1 项为草稿**。截至 2026 年 12 月 9 日，GitHub 记录中我共有 **72 项已合并 PR，分布在 38 个外部仓库**。 [GitHub 个人主页](https://github.com/Linxiushen) · [完整合并贡献索引](README.md#merged-contribution-index)

## 已合并

### 训练数据与分布式训练

| 项目 | 我提交的改动 | 实际作用 | 上游记录 |
| --- | --- | --- | --- |
| **Hugging Face DataTrove** | 为 Gopher 重复率过滤器补上空文档处理和回归测试。 | 自定义读取器或上游步骤产生空文档时，过滤器可以跳过该文档，数据清洗继续运行。 | [#528](https://github.com/huggingface/datatrove/pull/528) · [v0.10.1](https://github.com/huggingface/datatrove/releases/tag/v0.10.1) |
| **Hugging Face Datasets** | 创建不同的解码视图时保留原迭代器的线程池，并测试带预取任务的切换场景。 | 调整解码线程数或关闭解码后，原迭代器仍可按顺序读完已排队的样本。 | [#8855](https://github.com/huggingface/datasets/pull/8855) · [5.2.0](https://github.com/huggingface/datasets/releases/tag/5.2.0) |
| **Hugging Face Accelerate** | 让 `ParallelismConfig.to_json()` 返回已经构建的配置字典。 | 训练工具可以保存和复用并行配置，避免序列化时静默丢失配置。 | [#4326](https://github.com/huggingface/accelerate/pull/4326) · [v1.16.0](https://github.com/huggingface/accelerate/releases/tag/v1.16.0) |
| **腾讯 AngelSlim** | 按打包后的 token 块计算样本数，并对齐 attention mask 的批次维度。 | 数据准备阶段可正确取用多个完整块，也能处理短输入和空输入，避免取样越界或漏掉完整块。 | [#387](https://github.com/Tencent/AngelSlim/pull/387) |
| **字节跳动 Triton-distributed** | 让 AMD rocSHMEM 屏障在省略 stream 时使用当前 GPU 执行流。 | 调用方可以使用文档中的默认参数，在当前执行流上完成同步。 | [#211](https://github.com/ByteDance-Seed/Triton-distributed/pull/211) |
| **微软 FLAML** | 追加 AutoML 训练日志时延续已有记录 ID，并处理文件末尾缺少换行的情况。 | 顺序追加多轮训练日志时，检查点可以定位到正确的模型配置。 | [#1615](https://github.com/microsoft/FLAML/pull/1615) |

### 模型评测与实验可靠性

| 项目 | 我提交的改动 | 实际作用 | 上游记录 |
| --- | --- | --- | --- |
| **腾讯混元 HunyuanOCR** | 修复训练奖励解析，将带括号的识别文本与后续坐标正确区分。 | 格式有效的文本区域能进入 OCR 奖励计算，避免把正确识别误当成漏检。 | [#131](https://github.com/Tencent-Hunyuan/HunyuanOCR/pull/131) · [维护者复现](https://github.com/Tencent-Hunyuan/HunyuanOCR/pull/131#issuecomment-5797116113) |
| **字节跳动 Sa2VA** | 修复两个分割评测入口的空掩码交并比计算。 | 单个空掩码对产生的 NaN 不再阻断整张图像的匹配，其他有效匹配可以进入评分。 | [#171](https://github.com/bytedance/Sa2VA/pull/171) |
| **微软 FLAML** | 纠正时间序列 R² 评分中真实值和预测值的参数顺序，增加预测回归用例。 | 同一组预测得到正确的评价结果。PR 中的回归示例由 −2.0 修正到 0.4。 | [#1654](https://github.com/microsoft/FLAML/pull/1654) |
| **微软 SAMMO** | 在文件锁内，每次都按当前文件末尾追加模型调用缓存，并测试多个文件句柄交错写入。 | 复用文件缓存时可保留已写入的实验结果，避免旧偏移覆盖记录或留下损坏的 JSON。 | [#80](https://github.com/microsoft/sammo/pull/80) |

### 智能体、MCP 与代码审查

| 项目 | 我提交的改动 | 实际作用 | 上游记录 |
| --- | --- | --- | --- |
| **OpenAI Codex Security** | 将嵌套仓库的 Git 元数据排除在源码审查清单之外。 | 审查清单和覆盖统计更准确地反映待审源码。 | [#1099](https://github.com/openai/codex-security/pull/1099) |
| **OpenAI Codex Security** | 修正审查报告里源码摘录的行号。 | 工程师可以从报告定位到正确的源码行，复核发现更直接。 | [#1098](https://github.com/openai/codex-security/pull/1098) |
| **IBM MCP Context Forge** | 区分手工登记和自动发现的目录项，并在 OAuth 重新发现返回空结果时保留原目录。 | 一次空响应不会清空网关中已有的工具、资源和提示词。 | [#6049](https://github.com/IBM/mcp-context-forge/pull/6049) · [工程案例](../case-studies/ibm-mcp-catalog.md) |
| **腾讯 WeKnora** | 释放已断开的 MCP 客户端，在锁外清理捕获的旧连接。 | 一次慢断开不会占住其他服务需要的锁，清理旧连接时也可保护新连接。 | [#5194](https://github.com/Tencent/WeKnora/pull/5194) |
| **腾讯 WeKnora** | 更新知识库的模型配置时，保留请求未涉及的现有存储绑定。 | 更换模型时可继续使用原来的存储后端，避免意外切换到本地存储。 | [#5207](https://github.com/Tencent/WeKnora/pull/5207) |
| **AgentScope** | 递归检查工具参数修复是否丢失嵌套字段，必要时保留原始输入。 | 调用方仍能校验并报告有问题的参数，工具输入里的嵌套字段不会被静默删掉。 | [#2712](https://github.com/agentscope-ai/agentscope/pull/2712) |
| **Mobile-Agent-E** | 先解析原始动作 JSON，再考虑清理注释。 | 模型生成的合法网址和带井号的文本仍可作为动作参数，避免任务提前中止。 | [#294](https://github.com/X-PLUG/MobileAgent/pull/294) |

## 开放或草稿

| 项目 | 我提交的改动与作用 | GitHub 状态 | 上游记录 |
| --- | --- | --- | --- |
| **OpenAI Codex Plugin for Claude Code** | 把分支审查用到的文件列表、差异和提交日志固定到同一组 Git 提交。审查期间切分支或更新引用时，各部分仍对应同一版本。 | 开放 | [#840](https://github.com/openai/codex-plugin-cc/pull/840) |
| **OpenAI Codex Action** | 修复 Windows 上通过 npm 安装的 Codex 启动路径。Windows runner 可启动 Codex 并正确传递带引号的参数。PR 记录了 154 项本地测试通过。 | 开放 | [#190](https://github.com/openai/codex-action/pull/190) |
| **OpenAI gpt-oss** | 在生成前拒绝引用不可用历史响应的请求。客户端得到 HTTP 400，可以恢复缺失的会话上下文。 | 开放 | [#337](https://github.com/openai/gpt-oss/pull/337) |
| **Anthropic Claude Agent SDK** | 在写入前校验并暂存主会话与子代理的日志。日志损坏时给出源文件和行号，避免留下半导入的会话。 | 开放 | [#1576](https://github.com/anthropics/claude-agent-sdk-python/pull/1576) |
| **Anthropic Claude Agent SDK** | 合并高频会话日志的重复写入调度。合成测试中，调度次数从 9,500 降到 1，10,010 条记录全部按各自会话顺序写入。 | 开放 | [#1461](https://github.com/anthropics/claude-agent-sdk-python/pull/1461) |
| **Anthropic Claude Code Action** | 清理空任务分支前确认其远端提交仍是已检查的版本。若协作者在这期间推送新提交，清理会保留该分支。 | 开放 | [#1949](https://github.com/anthropics/claude-code-action/pull/1949) |
| **Google DeepMind Optax** | 修复 SM3 优化器对 JAX 跟踪值的布尔判断，使 `b2` 可在 `jax.jit` 中按训练计划动态变化。当前提交范围为 SM3。 | 开放 | [#1851](https://github.com/google-deepmind/optax/pull/1851) |
| **Google Genkit** | 让 Anthropic 和 Vertex AI 适配器将缓存读写计入输入 token 总量，并保留拆分字段。监控可以同时看到完整输入规模和缓存使用量。 | 开放 | [#7255](https://github.com/genkit-ai/genkit/pull/7255) |
| **Qwen-Agent** | 按批次处理同一轮的多个工具调用和结果。群聊智能体可以在并行工具调用后继续对话，同时保持消息顺序和可见范围。 | 开放 | [#1043](https://github.com/QwenLM/Qwen-Agent/pull/1043) |
| **OpenHands SDK** | 在模型未返回可见摘要时保留原会话历史。PR 的同步和异步回归各保留了测试中的全部 12 条事件。 | 草稿 | [#6956](https://github.com/OpenHands/software-agent-sdk/pull/6956) |

以上为独立开源贡献，开发和验证过程使用了 AI 辅助。每条上游记录可查看代码差异、验证范围与最新状态。 [更多工程案例](../case-studies/README.md)
