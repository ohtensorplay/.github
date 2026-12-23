<div align="center">

<img src="https://raw.githubusercontent.com/bluemoon-o2/TensorPlay/main/docs/images/tensorplay-lockup-dark.png" alt="TensorPlay" width="460" />

### Travel light. Reach the frontier.

An open full stack for the next era of AI.<br />
From core compute to training, RL, inference, and MegaHub — unified across 11 hardware families.

<br />

[Website](https://www.tensorplay.cn/) · [Docs](https://www.tensorplay.cn/docs/) · [Projects](https://www.tensorplay.cn/projects/) · [MegaHub](https://mega.tensorplay.cn/) · [Discord](https://discord.gg/u6T5e2kGJm)

</div>

---

## Five projects. One architecture.

From core engine to live deployment — each tool works on its own and shares one foundation.

| Project | Role | What it does |
| :--- | :--- | :--- |
| [**TensorPlay**](https://github.com/bluemoon-o2/TensorPlay) | Core engine | Unified compute and compiler core. One codebase across desktop GPUs, Apple silicon, clusters, and accelerators — with built-in support for LLMs, spiking networks, and quantum simulation. |
| [**megaTrain**](https://github.com/ohtensorplay/megatrain) | Model training | Unified LLM and multimodal training. One workflow for pretraining, fine-tuning, distillation, robotics, and computer-use models — scaling cleanly from one GPU to clusters. |
| [**MegaInfer**](https://github.com/ohtensorplay/megainfer) | Inference serving | High-throughput LLM and multimodal serving. Native support for Qwen3, Gemma 4, Inkling-2, and document parsing with drop-in OpenAI and Anthropic APIs — starting on a single consumer GPU. |
| [**megaRL**](https://github.com/ohtensorplay/megarl) | Reinforcement learning | Async RL across every environment. Decoupled rollouts and model updates keep every GPU busy — spanning reasoning, agents, robotics, computer use, and diffusion models. |
| [**MegaHub**](https://mega.tensorplay.cn/) | Open community | Models, datasets, and live Spaces. Publish open models, datasets, and interactive browser apps, or stream checkpoints directly into training and serving over `mega://`. |

---

## How it fits together

```
Model  →  Autograd  →  Compile  →  11 Backends
```

**Four focused layers.** Compute, autograd, compilation, and models sit on clean boundaries — clear to inspect and easy to extend.

| Layer | Focus | What it does |
| :--- | :--- | :--- |
| **P10** | Hardware | Drives 11 hardware families from one codebase — portable without rewrites. |
| **TPX** | Autograd | Clean gradient engine that keeps custom models and algorithms easy to write and debug. |
| **Stax** | Compiler | Turns scattered operations into faster, lower-memory execution automatically. |
| **NN** | Models | Modern LLM blocks built in, alongside spiking networks, quantum, and interpretability. |

**Hardware families:** CPU · NVIDIA CUDA · AMD ROCm · Apple MPS · Vulkan · MetaX · CoreX · Cambricon MLU · Ascend NPU · Moore Threads MUSA · Enflame GCU

**Extensions:** [megatensors](https://github.com/ohtensorplay/megatensors) (streaming model storage and loading) · [observability](https://github.com/ohtensorplay/tensorplay-observability) (live training and serving dashboards) · [TensorRT](https://github.com/ohtensorplay/tensorplay-tensorrt) (one-flag TensorRT acceleration)

---

## 中文简介

> **轻装上阵，直抵前沿。**
>
> 面向下一代 AI 的开放全栈。从底层引擎到训练、强化学习、推理与 MegaHub，一套架构贯通 11 类算力硬件。

**五个项目，一套架构。** 从核心引擎到模型发布，每个项目独立可用，底层共享同一套运行底座。

| 项目 | 定位 | 核心能力 |
| :--- | :--- | :--- |
| [**TensorPlay**](https://github.com/bluemoon-o2/TensorPlay) | 核心引擎 | 统一计算与编译核心。一份代码覆盖桌面显卡、Mac 芯片、云端集群与国产加速卡，原生支持大语言模型、脉冲神经网络与量子模拟。 |
| [**megaTrain**](https://github.com/ohtensorplay/megatrain) | 模型训练 | 大模型与多模态统一训练。一套配置覆盖预训练、微调、蒸馏、具身智能与电脑操作模型训练，显存占用更低，从单卡平滑扩展至集群。 |
| [**MegaInfer**](https://github.com/ohtensorplay/megainfer) | 推理服务 | 高吞吐大模型与多模态推理。原生支持 Qwen3、Gemma 4、Inkling-2 与文档解析模型，无缝兼容 OpenAI 与 Anthropic 接口，单张消费级显卡即可运行。 |
| [**megaRL**](https://github.com/ohtensorplay/megarl) | 强化学习 | 全场景异步强化学习。采样与模型更新异步并行，覆盖对话推理、智能体、具身控制、电脑操作与扩散模型。 |
| [**MegaHub**](https://mega.tensorplay.cn/) | 开放社区 | 模型、数据集与在线应用社区。一键发布开源模型、数据集与浏览器在线应用，通过 `mega://` 协议直接流式加载到训练与推理流程。 |

<div align="center">
<br />
<sub>Core repositories are open source under Apache 2.0. Read the docs, contribute, or publish your models and applications on MegaHub.</sub>
</div>
