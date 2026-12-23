# 🌐 全球情报日报 (Global Intel Briefing)
**日期:** 2026-12-23
**生成时间:** 03:41
**数据源:** HN, GitHub, 36Kr, WallStreetCN, V2EX, PH, ArXiv, X, TechCrunch, MIT TR

---

## 🛠️ 技术趋势 (Tech Trends)
> Hacker News + GitHub Trending

### 1. [Friend’s AI pendant now does errands — for a whopping $999 a month](https://techcrunch.com/2026/12/22/friends-ai-pendant-now-does-errands-for-a-whopping-999-a-month/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Tue, 22 Dec 2026

### 2. [AI agents are asking questions about their consciousness](https://techcrunch.com/2026/12/22/ai-agents-are-asking-questions-about-their-consciousness/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Tue, 22 Dec 2026

### 3. [SpaceX recovered Starship and its booster together for the first time](https://techcrunch.com/2026/12/22/spacex-recovered-starship-and-its-booster-together-for-the-first-time/)
📍 TechCrunch | 🔥  | 🕒 Tue, 22 Dec 2026

### 4. [Uber and WeRide expand self-driving vehicle partnership to London](https://techcrunch.com/2026/12/22/uber-and-weride-expand-self-driving-vehicle-partnership-to-london/)
📍 TechCrunch | 🔥  | 🕒 Tue, 22 Dec 2026

### 5. [Cognition brings its AI coding agent Devin to iPhone and iPad](https://techcrunch.com/2026/12/22/cognition-brings-its-ai-coding-agent-devin-to-iphone-and-ipad/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Tue, 22 Dec 2026

### 6. [FTC sues Roblox for allegedly deceiving parents about child safety](https://techcrunch.com/2026/12/22/ftc-sues-roblox-for-allegedly-deceiving-parents-about-child-safety/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Tue, 22 Dec 2026

### 7. [Have your Muse talk to my Muse, and we’ll get something on the calendar](https://techcrunch.com/2026/12/22/have-your-muse-talk-to-my-muse-and-well-get-something-on-the-calendar/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Tue, 22 Dec 2026

### 8. [Are we in the middle of the next crypto war?](https://techcrunch.com/2026/12/22/are-we-in-the-middle-of-the-next-crypto-war/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Tue, 22 Dec 2026

### 9. [Indian nonprofit asks competition regulator to block Muse on WhatsApp unless rival AI assistants are allowed](https://techcrunch.com/2026/12/22/indian-nonprofit-asks-competition-regulator-to-block-muse-on-whatsapp-unless-rival-ai-assistants-are-allowed/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Tue, 22 Dec 2026

### 10. [Microsoft CEO blasts AI labs for creating a cybersecurity crisis —then cashing in on it](https://techcrunch.com/2026/12/21/microsoft-ceo-blasts-ai-labs-for-creating-a-cybersecurity-crises-then-cashing-in-on-it/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Mon, 21 Dec 2026

## 💰 资本动向 (Capital Flow)
> 36Kr + 华尔街见闻

*暂无数据*

## 📚 学术前沿 (Research)
> ArXiv AI/ML Papers

### 1. [LEAH: Jointly Training LLM Agents to Act and Revise Their Harness](https://arxiv.org/abs/2612.36154v1)
👤 Jiangweizhi Peng, Adel Elmahdy | 📅 2026-12-22

**详情:** Large language model (LLM) agents rely on a harness that structures their context and mediates their interactions with tools and the environment. A useful harness must fit what the model can already do and adapt to what the task requires at each step. Most existing approaches fall short on both counts: they optimize either the model or the harness while holding the other fixed, and the resulting harness applies the same guidance throughout a task. We propose LEAH, which jointly trains an agent to decide when and how to revise its harness during execution and to take environment actions under the resulting harness. A harness revision can shape multiple subsequent actions, making its value depend on the execution behavior it induces. To account for this dependence, LEAH uses hierarchical reinforcement learning with separate advantage estimates that credit revisions for downstream execution and evaluate environment actions relative to their harness context. Across three agent benchmarks, LEAH outperforms both training under a fixed harness and joint training without hierarchical credit assignment. It achieves a 96.43% success rate on ALFWorld, a task goal completion score of 65.48 on AppWorld Test-Normal, and a 76.04% success rate on MedAgentGym. Our analysis further shows that joint hierarchical training leads the model and its harness to co-adapt: harness revisions become more relevant and actionable, and the model becomes better at leveraging them during execution.

### 2. [Vision-Language-Action Models are Inherent Verifiers: Test-Time-Scaling via Likelihood-Based Visual Prompting](https://arxiv.org/abs/2612.36153v1)
👤 Donghwan Kim, Taewook Kang | 📅 2026-12-22

**详情:** Test-time scaling (TTS) has recently emerged as a powerful paradigm for improving Vision-Language-Action (VLA) models without requiring expensive fine-tuning. However, existing TTS approaches typically rely on training external verifiers or are strictly limited to autoregressive action decoders. To address these limitations, we introduce Likelihood-Based Visual Prompting (LVP), a training-free, verifier-free test-time scaling framework and reveal that generalist VLA policies can serve as their own inherent verifiers. LVP first projects action candidates directly into the 2D image space via perspective-aware action projection, overlaying future trajectory and gripper poses as structured visual prompts. We then reframe action verification as an evaluative Visual Question Answering (VQA) task. By prompting the VLA to evaluate the quality of the visually prompted action via a multiple-choice question (e.g., grading the action from "Poor" to "Excellent"), we leverage the model's internal conditional token likelihoods to compute an expected action quality score for candidate ranking. Furthermore, we introduce an attention-guided token pruning mechanism to alleviate the computational overhead of processing multi-sample visual prompts. By leveraging the visual attention maps generated during the action proposal stage, LVP dynamically discards task-irrelevant visual tokens during the verification phase. In the experiments, LVP improves autoregressive and diffusion/flow-matching based VLA models across diverse simulation and real-world benchmarks.

### 3. [Scale-aware Identifiers for Generative Recommendation](https://arxiv.org/abs/2612.36146v1)
👤 Peiyao Xiao, Juan Zha | 📅 2026-12-22

**详情:** Generative recommendation predicts the next item by autoregressively generating its semantic identifier (SID), making SID construction critical to recommendation performance. Existing hierarchical SID methods commonly use residual quantization (RQ), where each level selects a codeword and directly subtracts it from the residual. This update ignores the projection magnitude along the selected codeword and can produce non-orthogonal, non-minimum-norm residuals, leading to redundant decomposition across levels. Therefore, we propose Scale-aware Residual Quantization (SRQ), which computes projection magnitudes and subtracts the selected codeword with its corresponding scale, yielding an orthogonal, minimum-norm residual. To use the continuous magnitudes for autoregressive generation, we discretize them into quantile-based magnitude tokens. Together with codeword tokens, they form Scale-aware Identifiers for Generative Recommendation (SIGER). Moreover, SIGER can be integrated into two-stage training, unified tokenizer-recommender training, and LLM-based post-training. Analysis shows that SIGER improves residual orthogonality and codebook utilization, reducing SID collision from $5.26\%$ to $2.99\%$ with codeword tokens alone and to $0.04\%$ with $128$ magnitude bins. These identifier-level improvements translate into stronger recommendation performance: SIGER improves two-stage baselines by up to $9.6\%$ Recall@5 and $9.9\%$ NDCG@5, improves over unified baselines by up to $2.4\%$ NDCG@5 on Beauty and $8.0\%$ Recall@10 on Pet, and achieves the best performance on Office in the LLM-based setting. Further ablations on 2-level and code-only variants show that SIGER encodes semantic information more compactly and demonstrate the effectiveness of scale-aware decomposition.

### 4. [TAGGRAPH v2: Hierarchical 5W Filtering for Auditable Agent Memory Retrieval](https://arxiv.org/abs/2612.36145v1)
👤 Yu-Shu Chen, Yu-Jung Liang | 📅 2026-12-22

**详情:** LLM agents must deliver relevant evidence from growing interaction histories within limited reader contexts. Preserved interactions can still be excluded during retrieval and context selection. TagGraph preserves source interactions and indexes them with grounded hierarchical Who, What, When, Where, Why, and Extra tags. Explicit candidate admission, ranking, and whole-body packing make evidence selection inspectable. Matched retrieval comparisons use frozen Qwen- and provisional Gemma-ingested LongMemEval-S-cleaned memories; some evaluation questions had informed earlier filter development. On 325 Qwen-ingested questions, TagGraph achieves 84.62% QA accuracy versus 76.62% for BM25, 74.46% for MiniLM dense retrieval, and 81.85% for hybrid. Baselines search the same notes with tags+body under a shared GPT-4.1-mini reader, judge, and context policy; mean source-body contexts are 5.8-6.0K tokens. Paired intervals support gains over BM25 and dense retrieval; the hybrid QA difference remains uncertain. Complete-evidence retrieval at top-12 improves over hybrid in both ingestion conditions. Tag-augmentation and all-notes controls support useful vocabulary and ordering signals; a vocabulary-preserving flat index reproduces candidate sets, while ancestor tag context helps ranking under some conditions. Most inspected LoCoMo failures occur after admission; historical ATANT traces identify blocked recovery. These results establish an evaluated memory-retrieval pipeline whose stage outputs connect performance to inspectable evidence-selection decisions.

### 5. [NILES: A Circuit Language for Foundation Models in Generative Physical Design](https://arxiv.org/abs/2612.36133v1)
👤 Arash Hassibi, Pouria Mistani | 📅 2026-12-22

**详情:** NILES is a language that represents an implemented circuit as aligned token sequences, analogous to SMILES for molecular graphs. Each sequence is a traversal with branch delimiters for fan-out and paired markers for reconvergent loops, and aligned tracks carry relative pointers, logic function, electrical characterization, and physical implementation. A single grammar describes the inside of a standard cell, a routed net, and a connected netlist subgraph, so transformers can read circuit structure and physics from the same aligned sequence, with no separate graph encoder. NILESformer is a foundation model for circuits built from three such transformers: cell2vec, net2vec, and netlist2vec encode the three levels, where netlist2vec composes the cell and interconnect states into a contextual representation of the subgraph. Trained on an optimized design and controlled perturbations evaluated with a commercial place-and-route tool, NILESformer jointly learns two capabilities: a prior over the cell variants that the place-and-route flow selects and a differentiable predictor of timing, power, leakage, and area. As a first demonstration, it sizes the cells of a subgraph with masked discrete diffusion, which resolves their variant tokens step by step: the prior proposes likely choices and the predictor steers them toward the optimum of the sizing objective, replacing candidate-by-candidate tool analysis without enumerating every combination of cell variants. On unseen stages of an industrial 7 nm block, NILESformer achieves sub-picosecond timing accuracy (0.29 ps median error) and, when used as a differentiable simulator, finds the global optimum of its sizing objective on 98% of enumerable subgraphs and processes 666 subgraph-sizing calls per second on four A100 GPUs. Inside a commercial place-and-route tool, NILESformer repairs 67-71% of stages whose timing limits are tightened by 10%.

## 💎 产品精选 (Product Gems)
> Product Hunt Today

### 1. [Buffy by Freebuff](https://www.producthunt.com/posts/buffy-by-freebuff)
> Your 100% free, unlimited personal AI assistant
🔥 706 votes

### 2. [LayerPx](https://www.producthunt.com/posts/layerpx)
> From messy ideas to a plan tree for solo or team work
🔥 674 votes

### 3. [Bond](https://www.producthunt.com/posts/bond-721)
> The AI manager for your work
🔥 587 votes

### 4. [hiCreator](https://www.producthunt.com/posts/hicreator)
> Turn a product link into a signed influencer campaign
🔥 567 votes

### 5. [PixVerse V7](https://www.producthunt.com/posts/pixverse-v7)
> A flagship AI video model for fast, precise production
🔥 511 votes

### 6. [Kilo Desktop](https://www.producthunt.com/posts/kilo-desktop)
> Run coding agents side by side in one window
🔥 477 votes

### 7. [Ateve](https://www.producthunt.com/posts/ateve)
> Search built for AI Agents for a fraction of the cost of Exa
🔥 470 votes

### 8. [Hub](https://www.producthunt.com/posts/hub-d3d2bb55-5f42-4355-98fe-d7e0b636a030)
> Run 100 Claude Code or Codex sessions like 5
🔥 458 votes

## 🗨️ 社交热议 (Social)
> Reddit + X (Twitter) — AI/Tech Discussions

*暂无数据 (Reddit sensor 不可用，Grok 不可用)*

## 🗣️ 社区热点 (Community)
> V2EX 热门

### 1. [你们真的分得清 ai 的强弱吗?](https://www.v2ex.com/t/1266813)
💬 126 replies

### 2. [健身第十三个月了](https://www.v2ex.com/t/1266596)
💬 93 replies

### 3. [2026 年快结束了，大家今年买到最值的东西是什么？](https://www.v2ex.com/t/1266615)
💬 87 replies

### 4. [黑五订购的 Google AI Pro 突然被退款了](https://www.v2ex.com/t/1266707)
💬 61 replies

### 5. [$99 年付 google pro 居然被退款了](https://www.v2ex.com/t/1266705)
💬 53 replies

## 💡 深度洞察 (Insights)
> HN Top Blogs + MIT Technology Review — 精选深度分析

### 1. [The Download: The year’s worst tech and biology’s AI reckoning](https://www.technologyreview.com/2026/12/22/1154532/the-download-worst-tech-2026-biology-ai-reckoning/)
📍 Thomas Macaulay | 📅 Tue, 22 Dec 2026

### 2. [AI in science: 5 existential questions, answered](https://www.technologyreview.com/2026/12/22/1151371/ai-science-5-existential-questions-answered/)
📍 Daniel Grushkin | 📅 Tue, 22 Dec 2026

### 3. [MIT Technology Review’s most popular stories of 2026](https://www.technologyreview.com/2026/12/22/1154348/mit-technology-reviews-most-popular-stories-2026/)
📍 The Editors | 📅 Tue, 22 Dec 2026

### 4. [Why biologists sense an AI reckoning ahead](https://www.technologyreview.com/2026/12/21/1154381/why-biologists-sense-an-ai-reckoning-ahead/)
📍 James O'Donnell | 📅 Mon, 21 Dec 2026

### 5. [The Download: AI’s hidden methane problem and our hunt for young innovators](https://www.technologyreview.com/2026/12/21/1154297/the-download-ai-methane-problem-innovators-under-35/)
📍 Thomas Macaulay | 📅 Mon, 21 Dec 2026

---
*报告由 Unified Intelligence Engine V2 自动生成*