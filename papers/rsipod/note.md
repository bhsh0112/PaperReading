# RSIPod：Towards Live-Editable LLM Infra for RSI

- **材料类型**：Hao AI Lab 技术博客；本条按技术文章记录，不将其当作已确认发表的会议或期刊论文。
- **原文**：[博客](https://haoailab.com/blogs/rsipod/)；[已归档 HTML](<Towards Live-Editable LLM Infra for RSI.html>)。
- **官方源码**：[hao-ai-lab/rsipod](https://github.com/hao-ai-lab/rsipod)；[本仓库源码归档与来源说明](../../srcs/rsipod/README.md)。
- **源码核对版本**：`bbfa77d08343294adf5d811f9d605b9cedc4d06d`；整理日期：2026-12-15。
- **阅读范围**：博客、官方接口与快速开始、核心热更新代码、vLLM 适配与验证文档。本轮为阅读与源码分析，未运行真实 GPU 复现。当前开源代码的扩展能力与博客发布时的实现不应完全混为一谈。

> **一句话理解**：在反复“修改—测试”的过程中，根据修改影响的代码与状态，只更新、重建或重启必要部分，保留可安全复用的昂贵初始化结果，并用执行检查、撤销和恢复机制维持实验可信度。

## 1. 提出动机：反复冷启动拖慢代码自迭代

RSI（Recursive Self-Improvement，递归自我改进）的代码优化循环会反复提出补丁、运行测试、根据反馈继续修改。每次测试若都完整启动引擎，就会重复支付进程初始化、权重加载、GPU 内核准备和 CUDA Graph 捕获等成本。

即使只改一行局部计算或调度逻辑，也可能重新做大量与这次修改无关的准备工作。因此，瓶颈不一定是提出修改或实际计算太慢，而是**每次验证修改的周转时间过长**。博客关注的是降低这个系统开销，使固定时间预算能支持更多有效实验，不等于每个补丁都会提升模型能力。

这里的 wall-clock time 指从开始到结束实际流逝的时间，包括加载、编译、计算、等待与恢复等；不能只看 GPU 内核执行时间。

同时，完整重启还承担了清理旧状态的作用。省掉重启后，必须额外处理：进程仍持有旧函数、GPU 仍执行旧编译结果、多进程版本不一致、失败补丁的副作用，以及前后实验共享状态造成的污染。

## 2. 解决问题的思路：选择最小的安全更新范围

核心不是简单“永远不重启”，而是**按修改边界选择代价尽可能低的更新方式**。

| 修改影响 | 处理方式 | 可保留的准备工作 |
| --- | --- | --- |
| Python 函数或方法实现 | 原地替换活动函数的实现 | 兼容的模型对象、权重与其他运行状态 |
| Triton 内核 | 更新源码并使相关编译缓存失效，处理受影响调用者 | 无关内核与常驻权重 |
| CUDA Graph 内的计算路径 | 刷新或重新捕获受影响的图 | 无关执行图及兼容的常驻状态 |
| 缓冲区、运行器或资源布局 | 重建受影响资源 | 未受影响且仍兼容的部分 |
| 原生 C++/CUDA 算子 | 编译版本化动态库、重新绑定算子，必要时重建图 | 可兼容复用的权重和环境 |
| 启动逻辑、配置或不可恢复故障 | 拒绝直接替换，采用适用的恢复或重启路径 | 在恢复机制支持且安全时复用常驻资源 |

依据：[接口中的更新分组](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/core/INTERFACE.md)、[重启边界与机制](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/docs/mechanisms.md)。不同适配器支持范围不同，不能假定所有引擎具备表中全部能力。

**判断主要由 Python 源码中的程序规则、运行时检查和引擎适配实现，补丁字段与配置补充更新要求；底层关键决策不依赖大模型自由判断。** 大模型可以在上层负责提出补丁、调用接口和分析反馈；运行时负责按已实现的规则安装与验证。它不是能自动理解任意修改全部后果的通用程序分析器。

## 3. 实现的核心：热替换、受控切换与状态恢复

### 3.1 Python 代码怎样作用到活动进程

修改磁盘文件不会自动修改进程中已经加载的函数。`swap.py` 分析、准备新实现并定位活动对象；`journal.py` 的 `set_code()` 保存旧代码和相关属性，再设置函数的 `__code__`，按需更新默认参数。

其关键是**保留原函数对象，替换内部实现**，让原有引用在后续调用时使用新代码。模型权重是其他内存对象，若修改不影响权重或其布局，就不必重新加载。

更新不追溯改变已经执行的计算。提交前的 `validate()` 会检查目标身份及代码版本，并检查旧代码是否仍被运行栈或挂起帧持有；不满足安全条件时阻止提交。

源码：[swap.py](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/core/kernel/swap.py)、[journal.py](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/core/kernel/journal.py)。

### 3.2 为什么还要处理 GPU 内核与执行图

Python 函数换了，不代表 GPU 已经执行新实现：Triton 会使用已编译内核，CUDA Graph 可以直接重放捕获的 GPU 操作，绕过新的 Python 调用。

因此必须沿真实执行路径处理相关缓存、内核和图；对不支持直接更新的路径应拒绝或使用更大的重建边界。**“源码改了”“安装成功”“新代码实际执行”“结果正确”是四件不同的事。**

依据：[内核与执行图说明](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/docs/kernels-and-graphs.md)。

### 3.3 怎样防止切换到一半继续推理

事务分为准备与提交两阶段：先在旧实现仍可运行时准备补丁，再在统一执行间隙重新验证并提交。vLLM 适配器暂停新批次调度，等待已发出的批次计算完成，并在主循环中协调 engine core 和参与 worker；图重建也在相应间隙完成。

正常且参与者按时响应时，这用于避免同一步计算中不同参与者运行不同版本。超时、迟到提交或进程故障可能使结果无法确认；代码会记录不可信状态，vLLM 适配器另有等待未完成回滚的门控。**不能把正常路径的协调切换夸大为任意故障下的无条件原子性。**

源码：[coordinator.py](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/core/kernel/coordinator.py)、[vLLM host.py](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/repos/vllm/adapter/host.py)。

### 3.4 修改有问题时如何处理

| 故障阶段 | 处理原则 | 边界 |
| --- | --- | --- |
| 安装前发现不兼容 | 拒绝修改 | 只能覆盖已实现的检查 |
| 提交中途失败 | 撤销已执行的受管理修改 | 撤销失败则不能视为恢复完成 |
| 测试异常、超时、参与者失联 | 标记会话不可信，限制继续安装 | 需撤销、恢复或重新启动 |
| 正常返回但数值或语义错误 | 由正确性测试识别 | 执行见证本身不能判断算法正确 |
| CUDA 状态损坏或进程崩溃 | 使用适配的进程恢复路径 | 无法仅靠替换回旧函数解决 |

日志按逆序恢复受管理的修改，未完整撤销时会报告失败；`Session` 管理 `base / edited / poisoned` 状态，并在必要时要求进程恢复。

**撤销代码不等于撤销代码运行过后的全部副作用。** 如果补丁原地改写了权重或缓存，恢复旧函数不会自动恢复那些数值；外部文件等副作用同样需要单独处理。

源码：[journal.py](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/core/kernel/journal.py)、[session.py](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/core/kernel/session.py)。

### 3.5 怎样理解结果污染与验证

需要分别检查三种情况：

1. **一步内混合版本**：通过协调切换尽量避免；故障情况下需要停止信任结果并恢复。
2. **一个请求跨越两个版本**：批次间隙不等于所有请求完成。前半段由旧版本生成、后半段由新版本生成，或新版本读取旧 KV cache，都可能导致混合结果；是否可复用取决于计算语义与缓存兼容性。
3. **不同实验互相影响**：缓存、随机数状态、数据位置、请求队列或可变张量未恢复，会改变下一轮结果。需为项目明确实现状态重置。

当前核对的 vLLM `conformance_lab.py` 中，默认 `_reset_state_only()` 主要重置前缀缓存，不能据此声称所有状态均已恢复。这是该代码路径的范围，不代表整个框架无法扩展其他重置措施。

`witness` 区分真实执行与图捕获阶段调用。**`proven=True` 仅表示满足相应执行见证检查，不保证数值等价或任务正确。** 适配器记录输出哈希，也不自动等于已与基准比较。

迁移时最重要的验证是：相同代码、输入、规定初始状态与随机性条件下，**热更新的新版本与重新启动的新版本结果一致**；撤销并清理状态后再验证恢复基准。浮点非确定性存在时，需事先规定合理的比较方式和容差。

依据：[接口保证范围](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/core/INTERFACE.md)、[witness.py](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/core/kernel/witness.py)、[vLLM 适配器](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/repos/vllm/adapter/conformance_lab.py)。

## 4. 应用方式：作为依赖使用，为项目单独实现适配

### 4.1 开源包与使用入口

官方仓库可以从源码安装为 Python 包，要求 Python 3.11+；CPU 示例不需要实际 GPU，引擎示例需要另行准备相应依赖、模型和 GPU 环境。不要将源码安装路径写成已经确认存在的 PyPI 发布包。

```bash
git clone https://github.com/hao-ai-lab/rsipod.git
cd rsipod
git checkout bbfa77d08343294adf5d811f9d605b9cedc4d06d
pip install -e .
rsipod doctor
rsipod list
rsipod conformance toy
```

实际接入通过 `install`（安装补丁）、`check`（运行并检查）、`reset`（清理状态或恢复进程）、`uninstall`（撤销）、`status`（查看状态）组织；`fresh_check` 用于新进程对照。具体参数、支持边界以该版本接口和适配器为准。

依据：[Quick Start](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/docs/quickstart.md)、[打包配置](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/pyproject.toml)。

### 4.2 洁净迁移到其他 RSI 项目（讨论后的应用建议）

以下为根据机制与源码形成的应用建议，不是博客已经验证的任意项目迁移结果。

**推荐“安装并固定版本的通用包 + 项目独立适配层”**：保留原 RSI 决策循环，复用通用更新机制，在自己的适配层实现安全暂停点、状态重置、测试和恢复。不要直接复制 vLLM 的调度与 KV cache 逻辑到无关项目，也不要仅安装包就认为已完成接入。

实施顺序：

1. 测量初始化与实际实验各占多少时间；若主要耗时在训练，省掉启动的总收益可能有限。
2. 第一版只支持局部、易验证的修改；不支持或无法判断的修改沿用独立启动流程。
3. 逐项列出只读可复用状态、每轮必须恢复的状态，以及故障后必须丢弃的状态。
4. 实现适配器；官方模板建议继承 `BaseLab`，补充 `_start_engine()`、`_stop_engine()`、`_run_workload()`、`_reset_state()` 等入口，并补充新进程验证与故障注入。
5. 每个独立候选从明确的代码基准和实验状态开始；若累计已接受补丁，显式记录新基准。
6. 验证重复性、热更新与新进程一致性、撤销后恢复、故障处理及多轮稳定性，再比较完整周转耗时。

以自动驾驶候选轨迹评分为例，可以先保留固定模型权重和只读数据，只更新评分函数，清理旧评分及依赖缓存，并与新进程评分结果比较。修改网络结构、训练权重或仿真状态则需要更完整适配，不能直接假定可安全复用。

官方提供的适配与验收入口：[模板](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/template/adapter/lab.py)、[一致性测试说明](https://github.com/hao-ai-lab/rsipod/blob/bbfa77d08343294adf5d811f9d605b9cedc4d06d/core/conformance/README.md)。测试覆盖受支持路径，不构成对任意修改安全性的证明。

### 4.3 适用边界

最适合的是**重复初始化成本高、相邻实验修改局部、状态兼容性可以明确验证**的循环。收益受可复用程度、恢复频率及实际测试耗时影响，不应把博客中的加速倍数直接套用到其他项目。

RSI 是重要应用场景，但人工修改引擎也可使用这些机制；只修改提示词或 skill 文本时，复用常驻模型服务可能已经足够，不一定需要代码热更新。
