---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: "zh"
---

{% raw %}
> 从 46 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [OpenBMB 推出 MiniCPM-o 开源多模态大模型项目](#item-tech-news-1) ⭐️ 8.0/10
2. [Unsloth：用于本地运行与训练大语言模型和扩散模型的开源 Python 库](#item-tech-news-2) ⭐️ 8.0/10
3. [NVIDIA 开源 SkillEvaluator：用于 AI 代理技能的多层级评估框架](#item-tech-news-3) ⭐️ 8.0/10
4. [nv-uefi-unlocker：基于 Rust 的开源 UEFI 预驱动 NVIDIA GPU 解锁工具](#item-tech-news-4) ⭐️ 7.0/10
5. [KeygraphHQ/shannon：用于 Web 应用与 API 的开源 AI 渗透测试工具](#item-tech-news-5) ⭐️ 7.0/10
6. [Google 开源漏洞扫描工具 OSV-Scanner](#item-tech-news-6) ⭐️ 7.0/10
7. [Firecrawl：面向 AI 智能体的开源网页抓取与知识基础设施工具](#item-tech-news-7) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenBMB 推出 MiniCPM-o 开源多模态大模型项目](https://github.com/OpenBMB/MiniCPM-o) ⭐️ 8.0/10

OpenBMB 开源了 MiniCPM-o 项目，这是一个聚焦于端到端视觉、音频与语言能力的开源多模态 AI 仓库。该模型具备边思考边行动、能看、能听、能说的高级交互特性，在 GitHub 日榜上获得单日 365 颗星、总计 28,362 颗星的关注。

github · OpenBMB · 1月1日 23:29

**「背景」** 多模态大模型旨在打破单一文本或图像的交互限制，使人工智能能够同时处理和理解来自视觉、听觉等多种感官的信息。

**标签**: `#artificial intelligence`, `#machine learning`, `#open source`, `#multimodal models`

---

<a id="item-tech-news-2"></a>
### [Unsloth：用于本地运行与训练大语言模型和扩散模型的开源 Python 库](https://github.com/unslothai/unsloth) ⭐️ 8.0/10

Unsloth 是一个开源 Python 库，支持在本地高效运行和训练大语言模型与扩散模型。该项目在 GitHub 上已获得超过 86,500 枚星标，并支持 GGUF、MLX、Qwen4、DeepSeek-V4.1、Gemma 4 以及 FLUX 等多种主流模型和格式。

github · unslothai · 1月1日 23:29

**「背景」** 在本地硬件上高效微调和运行大型语言模型与扩散模型通常需要消耗大量显存和计算资源，这催生了对专用优化和量化工具库的需求。

**「影响」** AI 开发者和研究人员可以利用 Unsloth 在本地资源受限的环境中更高效地训练和部署新一代大模型及扩散模型。

**标签**: `#artificial intelligence`, `#machine learning`, `#open source`, `#software engineering`

---

<a id="item-tech-news-3"></a>
### [NVIDIA 开源 SkillEvaluator：用于 AI 代理技能的多层级评估框架](https://github.com/NVIDIA/SkillEvaluator) ⭐️ 8.0/10

NVIDIA 推出了 SkillEvaluator，这是一个开源的多层级框架，用于评估 AI 代理的技能和插件。该项目提供安全扫描、质量门禁、兼容性检查、语义重叠检测、合成数据集生成以及实时代理评估，并内置了可复用的 CI 模板以便集成到任意代码库中。

github · NVIDIA · 1月1日 23:29

**「背景」** 随着 AI 代理越来越多地通过外部技能和插件来扩展功能，如何确保这些扩展的安全性、质量以及对代理行为的实际影响成为了开发中的关键挑战。

**标签**: `#artificial intelligence`, `#machine learning`, `#open source`, `#software engineering`, `#AI agents`

---

<a id="item-tech-news-4"></a>
### [nv-uefi-unlocker：基于 Rust 的开源 UEFI 预驱动 NVIDIA GPU 解锁工具](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

开发者 physicsdolphin 推出了名为 nv-uefi-unlocker 的开源 UEFI 预驱动 NVIDIA GPU 解锁工具，使用 Rust 编写并在 GitHub 上获得广泛关注。该工具通过 SEC2 清理器、FWSEC/WPR2、签名启动程序以及通用任意 PLM 攻击 falcgen 负载等技术实现，支持在 Windows、Linux 和 Hackintosh 等所有 EFI 引导系统上启用 Resizable BAR、TPC 和 GPC 调整等高级功能。目前该工具已在多数 RTX 20、30、40 系列以及 GTX 16 系列显卡上通过验证。

github · physicsdolphin · 1月1日 23:29

**「背景」** Resizable BAR（可调整大小的基址寄存器）是一项 PCIe 技术，允许 CPU 一次性访问整个 GPU 显存以提升游戏性能，而 TPC 和 GPC 则是 NVIDIA GPU 架构中的处理集群单元。通常这些底层功能的启用和修改受到显卡固件与驱动程序的严格限制，需要通过定制固件或底层引导修改来进行解锁。

**「影响」** 该工具允许用户在跨操作系统的 EFI 引导阶段直接对 NVIDIA 显卡进行底层修改，从而在不支持官方调整的硬件或系统组合上实现性能优化和高级功能配置。

**标签**: `#gpu`, `#uefi`, `#rust`, `#hardware`, `#open source`

---

<a id="item-tech-news-5"></a>
### [KeygraphHQ/shannon：用于 Web 应用与 API 的开源 AI 渗透测试工具](https://github.com/KeygraphHQ/shannon) ⭐️ 7.0/10

KeygraphHQ 推出了开源项目 Shannon，这是一个专为 Web 应用程序和 API 设计的 AI 渗透测试工具。该项目采用 TypeScript 编写，能够在代码发布到生产环境之前自动分析源代码、识别攻击向量并执行真实漏洞利用以验证安全性。目前该项目在 GitHub 上受到广泛关注，已获得超过 5.6 万颗星标。

github · KeygraphHQ · 1月1日 23:29

**「背景」** 传统的渗透测试和静态代码分析工具通常依赖预定义的规则或签名来查找漏洞，往往需要安全专家进行大量的手动验证。随着大语言模型技术的发展，将 AI 引入自动化代码审计与漏洞利用验证成为当前软件安全领域的新方向。

**标签**: `#artificial intelligence`, `#security`, `#open source`, `#software engineering`, `#web applications`

---

<a id="item-tech-news-6"></a>
### [Google 开源漏洞扫描工具 OSV-Scanner](https://github.com/google/osv-scanner) ⭐️ 7.0/10

Google 的 OSV-Scanner 是一款使用 Go 语言编写的漏洞扫描工具，旨在帮助开发团队保护软件依赖项的安全。该工具直接与 OSV.dev 数据库集成，可识别开源项目中的已知安全漏洞。目前该项目在 GitHub 上已获得超过 12,600 枚星标。

github · google · 1月1日 23:29

**「背景」** 随着软件供应链攻击的增多，针对第三方依赖项的安全扫描成为保障应用安全的重要环节。OSV.dev 是由 Google 维护的一个开源漏洞聚合数据库，旨在提供机器可读且准确的漏洞信息。

**「影响」** 开发团队可以将 OSV-Scanner 集成到开发工作流和 CI/CD 管道中，从而自动检测和防范由于第三方依赖引入的安全风险。

**标签**: `#security`, `#software-engineering`, `#open-source`, `#vulnerability-scanning`

---

<a id="item-tech-news-7"></a>
### [Firecrawl：面向 AI 智能体的开源网页抓取与知识基础设施工具](https://github.com/firecrawl/firecrawl) ⭐️ 6.0/10

开源项目 firecrawl/firecrawl 是一款旨在将网页数据转换为适合大语言模型和 AI 智能体使用的格式的工具。该项目使用 TypeScript 编写，当前在 GitHub 上拥有 228,304 总星标，并单日新增 912 枚星标。它致力于连接智能体与互联网，提供网页抓取和数据转换功能。

github · firecrawl · 1月1日 23:29

**「背景」** 随着大语言模型和 AI 智能体的普及，如何高效地从网页中提取结构化且易于模型处理的文本内容成为了开发中的常见需求。传统的网页抓取工具往往输出杂乱的 HTML，而专门面向 LLM 的转换工具能够将网页直接转化为整洁的 Markdown 格式。

**标签**: `#artificial intelligence`, `#open source`, `#web scraping`, `#typescript`, `#ai agents`

---
{% endraw %}
