# 论文与技术文章阅读索引

按阅读材料的**主要研究问题**分类，每篇只收录一次；用关键词补充交叉主题。点击论文标题进入本分支对应目录，查看原文与 `note.md`。已归档不等于已完成全文精读，空白笔记表示尚未整理。

当前收录：**7 篇阅读材料（6 篇论文、1 篇技术博客）**。更新时间：2026-12-15。

## 分类导航

| 分类 | 查找的问题 |
| --- | --- |
| [视觉表征与知识迁移](#视觉表征与知识迁移) | 视觉特征、基础模型知识如何帮助驾驶？ |
| [驾驶推理与因果验证](#驾驶推理与因果验证) | 推理是否依赖视觉证据、是否形成因果理解？ |
| [规划与轨迹生成](#规划与轨迹生成) | 如何表示、生成、组合和筛选驾驶轨迹？ |
| [评测与泛化](#评测与泛化) | 高分是否来自记忆，模型能否迁移到新场景？ |
| [智能体技能与自我改进](#智能体技能与自我改进) | 如何从执行反馈优化可复用技能与工作流程？ |

## 视觉表征与知识迁移

| 论文 | 一句话概括 | 关键词 |
| --- | --- | --- |
| [ViRA · Do Better Visual Representations Always Lead to Better End-to-End Autonomous Driving?](vira/) | 通过视觉表征对齐研究基础模型如何改善驾驶规划，并分析对齐目标与感知监督的影响。 | VFM、表征对齐、感知监督 |
| [GenCeption · Video Generation Models are General-Purpose Vision Learners](genception/) | 将视频生成预训练模型改造成文本指令控制的单步感知模型，以统一表示学习多种密集与稀疏视觉任务。 | 视频生成预训练、多任务感知、DiT、合成数据 |

## 驾驶推理与因果验证

| 论文 | 一句话概括 | 关键词 |
| --- | --- | --- |
| [Teaching VLMs What to Say, Not How to Reason: Rethinking Counterfactual Reasoning in Autonomous Driving](counterfactual-reasoning/) | 实验表明，所测 VLM 的反事实推理主要改变动作分布，未形成视觉证据支撑的因果理解。 | VLM、反事实推理、语言捷径 |

## 规划与轨迹生成

| 论文 | 一句话概括 | 关键词 |
| --- | --- | --- |
| [θ-Drive: Rethinking Path Representation in Decoupled Diffusion Planning for End-to-End Autonomous Driving](theta-drive/) | 将轨迹解耦为航向角路径与速度曲线，通过双分支扩散生成和候选重评分完成规划。 | 轨迹表示、扩散规划、路径速度解耦 |

## 评测与泛化

| 论文 | 一句话概括 | 关键词 |
| --- | --- | --- |
| [Off the Driven Path: Transferable Road Understanding in Driving VLAs](off-the-driving-path/) | 用 Road-KSU 与地理隔离评测区分道路记忆和泛化，揭示驾驶得分与道路理解并不同步提升。 | VLA、Road-KSU、地理泛化 |

## 智能体技能与自我改进

| 论文 | 一句话概括 | 关键词 |
| --- | --- | --- |
| [SkillOpt: Executive Strategy for Self-Evolving Agent Skills](skillopt/) | 冻结执行模型，以轨迹反馈、有界文本编辑和验证门控优化可复用的技能文档。 | Agent skill、文本优化、自我改进、验证门控 |
| [RSIPod · Towards Live-Editable LLM Infra for RSI（技术博客）](rsipod/) | 按修改影响选择最小安全更新范围，复用常驻状态，并以执行检查、撤销和恢复减少 RSI 实验周转时间。 | RSI、GPU 基础设施、热更新、实验验证 |

RSIPod 已整理[阅读笔记](rsipod/note.md)，并归档[固定版本源码](../srcs/rsipod/README.md)。

## 维护约定

- 归档新论文或明确指定的技术文章时，同步增加标题、目录链接、一句话概括与少量关键词，并更新总数。
- 优先复用已有分类；确有新研究问题且现有分类无法容纳时再增类，不按作者、年份或模型名称堆分类。
- 一句话写清论文的问题、机制或主要发现，避免“提出新方法、取得优异效果”等空泛表述；不将局部实验结论推广到所有模型。
- 分类仅用于索引导航，不要求搬动现有论文目录。改名或移动目录时，同步修复链接。
- 每个分支使用本分支有效的相对链接；`main` 保留示例，`shanhao` 维护真实已读条目。
- 不将待阅读清单、空白笔记或示例条目计为额外已读论文；技术博客标明文献类型，单独统计，不充作论文。

## 摘要核对来源

一句话概括依据论文摘要及已核对的方法内容整理，详细结论以归档原文为准：[ViRA](https://arxiv.org/abs/2610.09695)、[Teaching VLMs](https://arxiv.org/abs/2611.24376)、[θ-Drive](https://hal.science/hal-05861105v1)、[Off the Driven Path](https://arxiv.org/abs/2611.33878)、[SkillOpt v2](https://arxiv.org/abs/2605.23904v2)、[RSIPod 技术博客](https://haoailab.com/blogs/rsipod/)、[GenCeption 项目与论文](https://genception.github.io/)。
