![Second Me](https://github.com/mindverse/Second-Me/blob/master/images/cover.png)

<div align="center">
  
[![官网](https://img.shields.io/badge/Second_Me-官网-blue?style=flat-square&logo=homebridge)](https://www.secondme.io/)
[![AI原生记忆](https://img.shields.io/badge/AI原生记忆-arXiv-orange?style=flat-square&logo=academia)](https://arxiv.org/abs/2406.18312)
[![AI原生记忆 2.0](https://img.shields.io/badge/AI原生记忆_2.0-arXiv-red?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2503.08102)
[![Discord](https://img.shields.io/badge/聊天-Discord-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/GpWHQNUwrg)
[![Twitter](https://img.shields.io/badge/关注-@SecondMe_AI-1DA1F2?style=flat-square&logo=x&logoColor=white)](https://x.com/SecondMe_AI1)
[![Reddit](https://img.shields.io/badge/加入-Reddit-FF4500?style=flat-square&logo=reddit&logoColor=white)](https://www.reddit.com/r/SecondMeAI/)
[![查看FAQ](https://img.shields.io/badge/FAQ-GitBook-blue?style=flat-square)](https://secondme.gitbook.io/secondme/faq)

</div>


## 我们的愿景

像 OpenAI 这样的公司构建了威胁人类独立性的"超级 AI"。我们渴望个性化：能够放大而非抹消**你**的 AI。

我们正在用"**Second Me**"挑战这一现状：一个开源原型，让你打造属于自己的**AI 自我**——一个保存着你、传递你的上下文、为你的利益而奋斗的全新 AI 物种。

它**本地训练和托管**——你的数据，你掌控——同时又**全球连接**，在 AI 网络中扩展你的智能。不仅如此，它还是你的 AI 身份接口——一个连接你的 AI 与世界的大胆标准，激发 AI 自我之间的协作，构建真正原生的明日 AI 应用。

技术爱好者、AI 专业人士、领域专家，加入我们吧！Second Me 是你将心灵延伸到数字地平线的启动台。

## 主要功能

### **用 AI 原生记忆训练你的 AI 自我** ([论文](https://arxiv.org/abs/2503.08102))
今天就开始用你自己的记忆训练你的 Second Me！使用分层记忆建模 (HMM) 和 Me-对齐算法，你的 AI 自我会捕获你的身份，理解你的上下文，并真实地反映你。

 <p align="center">
  <img src="https://github.com/user-attachments/assets/a84c6135-26dc-4413-82aa-f4a373c0ff89" width="94%" />
</p>


### **在 Second Me 网络中扩展你的智能**
从你的笔记本电脑将你的 AI 自我发射到我们的去中心化网络中——任何人或任何应用都可以在你的许可下连接，将你的上下文作为你的数字身份分享。

<p align="center">
  <img src="https://github.com/user-attachments/assets/9a74a3f4-d8fd-41c1-8f24-534ed94c842a" width="94%" />
</p>


### 用 Second Me 构建明日应用
**角色扮演**：你的 AI 自我切换角色，在不同场景中代表你。  
**AI 空间**：与其他 Second Mes 协作，激发创意或解决问题。

<p align="center">
  <img src="https://github.com/user-attachments/assets/bc6125c1-c84f-4ecc-b620-8932cc408094" width="94%" />
</p>

### 100% **隐私和控制**
与传统的中心化 AI 系统不同，Second Me 确保你的信息和智能完全保持本地化和私密性。



## 开始使用并与我们保持联系
给我们点星并加入我们，你将及时收到来自 GitHub 的所有版本通知！


 <p align="center">
  <img src="https://github.com/user-attachments/assets/5c14d956-f931-4c25-b0b3-3c2c96cd7581" width="94%" />
</p>


## 快速开始

### 📊 模型大小与内存参考指南

*注意：表中的"B"代表"十亿参数模型"。显示的数据仅为示例；实际支持的模型大小可能因系统优化、部署环境和其他硬件/软件条件而有所不同。*

| 内存 (GB) | Docker 部署 (Windows/Linux) | Docker 部署 (Mac) | 集成设置 (Windows/Linux) | 集成设置 (Mac) |
|--------------|-----------------------------|-------------------|--------------------------|----------------|
| 8            | ~0.8B（示例）                | ~0.4B（示例）       | ~1.0B（示例）              | ~0.6B（示例）    |
| 16           | 1.5B（示例）                 | 0.5B（示例）        | ~2.0B（示例）              | ~0.8B（示例）    |
| 32           | ~2.8B（示例）                | ~1.2B（示例）       | ~3.5B（示例）              | ~1.5B（示例）    |

> **注意**：0.5B 以下的模型可能无法为复杂任务提供令人满意的性能。我们正在持续改善跨平台支持 - 如遇到不同操作系统上的反馈或兼容性问题，请[提交 issue](https://github.com/mindverse/Second-Me/issues/new)。

> **MLX 加速**：Mac M 系列用户可以使用 [MLX](https://github.com/mindverse/Second-Me/tree/master/lpm_kernel/L2/mlx_training) 运行更大的模型（仅限命令行）。

### ⚡ 仅需 3 步即可运行你的 Second Me：

```bash
# 1. 克隆仓库
git clone https://github.com/mindverse/Second-Me.git
cd Second-Me
# 2. 启动 Docker 容器
make docker-up
# 3. 访问 Web 界面
# 打开浏览器访问：http://localhost:3000
```

👉 详细说明——包括集成（非 Docker）设置、模型选择、内存要求和平台特定提示，请查看完整的 [GitBook 部署指南](https://secondme.gitbook.io/secondme/guides/deployment)。

❓ 对设置、模型或任何故障排除有疑问？[查看我们的 FAQ](https://secondme.gitbook.io/secondme/faq)。

## 教程和用例
🛠️ 随时参考[用户教程](https://secondme.gitbook.io/secondme/getting-started)来构建你的 Second Me。

💡 查看以下链接，了解 Second Me 在现实场景中的应用：
- [Felix AMA（角色扮演应用）](https://app.secondme.io/example/ama)
- [15天欧洲城市行程头脑风暴（网络应用）](https://app.secondme.io/example/brainstorming)
- [快速约会配对破冰（网络应用）](https://app.secondme.io/example/Icebreaker)


## 下一步计划：2025年5月

Second Me 继续发展为 AI 的开源身份基础设施。以下是 5 月的计划：

- 🗂️ **版本控制**：更智能的记忆和身份状态版本管理  
- 🧠 **持续训练管线**：让你的 AI 自我持续进化，基于新的记忆输入进行持续更新。
- ⚙️ **性能和稳定性改进**：在推理能力、模型对齐和基础模型升级方面进行全面增强
- ☁️ **云解决方案**：探索基于云的模型训练（微调）和模型部署解决方案，减轻用户本地机器的硬件负担。

## 贡献

我们希望你能帮助塑造未来——无论是修复错误、构建新功能还是改进文档。

- 📘 查看我们的[贡献指南](./CONTRIBUTING.md)开始参与  
- 💻 在 [GitHub](https://github.com/mindverse/Second-Me) 上提交想法、问题或 PR  
- 💬 在我们的 [Discord](https://discord.gg/GpWHQNUwrg) 中加入对话并保持更新——这里是社区的聚集地


## 贡献者

我们想要感谢所有为 Second Me 做出贡献的人！如果你有兴趣为智能上传的未来做出贡献，无论是通过代码、文档还是想法，请随时向我们的仓库提交拉取请求：[Second-Me](https://github.com/Mindverse/Second-Me)。


<a href="https://github.com/mindverse/Second-Me/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=mindverse/Second-Me" />
</a>

由 [contrib.rocks](https://contrib.rocks) 制作。

## 致谢

这项工作利用了开源社区的力量。

在数据合成方面，我们使用了微软的 [GraphRAG](https://github.com/microsoft/graphrag)。

在模型部署方面，我们使用了 [llama.cpp](https://github.com/ggml-org/llama.cpp)，它提供了高效的推理能力。

我们的基础模型主要来自 [Qwen2.5](https://huggingface.co/Qwen) 系列。

我们还要向所有体验过 Second Me 的用户表示诚挚的感谢。我们认识到整个管线还有很大的优化空间，我们完全致力于迭代改进，确保每个人都能在本地享受到最佳体验。

## 许可证

Second Me 是根据 Apache 许可证 2.0 授权的开源软件。详情请参阅 [LICENSE](LICENSE) 文件。

[license]: ./LICENSE

## Star 历史

<a href="https://www.star-history.com/#mindverse/Second-Me&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=mindverse/Second-Me&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=mindverse/Second-Me&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=mindverse/Second-Me&type=Date" />
 </picture>
</a>
