# 🌐 全球情报日报 (Global Intel Briefing)
**日期:** 2026-12-04
**生成时间:** 11:41
**数据源:** HN, GitHub, 36Kr, WallStreetCN, V2EX, PH, ArXiv, X, TechCrunch, MIT TR

---

## 🛠️ 技术趋势 (Tech Trends)
> Hacker News + GitHub Trending

### 1. [A former textile factory in Lithuania aims to become Europe’s largest tech campus](https://techcrunch.com/2026/12/04/a-former-textile-factory-in-lithuania-aims-to-become-europes-largest-tech-campus/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Fri, 04 Dec 2026

### 2. [T. Rowe Price raises $880M for late-stage startups](https://techcrunch.com/2026/12/03/t-rowe-price-raises-880m-for-late-stage-startups/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Fri, 04 Dec 2026

### 3. [Nvidia CEO Jensen Huang’s credibility takes a beating in the Senate](https://techcrunch.com/2026/12/03/nvidia-ceo-jensen-huangs-credibility-takes-a-beating-in-the-senate/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Fri, 04 Dec 2026

### 4. [Jensen Huang lied to Congress and should be prosecuted, Warren says](https://techcrunch.com/2026/12/03/jensen-huang-lied-to-congress-and-should-be-prosecuted-warren-says/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Fri, 04 Dec 2026

### 5. [Inference startup Baseten raises $3B at $30B valuation](https://techcrunch.com/2026/12/03/inference-startup-baseten-raises-3b-at-30b-valuation/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Thu, 03 Dec 2026

### 6. [Trump backs congressional investigation into Nvidia CEO Jensen Huang](https://techcrunch.com/2026/12/03/trump-backs-congressional-investigation-into-nvidia-ceo-jensen-huang/)
📍 TechCrunch | 🔥  | 🕒 Thu, 03 Dec 2026

### 7. [Vibe-coding startups look to advertising for growth, but spam risks loom](https://techcrunch.com/2026/12/03/vibe-coding-startups-look-to-advertising-for-growth-but-spam-risks-loom/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Thu, 03 Dec 2026

### 8. [US banks are sharing Social Security numbers with advertising giants Reddit and X](https://techcrunch.com/2026/12/03/us-banks-are-sharing-social-security-numbers-with-advertising-giants-reddit-and-x/)
📍 TechCrunch | 🔥  | 🕒 Thu, 03 Dec 2026

### 9. [Tesla and SpaceX aren’t merging yet: ‘We cannot guarantee that we will’](https://techcrunch.com/2026/12/03/tesla-and-spacex-arent-merging-yet-we-cannot-guarantee-that-we-will/)
📍 TechCrunch | 🔥  | 🕒 Thu, 03 Dec 2026

### 10. [Cognition reaches $78B valuation just 3 months after hitting $48B](https://techcrunch.com/2026/12/03/cognition-reaches-78b-valuation-just-3-months-after-hitting-48b/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Thu, 03 Dec 2026

## 💰 资本动向 (Capital Flow)
> 36Kr + 华尔街见闻

*暂无数据*

## 📚 学术前沿 (Research)
> ArXiv AI/ML Papers

### 1. [Agentic Geometric Perception](https://arxiv.org/abs/2612.06322v1)
👤 Seokju Cho, Chan Hee Song | 📅 2026-12-03

**详情:** AI agents enable a new paradigm of problem solving in which they dynamically compose tools, inspect intermediate results, and adapt their strategies rather than following a fixed procedure. We explore this capability in geometric perception, the recovery of 3D structure and motion from visual observations, where images and videos captured in the wild may require different sources of evidence and reasoning strategies. Existing methods, whether feed-forward, optimization-based, or their combination, follow inference procedures designed in advance, limiting their ability to handle unexpected inputs and to correct errors. We introduce Agentic Geometric Perception, a formulation in which an agent uses test-time computation to search over the inference procedure itself. We instantiate this formulation with an off-the-shelf coding agent that, given images or video, a natural language task description, and existing methods as tools, writes and executes a program tailored to each sample without task-specific training. Across 12 tasks spanning camera and object pose estimation, point tracking, and view synthesis, this minimal instantiation outperforms the strongest existing method in 15 of 16 benchmark settings, with accuracy improvements of up to 5.8x. Beyond improving accuracy, the programs constructed by the agent reveal useful combinations of information and geometric reasoning, suggesting directions for future geometric perception methods.

### 2. [LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration](https://arxiv.org/abs/2612.06318v1)
👤 Mian-Heng Shan, Cheng-De Fan | 📅 2026-12-03

**详情:** Feature caching accelerates Diffusion Transformers (DiTs) by reusing intermediate features across timesteps. Recently, forecasting-based methods have shown that module features evolve predictably across timesteps, enabling temporal extrapolation for feature forecasting. However, storing module-level features and their historical states introduces substantial cache memory overhead. To solve this problem, we propose LiteCa, a training-free and plug-and-play memory-efficient feature caching framework. We observe that the Adaptive Layer Normalization (AdaLN) modulation parameters exhibit a low-rank structure, enabling LiteCa to build a more compact cache representation with an adjustable rank for different memory budgets. We further introduce Test-Time Correction to improve generation quality without changing the original forecasting method. Experiments on recent DiT models show that LiteCa reduces feature-cache memory by 90-99% compared with module-level caching, while improving both inference speed and generation quality and achieving state-of-the-art performance. Project page: https://samynhn.github.io/LiteCa/

### 3. [Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours](https://arxiv.org/abs/2612.06312v1)
👤 Jerry Xiong, Ying Shen | 📅 2026-12-03

**详情:** Autoregressive video diffusion has emerged as a promising approach for training expressive world models which can simulate complex interactions in dynamic environments. However, existing video diffusion models are typically highly expensive to train, which can often limit open-source research to fine-tuning of existing models or inference-time approaches with limited flexibility. In this work, we introduce WDDQ, a computationally efficient training recipe for a world model for Minecraft. In particular, we develop an autoencoder with a highly compressed latent space, a high-fidelity causal diffusion decoder, and a world model architecture combining an efficient masked predictor with a diffusion model that generates latent frames conditional on predictor outputs. Using this recipe, we train a world model that outperforms existing open-source models while training from scratch using less than 50 GPU hours. Unlike prior work, we accomplish this without distilling pretrained visual encoders, overfitting on specific scenes, or leveraging privileged information about 3D positions or geometry

### 4. [Introspective Features for Failure Prediction in Vision-Language-Action Models](https://arxiv.org/abs/2612.06308v1)
👤 Ziyao Shangguan, Ann Song | 📅 2026-12-03

**详情:** Existing approaches for failure prediction in vision-language-action models (VLAs) rely on information derived from policy inputs, outputs, and latent representations. However, the predictive value of relationships among internal signals, such as attention weights, value vectors, and hidden states, and their evolution during execution remains underexplored. We hypothesize that these patterns can support early and accurate prediction of a VLA's eventual failure. To capture these patterns, we introduce WAIT features, a set of hypothesis-driven introspective features organized around four categories: World Sensitivity, Attention-Attribution Agreement, Internal Coordination, and Temporal Consistency. We then learn temporal patterns over these features using episode-level outcome labels. Across three policy families and two LIBERO-based task settings, our models predict failures earlier and more accurately than existing methods and generalize to unseen tasks.

### 5. [MINDI: The Missing Instance Dimension in Visual Foundation Models](https://arxiv.org/abs/2612.06304v1)
👤 Florent Chiaroni, Ola Ahmad | 📅 2026-12-03

**详情:** Modern visual foundation models have demonstrated remarkable semantic representation capabilities. Yet, their dense features often lack the instance-level discrimination needed to separate individual objects, particularly those belonging to the same category. As a result, extracting instance-level predictions from frozen backbones commonly requires sophisticated task-specific decoders. We challenge this paradigm with MINDI, a representation-learning framework that explicitly incorporates category-agnostic instance discrimination into visual foundation models while preserving their semantic capabilities. By jointly optimizing instance discrimination and semantic knowledge distillation, MINDI learns complementary representations within a single backbone. Extensive experiments across six diverse benchmarks (COCO, PASCAL VOC, Cityscapes, ADE20K, LVIS, and iSAID) demonstrate improved instance separability and successful transfer to unseen categories and visual domains, while retaining competitive semantic quality. MINDI-L/16 substantially improves instance ARI over the original DINOv3-L/16 by 20.7 points on LVIS novel, whose vocabulary comprises 1,124 categories, all unseen during MINDI supervision. Crucially, the resulting frozen features support effective instance segmentation through a non-parametric procedure, without a learned downstream decoder or gradient-based adaptation. This direct usability underscores the value of learning instance-discriminative structure within the backbone itself. Code will be made publicly available.

## 💎 产品精选 (Product Gems)
> Product Hunt Today

### 1. [Alsona](https://www.producthunt.com/posts/alsona)
> AI agents that turn buying signals into booked sales calls
🔥 594 votes

### 2. [hiCreator](https://www.producthunt.com/posts/hicreator)
> Turn a product link into a signed influencer campaign
🔥 498 votes

### 3. [Product Hunt MCP](https://www.producthunt.com/posts/product-hunt-mcp-2)
> The community you trust in the assistant you use
🔥 484 votes

### 4. [RankSpot](https://www.producthunt.com/posts/rankspot-2)
> Pay-as-you-go SEO and AI Search execution layer for agents
🔥 476 votes

### 5. [TheBold](https://www.producthunt.com/posts/thebold)
> Turn execution into meetings with investors
🔥 446 votes

### 6. [Hub](https://www.producthunt.com/posts/hub-d3d2bb55-5f42-4355-98fe-d7e0b636a030)
> Run 100 Claude Code or Codex sessions like 5
🔥 444 votes

### 7. [Creatify Max](https://www.producthunt.com/posts/creatify-max)
> Your ad teammate, from strategy to creation to launch
🔥 439 votes

### 8. [Plurai Simulation](https://www.producthunt.com/posts/plurai-simulation)
> A simulated world that makes your agent improve on every run
🔥 438 votes

## 🗨️ 社交热议 (Social)
> Reddit + X (Twitter) — AI/Tech Discussions

*暂无数据 (Reddit sensor 不可用，Grok 不可用)*

## 🗣️ 社区热点 (Community)
> V2EX 热门

### 1. [年轻人的第一套房交作业！](https://www.v2ex.com/t/1262135)
💬 178 replies

### 2. [被阿里云封了，不光是封实例，账号也永封](https://www.v2ex.com/t/1262024)
💬 97 replies

### 3. [又要到周末了，大家周末又啥安排](https://www.v2ex.com/t/1262079)
💬 79 replies

### 4. [Token 滞销，领福利啦！](https://www.v2ex.com/t/1262104)
💬 67 replies

### 5. [登录反重力要验证身份信息](https://www.v2ex.com/t/1262069)
💬 65 replies

## 💡 深度洞察 (Insights)
> HN Top Blogs + MIT Technology Review — 精选深度分析

### 1. [Here’s how AI is hijacking the drug industry from the inside](https://www.technologyreview.com/2026/12/04/1150713/heres-how-ai-is-hijacking-the-drug-industry-from-the-inside/)
📍 Antonio Regalado | 📅 Fri, 04 Dec 2026

### 2. [Air-breathing engines are in a race for the lowest Earth orbits](https://www.technologyreview.com/2026/12/04/1150807/air-breathing-electric-propulsion-race-for-very-low-earth-orbit/)
📍 David Hambling | 📅 Fri, 04 Dec 2026

### 3. [Rethinking governance for AI at scale](https://www.technologyreview.com/2026/12/03/1148873/rethinking-governance-for-ai-at-scale/)
📍 MIT Technology Review Insights | 📅 Thu, 03 Dec 2026

### 4. [Building for two complementary modes of AI work](https://www.technologyreview.com/2026/12/03/1148908/building-for-two-complementary-modes-of-ai-work/)
📍 MIT Technology Review Insights | 📅 Thu, 03 Dec 2026

### 5. [The Download: A renewables power couple and encryption alarm bells](https://www.technologyreview.com/2026/12/03/1150629/the-download-wind-solar-renewables-ai-encryption-fears/)
📍 Thomas Macaulay | 📅 Thu, 03 Dec 2026

---
*报告由 Unified Intelligence Engine V2 自动生成*