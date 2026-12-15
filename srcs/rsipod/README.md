# RSIPod 源码归档

- **官方仓库**：https://github.com/hao-ai-lab/rsipod
- **固定提交**：[`bbfa77d08343294adf5d811f9d605b9cedc4d06d`](https://github.com/hao-ai-lab/rsipod/tree/bbfa77d08343294adf5d811f9d605b9cedc4d06d)
- **归档日期**：2026-12-15。
- **许可证**：[Apache-2.0](LICENSE)，保留官方许可证原文；代码作者与版权归属见上游文件。
- **对应阅读笔记**：[RSIPod](../../papers/rsipod/note.md)。

## 归档内容

[rsipod-source.zip](rsipod-source.zip) 保存该提交下与实现、使用和验证相关的源码快照，解压后顶层目录为 `rsipod/`。共 **249 个文件**，包含 `core/`、`repos/`、`scripts/`、`template/`、`docs/`，以及上游 `README.md`、`pyproject.toml`、`LICENSE`、`CONTRIBUTING.md`、`SECURITY.md`。

这是必要源码与文档的选取归档，**不是整个上游 Git 仓库或完整发行包**；没有 Git 历史，未收录站点、宣传图片、客户端技能和根目录代理指令。保留入选文件的原始内容，不包含本次自行修改的上游实现，也未添加模型权重或数据集。

为避免把数百个上游文件混入阅读仓库，源码以 ZIP 保存；它是实际源码，不是仅指向外部仓库的链接。文件清单、每文件字节数和 SHA-256 见 [source-manifest.json](source-manifest.json)。

- 压缩包大小：`1247753` 字节。
- 压缩包 SHA-256：`02a9c050dacf472871f541e7dcd089997116ab2d17cf1a3bd5c3a4fbff37ab08`。

## 阅读代码的入口

下表路径均相对于压缩包中的 `rsipod/`；超链接固定到同一上游提交，便于直接浏览。

| 入口 | 关注内容 |
| --- | --- |
| [core/INTERFACE.md](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/core/INTERFACE.md) | 五个接口、结果保证范围和新进程验证 |
| [core/kernel/swap.py](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/core/kernel/swap.py) | 修改分析、活动对象定位、检查与应用 |
| [core/kernel/journal.py](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/core/kernel/journal.py) | 保存旧实现、受管理修改及逆序撤销 |
| [core/kernel/coordinator.py](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/core/kernel/coordinator.py) | 两阶段事务、统一执行间隙、超时处理 |
| [core/kernel/session.py](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/core/kernel/session.py) | 基准、已修改和不可信会话状态 |
| [core/kernel/jit.py](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/core/kernel/jit.py) | Triton 内核及依赖处理 |
| [core/kernel/witness.py](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/core/kernel/witness.py) | 实际执行与图捕获调用的区分 |
| [repos/vllm/adapter/host.py](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/repos/vllm/adapter/host.py) | vLLM 主循环中的批次排空、提交和回滚门控 |
| [repos/vllm/adapter/conformance_lab.py](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/repos/vllm/adapter/conformance_lab.py) | 补丁接口、检查、重置和新进程对照 |
| [core/rsipod/lab.py](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/core/rsipod/lab.py) | 通用 BaseLab 与适配器共用流程 |
| [template/adapter/lab.py](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/template/adapter/lab.py) | 新项目接入模板 |
| [core/conformance/README.md](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/core/conformance/README.md) | 重复性、热更新一致性、撤销和故障恢复验收 |

## 使用方式与核验范围

本次完成源码归档及内容校验，**没有安装该包或运行真实 GPU 实验**。博客发布时的能力与本快照中的扩展实现应区分。

推荐使用上游固定提交安装包，再在目标项目中维护独立适配层；本归档供阅读、追溯和离线参考。解压后可阅读代码、依照 `docs/quickstart.md` 准备环境，但 ZIP 不是含全部依赖的离线安装包；某些脚本还可能需要外部引擎、模型、GPU 或本归档未收录的上游资产。

迁移前先运行 CPU 示例，再对明确支持的修改范围验证“热更新后的新版本与重新启动的新版本一致”。不能把安装成功或 `proven=True` 当成已经完成项目适配或通过数值正确性验证。
