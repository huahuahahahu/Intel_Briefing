# 🌐 全球情报日报 (Global Intel Briefing)
**日期:** 2026-11-29
**生成时间:** 03:59
**数据源:** HN, GitHub, 36Kr, WallStreetCN, V2EX, PH, ArXiv, X, TechCrunch, MIT TR

---

## 🛠️ 技术趋势 (Tech Trends)
> Hacker News + GitHub Trending

### 1. [Iran reportedly used Starlink in military operations against U.S.](https://techcrunch.com/2026/11/28/iran-reportedly-used-starlink-in-military-operations-against-u-s/)
📍 TechCrunch | 🔥  | 🕒 Sat, 28 Nov 2026

### 2. [Anthropic denies that Claude is ‘trained to sabotage work’](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Sat, 28 Nov 2026

### 3. [OpenAI’s new countersuit accuses Apple of ‘unlawfully pressuring vendors’](https://techcrunch.com/2026/11/28/openais-new-countersuit-accuses-apple-of-unlawfully-pressuring-vendors/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Sat, 28 Nov 2026

### 4. [This new sports app is designed specifically for women’s sports](https://techcrunch.com/2026/11/28/this-new-sports-app-is-designed-specifically-for-womens-sports/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Sat, 28 Nov 2026

### 5. [Sakana AI’s CEO says its homegrown models are about more than Japan’s national security](https://techcrunch.com/2026/11/28/sakana-ais-ceo-says-its-homegrown-models-are-about-more-than-japans-national-security/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Sat, 28 Nov 2026

### 6. [Nvidia hits pause on chip shipments to Southeast Asia](https://techcrunch.com/2026/11/26/nvidia-hits-pause-on-chip-shipments-to-southeast-asia/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Thu, 26 Nov 2026

### 7. [Is Alice Huang a spy or not?](https://techcrunch.com/2026/11/26/is-alice-huang-a-spy-or-not/)
📍 TechCrunch | 🔥  | 🕒 Thu, 26 Nov 2026

### 8. [X finally gets parental controls after 20 years](https://techcrunch.com/2026/11/26/x-finally-gets-parental-controls-after-20-years/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Thu, 26 Nov 2026

### 9. [A month with the iPhone Duo has changed how I use my phone](https://techcrunch.com/2026/11/26/a-month-with-the-iphone-duo-has-changed-how-i-use-my-phone/)
📍 TechCrunch | 🔥  | 🕒 Thu, 26 Nov 2026

### 10. [Grand Theft Auto VI proves why efficiency isn’t a virtue](https://techcrunch.com/2026/11/26/as-anthropic-ipos-grand-theft-auto-vi-proves-why-efficiency-isnt-a-virtue/)
📍 TechCrunch | 🔥 🔥 Featured | 🕒 Thu, 26 Nov 2026

## 💰 资本动向 (Capital Flow)
> 36Kr + 华尔街见闻

*暂无数据*

## 📚 学术前沿 (Research)
> ArXiv AI/ML Papers

### 1. [Stable Gated DeltaNet-2: Understanding and Mitigating Recurrent State Instability](https://arxiv.org/abs/2611.34051)
👤 Xichong Zhang, Xixuan Hao | 📅 2026-11-25

**详情:** Linear attention offers an efficient solution for long-sequence modeling via linear complexity and fixed-size recurrent states. Gated DeltaNet-2 (GDN-2) introduces independent channel-wise control over erasure and writing, enhancing state-update expressiveness and in-context retrieval, yet it suffers from training failures during long-context training. We trace these failures to the asymmetry between reading and modification directions during erasure, which yields non-normal erase operators whose directional gains accumulate across tokens, triggering exponential state growth even without new writes. To resolve this, we propose , employing symmetric erasure to ensure non-expansive state propagation and decay-regulated residual writing to preserve writing flexibility. Theoretically, we establish an O(T) upper bound on recurrent state growth while retaining chunkwise parallel computation. Experiments on ~1.6B parameter models show that  achieves stable training alongside improved long-context retrieval. Compared to GDN-2, it boosts the 128K average RULER score by 6.80 points in the recurrent setting and average accuracy across nine downstream tasks by 0.62 points in the hybrid setting.

### 2. [OS-Omni: Benchmarking Generalist Computer-Using Agents on Long-Horizon Workflows Across Platforms](https://arxiv.org/abs/2611.34232)
👤 Hui Shen, Yunta Hsieh | 📅 2026-11-25

**详情:** Computer-using agents are increasingly expected to complete realistic user goals rather than isolated GUI actions. However, existing benchmarks typically isolate web, mobile, or desktop environments, leaving it unclear whether a single generalist agent can execute long-horizon workflows that span multiple operating systems and persistent application states. We introduce OS-Omni, a live cross-platform benchmark and execution environment for evaluating computer-using agents across Windows, Ubuntu, macOS, iOS, Android, and Web environments. OS-Omni is released in versioned waves of 300 tasks each; this paper focuses on the first release, v1, which contains 48 tasks per platform and 12 cross-platform workflows that pair a desktop with an Android phone. OS-Omni provides reproducible initialization, platform-specific adapters, trajectory logging, and executable final-state evaluators, and includes controlled service-backed applications for workflows involving account, cart, budget, calendar, message, and other persistent state. Human studies show that OS-Omni tasks require 67.54 interaction steps, substantially exceeding OSWorld references of 15.0 steps. On v1, the strongest evaluated agent, Claude Opus 5.5, reaches 68.5% average success, trailing the 77.3% human reference by 8.8 points; the gap is uneven across platforms, with frontier models exceeding humans on Linux but trailing them by more than 25 points on iOS and macOS. These results indicate that current agents remain far from platform-robust, long-horizon computer use, especially when success requires sustained state tracking and durable final-state changes.

### 3. [Solve Vision with Code: Coding Agents Are Stronger Visual Reasoners Than Video Models](https://arxiv.org/abs/2611.34813)
👤 Dezhi Luo, Fengyuan Yu | 📅 2026-11-25

**详情:** Video generation models are increasingly evaluated as visual reasoners: given a first frame and a natural-language prompt, can the model produce the video in which the specified task is carried out? The paradigm is considered advantageous because the reasoning is native to the visual medium, unfolding directly in the frames rather than through language or code. Whether this native route is in fact the more reliable path to visual reasoning has not been tested against a symbolic alternative under the same conditions. We therefore pose the same tasks, with identical inputs, output specification and evaluator, to both media: rather than denoising pixels, a coding agent writes a program that renders the answer video, which an unmodified rule-based evaluator scores. On VBVR-Pro-Bench (Xu et al., 2026), a 500-instance suite spanning five cognitive categories with symbolic ground truth, the agent receives the same first frame and prompt as the video model, with no access to ground truth, metadata or generation models, and one attempt per instance. Three closed-model agents (Codex with gpt-6-astra, Claude Code with Fable 5.1 and Gemini CLI with Gemini 3.1 Pro) score 0.923, 0.894 and 0.893, each more than 0.22 above the strongest video model. Among 23 runnable open-weight models, the best, GLM-5, reaches 0.572, above all video models except the RL-trained one. Together, we show that for tasks whose solutions can be computed from a first frame and a prompt, program synthesis is currently a substantially more reliable route to visual reasoning than video generation. We further distinguish depictive programs, which navigate the image to recover a transferable scheme, from propositional programs, which operate on hard-coded values, revealing how visual reasoning unfolds in agent-written programs and what it implies for its nature of reasoning in general.

### 4. [What a Forecasting Leaderboard Can Establish: Resolution Reporting for Zero-Shot Time-Series Models](https://arxiv.org/abs/2611.31619)
👤 Arya Sikder, Sriram Pillutla | 📅 2026-11-23

**详情:** A foundation model for time series is pretrained once and then asked to forecast series it has never seen, so the evidence for it is its score on held-out datasets. Such datasets are scarce, and a few public leaderboards carry most comparisons, yet none of them states how small a difference its datasets can detect. We call that quantity the resolution of a board and introduce Vernier, a tool that computes it from the files a board already publishes. Vernier also reports which entries a board cannot separate from its leader and whether its order changes when unrelated parties submit. GIFT-Eval resolves 6.8 rank places, and its displayed neighbours sit 0.91 apart. The ten places of its top ten hold fewer than two resolvable steps. fev-bench, Chronos Benchmark II and TIME show the same pattern: their resolution is 3.6 to 19 times the gap between neighbours. With each of its 2,554 series as an independent source, BOOM is the one board that resolves its top ten. Below the resolution the order depends on who else submitted: across four boards, rules that rank against the pool reversed 43 top-ten pairs with neither entry rerun, in one update in seven. Boards also do not record how much history a model receives. On 70 configurations, shortening it raised the error of three of four open models, two of them by 15%. We release Vernier, which runs this report with one command on any leaderboard that publishes per-dataset scores: https://github.com/therealram18/vernier

### 5. [ProxyGenBench: Benchmarking Proxy-Guided Video Generation](https://arxiv.org/abs/2611.34457)
👤 Zhenchen Tang, Haolin Lu | 📅 2026-11-25

**详情:** Recent video generators produce realistic videos, yet controlling how scenes unfold remains challenging. Structural proxies, such as animated 3D blockouts, guide generation by specifying scene layout, motion, camera behavior, and event order. However, these coarse inputs leave details unspecified and may contain artifacts that should not be reproduced. Successful proxy-guided generation must therefore Preserve intended structure, Complete missing content and correct proxy artifacts, and Bind text, image, and audio conditions to the right entities and events. We introduce ProxyGenBench to study these interacting requirements, with 312 evaluation cases from 60 scenes across three scene tasks and controlled variations in proxy fidelity, text detail, and multimodal inputs. We evaluate five video generators using verified, case-specific checklists. Experiments show that proxies improve spatiotemporal control, but greater proxy detail can coincide with poorer completion, while strong structural adherence does not ensure correct binding.

## 💎 产品精选 (Product Gems)
> Product Hunt Today

### 1. [Alsona](https://www.producthunt.com/posts/alsona)
> AI agents that turn buying signals into booked sales calls
🔥 564 votes

### 2. [beacon.sh](https://www.producthunt.com/posts/beacon-sh)
> Open-source self-improving memory for AI coding agents
🔥 533 votes

### 3. [Wanaka Studio](https://www.producthunt.com/posts/wanaka-studio)
> Make and publish 3D games with the first AI game engine
🔥 500 votes

### 4. [Empacer](https://www.producthunt.com/posts/empacer)
>  The voice-first assistant for small and medium businesses
🔥 488 votes

### 5. [Screen Studio 4.0](https://www.producthunt.com/posts/screen-studio-4-0)
> Glass Loupe, Camera Cutout, Edit by Transcript, and more
🔥 477 votes

### 6. [RankSpot](https://www.producthunt.com/posts/rankspot-2)
> Pay-as-you-go SEO and AI Search execution layer for agents
🔥 472 votes

### 7. [Product Hunt MCP](https://www.producthunt.com/posts/product-hunt-mcp-2)
> The community you trust in the assistant you use
🔥 470 votes

### 8. [Scalekit](https://www.producthunt.com/posts/scalekit)
> MCP gateway for production agents that acts on your behalf
🔥 447 votes

## 🗨️ 社交热议 (Social)
> Reddit + X (Twitter) — AI/Tech Discussions

*暂无数据 (Reddit sensor 不可用，Grok 不可用)*

## 🗣️ 社区热点 (Community)
> V2EX 热门

### 1. [Antigravity 被封号了](https://www.v2ex.com/t/1260571)
💬 59 replies

### 2. [指纹浏览器这个词是什么时候开始出现的? 好奇怪的叫法](https://www.v2ex.com/t/1260584)
💬 34 replies

### 3. [买了 gemini pro 年会员，我后悔了。](https://www.v2ex.com/t/1260623)
💬 30 replies

### 4. [作为一名普通程序员，好像看不到未来了](https://www.v2ex.com/t/1260547)
💬 28 replies

### 5. [办公室头顶装摄像头怎么摸鱼](https://www.v2ex.com/t/1260560)
💬 22 replies

## 💡 深度洞察 (Insights)
> HN Top Blogs + MIT Technology Review — 精选深度分析

### 1. [The Download: Innovators Under 35 nominations are open, and a bionic window into the mind](https://www.technologyreview.com/2026/11/27/1149960/the-download-the-download-innovators-under-35-nominations-bionic-hand/)
📍 Thomas Macaulay | 📅 Fri, 27 Nov 2026

### 2. [Our 2027 Innovators Under 35 competition is now open](https://www.technologyreview.com/2026/11/27/1149857/2027-innovators-under-35-competition-nominate/)
📍 Amy Nordrum | 📅 Fri, 27 Nov 2026

### 3. [How cutting-edge prosthetics can help probe the human mind](https://www.technologyreview.com/2026/11/27/1149946/cutting-edge-prosthetics-allow-researchers-to-probe-the-human-mind/)
📍 Jessica Hamzelou | 📅 Fri, 27 Nov 2026

### 4. [The Download: Better bionic hands and AI’s natural-gas boom](https://www.technologyreview.com/2026/11/26/1149934/the-download-better-bionic-hands-ai-natural-gas-boom/)
📍 Thomas Macaulay | 📅 Thu, 26 Nov 2026

### 5. [The next generation of bionic hands is here—and they can feel](https://www.technologyreview.com/2026/11/26/1149923/the-next-generation-of-bionic-hands-is-here-and-they-can-feel/)
📍 Jessica Hamzelou | 📅 Thu, 26 Nov 2026

---
*报告由 Unified Intelligence Engine V2 自动生成*