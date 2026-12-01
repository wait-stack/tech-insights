# OmniMemEval Agent Memory 结果对比：Hermes、OpenClaw、MemOS 与 Mem0

> 核对日期 2026-12-01。数据来自 OmniMemEval 官方 Agent Memory 结果页，本文汇总公开成绩，未独立复跑。

**MemOS 在 Hermes 和 OpenClaw 上的五项成功率都高于各自的无插件基线。** 软件工程在两个 Agent 上都出现成功率上升且轮数减少。竞赛编程的成功率也都提高，但在 OpenClaw 上少用 14.47 轮，在 Hermes 上多用 3.36 轮。Mem0 在两个 Agent 上均提高了数学推理、竞赛编程和知识工作的成功率，信息检索则均有下降。[官方结果](https://github.com/MemTensor/OmniMemEval/blob/main/docs/agent_memory/results.md#results)

## 评测口径

- 基线是各 Agent 的无插件配置。公开结果使用 OpenClaw 2026.5.7、Hermes Agent v0.18.0 和本地 MemOS 插件 2.0.8。两种 Agent 的答题模型均为 `qwen3.6-flash` 的 no-thinking 模式，判分模型使用 thinking 模式。公开结果页未注明 Mem0 的具体版本，也未单列 MemOS Cloud 的成绩。[版本与配置](https://github.com/MemTensor/OmniMemEval/blob/main/docs/agent_memory/results.md#data-and-evaluation-setup)
- 成功率是三次独立运行的平均单次通过率。平均轮数统计一次任务执行中的模型回复轮数。OmniMath 报告平均回复字符数。下表括号内是相对同一 Agent 无插件基线的差值，成功率差值以百分点计。[指标定义](https://github.com/MemTensor/OmniMemEval/blob/main/docs/agent_memory/results.md#metrics)
- OmniMemEval 文档列出的测试题数依次为 BrowseComp-Plus 65、OmniMath 100、SWE-Bench 26、LiveCodeBench 39、GDPVal 58。上游当前数据卡的后三域分别为 56、86、60，复现时应核对题目清单以及数据版本。[OmniMemEval 数据说明](https://github.com/MemTensor/OmniMemEval/blob/main/docs/agent_memory/README.md#data-preparation) · [上游划分变更](https://huggingface.co/datasets/EverMind-AI/EvoAgentBench/commit/d82e542104ab20845c7c5014f1f8c4735f1412ed)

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
- **检验记忆能否替代重试，需要预算匹配的对照。** 公开表只汇总单次通过率和平均轮数或字符数。可以在同一批题上固定 Agent、模型、工具和总 token 或时间预算，对比空记忆与训练后记忆，并让两组获得同样的可见反馈和重试机会。按题记录最终是否成功、消耗多少预算，并检查记忆命中的内容是否改变了解题步骤。平均轮数和字符数也无法覆盖训练、检索、工具执行的全部成本。[评测协议](https://github.com/MemTensor/OmniMemEval/blob/main/docs/agent_memory/README.md#evaluation-protocols)
