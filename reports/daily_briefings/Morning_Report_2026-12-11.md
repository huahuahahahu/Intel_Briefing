# 🌐 全球情报日报 (Global Intel Briefing)
**日期:** 2026-12-11
**生成时间:** 12:21
**数据源:** HN, GitHub, 36Kr, WallStreetCN, V2EX, PH, ArXiv, X, TechCrunch, MIT TR

---

## 🛠️ 技术趋势 (Tech Trends)
> Hacker News + GitHub Trending

### 1. [AI agent Instinct rolls out its own app ahead of WhatsApp removal](https://techcrunch.com/2026/12/10/ai-agent-instinct-rolls-out-its-own-app-ahead-of-whatsapp-removal/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Fri, 11 Dec 2026

### 2. [Ex-special forces founders raise $24.5M to bring military tactics to disasters](https://techcrunch.com/2026/12/10/ex-special-forces-founders-raise-24-5m-to-bring-military-tactics-to-disasters/)
📍 TechCrunch | 🔥  | 🕒 Fri, 11 Dec 2026

### 3. [Nvidia’s stock gives back its Huang bump entirely](https://techcrunch.com/2026/12/10/nvidias-stock-gives-back-its-huang-bump-entirely/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Fri, 11 Dec 2026

### 4. [It shouldn’t be this easy to launch an online smear campaign](https://techcrunch.com/2026/12/10/it-shouldnt-be-this-easy-to-launch-an-online-smear-campaign/)
📍 TechCrunch | 🔥  | 🕒 Thu, 10 Dec 2026

### 5. [StrictlyVC’s going to the Googleplex: Join Astro Teller and Gideon Yu February 4](https://techcrunch.com/2026/12/10/strictlyvcs-going-to-the-googleplex-join-astro-teller-and-gideon-yu-february-4/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Thu, 10 Dec 2026

### 6. [Runlayer nabs $90M from Iconiq, Satya Nadella, and Mustafa Suleyman](https://techcrunch.com/2026/12/10/runlayer-nabs-90m-from-iconiq-satya-nadella-and-mustafa-suleyman/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Thu, 10 Dec 2026

### 7. [Rocket Money promised subscription savings — now it’s paying $27.5M to settle FTC claims](https://techcrunch.com/2026/12/10/rocket-money-promised-subscription-savings-now-its-paying-27-5m-to-settle-ftc-claims/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Thu, 10 Dec 2026

### 8. [Here is Jensen Huang’s plan to stop Nvidia chip diversion](https://techcrunch.com/2026/12/10/here-is-jensen-huangs-plan-to-stop-nvidia-chip-diversion/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Thu, 10 Dec 2026

### 9. [Google engineer resigns over ‘reckless pace of AI development’](https://techcrunch.com/2026/12/10/google-engineer-resigns-over-reckless-pace-of-ai-development/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Thu, 10 Dec 2026

### 10. [AI fintech Rogo hits $3.75B valuation 8 months after its last mega-raise](https://techcrunch.com/2026/12/10/ai-fintech-rogo-hits-3-75b-valuation-8-months-after-its-last-mega-raise/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Thu, 10 Dec 2026

## 💰 资本动向 (Capital Flow)
> 36Kr + 华尔街见闻

*暂无数据*

## 📚 学术前沿 (Research)
> ArXiv AI/ML Papers

### 1. [MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search](https://arxiv.org/abs/2612.17347v1)
👤 Kartik Narayan, Tian Cao | 📅 2026-12-10

**详情:** Multimodal large language models (MLLMs) are now capable of leveraging external search tools for visual question answering. However, existing multimodal deep research systems still exhibit shallow multimodal reasoning. Current benchmarks typically rely on a single image, after which retrieval and reasoning proceed largely in the textual domain. Likewise, most data generation pipelines remain text-centric, using images primarily as retrieval cues rather than integral components of reasoning. This setup fails to capture challenges such as cross-image evidence aggregation, visual disambiguation, and reasoning over distributed visual context. To quantify these limitations, we introduce MI-MMSearch, a benchmark of 339 questions spanning 1-image, 2-image, and 3-image settings. Our tasks require joint reasoning over interconnected visual and textual evidence distributed across multiple images and external knowledge sources, preventing reliance on single-image or text-only shortcuts. The evaluations of state-of-the-art multimodal search agents on our benchmark reveals significant performance degradation as image cardinality increases, exposing failures in cross-image grounding, planning, and multimodal tool use. These findings highlight the need for deeper integration of visual evidence in future MLLM-based research agents.

### 2. [Agentic Video Motion Editing with Point Tracks](https://arxiv.org/abs/2612.17336v1)
👤 Cheng-De Fan, Mian-Heng Shan | 📅 2026-12-10

**详情:** Many video edits change what happens rather than how things look: a pass should reach another player, or a ball should knock down all ten pins. Such motion edits must change the actions and the events they cause while keeping the rest of the video intact. Yet existing instruction-based editors and video generation models struggle with these tasks. We present an agentic framework for text-driven video motion editing. First, a coding agent measures the motion of the source video as point tracks with vision tools and writes code that turns these source tracks into target tracks for the prompt. We then use a track-conditioned video-to-video model to generate the edited video. The target tracks specify where each tracked point moves, so the model follows the edit instead of inferring it from text. The unchanged tracks preserve the rest of the scene. Finally, a fresh session of the agent reviews the result and, if the user approves, revises the tracks. Experiments on edits to actions, interactions, and physical events show that our method improves edit accuracy and preservation compared with open video editors and commercial video generation models. Project page: https://agentic-video-motion-editing.github.io/

### 3. [Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?](https://arxiv.org/abs/2612.17333v1)
👤 Jiacheng Zhu, Yuxiang Wei | 📅 2026-12-10

**详情:** AI systems are becoming increasingly capable of building their successors, turning recursive self-improvement (RSI) from an idea into a measurable capability. However, most existing benchmarks on RSI cover only limited settings with a focus on small models and limited GPU access. We introduce Mini-Frontier-Lab (MFL), a benchmark that emulates the development loop of frontier models. Our benchmark consists of 29 long-horizon, open-ended research tasks on large-scale architectures, realistic LLM training stacks and an 8-GPU node. Key to the realism and difficulty of the benchmark is \emph{chain-of-environments}, where an agent carries its deliverable from one task into the next, an evaluation setup that mirrors the full R\&amp;D cycle of frontier models. For instance, in the ``full-loop'' setting, we take 5 of the 29 tasks, on pre-training, mid-training, SFT, RL and RLHF, and evaluate an agent in building an LLM from scratch. We complement each open-ended task with a frontier bar: a level of performance, set by human experts, that an agent must reach to solve the task. We find our benchmark extremely difficult for current models: across 8 frontier models, the best can reach the bar at a rate of 3.4\% (pass@1). Overall, our benchmark suggests a meaningful gap between current AI capabilities and full RSI.

### 4. [Cognitive Zeitgeist: Interactive Framework to map how Tools impact Humans](https://arxiv.org/abs/2612.17326v1)
👤 Nataliya Kosmyna, Eugene Hauptmann | 📅 2026-12-10

**详情:** Humans are fragile species, we evolved to survive in societies, working together, relying closely on how we model other humans' performance and behaviors, ultimately making information our survival currency. Cognitively, there is a tax on all information we input, output, process, keep, remember, and even when we forget. We built tools to help ourselves with all types of cognitive tasks, from students who are learning to older adults living with neurodegenerative diseases such as Alzheimer's or other forms of dementia. The distribution of our cognitive efforts around how we process information splintered starting with the first songs, cave paintings and all the way to the written books, calculators, websites, mobile phones, Large Language Models (LLMs), Brain-Computer Interfaces (BCIs). This work addresses the spectrum of cognitive abilities impacted by use of multitude of our current and future technologies, providing the summary for future cognitive anthropologists to dig deeper. We offer a multidimensional framework to map the impact on human cognition in temporal, attentional, augmentation, diminishment, and other dimensions. Our framework builds upon analysis of over 160 papers and provides an overview of each tool in the proposed framework and its cognitive impact on each age group. Finally, we introduce KChart interactive tool to be able to track the impact on the human cognition and differentiate between multiple tools.

### 5. [PhysHow: Grounding Procedural Knowledge into Physical Experience](https://arxiv.org/abs/2612.17324v1)
👤 Jieneng Chen, Ruihong Shen | 📅 2026-12-10

**详情:** Coding agents improve quickly because every software task can be checked by running its tests. Physical procedures, however, have no such check. Over 200,000 online guides tell a person to "rinse the test tube," but not that water enters only beneath the running spout or that a filled tube spills when tilted, details a robot can learn only by trying. We present PhysHow, which grounds written procedures into simulation environments where such details become physical experience. From a guide, a coding agent writes the scene, subgoals with safety constraints, and physical interaction rules, and revises them from simulation diagnostics until the environment passes a physical fail-to-pass check. The goal must stay unmet when the robot stays still, and a closed-loop expert must reach it in every sampled scene, so environments are verified without human inspection. PhysHow achieves over 90% physical validity and produces PhysHow-Studio, a collection of 500 environments. Frontier agentic policies achieve at most 28.9% success on the evaluation set, revealing their limited ability to handle the diverse physical tasks. Practice in PhysHow-Studio raises average success across two models on unseen tasks from 25.0% to 37.5%, while expert demonstrations improve a $π_{0.5}$ policy from 0% to 14.5% without human teleoperation. Surprisingly, PhysHow-derived experience also improves real-world robot execution without live human guidance: on tube insertion, two agentic models each succeed in all five trials, compared with three of five for a human-guided baseline, while more than halving mean trial duration. PhysHow paves a way for robots to turn written procedures into physical experience at scale.

## 💎 产品精选 (Product Gems)
> Product Hunt Today

### 1. [hiCreator](https://www.producthunt.com/posts/hicreator)
> Turn a product link into a signed influencer campaign
🔥 547 votes

### 2. [Buffy by Freebuff](https://www.producthunt.com/posts/buffy-by-freebuff)
> Your 100% free, unlimited personal AI assistant
🔥 536 votes

### 3. [Bond](https://www.producthunt.com/posts/bond-721)
> The AI manager for your work
🔥 491 votes

### 4. [RankSpot](https://www.producthunt.com/posts/rankspot-2)
> Pay-as-you-go SEO and AI Search execution layer for agents
🔥 476 votes

### 5. [Hub](https://www.producthunt.com/posts/hub-d3d2bb55-5f42-4355-98fe-d7e0b636a030)
> Run 100 Claude Code or Codex sessions like 5
🔥 454 votes

### 6. [TheBold](https://www.producthunt.com/posts/thebold)
> Turn execution into meetings with investors
🔥 447 votes

### 7. [Creatify Max](https://www.producthunt.com/posts/creatify-max)
> Your ad teammate, from strategy to creation to launch
🔥 442 votes

### 8. [Plurai Simulation](https://www.producthunt.com/posts/plurai-simulation)
> A simulated world that makes your agent improve on every run
🔥 441 votes

## 🗨️ 社交热议 (Social)
> Reddit + X (Twitter) — AI/Tech Discussions

*暂无数据 (Reddit sensor 不可用，Grok 不可用)*

## 🗣️ 社区热点 (Community)
> V2EX 热门

### 1. [求助，老公被裁后在家炒股一年](https://www.v2ex.com/t/1263917)
💬 180 replies

### 2. [上了 10 年班才发现 windows 可以快速复制绝对路径](https://www.v2ex.com/t/1263801)
💬 107 replies

### 3. [刚在 x 上看到一个话题 你用的第一个代码编辑器是什么？](https://www.v2ex.com/t/1263831)
💬 106 replies

### 4. [请教一下海归入职地方国企的问题](https://www.v2ex.com/t/1263834)
💬 94 replies

### 5. [求助, 发现家里人在赌博该怎么办](https://www.v2ex.com/t/1263817)
💬 93 replies

## 💡 深度洞察 (Insights)
> HN Top Blogs + MIT Technology Review — 精选深度分析

### 1. [Four not-quite-breakthroughs that will shape 2027](https://www.technologyreview.com/2026/12/11/1152143/2027-breakthroughs-organ-preservation-tech/)
📍 Amy Nordrum | 📅 Fri, 11 Dec 2026

### 2. [AI is infiltrating IVF. We don’t know if it’s actually helping.](https://www.technologyreview.com/2026/12/11/1152260/ai-is-infiltrating-ivf-we-dont-know-if-its-actually-helping/)
📍 Jessica Hamzelou | 📅 Fri, 11 Dec 2026

### 3. [The Download: An AI doomsday forecast and the end of gas stations](https://www.technologyreview.com/2026/12/10/1152196/the-download-ai-2027-doomsday-forecast-gas-stations-evs/)
📍 Thomas Macaulay | 📅 Thu, 10 Dec 2026

### 4. [The EV transition is coming. What happens to gas stations?](https://www.technologyreview.com/2026/12/10/1152063/gas-stations-closing/)
📍 Casey Crownhart | 📅 Thu, 10 Dec 2026

### 5. [Roundtables: What’s Working, What’s Changing, What’s Next in 2027](https://www.technologyreview.com/2026/12/10/1150376/roundtables-whats-working-whats-changing-whats-next-in-2027/)
📍 MIT Technology Review | 📅 Thu, 10 Dec 2026

---
*报告由 Unified Intelligence Engine V2 自动生成*