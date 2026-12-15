# Hugging Face 开源贡献 · 全部 PR

**陈旭林（[Linxiushen](https://github.com/Linxiushen)） · AI 技术顾问 / AI Technology Consultant**

我在 Hugging Face 的贡献主要围绕训练数据处理、训练与检查点可靠性、模型评测，以及模型图优化的正确性。

截至 **2026 年 12 月 15 日（北京时间）**，在 GitHub **`huggingface` 官方组织**下共提交 **19 个 PR，覆盖 7 个项目**：**4 个已合并、10 个开放的非草稿、1 个开放的文档草稿、4 个已关闭未合并**。其中 18 项涉及代码，1 项仅修改文档。下文逐项说明问题、改动和作用，并链接到上游记录。

[核对全部 PR](https://github.com/search?q=org%3Ahuggingface+author%3ALinxiushen+is%3Apr&type=pullrequests) · [AI 开源贡献精选](ai-pr-portfolio.md) · [完整合并贡献索引](README.md#merged-contribution-index)

## 涉及哪些项目

| 项目 | 项目用途 | 我的 PR 数 | 当前状态 |
| --- | --- | ---: | --- |
| [Datasets](https://github.com/huggingface/datasets) | AI 数据集加载、变换、缓存与流式读取。 | 5 | 2 已合并，3 开放 |
| [Accelerate](https://github.com/huggingface/accelerate) | 简化 PyTorch 多设备、分布式训练及模型加载。 | 5 | 1 已合并，4 已关闭未合并 |
| [Evaluate](https://github.com/huggingface/evaluate) | 统一模型与数据集的指标计算、评测流程。 | 3 | 3 开放 |
| [Optimum](https://github.com/huggingface/optimum) | 为模型训练、推理提供硬件与计算图优化工具。 | 2 | 2 开放 |
| [LeRobot](https://github.com/huggingface/lerobot) | 机器人学习的数据、训练与评估工具。 | 2 | 1 开放，1 文档草稿 |
| [DataTrove](https://github.com/huggingface/datatrove) | 可组合的数据处理、过滤管线，用于训练语料准备等工作。 | 1 | 1 已合并 |
| [Lighteval](https://github.com/huggingface/lighteval) | 跨多个后端的大语言模型评测工具。 | 1 | 1 开放 |
| **合计** | | **19** | **4 已合并 / 11 开放（含 1 草稿）/ 4 已关闭未合并** |

## 已合并：4 项上游采纳的修复

日期统一为北京时间。

| PR | 具体贡献 | 实际作用 | 合并日期 |
| --- | --- | --- | --- |
| **DataTrove [#528](https://github.com/huggingface/datatrove/pull/528)** | 在 `GopherRepetitionFilter` 计算重复率前拒绝空文本，返回 `empty` 原因，并补充回归测试。 | 自定义读取器、内存文档或上游步骤产生空文本时，过滤器能丢弃该文档，避免 `ZeroDivisionError` 中断清洗。默认读取器通常已跳过空文本，修复针对可直接调用的过滤器路径。 | 2026-09-24 |
| **Accelerate [#4326](https://github.com/huggingface/accelerate/pull/4326)** | 给 `ParallelismConfig.to_json()` 补上缺失的 `return`，返回原本已构建的配置字典。 | 调用方能够序列化、记录和保存并行配置，避免得到 `None`、静默丢失设置。这项生产代码改动只有一行。 | 2026-09-26 |
| **Datasets [#8677](https://github.com/huggingface/datasets/pull/8677)** | 对 GenBank 多片段位置取最小起点、最大终点，并从相应片段取得边界标记；保留原片段顺序，增加负链回归测试。 | 正确读取负链多外显子坐标，避免出现起点大于终点的倒置区间；改善生物序列数据的解析正确性。 | 2026-10-05 |
| **Datasets [#8855](https://github.com/huggingface/datasets/pull/8855)** | 创建新的流式数据解码视图时，保留旧视图仍在使用的解码线程池；增加有预取任务的回归测试。 | 调整线程数或关闭解码后，原迭代器仍能按顺序读完样本，避免排队任务被取消并触发 `CancelledError`。 | 2026-10-20 |

## 仍开放：10 项代码 PR

这些改动已提交，但截至核对时尚未合并。下表说明各补丁处理的行为。

| PR | 具体贡献 | 要解决的问题与作用 |
| --- | --- | --- |
| **Datasets [#8652](https://github.com/huggingface/datasets/pull/8652)** | 在 JSON 的 pandas 读取路径默认启用 `precise_float=True`，保留显式覆盖，并补充回归测试。 | 减少解析引入的浮点尾数误差，例如 `0.7` 变为 `0.7000000000000001`；有助于保持后续序列化的工具调用训练目标与原始数值一致。 |
| **Datasets [#8900](https://github.com/huggingface/datasets/pull/8900)** | 仅在实际创建多进程池时临时设置 `TOKENIZERS_PARALLELISM`，并通过原环境对象在 `finally` 中恢复该键。 | 避免 `Dataset.map(num_proc=...)` 的临时设置泄漏到父进程和之后启动的子进程；同时覆盖缓存命中与建池失败路径。 |
| **Datasets [#8931](https://github.com/huggingface/datasets/pull/8931)** | 索引缓存文件没有父目录时使用当前目录，增加裸文件名与嵌套相对路径的回归测试。 | 让 `select`、`sort`、`shuffle`、`train_test_split` 可正常使用 `selected.arrow` 这样的缓存文件名，避免对空目录调用 `makedirs` 导致失败。 |
| **Evaluate [#832](https://github.com/huggingface/evaluate/pull/832)** | 正确处理组合评测中非主进程返回的 `None`。 | 避免分布式非主进程在合并指标结果时崩溃，保留由主进程汇总结果的行为。 |
| **Evaluate [#841](https://github.com/huggingface/evaluate/pull/841)** | 评分失败时也执行缓存与锁清理；清理同时出现文件系统错误时保留原始评分异常。 | 避免失败后的 Arrow 缓存、文件锁或内存引用阻塞下一次评测；再次计算需要重新提供输入。 |
| **Evaluate [#847](https://github.com/huggingface/evaluate/pull/847)** | 在 token 分类预测对齐时检查游标边界，对无匹配预测的词沿用已有的 `O` 回退。 | 分词器省略末尾输入词或返回空 token 时，评测不再因 `IndexError` 中断。 |
| **Optimum [#2538](https://github.com/huggingface/optimum/pull/2538)** | 先改写共享 Linear 的全部调用点，再对每个模块仅融合一次偏置；反向恢复时也只还原模块一次。 | 避免共享层后续调用出现矩阵维度不匹配，并保持融合、恢复前后的输出与参数状态。 |
| **Optimum [#2542](https://github.com/huggingface/optimum/pull/2542)** | 在 BatchNorm 融合前统计共享模块调用，对包含重复使用模块的组合保留原图。 | 避免改写共享 Conv/Linear/BatchNorm 后改变其他分支的输出，或删除模块后留下失效图引用；单次使用的合法组合仍可融合。 |
| **LeRobot [#4716](https://github.com/huggingface/lerobot/pull/4716)** | 限制每个任务分给评估集的 episode 数，至少保留一条用于训练；对无法形成评估集的情况给出明确错误。 | 避免小样本任务的全部数据被划入评估集、从训练集中消失。 |
| **Lighteval [#1392](https://github.com/huggingface/lighteval/pull/1392)** | 为 `pass_at_k_letters` 开启无锚点选项字母提取，增加带 `\boxed{C}` 最终答案的用例。 | 修复正确的带框选项答案被判错的场景。代价是无锚点文本中的其他选项字母也可能被提取，不能理解为所有推理答案都能正确识别。 |

## 开放的文档草稿：1 项

| PR | 具体贡献 | 作用与边界 |
| --- | --- | --- |
| **LeRobot [#5569](https://github.com/huggingface/lerobot/pull/5569) · Draft** | 澄清 Meta-World `pick-place-v3` 的成功语义：物体距目标 7 cm 以内即触发成功，LeRobot 将其映射为 `is_success` 并结束 episode。 | 提醒评估者分别记录释放物体、失败后重新抓取等事件，避免把标准成功信号当作这些能力的证据。**仅文档改动，无 API 或运行行为变更。** |

## 已关闭、未合并：4 项代码提案

以下四项均于 **2026-11-14（北京时间）**关闭。维护者在评论中说明 Accelerate 采用新的贡献流程，批量关闭既有 PR，要求按新指南更新后再重新打开；每项的原评论均附在表内。它们保留在完整提交记录中，**不计入已合并成果**。

| PR | 已提交的修复内容 | 要解决的问题与作用 | 关闭说明 |
| --- | --- | --- | --- |
| **Accelerate [#4437](https://github.com/huggingface/accelerate/pull/4437)** | 将旧检查点的保留清理移至新状态成功保存之后，并在参与进程之间增加保存后屏障。 | 避免 `save_state()` 失败前先删除上一份可用检查点；并非让整个保存过程变成原子操作。 | [维护者评论](https://github.com/huggingface/accelerate/pull/4437#issuecomment-6866382881) |
| **Accelerate [#4467](https://github.com/huggingface/accelerate/pull/4467)** | 在 `finally` 中清理加载检查点时创建的临时权重 offload 目录，保留调用方的持久目录。 | 加载损坏分片、写权重或恢复张量失败后，避免临时文件随重试不断积累。 | [维护者评论](https://github.com/huggingface/accelerate/pull/4467#issuecomment-6866348294) |
| **Accelerate [#4468](https://github.com/huggingface/accelerate/pull/4468)** | 在 `join_uneven_inputs` 中识别不可直接修改批次策略的可迭代数据集，并保证异常路径恢复原设置。 | 避免非 dispatch 的流式 loader 触发 `BatchSampler.even_batches` 属性错误，以及上下文进入失败后残留错误批次设置。 | [维护者评论](https://github.com/huggingface/accelerate/pull/4468#issuecomment-6866346155) |
| **Accelerate [#4485](https://github.com/huggingface/accelerate/pull/4485)** | 在 XLA 广播的递归容器分支传递源 rank。 | 嵌套列表、元组、字典中的张量按指定源进程广播，避免非零源 rank 意外退回 rank 0。验证使用 CPU 张量和模拟 XLA 传输。 | [维护者评论](https://github.com/huggingface/accelerate/pull/4485#issuecomment-6866325899) |

## 核对口径

- 范围为账号 `Linxiushen` 在 GitHub `huggingface` 官方组织仓库中作为作者提交的全部 PR；外部生态仓库、未提交原型和 issue 不计入这 19 项。
- 本页于 **2026-12-14 09:06（北京时间）**通过已认证 GitHub REST / GraphQL API 重新检索 `huggingface` 官方组织下作者为 `Linxiushen` 的全部 PR，核对作者、当前状态、草稿标记、head、PR 说明、变更文件列表和页面覆盖范围；两种接口均返回 19 项，无遗漏。各项 head 与此前逐项代码及变更文件审查时一致。
- 最近复核：2026-12-15 通过 GitHub 官方组织作者检索与当轮库存再次核对全部 19 项，PR 集合、状态及草稿标记一致，公开页无遗漏。代码说明沿用此前逐项核验的变更证据，本次没有重新运行测试。
- 本次整理读取既有代码、PR 说明和测试改动，没有重新运行各项目测试。具体历史测试环境和限制见各 PR；不将局部回归测试等同于完整训练、生产部署或性能提升。
- 这些记录反映公开开源贡献。当前职业称谓为 **AI 技术顾问 / AI Technology Consultant**；组织仓库中的贡献不代表受雇于该组织或获得商业背书。
