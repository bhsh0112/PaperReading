# PaperReading

A personal repository for paper reading, academic writing, and research reflections.

Start with the [categorized paper index](papers/index.md). This branch maintains actual reading records; the index groups papers by research question and links to each paper folder.

## Repository structure

| Path | Purpose |
| --- | --- |
| [`papers/index.md`](papers/index.md) | Categorized paper navigation with one-sentence descriptions and folder links. |
| `papers/` | One directory per paper, containing the original paper and `note.md`. |
| `srcs/` | Source code explicitly requested for archiving. |
| `paper-writing-notebook.md` | A notebook of academic writing examples and writing insights. |
| [`Thinkings.md`](Thinkings.md) | Hypotheses to validate and potential paper research ideas, with their supporting evidence. |
| `research-reflections.md` | Personal reflections on research, including broader perspectives and understanding. |
| [`SKILL.md`](SKILL.md) | The evolving paper reading and recording workflow. |
| `README.md` | Repository structure and maintenance conventions, in English followed by Chinese. |

The index covers archived papers and explicitly requested technical articles, with blogs labeled and counted separately. Blog originals may be saved as HTML in the same per-item directory structure. Notes are populated only when requested; source code is archived only on request.

## Paper reading workflow

- When a paper is read, archive its original document under `papers/<paper-title>/`. Name the original file after the paper's full title, preserving its file extension (normally `.pdf`).
- Replace characters that are invalid in filenames with safe alternatives while preserving the title's meaning. Use a stable, distinct directory name if titles conflict.
- Each paper directory has a `note.md`. Keep it empty until explicitly asked to organize the reading discussion into notes.
- When requested, summarize the relevant discussion into that paper's `note.md`. Distinguish the paper's claims, the reader's understanding, and assistant analysis; preserve uncertainties and source information when available.
- Update the existing paper directory when revisiting a paper.

For example, a paper titled *Example Paper* would use `papers/Example Paper/Example Paper.pdf` and `papers/Example Paper/note.md`. This example is a naming convention, not an initialized entry.

## Source code

Archive code in `srcs/` only when explicitly requested. Saving source code is not a default step of paper reading. Use descriptive subdirectory names and retain available source, version, and license information when adding code.

Archived source: [RSIPod](srcs/rsipod/README.md), with a pinned source snapshot, file checksums, and license.

## Academic writing notebook

Maintain `paper-writing-notebook.md` from content explicitly supplied or designated by the reader. Keep the following separate:

- Original sentences from other papers, with available attribution.
- The reader's personal takeaways and proposed extensions.
- Assistant analysis or suggested rewrites, clearly labeled when included.

Do not treat a personal extension as a claim from the source paper or assume that the original citations support it.

## Hypotheses and research ideas

Maintain [Thinkings.md](Thinkings.md) in two parts: (1) conclusions to validate, recording the source paper, necessary paper content, and the hypothesis itself; (2) potential paper research ideas, recording the idea and the evidence that motivated it, with citations when needed. Separate established paper findings from personal hypotheses and assistant suggestions. Keep stable H/I IDs and validation status. The `main` branch contains the structure; `shanhao` contains actual entries. Broader views on doing research belong in `research-reflections.md`.

## Research reflections

Maintain `research-reflections.md` as the reader's **Research Reflections** notebook. Record broader research understanding and perspectives supplied by the reader. Preserve the reader's intended meaning and distinguish their views from assistant commentary.

## Reading and recording workflow

Follow [SKILL.md](SKILL.md) for the detailed workflow. Maintain it on the `shanhao` branch as the reader clarifies reading methods and recording preferences in future relevant conversations. Keep explicit conventions separate from provisional defaults. This is a repository document; saving it here alone does not install it in another client.

## Index maintenance

Use research-question categories: visual representations and knowledge transfer; driving reasoning and causal validation; planning and trajectory generation; evaluation and generalization; agent skills and self-improvement. Assign each paper one primary category and add a few search keywords. Update the index when adding or moving a paper, and verify its folder link. The `main` branch keeps the example; `shanhao` keeps actual entries.

---

# PaperReading（论文阅读）

用于积累论文阅读、学术写作与科研思考的个人仓库。

从[分类论文索引](papers/index.md)开始查找。本分支维护真实阅读记录，索引按研究问题分类，提供一句话概括和论文目录链接。

## 仓库结构

| 路径 | 用途 |
| --- | --- |
| [`papers/index.md`](papers/index.md) | 分类论文索引，含一句话概括及论文目录链接。 |
| `papers/` | 每篇论文一个独立目录，存放论文原文与 `note.md`。 |
| `srcs/` | 仅存放明确要求归档的源码。 |
| `paper-writing-notebook.md` | 论文写作积累本，记录写作原句、心得与拓展想法。 |
| [`Thinkings.md`](Thinkings.md) | 待验证结论与潜在论文研究 idea，记录想法及其来源依据。 |
| `research-reflections.md` | 科研思考录，记录对科研的宏观理解与认识。 |
| [`SKILL.md`](SKILL.md) | 持续维护的论文阅读与记录工作流。 |
| `README.md` | 仓库结构与维护约定，先英文、后中文。 |

索引收录本分支已归档论文及用户明确指定的技术文章；博客标明类型并单独统计，可在同样的独立目录结构中保存 HTML 原文。阅读笔记按要求整理，源码按要求归档。

## 论文阅读流程

- 每阅读一篇论文，将论文原文归档至 `papers/<论文名>/`。原文文件以论文完整标题命名，保留原文件扩展名，通常为 `.pdf`。
- 标题包含文件名不允许的字符时，以安全字符替代并保留原意；遇到同名论文时，使用稳定且可区分的目录名。
- 每篇论文目录包含 `note.md`。在用户明确提出整理笔记前，该文件保持为空。
- 用户提出整理要求后，将相关阅读讨论整理至对应的 `note.md`；区分论文观点、用户理解与助手分析，保留尚未解决的问题和可用出处。
- 重读同一篇论文时，更新已有目录。

例如，标题为 *Example Paper* 的论文使用 `papers/Example Paper/Example Paper.pdf` 和 `papers/Example Paper/note.md`。此处仅说明命名方式，不创建示例条目。

## 源码归档

仅在用户明确要求时，将源码存入 `srcs/`。源码归档不是每次论文阅读的默认操作。添加源码时，使用含义清晰的子目录名，并保留已有的来源、版本及许可证信息。

已归档源码：[RSIPod](srcs/rsipod/README.md)，含固定版本源码快照、文件校验清单与许可证。

## 论文写作积累本

`paper-writing-notebook.md` 仅收录用户提供或指定的内容，分开记录：

- 他人论文中的原句，以及可用的出处信息。
- 用户个人心得与认为可以拓展的内容。
- 助手分析或建议改写，如收录则单独标明。

不把用户的拓展想法归为原论文观点，也不默认原句所引文献能够支撑新增表述。

## 待验证结论与研究想法

[Thinkings.md](Thinkings.md) 分为两部分：①有待验证的结论，记录想法出处（论文名及必要论文内容）和待验证结论；②可能发展成论文的研究 idea，记录想法本身及产生依据，必要时引用论文。区分论文已知发现、个人推论与助手建议，使用稳定的 H/I 编号并维护验证状态。`main` 保留结构，`shanhao` 维护真实条目；对科研的宏观认识仍记入 `research-reflections.md`。

## 科研思考录

`research-reflections.md` 命名为“科研思考录”，记录用户提供的科研宏观理解与认识。整理时保留用户原意，区分用户观点与助手补充。

## 阅读与记录工作流

详细执行方式见 [SKILL.md](SKILL.md)。后续相关交流中，根据用户明确的方法调整和记录偏好，持续在 `shanhao` 分支维护；区分已确认约定与暂定默认方法。该文件是仓库内的工作流文档，保存到仓库本身不等同于在其他客户端安装。

## 索引维护

按研究问题分类：视觉表征与知识迁移、驾驶推理与因果验证、规划与轨迹生成、评测与泛化，以及智能体技能与自我改进。每篇归入一个主类，用少量关键词补充检索；新增或移动论文时同步更新索引并检查目录链接。`main` 保留示例，`shanhao` 维护真实条目。
