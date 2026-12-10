# PaperReading

A personal repository for paper reading, academic writing, and research reflections.

## Repository structure

| Path | Purpose |
| --- | --- |
| `papers/` | One directory per paper, containing the original paper and `note.md`. |
| `srcs/` | Source code explicitly requested for archiving. |
| `paper-writing-notebook.md` | A notebook of academic writing examples and writing insights. |
| `research-reflections.md` | Personal reflections on research, including broader perspectives and understanding. |
| [`SKILL.md`](SKILL.md) | The evolving paper reading and recording workflow. |
| `README.md` | Repository structure and maintenance conventions, in English followed by Chinese. |

The two directories initially contain only `.gitkeep` placeholders. The two notebooks are initially empty.

## Paper reading workflow

- When a paper is read, archive its original document under `papers/<paper-title>/`. Name the original file after the paper's full title, preserving its file extension (normally `.pdf`).
- Replace characters that are invalid in filenames with safe alternatives while preserving the title's meaning. Use a stable, distinct directory name if titles conflict.
- Each paper directory has a `note.md`. Keep it empty until explicitly asked to organize the reading discussion into notes.
- When requested, summarize the relevant discussion into that paper's `note.md`. Distinguish the paper's claims, the reader's understanding, and assistant analysis; preserve uncertainties and source information when available.
- Update the existing paper directory when revisiting a paper.

For example, a paper titled *Example Paper* would use `papers/Example Paper/Example Paper.pdf` and `papers/Example Paper/note.md`. This example is a naming convention, not an initialized entry.

## Source code

Archive code in `srcs/` only when explicitly requested. Saving source code is not a default step of paper reading. Use descriptive subdirectory names and retain available source, version, and license information when adding code.

## Academic writing notebook

Maintain `paper-writing-notebook.md` from content explicitly supplied or designated by the reader. Keep the following separate:

- Original sentences from other papers, with available attribution.
- The reader's personal takeaways and proposed extensions.
- Assistant analysis or suggested rewrites, clearly labeled when included.

Do not treat a personal extension as a claim from the source paper or assume that the original citations support it.

## Research reflections

Maintain `research-reflections.md` as the reader's **Research Reflections** notebook. Record broader research understanding and perspectives supplied by the reader. Preserve the reader's intended meaning and distinguish their views from assistant commentary.

## Reading and recording workflow

Follow [SKILL.md](SKILL.md) for the detailed workflow. Maintain it on the `shanhao` branch as the reader clarifies reading methods and recording preferences in future relevant conversations. Keep explicit conventions separate from provisional defaults. This is a repository document; saving it here alone does not install it in another client.

## Initialization scope

This initial setup creates only the repository structure, empty notebooks, and this README. It does not import existing papers, notes, source code, writing entries, or research reflections.

---

# PaperReading（论文阅读）

用于积累论文阅读、学术写作与科研思考的个人仓库。

## 仓库结构

| 路径 | 用途 |
| --- | --- |
| `papers/` | 每篇论文一个独立目录，存放论文原文与 `note.md`。 |
| `srcs/` | 仅存放明确要求归档的源码。 |
| `paper-writing-notebook.md` | 论文写作积累本，记录写作原句、心得与拓展想法。 |
| `research-reflections.md` | 科研思考录，记录对科研的宏观理解与认识。 |
| [`SKILL.md`](SKILL.md) | 持续维护的论文阅读与记录工作流。 |
| `README.md` | 仓库结构与维护约定，先英文、后中文。 |

初始化时，两个目录仅包含用于保留空目录的 `.gitkeep`，两份总体文档均为空。

## 论文阅读流程

- 每阅读一篇论文，将论文原文归档至 `papers/<论文名>/`。原文文件以论文完整标题命名，保留原文件扩展名，通常为 `.pdf`。
- 标题包含文件名不允许的字符时，以安全字符替代并保留原意；遇到同名论文时，使用稳定且可区分的目录名。
- 每篇论文目录包含 `note.md`。在用户明确提出整理笔记前，该文件保持为空。
- 用户提出整理要求后，将相关阅读讨论整理至对应的 `note.md`；区分论文观点、用户理解与助手分析，保留尚未解决的问题和可用出处。
- 重读同一篇论文时，更新已有目录。

例如，标题为 *Example Paper* 的论文使用 `papers/Example Paper/Example Paper.pdf` 和 `papers/Example Paper/note.md`。此处仅说明命名方式，不创建示例条目。

## 源码归档

仅在用户明确要求时，将源码存入 `srcs/`。源码归档不是每次论文阅读的默认操作。添加源码时，使用含义清晰的子目录名，并保留已有的来源、版本及许可证信息。

## 论文写作积累本

`paper-writing-notebook.md` 仅收录用户提供或指定的内容，分开记录：

- 他人论文中的原句，以及可用的出处信息。
- 用户个人心得与认为可以拓展的内容。
- 助手分析或建议改写，如收录则单独标明。

不把用户的拓展想法归为原论文观点，也不默认原句所引文献能够支撑新增表述。

## 科研思考录

`research-reflections.md` 命名为“科研思考录”，记录用户提供的科研宏观理解与认识。整理时保留用户原意，区分用户观点与助手补充。

## 阅读与记录工作流

详细执行方式见 [SKILL.md](SKILL.md)。后续相关交流中，根据用户明确的方法调整和记录偏好，持续在 `shanhao` 分支维护；区分已确认约定与暂定默认方法。该文件是仓库内的工作流文档，保存到仓库本身不等同于在其他客户端安装。

## 初始化范围

本次仅建立仓库框架、空白总体文档和本 README，不导入已有论文、阅读笔记、源码、写作条目或科研思考。
