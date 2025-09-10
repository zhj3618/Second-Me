![Second Me](https://github.com/mindverse/Second-Me/blob/master/images/cover.png)

<div align="center">
  
[![Homepage](https://img.shields.io/badge/Second_Me-Homepage-blue?style=flat-square&logo=homebridge)](https://www.secondme.io/)
[![AI-native Memory](https://img.shields.io/badge/AI--native_Memory-arXiv-orange?style=flat-square&logo=academia)](https://arxiv.org/abs/2406.18312)
[![AI-native Memory 2.0](https://img.shields.io/badge/AI--native_Memory_2.0-arXiv-red?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2503.08102)
[![Discord](https://img.shields.io/badge/Chat-Discord-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/GpWHQNUwrg)
[![Twitter](https://img.shields.io/badge/Follow-@SecondMe_AI-1DA1F2?style=flat-square&logo=x&logoColor=white)](https://x.com/SecondMe_AI1)
[![Reddit](https://img.shields.io/badge/Join-Reddit-FF4500?style=flat-square&logo=reddit&logoColor=white)](https://www.reddit.com/r/SecondMeAI/)
[![查看常见问题](https://img.shields.io/badge/FAQ-GitBook-blue?style=flat-square)](https://secondme.gitbook.io/secondme/faq)

</div>


> 语言/Languages: [English](README.md) | [日本語](README_ja.md) | 简体中文

## 我们的愿景

像 OpenAI 这样的公司构建了威胁人类独立性的“超级 AI”。而我们渴望的是个体性：一种能强化而非抹去“你”的 AI。

我们用「**Second Me**」来挑战这一点：一个开源原型，让你打造属于自己的**AI 分身**——一种新的 AI 物种，保存你的自我、传递你的语境、捍卫你的利益。

它**在本地训练与部署**——数据归你控制；同时又能**全球互联**，将你的智能扩展到一个 AI 网络之上。更重要的是，它是你的 AI 身份接口：将你的 AI 与世界相连，促进 AI 分身之间的协作，推动构建真正原生于 AI 时代的应用。

技术爱好者、AI 从业者、各领域专家，加入我们吧！Second Me 是你将思维延展至数字地平线的跳板。

## 核心特性

### 使用 **AI-Native Memory** 训练你的 AI 分身（[论文](https://arxiv.org/abs/2503.08102)）
从今天开始，用你的记忆训练你的 Second Me！借助分层记忆建模（HMM）与 Me-Alignment 算法，你的 AI 分身将捕捉你的身份、理解你的语境，并真实地反映“你”。

<p align="center">
  <img src="https://github.com/user-attachments/assets/a84c6135-26dc-4413-82aa-f4a373c0ff89" width="94%" />
</p>


### 在 Second Me 网络上**扩展你的智能**
将你的 AI 分身从本地一键发布到我们的去中心化网络——在你的许可下，任何人或应用都可连接，并以你的数字身份共享你的语境。

<p align="center">
  <img src="https://github.com/user-attachments/assets/9a74a3f4-d8fd-41c1-8f24-534ed94c842a" width="94%" />
</p>


### 用 Second Me 构建明日应用
**角色扮演（Roleplay）**：你的 AI 分身可在不同场景切换人格来代表你。  
**AI 空间（AI Space）**：与其他 Second Me 协作，激发创意或解决问题。

<p align="center">
  <img src="https://github.com/user-attachments/assets/bc6125c1-c84f-4ecc-b620-8932cc408094" width="94%" />
</p>

### 100% **隐私与控制**
不同于传统的中心化 AI 系统，Second Me 确保你的信息与智能留在本地并完全私密。


## 开始使用与关注我们
Star 并加入项目，你将第一时间收到 GitHub 的新版本通知！

<p align="center">
  <img src="https://github.com/user-attachments/assets/5c14d956-f931-4c25-b0b3-3c2c96cd7581" width="94%" />
</p>


## 快速开始

### 📊 显存与模型大小（参考）

说明：“B”表示“十亿参数模型”。下表为示例数据；实际可支持的模型规模取决于系统优化、部署环境以及软硬件条件。

| 显存 (GB) | Docker 部署 (Windows/Linux) | Docker 部署 (Mac) | 一体化部署 (Windows/Linux) | 一体化部署 (Mac) |
|-----------|------------------------------|-------------------|-----------------------------|------------------|
| 8         | ~0.8B（示例）                 | ~0.4B（示例）       | ~1.0B（示例）               | ~0.6B（示例）     |
| 16        | 1.5B（示例）                  | 0.5B（示例）        | ~2.0B（示例）               | ~0.8B（示例）     |
| 32        | ~2.8B（示例）                 | ~1.2B（示例）       | ~3.5B（示例）               | ~1.5B（示例）     |

> 注意：低于 0.5B 的模型在复杂任务上可能效果不佳。我们持续改进跨平台支持——若有兼容性问题，欢迎[提交 Issue](https://github.com/mindverse/Second-Me/issues/new)。

> MLX 加速：Mac M 系列用户可使用 [MLX](https://github.com/mindverse/Second-Me/tree/master/lpm_kernel/L2/mlx_training) 运行更大模型（仅命令行）。

### ⚡ 三步跑起来你的 Second Me

```bash
# 1. 克隆仓库
git clone https://github.com/mindverse/Second-Me.git
cd Second-Me
# 2. 启动 Docker 容器
make docker-up
# 3. 访问 Web 界面
# 打开浏览器访问: http://localhost:3000
```

👉 需要更详细的说明（包括非 Docker 的一体化部署、模型选择、显存需求、平台提示）请查看完整的 [GitBook 部署指南](https://secondme.gitbook.io/secondme/guides/deployment)。

❓ 安装、模型或故障排查问题？请查看[常见问题](https://secondme.gitbook.io/secondme/faq)。

## 教程与用例
🛠️ 参照[使用教程](https://secondme.gitbook.io/secondme/getting-started)构建你的 Second Me。

💡 下面这些链接展示了 Second Me 在真实场景中的使用方式：
- [Felix AMA（角色扮演应用）](https://app.secondme.io/example/ama)
- [头脑风暴 15 天欧洲城市行程（网络应用）](https://app.secondme.io/example/brainstorming)
- [快速约会破冰（网络应用）](https://app.secondme.io/example/Icebreaker)


## 接下来要做的事：2025 年 5 月

Second Me 正在持续演进，成为 AI 的开源身份基础设施。以下是 5 月的重点：

- 🗂️ **版本控制**：更智能的记忆与身份状态版本管理  
- 🧠 **持续训练流水线**：基于新增记忆的不断更新，让你的 AI 分身持续进化
- ⚙️ **性能与稳定性优化**：在推理能力、对齐能力与基础模型上持续增强
- ☁️ **云端方案**：探索云端训练（微调）与部署，降低本地硬件负担

## 参与贡献

我们期待你来共建未来——无论是修 Bug、加特性还是完善文档。

- 📘 参见[贡献指南](./CONTRIBUTING.md)开启你的首次贡献  
- 💻 在 [GitHub](https://github.com/mindverse/Second-Me) 提交想法、Issue 或 PR  
- 💬 加入我们的 [Discord](https://discord.gg/GpWHQNUwrg) 获取最新进展与社区交流


## 贡献者

感谢所有为 Second Me 贡献的朋友！如果你也愿意为“智能上传”的未来贡献代码、文档或想法，欢迎向我们的仓库提交 PR：[Second-Me](https://github.com/Mindverse/Second-Me)。

<a href="https://github.com/mindverse/Second-Me/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=mindverse/Second-Me" />
</a>

基于 [contrib.rocks](https://contrib.rocks) 制作。

## 致谢

本项目离不开开源社区的力量。

数据合成使用了微软的 [GraphRAG](https://github.com/microsoft/graphrag)。

模型部署使用了 [llama.cpp](https://github.com/ggml-org/llama.cpp)，提供高效推理能力。

我们的基础模型主要来自 [Qwen2.5](https://huggingface.co/Qwen) 系列。

我们也由衷感谢所有体验过 Second Me 的用户。我们清楚地认识到整个链路仍有很大优化空间，并将持续迭代，力求让每个人都能在本地拥有更好的使用体验。

## 许可证

Second Me 以 Apache License 2.0 开源。详见 [LICENSE](LICENSE) 文件。

[license]: ./LICENSE

## Star 历史

<a href="https://www.star-history.com/#mindverse/Second-Me&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=mindverse/Second-Me&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=mindverse/Second-Me&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=mindverse/Second-Me&type=Date" />
 </picture>
</a>

