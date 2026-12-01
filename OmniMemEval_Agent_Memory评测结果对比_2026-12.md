# OmniMemEval Agent Memory 结果对比：Hermes、OpenClaw、MemOS 与 Mem0

> 核对日期 2026-12-01。数据来自 OmniMemEval 官方 Agent Memory 结果页，本文汇总公开成绩，未独立复跑。

**MemOS 在 Hermes 和 OpenClaw 上的五项成功率都高于各自的无插件基线。** 软件工程在两个 Agent 上都出现成功率上升且轮数减少。竞赛编程的成功率也都提高，但在 OpenClaw 上少用 14.47 轮，在 Hermes 上多用 3.36 轮。Mem0 在两个 Agent 上均提高了数学推理、竞赛编程和知识工作的成功率，信息检索则均有下降。[官方结果](https://github.com/MemTensor/OmniMemEval/blob/main/docs/agent_memory/results.md#results)

**对 Harness 记忆评测有用，最适合测跨任务经验复用。** 训练任务和测试任务有意共享部分解题能力。要判断记忆是否能比本轮反馈和重试带来额外收益，需要在同一 Harness 上固定执行预算，并控制测试时能读取的记忆。[EvoAgentBench 论文 §3.2.5](https://arxiv.org/html/2607.05202v1#S3.SS2.SSS5)

## 评测口径

- 基线是各 Agent 的无插件配置。公开结果使用 OpenClaw 2026.5.7、Hermes Agent v0.18.0 和本地 MemOS 插件 2.0.8。两种 Agent 的答题模型均为 `qwen3.6-flash` 的 no-thinking 模式，判分模型使用 thinking 模式。公开结果页未注明 Mem0 的具体版本，也未单列 MemOS Cloud 的成绩。[版本与配置](https://github.com/MemTensor/OmniMemEval/blob/main/docs/agent_memory/results.md#data-and-evaluation-setup)
- 成功率是三次独立运行的平均单次通过率。平均轮数统计一次任务执行中的模型回复轮数。OmniMath 报告平均回复字符数。下表括号内是相对同一 Agent 无插件基线的差值，成功率差值以百分点计。[指标定义](https://github.com/MemTensor/OmniMemEval/blob/main/docs/agent_memory/results.md#metrics)

## 五个数据集如何划分 train 和 test

切分单位是**完整任务**。在 OmniMemEval 公开的记忆插件协议里，Harness 先执行训练题，在同一训练会话内接收验证反馈，等记忆写入和处理完成后按领域备份。每轮测试从备份恢复，再执行测试题。这里的训练指在运行时积累任务经验，底座模型权重无需更新。[OmniMemEval 评测协议](https://github.com/MemTensor/OmniMemEval/blob/main/docs/agent_memory/README.md#protocols)

| 数据集 | OmniMemEval 文档 train / test | EvoAgentBench 当前 train / test | 分组单位与训练、测试的关系 |
| --- | ---: | ---: | --- |
| BrowseComp-Plus | 154 / 65 | 154 / 65 | 按检索问题 ID 切分。演员、体育和论文等主题内都有训练题和测试题，目标实体或作品随题变化。 |
| OmniMath | 478 / 100 | 478 / 100 | 按完整数学题切分，题目直接存于 `train.jsonl`、`test.jsonl`。核对本地副本时，两侧题号和完整题面的交集均为 0。 |
| SWE-Bench | 101 / 26 | 87 / 56 | 按 GitHub 缺陷修复实例 ID 切分。旧版按仓库及子系统等分组，同一仓库或组件可以同时出现在两侧。 |
| LiveCodeBench | 97 / 39 | 182 / 86 | 按竞赛编程题 ID 切分。旧版为测试题列出相关训练题。每道题用于判分的测试用例是另一层数据。 |
| GDPVal | 87 / 58 | 105 / 60 | 按工作任务 UUID 切分，每道任务有独立需求和附件。同一职业可以出现在两侧。 |
| 总计 | 917 / 288 | 1,006 / 367 | 上游更新了 SWE-Bench、LiveCodeBench 和 GDPVal 的题目清单。 |

复现公开成绩时，应固定实际运行所用的上游 revision 和任务 ID 清单。仅按当前数据卡下载，有三个领域的切分会和 OmniMemEval 文档所列的数量不同。[OmniMemEval 数据说明](https://github.com/MemTensor/OmniMemEval/blob/main/docs/agent_memory/README.md#data-source) · [上游数据卡](https://huggingface.co/datasets/EverMind-AI/EvoAgentBench#benchmark-overview) · [上游划分变更](https://huggingface.co/datasets/EverMind-AI/EvoAgentBench/commit/d82e542104ab20845c7c5014f1f8c4735f1412ed)

**上游论文如何选题。** 作者从 Agent 解题轨迹中抽取具体可执行的搜索、解题或检查方法，把共享这些方法的任务连成图。每道入选测试题至少要在同一社区找到一道共享可迁移能力的训练题。构建数据时也参考无演化基线的表现，在满足约束的任务中保留一定提升空间。这一规则对应论文的四域划分。OmniMath 单独发布，这里只确认其文件和题号边界。三个领域的旧版切分应以各自发布的任务清单为准。[论文 §3.2.5、表 2 与附录 A.6](https://arxiv.org/html/2607.05202v1#S3.SS2.SSS5)

### 样本对照

| 数据集 | 训练样本 | 测试样本 | 可能复用的经验 |
| --- | --- | --- | --- |
| BrowseComp-Plus | `106` 根据人物与作品线索找一部短片。 | `70` 根据演员履历与改编作品线索找其首部电视剧。 | 先用罕见线索锁定人物，再交叉核对年代和履历。同属演员检索分组。[官方分组清单](https://huggingface.co/datasets/EverMind-AI/EvoAgentBench/tree/main/Information%20Retrieval) |
| OmniMath | `211` 求满足指定条件的 6×6 网格最大涂色数。 | `2080` 求随机选择的四格中心恰好构成正方形的概率。 | 两题是从各自切分挑出的示例。相同的网格尺寸只提供表面相似性，极值证明和几何计数要分别选用合适的方法。[官方数学题文件](https://huggingface.co/datasets/EverMind-AI/EvoAgentBench/tree/main/Reasoning%20%26%20Problem%20Decomposition) |
| SWE-Bench | `django-11163` 修复 `model_to_dict()` 对空字段列表的处理。 | `django-11433` 修复 `ModelForm` 中覆盖字段默认值的问题。 | 旧版同属 Django 表单分组。可复用对表单实现和回归测试位置的了解。[训练题](https://github.com/django/django/pull/11163) · [测试题](https://github.com/django/django/pull/11433) · [旧版分组](https://huggingface.co/datasets/EverMind-AI/EvoAgentBench/commit/d82e542104ab20845c7c5014f1f8c4735f1412ed) |
| LiveCodeBench | `abc315_e` 按先修依赖找出必读书目及合法顺序。 | `abc324_f` 在有向无环图中求美丽值总和与成本总和之比最大的路径。 | 旧版同组。拓扑排序相关经验有机会迁移，测试题还需要处理比值优化。[训练题](https://atcoder.jp/contests/abc315/tasks/abc315_e?lang=en) · [测试题](https://atcoder.jp/contests/abc324/tasks/abc324_f?lang=en) · [旧版分组](https://huggingface.co/datasets/EverMind-AI/EvoAgentBench/commit/d82e542104ab20845c7c5014f1f8c4735f1412ed) |
| GDPVal | `43dc9778…` 根据附件为客户准备个人所得税申报表。 | `7b08cd4d…` 根据收入、成本和预扣税等附件，制作巡演损益表。 | 两题都在新版会计与审计职业下。可以复用核对附件、期间和金额的做法。[新版任务清单](https://huggingface.co/datasets/EverMind-AI/EvoAgentBench/tree/main/Knowledge%20Work) · [GDPVal 数据集](https://huggingface.co/datasets/openai/gdpval) |

## OpenClaw

| 任务 | 无插件成功率 | MemOS 成功率 | Mem0 成功率 | 无插件平均轮数／字符数 | MemOS 平均轮数／字符数 | Mem0 平均轮数／字符数 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 信息检索 BrowseComp-Plus | 18.46% | 23.85%（+5.39） | 13.33%（−5.13） | 35.10 轮 | 43.30（+8.20） | 36.40（+1.30） |
| 数学推理 OmniMath | 52.00% | 61.00%（+9.00） | 53.00%（+1.00） | 5,658.60 字符 | 5,164.20（−494.40） | 6,090.53（+431.93） |
| 软件工程 SWE-Bench | 26.92% | 38.46%（+11.54） | 26.92%（0.00） | 58.80 轮 | 49.55（−9.25） | 55.78（−3.02） |
| 竞赛编程 LiveCodeBench | 51.28% | 64.96%（+13.68） | 60.68%（+9.40） | 23.90 轮 | 9.43（−14.47） | 6.27（−17.63） |
| 知识工作 GDPVal | 34.48% | 62.07%（+27.59） | 41.38%（+6.90） | 17.20 轮 | 23.93（+6.73） | 17.28（+0.08） |

[官方 OpenClaw 结果](https://github.com/MemTensor/OmniMemEval/blob/main/docs/agent_memory/results.md#openclaw)

## Hermes

| 任务 | 无插件成功率 | MemOS 成功率 | Mem0 成功率 | 无插件平均轮数／字符数 | MemOS 平均轮数／字符数 | Mem0 平均轮数／字符数 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 信息检索 BrowseComp-Plus | 18.97% | 20.75%（+1.78） | 17.95%（−1.02） | 43.23 轮 | 36.20（−7.03） | 42.73（−0.50） |
| 数学推理 OmniMath | 62.00% | 72.67%（+10.67） | 64.33%（+2.33） | 10,872.80 字符 | 5,915.70（−4,957.10） | 11,740.00（+867.20） |
| 软件工程 SWE-Bench | 37.18% | 52.56%（+15.38） | 34.62%（−2.56） | 84.93 轮 | 76.37（−8.56） | 94.37（+9.44） |
| 竞赛编程 LiveCodeBench | 52.99% | 64.10%（+11.11） | 57.26%（+4.27） | 22.27 轮 | 25.63（+3.36） | 25.63（+3.36） |
| 知识工作 GDPVal | 54.60% | 55.17%（+0.57） | 56.90%（+2.30） | 62.57 轮 | 58.60（−3.97） | 57.73（−4.84） |

[官方 Hermes 结果](https://github.com/MemTensor/OmniMemEval/blob/main/docs/agent_memory/results.md#hermes)

## 如何解读

- **竞赛编程体现了 Agent 与插件组合的差异。** 在 OpenClaw 上，两种插件都提高了成功率并减少轮数，MemOS 的通过率更高，Mem0 的轮数更少。在 Hermes 上，两种插件都用 25.63 轮，较基线多 3.36 轮，MemOS 的通过率比 Mem0 高 6.84 个百分点。由此评价轮次收益时，应保留具体的 Agent 和插件组合。[竞赛编程结果](https://github.com/MemTensor/OmniMemEval/blob/main/docs/agent_memory/results.md#results)
- **GDPVal 的收益集中在 OpenClaw。** MemOS 在 OpenClaw 上提升 27.59 个百分点，同时多用 6.73 轮。在 Hermes 上只提升 0.57 个百分点，同时少用 3.97 轮。公开快照未报告显著性检验，0.57 个百分点只能作为这批运行的观测值。[官方结果与统计口径](https://github.com/MemTensor/OmniMemEval/blob/main/docs/agent_memory/results.md#metrics)

## 这套数据对 Harness 记忆评测有多大用处

- **适合比较同类任务之间的经验复用。** SWE-Bench 可观察上次修复留下的仓库知识能否帮 Harness 更快定位这次的改动。LiveCodeBench 可观察过往算法或边界检查方法能否迁移。GDPVal 可观察验证清单能否帮 Harness 在新附件中发现遗漏。固定同一 Harness 后，插件相对基线的变化可以反映该组合的端到端收益。不同 Harness 各有工具、上下文与执行流程。跨 Harness 的分差同时包含这些因素。[论文实验设置](https://arxiv.org/html/2607.05202v1#S4.SS1) · [OmniMemEval 版本与配置](https://github.com/MemTensor/OmniMemEval/blob/main/docs/agent_memory/results.md#data-and-evaluation-setup)
- **轮数能反映部分执行效率。** 有些题靠读取报错、调整实现、再运行就能解出，短期反馈可能吸收大部分记忆收益。另一些题的错误当场难以发现，例如损益表漏项，历史检查清单可能减少重复犯错。榜单汇总单次通过率和平均轮数或字符数，尚缺相同预算下的反馈重试对照，也缺构建记忆、检索与工具执行的完整成本。[官方指标](https://github.com/MemTensor/OmniMemEval/blob/main/docs/agent_memory/results.md#metrics)
- **外推范围取决于切分。** 有训练侧相关经验的测试题能回答 Harness 是否会在类似工作中改进。评估跨仓库泛化时可另外做仓库留出，评估用户偏好更新、长期状态一致性和记忆隔离时需要各自的任务与评分规则。[论文切分与局限](https://arxiv.org/html/2607.05202v1#S3.SS2.SSS5)

### 用预算匹配的对照检验记忆能否替代重试

在同一批测试题上固定 Harness 版本、模型、工具、记忆接口和总 token 或时间预算。在独立测试会话中分别使用空记忆库和训练后记忆库，再分别限制为一次提交或允许根据可见反馈重试，形成四组。一次提交组仍可使用任务正常开放的工具。隐藏判分结果只用于最终评分，测试从固定记忆快照开始，避免前一题的写入影响后续题目。[OmniMemEval 记忆备份与恢复](https://github.com/MemTensor/OmniMemEval/blob/main/docs/agent_memory/README.md#protocols)

逐题记录首次和最终是否通过、轮数、token、耗时，以及检索到的训练经验是否影响了关键步骤。**两组重试后都能做对时，看记忆是否节省总成本。空库重试仍失败、训练记忆组答对时，再核查是哪条经验带来了变化。** 同时报告构建和维护记忆的成本，才能判断这种收益是否适用于持续运行的 Harness。
