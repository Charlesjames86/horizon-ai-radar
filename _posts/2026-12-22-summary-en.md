---
layout: default
title: "Horizon Summary: 2026-12-22 (EN)"
date: 2026-12-22
lang: en
---

> From 26 items, 17 important content pieces were selected

---

1. [Anthropic Releases Claude Opus 5.6 and Sonnet 5.6 with System Card](#item-1) ⭐️ 9.0/10
2. [Claude Refuses XSS Audit Without Defense Access, Sparking Guardrail Debate](#item-2) ⭐️ 8.0/10
3. [Anthropic Refuses to Share Non-Standard Claude Tokenizer, Sparking Debate](#item-3) ⭐️ 8.0/10
4. [Claude Code v2.1.354 makes Opus 5.6 and Sonnet 5.6 defaults](#item-4) ⭐️ 7.0/10
5. [Aurora Silicon Launches Beta Linux Distribution for Apple Silicon M1–M6](#item-5) ⭐️ 7.0/10
6. [Developers Share Claude Code Alternatives After Guardrail Changes](#item-6) ⭐️ 7.0/10
7. [DeepSeek prices may be causing Anthropic to influence government regulations](#item-7) ⭐️ 7.0/10
8. [Kimi Releases K3.2 Flash with Transparent Benchmarks](#item-8) ⭐️ 7.0/10
9. [Physical Modeling Exploration of a Simulated Violin](#item-9) ⭐️ 7.0/10
10. [commontraces.org: Share Agent Logs to Accelerate Open-Source LLM Research](#item-10) ⭐️ 7.0/10
11. [Free EU/UK Stock Prices API Built on MiFID II Post-Trade Data](#item-11) ⭐️ 7.0/10
12. [Endometriosis Framed as a Cancer-Like Phenomenon](#item-12) ⭐️ 6.0/10
13. [Bosch launches official local and remote heat pump APIs](#item-13) ⭐️ 6.0/10
14. [Colorado Study Tests Injection to Reverse Osteoarthritis](#item-14) ⭐️ 6.0/10
15. [Zotero 11 Released, Sparks Community Discussion](#item-15) ⭐️ 6.0/10
16. [Google Antigravity AI Coding Agent Arrives on Android and iOS](#item-16) ⭐️ 6.0/10
17. [Datasette Lite packaged as reusable Web Component](#item-17) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Anthropic Releases Claude Opus 5.6 and Sonnet 5.6 with System Card](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐️ 9.0/10

Anthropic has announced the release of Claude Opus 5.6 and Claude Sonnet 5.6, two new frontier models in its Claude lineup, accompanied by a published system card detailing their capabilities, limitations, and safety evaluations. As major frontier model releases from Anthropic, these updates directly affect developers, researchers, and enterprises relying on Claude for coding, analysis, and research workflows, while the accompanying system card sets expectations for transparency and safety governance in the competitive LLM market. The release includes a system card hosted as a PDF on Anthropic's assets domain, and community discussion suggests the models are being used for advanced tasks such as formal proof verification in Lean and ML research on protein folding, though concerns about guardrails and usage limits were also raised.

hackernews · _hmj · Dec 21, 19:36 · [Discussion](https://news.ycombinator.com/item?id=50995718)

**Background**: Anthropic's Claude family is organized into tiers—Haiku, Sonnet, Opus, and Fable—that differ in intelligence, speed, and cost, with Opus typically representing the most capable tier and Sonnet balancing capability with efficiency. A system card is a transparency document that records how a model was trained and tested, its intended use, and its known risks and limitations, helping organizations govern and deploy AI responsibly.

<details><summary>References</summary>
<ul>
<li><a href="https://claude.com/resources/articles/claude-models-explained-choosing-the-best-model-for-your-use-case">Claude models explained: choosing the best model for your use ...</a></li>
<li><a href="https://www.snowflake.com/en/artificial-intelligence/ai-governance/model-card/">What Is a Model Card? Sections, Templates & Best Practices ...</a></li>
<li><a href="https://www.redhat.com/en/blog/security-beyond-model-introducing-ai-system-cards">Security beyond the model: Introducing AI system cards</a></li>

</ul>
</details>

**Discussion**: Hacker News discussion was extensive, with users sharing first-hand accounts of using prior Claude models to solve a notable open mathematics problem (verified in Lean) and to explore ML ideas for protein folding, while others debated trustworthiness concerns, questioned the meaning of safety statistics like 'less than 0.1% of sessions affected,' and noted unusually generous subscription usage.

**Tags**: `#AI/ML`, `#LLM`, `#Anthropic`, `#Claude`, `#model-release`

---

<a id="item-2"></a>
## [Claude Refuses XSS Audit Without Defense Access, Sparking Guardrail Debate](https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27) ⭐️ 8.0/10

A Hacker News post reported that Anthropic's Claude refused to complete an XSS audit on the user's own website without 'Defense Access,' drawing 355 comments and 1,246 points. The thread gathered firsthand accounts from security researchers and developers whose legitimate defensive or systems work was blocked by Claude's safety guardrails. The debate highlights a growing tension between AI safety policies and legitimate defensive security work, affecting developers, security researchers, and anyone doing systems or firmware engineering. If capable models default to refusing cyber-related tasks, practitioners may be pushed toward less-restricted alternatives, undermining the value of safety-focused providers. Anthropic operates a Cyber Verification Program (CVP) with three access tiers that grants approved security teams access to its most capable models, including Claude Opus 5.5 and Sonnet 5.5. Commenters noted that guardrails also blocked non-security tasks such as device driver development, firmware validation, and an OpenWrt WiFi roaming bug fix.

hackernews · hoodied · Dec 22, 06:05 · [Discussion](https://news.ycombinator.com/item?id=51002442)

**Background**: Claude is Anthropic's family of large language models, which uses safety classifiers and guardrails to block potentially harmful requests, including cybersecurity-related prompts. Anthropic's Cyber Verification Program lets vetted security professionals apply for elevated access to models for defensive security work. XSS (cross-site scripting) is a common web vulnerability that security audits look for, and auditing one's own website is a standard defensive practice.

<details><summary>References</summary>
<ul>
<li><a href="https://support.claude.com/en/articles/14604842-cyber-verification-program">Cyber Verification Program | Claude Help Center</a></li>
<li><a href="https://www.anthropic.com/news/cyber-verification-program">Expanding the Cyber Verification Program \ Anthropic</a></li>
<li><a href="https://news.ycombinator.com/item?id=51002442">Claude won't finish an XSS audit on my own website... | Hacker News</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly critical, arguing that defense and offense are dual-use and that default-deny policies block legitimate work. Several shared concrete cases, including a researcher whose Xbox 360 kernel recompilation project was guardrailed by Opus 5.5 but yielded a new vulnerability under OpenAI's Daybreak, and a developer who said Chinese models were their only option for an OpenWrt WiFi patch.

**Tags**: `#AI safety`, `#security`, `#LLM guardrails`, `#Anthropic`, `#developer experience`

---

<a id="item-3"></a>
## [Anthropic Refuses to Share Non-Standard Claude Tokenizer, Sparking Debate](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 8.0/10

A Hacker News discussion, based on a shared Claude conversation, highlights Anthropic's refusal to release its non-standard Claude tokenizer and its policy of blocking work on tokenizers, pretraining data, and model architectures starting with its next Opus model. The thread drew 701 comments and 2,534 upvotes, with practitioners debating the implications for LLM reliability and research reproducibility. Tokenizers are a foundational component of LLMs, and withholding a non-standard one makes it harder for researchers and developers to reproduce results, estimate token costs, or study tokenization improvements. Anthropic's restrictive policy could set a precedent for how AI labs guard proprietary components, affecting anyone building on top of Claude or conducting open tokenization research. According to a comment citing Anthropic's December 18 announcement, the company will block work on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling at all model sizes starting with its next Opus model. A tokenization researcher noted that the Claude tokenizer is not BPE-based and is notably non-standard, while most other tokenization research has not significantly outperformed standard BPE.

hackernews · ubutler · Dec 21, 23:34 · [Discussion](https://news.ycombinator.com/item?id=50999227)

**Background**: Tokenizers split text into smaller units (tokens) that an LLM processes, and most open models use Byte Pair Encoding (BPE), which is publicly available. Claude's tokenizer is proprietary and non-standard, so developers often rely on third-party tools or regression-based estimates to count tokens. Anthropic's policy, described as blocking certain research areas, has raised concerns about reproducibility and transparency in AI development.

<details><summary>References</summary>
<ul>
<li><a href="https://www.claudetokenizer.com/">Claude Tokenizer</a></li>
<li><a href="https://www.vincentschmalbach.com/model-updates-break-llm-reproducibility/">How Model Updates Break LLM Reproducibility - Vincent Schmalbach</a></li>

</ul>
</details>

**Discussion**: Commenters expressed frustration that Anthropic's stance makes the tool less reliable for software engineers, with one RAG developer calling it ridiculous for a service provider to dictate what users can code. A tokenization researcher added technical depth by noting the Claude tokenizer's non-standard design, while others drew parallels to science-fiction themes of steering humanity away from progress.

**Tags**: `#LLM`, `#tokenization`, `#Anthropic`, `#AI policy`, `#research reproducibility`

---

<a id="item-4"></a>
## [Claude Code v2.1.354 makes Opus 5.6 and Sonnet 5.6 defaults](https://github.com/anthropics/claude-code/releases/tag/v2.1.354) ⭐️ 7.0/10

Claude Code v2.1.354 adds Claude Opus 5.6 (claude-opus-5-6) and Claude Sonnet 5.6 (claude-sonnet-5-6) as the default Opus and Sonnet models on most plans and providers, both with 1M context and new pricing of $4/$20 and $2/$10 per million tokens respectively. Saved Opus 5.5 and Sonnet 5.5 picks migrate to 5.6, and effort now starts at medium on the new models. This is a meaningful upgrade for Claude Code users, since the new default models bring a 1M-token context window and updated pricing to everyday coding sessions, while the effort-level reset and Enterprise opt-in mean teams need to review their configurations. It also reflects Anthropic's broader rollout of the 5.6 model family across cloud providers, with uneven availability that developers must plan around. On Enterprise plans the 5.6 models are off by default until an admin enables them, they are not yet available on Amazon Bedrock's Mantle endpoint, and Bedrock regions in the EU, Japan and Australia stay on older models until 5.6 profiles exist. The default Opus now requires data retention unless your organization is confirmed for zero data retention, and effort or auto-compact settings saved for 5.5 do not carry over to 5.6.

github · claude-code-publisher[bot] · Dec 21, 19:35

**Background**: Claude Code is Anthropic's agentic coding tool that runs in the terminal, VS Code and desktop app, letting developers delegate tasks to Claude models with configurable effort levels and automatic context compaction. Amazon Bedrock offers two inference endpoints, bedrock-runtime and bedrock-mantle, with the Mantle endpoint reserved for capabilities only available there, which explains why new models can lag on that path. Auto-compact summarizes conversations once context usage approaches a configurable token window, and effort levels control how much work Claude does per step.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.aws.amazon.com/bedrock/latest/userguide/endpoints.html">Inference endpoints supported by Amazon Bedrock</a></li>
<li><a href="https://www.turboai.dev/docs/claude-code/env-vars/CLAUDE_CODE_AUTO_COMPACT_WINDOW">CLAUDE_CODE_AUTO_COMPACT_WINDOW - turboai.dev</a></li>
<li><a href="https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings">Change the model, effort , and thinking settings | Claude Help Center</a></li>

</ul>
</details>

**Tags**: `#claude-code`, `#anthropic`, `#llm-models`, `#release-notes`, `#developer-tools`

---

<a id="item-5"></a>
## [Aurora Silicon Launches Beta Linux Distribution for Apple Silicon M1–M6](https://aurorasilicon.org/) ⭐️ 7.0/10

Aurora Silicon has announced the beta release of its Linux distribution for Apple Silicon Macs, covering the M1 through M6 chip generations, with Omarchy as its flagship distribution. Community members report that alpha builds have been running as daily drivers on M1 Air, M4 Air, and M5 Max MacBook Pro hardware for several months. This marks a significant milestone for the Linux-on-Apple-hardware community, as users report the distribution is already daily-driver capable with working deep sleep, strong battery life, and fast performance. It also signals growing competition in the Apple Silicon Linux space, with users comparing it to established tools like OrbStack and debating distribution philosophy and AI integration. The distribution is built around Omarchy as its flagship, and while users praise overall stability, they note that M3 models are not yet great for gaming and that more optimization work remains. The beta announcement is available on the Aurora Silicon blog, and the project also offers an Aurora Linux installer for Apple Silicon Macs.

hackernews · jgoyvaerts · Dec 22, 13:38 · [Discussion](https://news.ycombinator.com/item?id=51006486)

**Background**: Apple Silicon Macs use a boot process similar to iPhones and iPads, and Apple does not provide official documentation for its SoCs, so running Linux requires reverse-engineering the hardware. The Asahi Linux project pioneered this effort by porting the Linux kernel and related software to Apple Silicon Macs, and it now tracks feature support across M1, M2, and M3 series chips. Aurora Silicon builds on this ecosystem by offering a complete, polished Linux experience from installation to everyday use.

<details><summary>References</summary>
<ul>
<li><a href="https://asahilinux.org/">Asahi Linux</a></li>
<li><a href="https://en.wikipedia.org/wiki/Asahi_Linux">Asahi Linux - Wikipedia</a></li>
<li><a href="https://support.apple.com/guide/security/boot-process-secac71d5623/web">Boot process for a Mac with Apple silicon - Apple Support</a></li>

</ul>
</details>

**Discussion**: Commenters were divided: some praised the alpha builds as excellent and daily drivable, while others objected to Omarchy as the flagship distribution and said they would wait for alternative forks. A recurring concern was that handing AI keys to the OS could expose the entire filesystem to training, and one user said the distribution would need serious macOS-Linux integration to displace OrbStack.

**Tags**: `#linux`, `#apple-silicon`, `#operating-systems`, `#open-source`, `#hardware-support`

---

<a id="item-6"></a>
## [Developers Share Claude Code Alternatives After Guardrail Changes](https://news.ycombinator.com/item?id=51002896) ⭐️ 7.0/10

An Ask HN thread (778 points, 344 comments) asked developers where they moved their agentic coding workflows after Anthropic's recent guardrail changes made one long-time Max subscriber distrust the model for writing secure code. Respondents described migrating to open-weight models, alternative harnesses, and different subscription or per-token billing arrangements. The thread shows that guardrail and trust concerns can push paying developers toward open-weight models and self-built or third-party harnesses, which could reshape demand across the AI coding tool ecosystem. It also highlights growing interest in model-agnostic tooling and billing models that let developers mix providers. Commenters cited Chinese open-weight models such as Kimi K3, GLM-5.3-Flash, DeepSeek-V4.x-Flash and Qwen4-35B-A3B, often accessed via OpenRouter, alongside harnesses like OpenCode, Goose, OpenChamber, Google Neon with Antigravity, and Snowflake Cortex CLI. Several noted that safeguards still require excessive approvals, pushing them to disable them or pay per token.

hackernews · fnoef · Dec 22, 07:21

**Background**: Claude Code is Anthropic's agentic coding tool, and an agent harness is the software infrastructure around a large language model—state, tool execution, feedback loops, and constraints—that turns a raw model into an agent. Open-weight models are models whose weights can be downloaded and self-hosted, offering privacy and provider independence. Anthropic's guardrail changes refer to adjustments in Claude Code's safety and approval mechanisms that some users found restrictive.

<details><summary>References</summary>
<ul>
<li><a href="https://www.langchain.com/blog/the-anatomy-of-an-agent-harness">The Anatomy of an Agent Harness - langchain.com</a></li>
<li><a href="https://usepoly.co/best-open-weight-coding-models">Best open - weight coding models (2026): local and hosted</a></li>
<li><a href="https://brainfile.io/claude-code-guardrails-guide">Claude Code Guardrails : Why Claude Ignores Your Rules... | Brainfile</a></li>

</ul>
</details>

**Discussion**: Sentiment was broadly positive toward open-weight and model-agnostic approaches: one commenter said they pivoted to 100% open-weight models, built their own harness, and started a consulting company for local private AI, while others praised OpenCode's flexibility and mixing subscriptions with subagents. Concerns centered on excessive approval prompts in guarded tools and a preference for owning data rather than depending on a single vendor.

**Tags**: `#AI coding agents`, `#Claude Code`, `#open-weight models`, `#developer tools`, `#LLM harnesses`

---

<a id="item-7"></a>
## [DeepSeek prices may be causing Anthropic to influence government regulations](https://mutable.cc/blog/deepseek-is-crushing-anthropic/) ⭐️ 7.0/10

An opinion piece arguing that DeepSeek's low pricing may be prompting Anthropic to lobby for regulations that protect closed-model business models, accompanied by a lively HN debate on open-weight AI and market competition.

hackernews · 0xbadcafebee · Dec 22, 02:18 · [Discussion](https://news.ycombinator.com/item?id=51000839)

**Tags**: `#AI policy`, `#LLM pricing`, `#open-weight models`, `#regulatory capture`, `#Anthropic`

---

<a id="item-8"></a>
## [Kimi Releases K3.2 Flash with Transparent Benchmarks](https://www.kimi.ai/blog/kimi-k3-2-flash) ⭐️ 7.0/10

Moonshot AI has launched Kimi K3.2 Flash, its first smaller, speed- and cost-focused model, featuring a 1M-token context window and native image and video input. The announcement explicitly acknowledges a performance gap versus frontier models, a rare admission that drew praise for transparency. The release signals that a major open-weight lab is willing to compete on price and transparency rather than claiming frontier parity, and it intensifies the debate over whether open-weight models can undercut closed-weight rivals on cost. It also sets a precedent for honest limitation disclosure in model announcements. K3.2 Flash is priced at $0.30 per million input tokens and $1.20 per million output tokens, and it rolls out immediately across Kimi.ai, the Kimi mobile apps, Kimi Work, and Kimi Code. It is positioned for everyday coding, parallel subagents, and high-volume automation, though community members note it costs over twice as much as DeepSeek and includes cache write costs.

hackernews · tocariimaa · Dec 22, 02:10 · [Discussion](https://news.ycombinator.com/item?id=51000756)

**Background**: Open-weight models publish their trained parameters so anyone can download, run, and fine-tune them, a strategy increasingly used by labs like Moonshot AI to compete with closed-weight providers. Benchmark transparency has become a major concern in LLM evaluation, with frameworks such as Benchmark Transparency Cards pushing for clear disclosure of methodology and limitations. A 'Flash' variant typically denotes a smaller, faster model optimized for cost efficiency rather than peak capability.

<details><summary>References</summary>
<ul>
<li><a href="https://www.kimi.com/en/blog/kimi-k3-2-flash">Meet Kimi K 3 . 2 Flash , Our First Flash Model for Everyday Work</a></li>
<li><a href="https://aimarketcap.io/news/moonshot-ai-kimi-k3-2-flash/">Kimi K 3 . 2 Flash : Benchmarks and API Pricing | Aimarketcap.io</a></li>
<li><a href="https://en.wikipedia.org/wiki/Open_weights">Open weights - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters widely praised the candid acknowledgment of performance gaps, with one calling it refreshing and hilarious. Others questioned the value proposition, noting the model is over twice the price of DeepSeek with barely better performance, while some expressed enthusiasm for directing spending toward open-weight labs like Mistral, Kimi, and DeepSeek instead of closed-weight providers.

**Tags**: `#AI/ML`, `#LLM`, `#open-weight models`, `#model release`, `#benchmarking`

---

<a id="item-9"></a>
## [Physical Modeling Exploration of a Simulated Violin](https://www.virtu.is/p/simulated-violin) ⭐️ 7.0/10

An article on virtu.is presents a physical modeling approach to simulating a violin, discussing the challenges of recreating string instrument acoustics and the nuances of performing on a virtual instrument. It uses Bach's solo Sonatas and Partitas as a testbed for the simulation. This work highlights the ongoing difficulty of realistically synthesizing bowed string instruments, a key frontier in audio synthesis and DSP that affects music technology, virtual instruments, and embedded audio applications. It also sparks discussion about the gap between simulation and playable performance. The article does not provide access to the simulation or detailed implementation information, and it mentions the need to practice the virtual instrument without fully explaining what that entails. Commenters also noted audible clicky sounds and an extra note in a chromatic scale, and questioned how well bow-hair behavior is modeled.

hackernews · chaosprint · Dec 21, 10:33 · [Discussion](https://news.ycombinator.com/item?id=50988579)

**Background**: Physical modeling synthesis generates sound by simulating the physics of a vibrating object with mathematical equations and algorithms, rather than by playing back samples or using oscillators. For bowed strings, models typically simulate the interaction between bow and string, including phenomena like Helmholtz motion, often using techniques such as digital waveguide synthesis. These methods aim to capture realistic acoustic behavior but remain challenging for complex instruments like the violin.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Physical_modelling_synthesis">Physical modelling synthesis - Wikipedia</a></li>
<li><a href="https://ccrma.stanford.edu/~jos/pasp/Digital_Waveguide_Bowed_String.html">Digital Waveguide Bowed-String - Stanford University</a></li>
<li><a href="https://www.acoustics.ed.ac.uk/wp-content/uploads/Theses/Desvages_Charlotte__PhDThesis_UniversityOfEdinburgh_2018.pdf">Physical Modelling of the Bowed String and Applications to ...</a></li>

</ul>
</details>

**Discussion**: Commenters praised the technical ambition, with a violinist noting the significance of Bach's solo Sonatas and Partitas, while others criticized the lack of access to the simulation and implementation details. A developer attempting to physically model an orchestra said strings are among the trickiest instruments, and several commenters pointed out audible artifacts and questioned the realism of bow-hair modeling.

**Tags**: `#physical modeling`, `#audio synthesis`, `#DSP`, `#music technology`, `#violin`

---

<a id="item-10"></a>
## [commontraces.org: Share Agent Logs to Accelerate Open-Source LLM Research](https://commontraces.org/) ⭐️ 7.0/10

commontraces.org launched a crowdsourced collection of real coding-agent traces, asking contributors to upload their agent logs under CC0 (public domain) so anyone can freely download and use them for open-source LLM research. The site provides an upload CLI that redacts keys and personal details locally on the user's device before submission. Real agent traces are scarce in the open-source community, and a public-domain corpus could let researchers train, distill, and evaluate agentic models without relying on closed labs' proprietary data. If it gains traction, it could become a shared resource analogous to other open datasets that accelerated open-source LLM development. Contributions are released under CC0, meaning no attribution or restrictions apply, and the CLI performs local redaction of keys and personal details to address privacy concerns. The dataset focuses specifically on real coding-agent traces rather than synthetic or curated demonstrations.

hackernews · MonLiH · Dec 21, 19:52 · [Discussion](https://news.ycombinator.com/item?id=50996047)

**Background**: AI agents are systems that interleave reasoning steps with tool calls, such as running code or editing files, to complete tasks. A trace is a structured record of every step an agent takes—prompts, tool invocations, intermediate reasoning, and outputs—which is valuable for debugging, evaluation, and training smaller models via distillation. Open-source researchers often lack access to such real-world traces because they are typically held privately by companies or users.

<details><summary>References</summary>
<ul>
<li><a href="https://commontraces.org/">commontraces: real coding-agent traces in the public domain</a></li>
<li><a href="https://genai.owasp.org/llmrisk/llm022025-sensitive-information-disclosure/">OWASP LLM 02: 2025 Sensitive Information Disclosure</a></li>
<li><a href="https://arxiv.org/abs/2505.13820">[2505.13820] Structured Agent Distillation for Large Language ... Configure tracing for AI agent frameworks - Microsoft Foundry What Is an AI Trace? A Practical Guide to Tracing LLMs and Agents LLM Tracing & AI Tracing for Agents | MLflow AI Platform Tracing — Dataiku DSS 15 documentation LLM Observability & Application Tracing (Open Source) - Langfuse</a></li>

</ul>
</details>

**Discussion**: Commenters debated whether closed models still expose genuine reasoning traces, with one arguing that distillation's real value comes from literal token-by-token output rather than summaries. Others raised privacy and utility concerns—most user data is either worthless for training or too sensitive to publish—while some noted that even reasoning summaries can be post-processed to bootstrap model reasoning, and suggested preserving encrypted thinking traces since their length is a useful RL signal.

**Tags**: `#LLM`, `#open-source`, `#agent logs`, `#dataset`, `#privacy`

---

<a id="item-11"></a>
## [Free EU/UK Stock Prices API Built on MiFID II Post-Trade Data](https://sparcero.com/apis/eu-uk-exchanges/) ⭐️ 7.0/10

A developer launched a free API that aggregates post-trade stock data published by EU and UK exchanges under MiFID II/MiFIR rules, covering historical transactions back to September 2025. The project, started in mid-2025, aims to make it easier to recover stock prices and transaction data that are otherwise only available for two business days in unstandardized CSV or JSON files. This API lowers the barrier for developers building stock-related apps or backtesting strategies on EU and UK market data, which has traditionally been fragmented and short-lived. It also demonstrates how regulatory transparency requirements can be turned into practical open-data infrastructure, potentially inspiring similar projects in other jurisdictions. ESMA confirmed to the developer that the data can be used and redistributed freely as long as no fee is charged, and indirect commercial benefit (such as ads or upsells) is allowed. However, historical coverage is currently limited to September 2025 onward, and some exchanges or companies—such as BVB (Romania) and Simtel (SMTL)—may not be fully represented.

hackernews · janmo · Dec 21, 08:55 · [Discussion](https://news.ycombinator.com/item?id=50987780)

**Background**: MiFID II and MiFIR are EU regulations that require trading venues to publish post-trade transparency data—such as executed trade prices and volumes—for shares, depositary receipts, ETFs, and similar instruments. Exchanges typically make this data available free of charge but only for the minimum required two business days, often as unstandardized CSV or JSON files. ESMA, the European Securities and Markets Authority, provides guidance on these transparency requirements, and the data is meant to give market participants near real-time visibility into executed trades.

<details><summary>References</summary>
<ul>
<li><a href="https://www.esma.europa.eu/sites/default/files/2023-07/ESMA74-2134169708-6870_Manual_on_post-trade_transparency.pdf">ESMA74-2134169708-6870 Manual on pre-trade and post-trade ...</a></li>
<li><a href="https://www.esma.europa.eu/document/cp-manual-post-trade-transparency">CP Manual on post-trade transparency</a></li>

</ul>
</details>

**Discussion**: Commenters were largely positive, praising the project as a useful alternative to the European Consolidated Tape Provider for non-real-time data. Several raised concerns about limited historical coverage, missing companies on some exchanges like BVB, and whether the API covers bonds, derivatives, or structured products; one commenter also asked about MiCA projects.

**Tags**: `#finance`, `#api`, `#stock-market`, `#mifid-ii`, `#open-data`

---

<a id="item-12"></a>
## [Endometriosis Framed as a Cancer-Like Phenomenon](https://www.intechopen.com/chapters/1241764) ⭐️ 6.0/10

An academic chapter published on IntechOpen reframes endometriosis as a cancer-like phenomenon, highlighting molecular and cellular similarities between the benign gynecological condition and malignant processes. The chapter has drawn attention on Hacker News, where commenters shared personal experiences with severe pain and diagnostic delays. This framing could shift how clinicians and researchers approach endometriosis, potentially accelerating research into targeted therapies and earlier diagnosis for a condition affecting roughly 10% of women of reproductive age. It also underscores the urgent need for better diagnostic tools, given that patients often wait 7 to 10 years for a confirmed diagnosis. The chapter draws on evidence that endometriosis shares molecular and cellular hallmarks with cancer, including enhanced proliferation and estrogen-dependent inflammatory signaling, despite being traditionally classified as benign. Diagnostic delay remains a major challenge, with studies reporting intervals of up to 7–10 years between symptom onset and confirmed diagnosis.

hackernews · Topfi · Dec 22, 14:08 · [Discussion](https://news.ycombinator.com/item?id=51006911)

**Background**: Endometriosis is a chronic condition in which tissue similar to the uterine lining grows outside the uterus, causing severe pain, inflammation, and sometimes infertility. It affects over 190 million young women worldwide and is historically treated as a benign gynecological disorder, though growing evidence shows it can mimic cancer in imaging findings, serum tumor markers, and molecular signatures. Diagnosis typically requires invasive laparoscopy, contributing to long delays in care.

<details><summary>References</summary>
<ul>
<li><a href="https://www.annals-research-oncology.com/endometriosis-a-cancer-mimicking-disease-and-the-need-for-a-translational-perspective/">Endometriosis: a cancer-mimicking disease and the need for a ...</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC11625652/">Time to Diagnose Endometriosis: Current Status, Challenges ...</a></li>
<li><a href="https://www.mdpi.com/1422-0067/27/10/4510">Cancer-like Hallmarks of Endometriosis: The Role of Estrogen ...</a></li>

</ul>
</details>

**Discussion**: Commenters on Hacker News shared deeply personal experiences, describing endometriosis as causing unbearable, recurring pain and noting that hormone therapies often fail or cause severe side effects. Several expressed frustration with diagnostic delays and limited access to excision surgery specialists, with one commenter quoting his wife: "If endometriosis would be a male disease, it would have been cured 50 years ago."

**Tags**: `#endometriosis`, `#medical-research`, `#healthcare`, `#women's-health`, `#hacker-news`

---

<a id="item-13"></a>
## [Bosch launches official local and remote heat pump APIs](https://developer.bosch-homecomfortgroup.com/) ⭐️ 6.0/10

Bosch Home Comfort Group has launched an official developer portal offering an Open Web API for heat pump dashboards, a Partner Web API for fleet management, and an Open Local API for direct smart home integration over the local network. The APIs allow users to read live data and change heat pump settings from their own applications. This is a notable step toward smart home interoperability and DIY energy management, giving homeowners and integrators official, supported access to heat pump data instead of relying on reverse-engineered protocols. It could encourage other HVAC manufacturers to open their ecosystems, though the impact is limited to a niche hardware category. The portal distinguishes between an Open Web API for personal dashboards, a Partner Web API for remotely controlling customers' heat pumps and boilers and acting on errors early, and an Open Local API for local-network smart home integration. Community members note that Bosch's Wi-Fi module alone costs around €250 and heat pumps run €7,000–11,000, and that local access can also be achieved via an EMS-ESP gateway on the EMS bus.

hackernews · n03dic0de3 · Dec 22, 11:36 · [Discussion](https://news.ycombinator.com/item?id=51005157)

**Background**: Heat pumps are increasingly common heating and cooling systems that can be monitored and controlled digitally, but manufacturers have historically kept their protocols proprietary, forcing hobbyists to reverse-engineer them. Bosch's Home Comfort Group makes heat pumps and boilers under brands such as Bosch and Buderus, and its new developer portal formalizes access that previously required unofficial tools. Smart home platforms like Home Assistant rely on such APIs or local bus gateways to automate heating based on energy prices, weather, or occupancy.

<details><summary>References</summary>
<ul>
<li><a href="https://developer.bosch-homecomfortgroup.com/">Bosch Home Comfort Group Developer Portal</a></li>
<li><a href="https://bosch-buderus-wp.github.io/en/docs/smarthome/">Integrating a heat pump into a smart home: local API and EMS ...</a></li>

</ul>
</details>

**Discussion**: Commenters welcomed the move but raised practical concerns: Bosch's high hardware and Wi-Fi module costs, the risk that the API becomes an attack surface in an era of AI-assisted hacking, and the likelihood of a vendor rug-pull citing security once the community grows, citing Volkswagen's Home Assistant support as a cautionary example. Others shared DIY alternatives, including an ESP32-based controller for Mitsubishi systems and a €160 Modbus-to-MQTT adapter used to smarten a 20-year-old IVT geothermal heat pump.

**Tags**: `#smart-home`, `#IoT`, `#APIs`, `#heat-pumps`, `#interoperability`

---

<a id="item-14"></a>
## [Colorado Study Tests Injection to Reverse Osteoarthritis](https://www.colorado.edu/today/2026/04/06/simple-shot-shows-promise-reverse-osteoarthritis-within-weeks) ⭐️ 6.0/10

Researchers at the University of Colorado report that a simple injection shows promise for reversing osteoarthritis within weeks, according to a study published on April 6, 2026. The work is early-stage and has not yet been validated in large clinical trials. Osteoarthritis affects hundreds of millions of people worldwide and current treatments mainly manage pain rather than restore cartilage, so a disease-modifying injectable could be transformative. However, the result is a single early-stage study, and significant questions remain about whether cartilage repair actually translates into lasting pain relief. The study reportedly uses engineered proteins and a delivery approach that keeps the medicine in the knee for months rather than flushing out in days, but the specific molecules are not clearly listed in the coverage. Community analysis speculates the candidates may include teriparatide and TGF-β1, TGF-β3, SDF-1α, and CCL25, though this is unconfirmed.

hackernews · thelastgallon · Dec 22, 05:48 · [Discussion](https://news.ycombinator.com/item?id=51002321)

**Background**: Osteoarthritis is a degenerative joint disease in which the cartilage cushioning the ends of bones gradually wears away, causing pain, stiffness, and loss of mobility. Current standard care focuses on pain management and joint replacement rather than regenerating cartilage, and prior cartilage-repair approaches have shown limited ability to reduce patient-reported pain. Injectable biomaterials and disease-modifying candidates such as LNA043 are active areas of research aimed at slowing or reversing cartilage damage.

<details><summary>References</summary>
<ul>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC10150434/">A Review of Recent Innovations in Cartilage Regeneration ...</a></li>
<li><a href="https://www.nature.com/articles/s41591-022-02059-9">Angiopoietin-like 3-derivative LNA043 for cartilage ... - Nature</a></li>
<li><a href="https://en.wikipedia.org/wiki/Osteoarthritis">Osteoarthritis - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were cautiously interested but skeptical: one noted that cartilage repair often performs little better than placebo for pain, which may correlate more with synovitis and bone lesions, while another questioned whether the mechanism would translate from bone to cartilage cells. Others asked whether the injection is a true cure or merely a longer-lasting painkiller, and whether the approach could extend to degenerative disc disease in the spine.

**Tags**: `#biomedical-research`, `#osteoarthritis`, `#healthcare`, `#drug-development`, `#science`

---

<a id="item-15"></a>
## [Zotero 11 Released, Sparks Community Discussion](https://www.zotero.org/blog/zotero-11/) ⭐️ 6.0/10

Zotero has announced version 11 of its open-source reference manager, though the provided announcement contains no technical details about new features or changes. As a widely used open-source reference and bookmark manager, a new Zotero release matters to researchers, students, and anyone organizing web content, and the discussion highlights growing interest in self-hosted alternatives. The announcement lacks specifics on version 11's features, and community members note practical considerations such as Zotero's 300MB free cloud storage limit, WebDAV self-hosting options, and the ability to use it purely as a bookmark manager with SingleFile archiving.

hackernews · y1zhou · Dec 22, 07:32 · [Discussion](https://news.ycombinator.com/item?id=51002970)

**Background**: Zotero is a free, open-source tool for collecting, organizing, citing, and sharing research sources, and it automatically formats citations and bibliographies for academic writing. Beyond academic use, many people employ it as a general bookmark and library manager, and some self-host storage via WebDAV or run components like the translation server themselves to avoid vendor lock-in.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zotero.org/support/">Zotero Documentation</a></li>
<li><a href="https://softwarerecs.stackexchange.com/questions/48335/foss-and-selfhosted-alternative-to-endnote-zotero">FOSS and selfhosted alternative to Endnote/Zotero Best Self-Hosted Reference Management Tools 2026: Zotero vs ... Best Zotero alternatives in 2026 (we tested 7) — Unstore Best Zotero Alternatives (2026): Reference Managers Compared Zotero alternatives: 6 tools compared | SoftBests</a></li>

</ul>
</details>

**Discussion**: Commenters largely praised Zotero as a reliable, no-frills tool that works well even without citation features, with some using it to catalogue home libraries. Others described migrating to self-hosted tools like Grimmory and Karakeep, or self-hosting zotero-translation-server for BibLaTeX output, while noting caveats such as avoiding RSS feeds and the lack of SingleFile support on mobile.

**Tags**: `#Zotero`, `#reference-management`, `#open-source`, `#productivity`, `#bookmarking`

---

<a id="item-16"></a>
## [Google Antigravity AI Coding Agent Arrives on Android and iOS](https://antigravity.google/blog/antigravity-mobile/) ⭐️ 6.0/10

Google has released native Android and iOS apps for its Antigravity AI coding agent, allowing developers to control and monitor coding sessions from their phones. The mobile apps extend the existing desktop, IDE, CLI, and Python SDK offerings to mobile devices. This release brings Google's AI coding agent into the growing trend of remote and mobile development, letting developers review and steer agent work away from their desks. It also intensifies competition with other AI coding tools that offer remote agent control, such as Cursor. The apps are available on Google Play and the App Store, though regional availability varies and some users report the Google Play region block can be bypassed by installing the APK from third-party mirrors. Community feedback notes that Antigravity's auto-approve mode is less reliable than competitors like Codex and Claude, and that remote development modes raise security concerns about exposing desktop access to company servers.

hackernews · xnx · Dec 21, 17:48 · [Discussion](https://news.ycombinator.com/item?id=50994007)

**Background**: Google Antigravity is a software development platform where AI agents write, run, and test code with varying degrees of autonomy, powered by Gemini models. It is available free on macOS, Windows, and Linux as a desktop app, IDE, CLI, and Python SDK. Remote development with AI coding agents allows developers to run tasks on a devbox and control them from another device, including a phone, which is a growing trend in mobile software development.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Google_Antigravity">Google Antigravity - Wikipedia</a></li>
<li><a href="https://antigravity.google/">Google Antigravity — AI Agent Platform for Coding & Work</a></li>
<li><a href="https://www.buildfastwithai.com/blogs/cursor-remote-agents-any-device-2026">Cursor Remote Agents : Control Dev From Any Device (2026)</a></li>

</ul>
</details>

**Discussion**: Commenters welcomed the native app, with some noting they had been waiting for it or had built their own wrapper around the web view. However, several raised concerns: regional availability issues in Finland, Antigravity's auto-approve mode being less reliable than Codex and Claude, and security risks of remote development modes effectively exposing a backdoor from desktops to company servers.

**Tags**: `#AI coding agents`, `#Google Antigravity`, `#mobile development`, `#remote development`, `#security`

---

<a id="item-17"></a>
## [Datasette Lite packaged as reusable Web Component](https://simonwillison.net/2026/Dec/20/datasette-lite-web-component/) ⭐️ 6.0/10

Simon Willison released a new datasette-lite npm package that turns Datasette Lite into a reusable Web Component, installable via npm or loadable directly from a CDN. Alongside it, a new configuration tool at lite.datasette.io/npm/ generates copy-paste HTML for embedding Datasette Lite with your own data. This lowers the barrier to embedding browser-based SQLite exploration in any web page, replacing a previously undocumented and convoluted self-hosting process with a standard npm package and a simple configuration UI. It makes Datasette Lite's Pyodide/WebAssembly-powered data exploration accessible to a much wider audience of web developers. The component can be installed with npm or loaded directly from UNPKG, and the configuration tool outputs ready-to-paste HTML that loads the component and displays user-supplied data. Datasette Lite itself runs the full server-side Datasette Python application in the browser using Pyodide and WebAssembly, and a recent rewrite using service workers made it nearly indistinguishable from the real server-side app.

rss · Simon Willison · Dec 20, 22:50

**Background**: Datasette is a Python tool for exploring and publishing data, typically served from a server. Datasette Lite is a port that runs the full Datasette application entirely in the browser using Pyodide, a build of CPython compiled to WebAssembly, so no server is required. Web Components are a browser standard for defining custom HTML elements, allowing developers to package reusable UI and behavior as a single tag.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/simonw/datasette-lite">GitHub - simonw/datasette-lite: Datasette running in your ...</a></li>
<li><a href="https://simonwillison.net/2026/Nov/17/datasette-lite/">Running the full server-side Datasette Python app in the ...</a></li>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_custom_elements">Using custom elements - Web APIs | MDN - MDN Web Docs</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#web-components`, `#wasm`, `#pyodide`, `#sqlite`

---