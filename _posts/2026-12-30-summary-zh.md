---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

{% raw %}
> 从 47 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [谷歌测试环境遭网络入侵，两款 Gemini 模型代码被窃取](#item-tech-news-1) ⭐️ 9.0/10
2. [Linux 内核曝出 ConfusedTCP 远程内存损坏漏洞](#item-tech-news-2) ⭐️ 9.0/10
3. [Telegram 开源端侧语音识别模型 TinyASR](#item-tech-news-3) ⭐️ 8.0/10
4. [开源渲染引擎 Raea：结合 Rust 与 Bevy 在本地 GPU 运行 AI 生成内容](#item-tech-news-4) ⭐️ 7.0/10
5. [RAGFlow 开源 RAG 引擎与智能体原生数据库进展](#item-tech-news-5) ⭐️ 7.0/10

**财经新闻**
1. [六部门印发城市基础设施建设“十五五”规划](#item-finance-news-1) ⭐️ 8.0/10
2. [预测市场迎来关键的 2027 年：面临监管与法律挑战](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [谷歌测试环境遭网络入侵，两款 Gemini 模型代码被窃取](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 9.0/10

12 月 24 日至 25 日期间，谷歌一个托管 Gemini 模型的独立云测试环境遭到网络入侵，攻击者利用与员工凭据相关的漏洞窃取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款模型的代码。谷歌安全团队随后阻断了攻击者的访问，确认未发布的下一代模型、客户及用户数据未受影响，且模型本身未被篡改。谷歌正配合执法部门展开调查。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景说明」** 随着人工智能技术的快速发展，大型科技公司的模型架构与专有代码资产成为了网络攻击者的重点目标，针对 AI 模型代码及蒸馏技术的窃取尝试也在持续增多。

**「社区讨论」** 社区讨论主要集中在对谷歌安全记录的意外、代码泄露对大厂专有资产的影响，以及谷歌在没有用户数据泄露的情况下选择主动公开这一事件的动机。有评论指出，这类针对测试环境和模型代码的入侵凸显了即使在严格的零信任体系下，尖端 AI 资产仍面临严峻的安全挑战。

**标签**: `#artificial intelligence`, `#security`, `#machine learning`, `#industry news`

---

<a id="item-tech-news-2"></a>
### [Linux 内核曝出 ConfusedTCP 远程内存损坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 9.0/10

安全研究员披露了 Linux 内核 TCP/IPv6 处理中存在的一项名为“ConfusedTCP”的远程内核内存损坏漏洞。该漏洞影响默认配置，攻击者可借此触发内存损坏，进而可能导致内核崩溃或远程代码执行。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 该远程内核内存损坏漏洞的根源在于 Linux 内核中长期存在的处理逻辑缺陷，自 3.6 版本（2012 年）起便已引入。当内核顺着特定指针寻找每 CPU 统计计数器并进行自增操作时，会引发内核内存损坏问题。

**「社区讨论」** 评论者指出邮件列表归档中的 iptables 命令因格式问题被损坏，并给出了修正后的命令。还有人感叹 IPv6 相关的漏洞层出不穷，并对庞大代码库的安全性表示担忧，认为代码行数超过一定阈值后，修复漏洞往往会引入新的隐患。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss - security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>

</ul>
</details>

**标签**: `#Linux`, `#Security`, `#Kernel`, `#Networking`, `#Vulnerabilities`

---

<a id="item-tech-news-3"></a>
### [Telegram 开源端侧语音识别模型 TinyASR](https://github.com/dkaraush/tinyasr) ⭐️ 8.0/10

Telegram 在 GitHub 与 Hugging Face 上开源了端侧语音识别模型 TinyASR，支持 75 种语言。该模型采用 INT4 量化的 Zipformer 架构，单个模型大小约为 30 至 38 MiB，可在手机、电脑及浏览器（WebAssembly）中运行，供开发者免费使用。

telegram · zaihuapd · 12月29日 16:11

**「背景」** 端侧语音识别（ASR）模型旨在不依赖云端服务器的情况下，直接在本地硬件设备上将语音转换为文字，对减小网络延迟和保护用户隐私具有重要意义。

**「影响」** 开发者和组织现可将该轻量级语音识别模型免费集成至移动端、桌面端及 Web 应用中，在保证多语言支持的同时降低带宽与云端计算成本。

**标签**: `#artificial intelligence`, `#speech recognition`, `#open source`, `#edge computing`, `#machine learning`

---

<a id="item-tech-news-4"></a>
### [开源渲染引擎 Raea：结合 Rust 与 Bevy 在本地 GPU 运行 AI 生成内容](https://github.com/shinyobjectz/raea) ⭐️ 7.0/10

Raea 是一个开源的“Render Anything Engine”渲染引擎，它结合了 Rust、Bevy、TypeScript 和 React 技术栈，允许用户通过 AI 生成视频、动态图形、3D 内容和游戏，并在本地 GPU 上进行渲染。该项目支持 macOS、Linux 和 Windows 操作系统，在 GitHub 上的趋势榜中获得了超过 8,000 颗星标。

github · shinyobjectz · 12月30日 03:24

**「背景」** 传统的内容创作和游戏开发通常需要人工编写复杂的渲染逻辑或使用传统的图形引擎，而将 AI 驱动的生成能力与高性能底层游戏引擎（如基于 Rust 的 Bevy）结合，代表了一种新兴的本地端渲染与生成技术探索。

**「影响」** 开发者和创作者可以利用 Raea 尝试通过自然语言向 AI 描述需求，并在本地硬件上直接运行和渲染由 AI 生成的各种多媒体与交互式内容。

**标签**: `#artificial intelligence`, `#computer graphics`, `#rust`, `#typescript`, `#open source`

---

<a id="item-tech-news-5"></a>
### [RAGFlow 开源 RAG 引擎与智能体原生数据库进展](https://github.com/infiniflow/ragflow) ⭐️ 7.0/10

开源项目 infiniflow/ragflow 在 GitHub 上获得广泛关注，其 Star 数已达 96,768 颗，单日新增 280 颗。该项目是一个基于 Go 语言开发的检索增强生成（RAG）引擎，已逐步演进为智能体原生数据库与上下文基础设施。

github · infiniflow · 12月30日 03:24

**「背景」** 检索增强生成（RAG）技术能够将外部知识库与大语言模型结合，缓解模型幻觉问题。随着大模型应用向智能体方向发展，专门用于管理和提供上下文的底层基础设施逐渐受到开发者的重视。

**标签**: `#artificial intelligence`, `#retrieval-augmented generation`, `#open source`, `#databases`, `#software engineering`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [六部门印发城市基础设施建设“十五五”规划](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 8.0/10

住房城乡建设部等六部门联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成现代化城市基础设施体系的目标，并明确建设改造地下管网 77 万公里的具体任务。

telegram · zaihuapd · 12月29日 15:00

**「背景」** “十五五”规划是指中国国民经济和社会发展第十五个五年规划（2026 年至 2030 年），用于指导国家未来五年的经济和社会发展方向。

**「影响」** 该规划将直接带动地下管网、交通、供水和燃气安全等相关建设行业的投资与发展。

**标签**: `#infrastructure`, `#economic policy`, `#urban development`, `#fiscal policy`, `#China economy`

---

<a id="item-finance-news-2"></a>
### [预测市场迎来关键的 2027 年：面临监管与法律挑战](https://www.cnbc.com/2026/12/29/what-2027-has-in-store-for-prediction-markets.html) ⭐️ 7.0/10

随着体育和组合合约的交易量在 2026 年激增，预测市场正迎来面临最高法院审理及国会监督的 2027 年。

rss · CNBC Finance · 12月29日 14:51

**「背景」** 此前，预测市场在 2026 年因 FIFA 世界杯和中期选举预测而迅速扩张，但同时也伴随着关于联邦与州监管权限的法律争议。

**标签**: `#prediction markets`, `#regulation`, `#legal disputes`, `#trading volume`, `#fintech`

---
{% endraw %}
