---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: "zh"
---

{% raw %}
> 从 46 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [ChatGPT 桌面端在关闭隐私设置时仍会上传本地代码](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenBMB 开源 MiniCPM-o 5.5：支持全双工语音视觉与工具调用的 35B 模型](#item-tech-news-2) ⭐️ 8.0/10
3. [KeygraphHQ/shannon：用于 Web 应用与 API 的开源 AI 渗透测试代理](#item-tech-news-3) ⭐️ 7.0/10
4. [opendatalab/MinerU 开源文档转换工具](#item-tech-news-4) ⭐️ 7.0/10
5. [shinyobjectz/raea：支持本地 GPU 渲染的开源 TypeScript AI 媒体生成引擎](#item-tech-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [ChatGPT 桌面端在关闭隐私设置时仍会上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

ChatGPT 桌面端存在一个漏洞，导致其在用户关闭训练与分析设置的情况下，仍会将本地代码更改以及未被 \`.gitignore\` 排除的未跟踪文件（如 \`.env.local\` 等敏感文件）上传至服务器。官方对此进行了回应，确认该漏洞于 6 月份的 Codex 应用版本中引入，且由于服务器端对训练设置进行了限制，上传的数据未用于模型训练。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** 许多现代 AI 编码助手和桌面客户端通常会集成对本地开发环境的访问权限，以便读取代码库并提供上下文支持。同时，此类应用程序通常提供隐私开关，允许用户选择退出数据收集与模型训练。

**「影响」** 使用受影响的 ChatGPT 桌面端开发人员面临本地敏感凭据和未跟踪文件被意外传输的风险。受影响用户应检查其隐私与数据暴露情况，并关注官方修复补丁。

**「社区讨论」** 评论者指出，此次上传不仅包含代码更改，还涉及未经过文件名过滤或机密脱敏的未跟踪文件（如 \`.env.local\`），这引发了对桌面端应用安全性的强烈担忧。部分用户还注意到，类似的问题多发于大型桌面客户端，而命令行（CLI）编码代理则较少受到此类困扰。

**标签**: `#artificial intelligence`, `#privacy`, `#security`, `#software engineering`, `#developer tools`

---

<a id="item-tech-news-2"></a>
### [OpenBMB 开源 MiniCPM-o 5.5：支持全双工语音视觉与工具调用的 35B 模型](https://bsky.app/profile/mao-sere.bsky.social/post/3n5x2i3ia3k2r) ⭐️ 8.0/10

OpenBMB 于 2024 年 12 月 29 日在其 API 发布六天后，正式开源了 MiniCPM-o 5.5 的模型权重与代码，并采用 Apache-2.0 许可证。该模型是一个 35B-A3B 的混合专家（MoE）全双工多模态智能体，支持在单一连续流中同时进行听、看、说、推理和调用工具，并具备对话中途打断响应的能力。

bluesky · 萌音 · 12月31日 06:26

**「背景」** MiniCPM-o 是 OpenBMB 团队推出的系列端侧多模态模型，旨在将语音、视觉和语言处理能力融合进统一的架构中。此前的大多数多模态模型在实时交互和流式双向对话方面存在延迟或模态割裂的问题。

**「影响」** 开发者和研究人员现在可以自由下载并部署这一 35B 全双工多模态智能体，构建具备实时语音打断、视觉输入及工具调用能力的本地化 AI 应用。

**标签**: `#artificial intelligence`, `#open source`, `#machine learning`, `#multimodal models`

---

<a id="item-tech-news-3"></a>
### [KeygraphHQ/shannon：用于 Web 应用与 API 的开源 AI 渗透测试代理](https://github.com/KeygraphHQ/shannon) ⭐️ 7.0/10

KeygraphHQ/shannon 是一个采用 TypeScript 编写的开源 AI 渗透测试代理项目，在 GitHub 日榜上备受关注并已获得超过 5.5 万枚星标。该工具能够分析目标软件的源代码、识别潜在攻击向量，并在代码进入生产环境之前执行真实的漏洞利用来验证安全性。

github · KeygraphHQ · 12月31日 23:29

**「背景」** 传统的软件安全测试通常依赖静态代码分析工具或人工渗透测试，前者容易产生误报，后者则受限于专家资源和时间成本。近年来，大语言模型与自动化代理技术的结合推动了安全工具向自主分析和真实攻击验证方向发展。

**标签**: `#artificial intelligence`, `#software security`, `#penetration testing`, `#typescript`, `#open source`

---

<a id="item-tech-news-4"></a>
### [opendatalab/MinerU 开源文档转换工具](https://github.com/opendatalab/MinerU) ⭐️ 7.0/10

opendatalab/MinerU 是一个热门的开源 Python 仓库，能够将 PDF 和 Office 等复杂文档转换为结构化的 Markdown 与 JSON 格式，以适配大语言模型和智能体工作流。截至目前，该项目的 GitHub Star 数已突破 90,000 大关。

github · opendatalab · 12月31日 23:29

**「背景」** 在大语言模型和智能体应用开发中，如何高质量地从复杂的非结构化文档中提取文本和布局信息一直是一个关键的预处理瓶颈。

**「影响」** 开发者和数据工程师可以利用该工具简化文档解析流程，从而提升面向大语言模型的私有数据准备效率。

**标签**: `#artificial intelligence`, `#open source`, `#natural language processing`, `#python`, `#data engineering`

---

<a id="item-tech-news-5"></a>
### [shinyobjectz/raea：支持本地 GPU 渲染的开源 TypeScript AI 媒体生成引擎](https://github.com/shinyobjectz/raea) ⭐️ 7.0/10

开源项目 shinyobjectz/raea 推出了一款名为 Render Anything Engine 的 TypeScript 渲染引擎，允许用户通过 AI 在本地 GPU 上生成视频、动态图形、3D 内容和游戏。该项目结合了 Solid 与 Three.js 技术栈，目前已在 GitHub 上获得超过 9,500 枚星标，并支持 macOS、Linux 和 Windows 操作系统。

github · shinyobjectz · 12月31日 23:29

**「背景」** 传统的 AI 多媒体生成通常依赖云端服务器进行大规模处理，而现代 Web 图艺库和前端框架的发展使得在本地硬件上直接渲染复杂图形成为可能。

**「影响」** 开发者和 AI 从业者现在可以利用本地硬件直接运行该引擎，探索将生成式 AI 与前端三维及动态图形渲染相结合的新工作流。

**标签**: `#artificial intelligence`, `#typescript`, `#three.js`, `#graphics rendering`, `#open source`

---
{% endraw %}
