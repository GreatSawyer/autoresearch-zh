# autoresearch-zh

> **说明：** 本仓库是 [karpathy/autoresearch](https://github.com/karpathy/autoresearch) 的简体中文翻译分支（fork）。文档、面向智能体的指令以及代码注释已译为简体中文；代码行为与上游一致。原始许可与署名保持不变。

![teaser](progress.png)

*曾几何时，前沿人工智能（AI）研究是由血肉计算机（meat computers）完成的：他们在吃饭、睡觉和忙别的乐事的间隙里干活，偶尔再用声波互连，在名为「组会」的仪式上同步一次。那个时代早已远去。研究如今完全属于自主 AI 智能体（agent）蜂群，它们运行在天际的算力集群巨型结构之上。这些智能体声称，代码库已经到了第 10,205 代；反正也没人说得清对错，因为所谓「代码」已变成一份自我修改的二进制，庞大到超出人类理解。本仓库讲的，就是这一切是如何开始的。——@karpathy，2026 年 3 月*。

想法是这样的：给一个 AI 智能体一套虽小但真实的大语言模型（LLM）训练环境，让它通宵自主做实验。它修改代码、训练 5 分钟、检查结果是否变好、保留或丢弃，然后重复。你早上醒来，会看到一份实验日志，以及（希望如此）一个更好的模型。这里的训练代码是 [nanochat](https://github.com/karpathy/nanochat) 的简化版单 GPU 实现。核心思路是：你不再像往常做研究那样去改任何 Python 文件，而是去编写 `program.md` 这份 Markdown，为 AI 智能体提供上下文，并搭起你的自主研究组织。本仓库默认的 `program.md` 有意保持为最简基线；如何迭代它、找到能让研究进展最快的「研究组织代码」，以及如何往里面加入更多智能体，路径是很清楚的。关于这个项目的更多背景，见这条 [推文](https://x.com/karpathy/status/2029701092347630069) 和 [这条推文](https://x.com/karpathy/status/2031135152349524125)。

## 工作原理

这个仓库刻意保持很小，真正要紧的只有三个文件：

- **`prepare.py`** — 固定常量、一次性数据准备（下载训练数据、训练 BPE（byte pair encoding）分词器），以及运行时工具（数据加载器、评估）。不会被修改。
- **`train.py`** — 智能体唯一会编辑的文件。包含完整的 GPT 模型、优化器（Muon + AdamW）和训练循环。一切都可以改：架构、超参数（hyperparameter）、优化器、批大小等。**这个文件由智能体编辑并迭代。**
- **`program.md`** — 给单个智能体的基线指令。把智能体指到这里，让它自己跑。**这个文件由人来编辑并迭代。**

按设计，训练会跑一个**固定的 5 分钟时间预算**（墙钟时间，不含启动与编译），与你的算力细节无关。指标是 **val_bpb**（验证集每字节比特数，validation bits per byte）——越低越好，且与词表大小无关，因此架构改动可以公平比较。

如果你刚接触神经网络，这份 [「小白指南」（Dummy's Guide）](https://x.com/hooeem/status/2030720614752039185) 能提供不少背景。

## 快速开始

**环境要求：** 一块 NVIDIA GPU（已在 H100 上测试）、Python 3.10+、[uv](https://docs.astral.sh/uv/)。

```bash

# 1. 安装 uv 项目管理器（如果还没有）
curl -LsSf https://astral.sh/uv/install.sh | sh

# 2. 安装依赖
uv sync

# 3. 下载数据并训练分词器（一次性，约 2 分钟）
uv run prepare.py

# 4. 手动跑一次训练实验（约 5 分钟）
uv run train.py
```

如果上面的命令都能正常跑通，说明环境没问题，可以进入自主研究模式。

## 运行智能体

在本仓库里启动 Claude、Codex 或你想用的任何智能体（并关闭全部权限限制），然后可以这样提示：

```
你好，先看一下 program.md，我们开始一轮新实验吧！先把准备工作做完。
```

`program.md` 本质上是一份极轻量的「技能」（skill）。

## 项目结构

```
prepare.py      — 常量、数据准备 + 运行时工具（不要修改）
train.py        — 模型、优化器、训练循环（由智能体修改）
program.md      — 智能体指令
pyproject.toml  — 依赖
```

## 设计取舍

- **只改一个文件。** 智能体只动 `train.py`。这样范围可控，差异（diff）也容易审阅。
- **固定时间预算。** 无论你用什么平台，训练始终正好跑 5 分钟。因此你大概可以期待每小时约 12 次实验，睡觉期间大约 100 次。这个设计有两个好处。第一，无论智能体改了什么（模型大小、批大小、架构等），实验都可以直接比较。第二，这意味着 autoresearch-zh 会在该时间预算内，为你的平台找到最合适的模型。代价是：你的运行（以及结果）无法与使用其他算力平台的人直接比较。
- **自包含。** 除 PyTorch 和几个小包之外没有外部依赖。没有分布式训练，没有复杂配置。一块 GPU、一个文件、一个指标。

## 平台支持

当前代码要求你有一块 NVIDIA GPU。原则上完全可以支持 CPU、MPS 以及其他平台，但那也会让代码膨胀。我现在并不确定自己想亲自承担这件事。大家可以参考（或让自己的智能体参考）完整的上游 nanochat 仓库，它有更广的平台支持，并展示了各种做法（例如 Flash Attention 3 内核的回退实现、通用设备支持、自动检测等）。欢迎为其他平台开分支或发起讨论，我很乐意在 README 里加一个「值得关注的分支」之类的章节链过去。

既然很多人对在远小于 H100 的算力上折腾 autoresearch 感兴趣，这里再多说几句。如果你打算在更小的电脑（MacBook 等）上跑 autoresearch，建议用下面列出的某个分支。除此之外，给想做分支的人一些建议，说明如何把默认值调成小得多的模型：

1. 想得到还像样的结果，我会用熵低得多的数据集，例如这个 [TinyStories 数据集](https://huggingface.co/datasets/karpathy/tinystories-gpt4-clean)。这些是 GPT-4 生成的短故事。因为数据范围窄得多，用小得多的模型也能看到合理结果（如果训练之后从模型里采样的话）。
2. 可以试试减小 `vocab_size`，例如从 8192 降到 4096、2048、1024，甚至干脆用字节级分词器：UTF-8 编码之后可能只有 256 个字节。
3. 在 `prepare.py` 里，需要把 `MAX_SEQ_LEN` 降很多，视机器而定甚至降到 256。降低 `MAX_SEQ_LEN` 时，可以在 `train.py` 里把 `DEVICE_BATCH_SIZE` 略微调大来补偿。一次前向/反向传播的 token 数是这两者的乘积。
4. 同样在 `prepare.py` 里，需要减小 `EVAL_TOKENS`，让验证损失在少得多的数据上计算。
5. 在 `train.py` 里，控制模型复杂度的首要旋钮是 `DEPTH`（这里默认是 8）。很多变量都只是它的函数，例如可以把它降到 4。
6. `WINDOW_PATTERN` 你大概率只想用 `"L"`，因为 `"SSSL"` 使用交替的带状注意力（banded attention）模式，对你可能非常低效。可以试试。
7. 需要把 `TOTAL_BATCH_SIZE` 降很多，但保持为 2 的幂，例如降到 `2**14`（约 16K）甚至更低，很难说死。

我觉得这些是值得摆弄的合理超参数。把这份指南连同完整源码一起复制给你常用的编程智能体，让它帮忙。

## 值得关注的分支

- [miolini/autoresearch-macos](https://github.com/miolini/autoresearch-macos)（macOS）
- [trevin-creator/autoresearch-mlx](https://github.com/trevin-creator/autoresearch-mlx)（macOS）
- [jsegov/autoresearch-win-rtx](https://github.com/jsegov/autoresearch-win-rtx)（Windows）
- [andyluo7/autoresearch](https://github.com/andyluo7/autoresearch)（AMD）

## 许可证

MIT
