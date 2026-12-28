---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 42 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [OpenAI 称其 AI 已证明 BSD 猜想更强形式](#item-tech-news-1) ⭐️ 9.0/10
2. [SK 海力士提前量产 HBM4E 内存，首发八层 32 GB 版本](#item-tech-news-2) ⭐️ 8.0/10
3. [开源文档处理工具 MinerU 将 PDF 和 Office 转换为大模型就绪格式](#item-tech-news-3) ⭐️ 7.0/10
4. [NVIDIA/warp：用于高性能 GPU 加速模拟与机器学习的 Python 框架](#item-tech-news-4) ⭐️ 7.0/10
5. [JSON Huang：在 GPU 上高效解析 JSON 的算法](#item-tech-news-5) ⭐️ 7.0/10
6. [研究人员发布针对简化轮数 SHA-512 的新型碰撞攻击](#item-tech-news-6) ⭐️ 7.0/10
7. [英伟达 AI 芯片占用全球 6% 至 9% 的 EUV 产能](#item-tech-news-7) ⭐️ 7.0/10

**财经新闻**
1. [中国前 11 月工业企业利润增长 14.8%](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 称其 AI 已证明 BSD 猜想更强形式](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 9.0/10

OpenAI 宣布其内部 AI 成功证明了七大千禧年大奖难题之一的伯奇和斯温纳顿-戴尔猜想（BSD 猜想）的更强形式，相关结果已发布在 GitHub 上。这一进展距离该模型在 12 月 19 日提出较弱形式的证明仅过去 6 天。在此过程中，该模型还提出了两个新数学理论，其中一个理论单独包含 4 篇配套长文。目前，这两份证明仍有待独立同行的审查与验证。

telegram · zaihuapd · 12月27日 13:53

**「背景」** 伯奇和斯温纳顿-戴尔猜想（BSD 猜想）是数学界著名的千禧年大奖难题之一，长期以来一直吸引着全球数学家进行攻关。

**「影响」** 如果该证明经独立同行评审确认无误，将解决数学领域的重大历史难题，并标志着 AI 在处理复杂高级数学定理及递归自我改进能力上取得突破性进展。

**标签**: `#Artificial Intelligence`, `#Mathematics`, `#OpenAI`, `#Research`, `#Millennium Prize Problems`

---

<a id="item-tech-news-2"></a>
### [SK 海力士提前量产 HBM4E 内存，首发八层 32 GB 版本](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK 海力士于 12 月 27 日宣布完成下一代 AI 用 DRAM“HBM4E”的开发，并比原计划提前启动量产，先行投产由 8 颗 32 Gb DRAM 裸片垂直堆叠的八层 32 GB 版本。该产品采用第六代 10 纳米级工艺 DRAM、12 纳米基底芯片和 Advanced MR-MUF 封装，每引脚速度超 16 Gbps，能效较上一代 HBM4 提升逾 20%。此前，该公司已于 6 月开始提供 12 层 48 GB 版本的送样。

telegram · zaihuapd · 12月27日 06:06

**「背景」** 高带宽内存（HBM）是面向人工智能和高性能计算的高性能垂直堆叠 DRAM 解决方案，各主要半导体厂商正围绕更高层数与更快传输速率展开激烈竞争。

**「影响」** 此举进一步加剧了 SK 海力士与三星电子在下一代 AI 硬件内存供应领域的竞争，为追求更高能效与传输速率的 AI 系统提供了新的硬件选择。

**标签**: `#Hardware`, `#Artificial Intelligence`, `#Memory`, `#Semiconductors`

---

<a id="item-tech-news-3"></a>
### [开源文档处理工具 MinerU 将 PDF 和 Office 转换为大模型就绪格式](https://github.com/opendatalab/MinerU) ⭐️ 7.0/10

开源 Python 工具 opendatalab/MinerU 能够将 PDF 和 Office 等复杂文档转换为 Markdown 及 JSON 格式，为大语言模型和智能体工作流提供直接可用的数据输入。该项目在 GitHub 上备受关注，累计获得超过 87,000 枚星标。

github · opendatalab · 12月28日 02:45

**「背景」** 在构建大语言模型应用和智能体工作流时，传统文档（如 PDF 和 Office 文件）中的复杂排版、表格和公式难以被直接准确解析，这构成了数据预处理的一个长期工程痛点。

**「影响」** 开发者和组织可以利用该工具高效处理各类非结构化文档，从而提升大模型检索增强生成与智能体数据管道的文本提取质量。

**标签**: `#artificial intelligence`, `#open source`, `#python`, `#document processing`, `#llm`

---

<a id="item-tech-news-4"></a>
### [NVIDIA/warp：用于高性能 GPU 加速模拟与机器学习的 Python 框架](https://github.com/NVIDIA/warp) ⭐️ 7.0/10

NVIDIA 推出的 Warp 是一个专为高性能 GPU 加速模拟、机器人学和机器学习工作负载设计的 Python 框架。该仓库在 GitHub 上获得了超过 8,100 枚星标，单日增长 230 枚。该项目利用 Python 语言结合 GPU 计算能力，支持复杂的数值计算与仿真任务。

github · NVIDIA · 12月28日 02:45

**「背景」** 在深度学习、物理仿真和机器人控制领域，传统 Python 代码在处理高密度并行计算时常受限于 CPU 性能。通过将计算核心下沉至 GPU 执行，开发者可以大幅提升复杂物理场模拟和机器人运动学计算的运行效率。

**「影响」** 从事机器人研发、物理仿真和机器学习的工程师可以利用该框架编写在 GPU 上高效运行的 Python 代码，从而加速原型验证与大规模并行计算任务。

**标签**: `#Python`, `#GPU computing`, `#Machine Learning`, `#Robotics`, `#Simulation`

---

<a id="item-tech-news-5"></a>
### [JSON Huang：在 GPU 上高效解析 JSON 的算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

作者介绍并实现了名为“JSON Huang”的 GPU JSON 解析算法，旨在利用 GPU 并行计算提升解析效率，并在 GitHub 上开源了相关实现项目 pleasant。该算法通过并行扫描等技术处理状态机，作者正致力于使其在原始吞吐量和能效上超越现有 CPU 库 simdjson。不过，社区讨论指出，对于小型文档而言，GPU 解析的开销可能会抵消性能收益，其效率很大程度上取决于大文件和批量处理的数据规模及传输开销。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** JSON 解析通常在 CPU 上串行执行，而像 simdjson 这样针对现代 CPU 向量指令集优化的解析器已经达到了极高的单机吞吐量。将此类结构化数据解析迁移到 GPU 上，需要解决非结构化文本处理和并行状态机转换等传统上面临的计算挑战。

**「社区讨论」** 社区成员认为该算法对前缀和及并行计算状态机的解释非常优秀，但对于小文件来说，GPU 调度和数据传输的开销可能导致性能不如 CPU。此外，有开发者指出市场上已存在如 cuJSON 等类似的研究成果和实现，而其他开发者则分享了其在数据库引擎中结合 GPU 后端处理 JSON 的实际应用场景。

**标签**: `#GPU`, `#JSON`, `#Algorithms`, `#Performance`, `#Hardware`

---

<a id="item-tech-news-6"></a>
### [研究人员发布针对简化轮数 SHA-512 的新型碰撞攻击](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

一项最新研究详细介绍了针对减少至 38 轮的简化版 SHA-512 算法的新型碰撞攻击，并大幅降低了计算成本。尽管完整 80 轮的 SHA-512 算法并未被破解，但该研究表明 38 轮碰撞的计算复杂度已显著下降。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** SHA-512 是广泛使用的 SHA-2 加密散列函数家族的一部分，标准完整版本包含 80 个处理步骤。对减少轮数的简化版本进行密码分析是评估哈希函数内部结构安全边界和寻找弱点的常见方法。

**「社区讨论」** 社区讨论指出，尽管 38 轮攻击的成本在过去一年中大幅下降且 37 到 38 轮之间存在计算量陡峭变化的“悬崖”，但完整 80 轮的 SHA-512 依然安全。评论者认为该工作属于理论上的密码学进展，尚不会对标准算法构成实际威胁。

**标签**: `#cryptography`, `#security`, `#sha-512`, `#research`

---

<a id="item-tech-news-7"></a>
### [英伟达 AI 芯片占用全球 6% 至 9% 的 EUV 产能](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

一项分析显示，英伟达的 AI 芯片目前消耗了全球 6% 至 9% 的极端紫外线（EUV）光刻制造产能，这一比例较 2023 年的 1% 出现了显著增长。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** 极端紫外线（EUV）光刻技术是制造最先进半导体芯片（如尖端处理器和高带宽内存）不可或缺的核心工艺，而全球能够生产该设备的厂商极其稀少。

**「社区讨论」** 评论指出，高达一半的 EUV 产能用于制造高带宽内存（HBM），且这类资源主要由 AI 数据中心垄断，这可能会改变初创企业依赖商品化硬件进行创新的传统模式。此外，社区还对全球先进制程产能高度集中于单一供应商的供应链脆弱性表示了担忧。

**标签**: `#artificial intelligence`, `#hardware`, `#semiconductors`, `#nvidia`, `#supply chain`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国前 11 月工业企业利润增长 14.8%](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 8.0/10

中国国家统计局公布，2026 年前 11 个月全国规模以上工业企业利润同比增长 14.8%，达到 7.45 万亿元人民币，其中电子设备制造业利润同比激增 103.1%。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 国家统计局表示，这一增长主要受到人工智能相关设备持续需求的带动。

**「影响」** 电子设备制造和人工智能相关产业链的利润大幅增加，直接反映了相关科技硬件制造企业的盈利状况改善。

**标签**: `#Industrial Profits`, `#Macroeconomics`, `#Electronic Equipment`, `#Artificial Intelligence`, `#China Economy`

---
{% endraw %}
