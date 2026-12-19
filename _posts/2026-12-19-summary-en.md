---
layout: default
title: "Horizon Summary: 2026-12-19 (EN)"
date: 2026-12-19
lang: en
---

> From 32 items, 19 important content pieces were selected

---

1. [Meta Releases Muse Glimmer 1.5 Open-Weights 30B Dense Model](#item-1) ⭐️ 8.0/10
2. [GTA VI Runs at 30 FPS on Linux via Community Port](#item-2) ⭐️ 8.0/10
3. [Google launches Gemini Helium for fast, high-volume workloads](#item-3) ⭐️ 8.0/10
4. [Redis confirms GitHub breach: hijacked accounts hit signing key](#item-4) ⭐️ 8.0/10
5. [Anthropic Releases Rattle, a Verified Rust-Like Research Language](#item-5) ⭐️ 8.0/10
6. [CockroachDB to close source code for new versions](#item-6) ⭐️ 8.0/10
7. [Anthropic Blocks Claude from LLM Pretraining Research, Slows AI R&D Gains](#item-7) ⭐️ 8.0/10
8. [OpenAI launches GPT-Live-1.2 with full-duplex video](#item-8) ⭐️ 8.0/10
9. [Libjpeg-Turbo Maintainer Questions Project's Future Amid Burnout and AI Strain](#item-9) ⭐️ 8.0/10
10. [ATor Tool Triages Anna's Archive Torrent Swarm Health](#item-10) ⭐️ 7.0/10
11. [Cyberpunk 2077 Hits 70fps on M5 Max MacBook via Aurora Linux](#item-11) ⭐️ 7.0/10
12. [GitLab.com Adds Support for Post-Quantum SSH Keys](#item-12) ⭐️ 7.0/10
13. [chonk.cpp hits 107.9 tok/s on one RTX 3090 with Mistral 5 Nano](#item-13) ⭐️ 7.0/10
14. [Swarmholler: Offline Search and Torrent Retrieval for Book Catalogs](#item-14) ⭐️ 7.0/10
15. [Three bugs found in Anthropic's formally verified Rattle parser](#item-15) ⭐️ 7.0/10
16. [Cookie 'Reject All' Fails to Stop Tracking on 27%–87% of Popular Sites](#item-16) ⭐️ 7.0/10
17. [Google's LiteRT Accelerators Speed Up Gemma 4 on Desktop](#item-17) ⭐️ 7.0/10
18. [Wix Refunds Domain Transfer, Locks Account, Claims Ownership](#item-18) ⭐️ 6.0/10
19. [Datasette Paper adds collaborative markdown documents to Datasette](#item-19) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Meta Releases Muse Glimmer 1.5 Open-Weights 30B Dense Model](https://dev.meta.ai/models/muse-glimmer) ⭐️ 8.0/10

Meta has released Muse Glimmer 1.5, an open-weights 30B dense model with improved vision and coding capabilities, available on Hugging Face. The release drew strong community interest, with 620 points and 182 comments on Hacker News, including hands-on coding and vision evaluation reports. This release strengthens the open-weights model ecosystem by offering a capable dense alternative to competing models like Mistral 5 Nano and Qwen, giving developers more options for local deployment and customization. It also signals Meta's continued investment in open model releases with multimodal capabilities. As a dense 30B model, Muse Glimmer 1.5 activates all parameters for every token, which may make it slower than mixture-of-experts models like Mistral 5 Nano (7B activated) on the same hardware. However, community reports note it uses significantly fewer tokens per task—about 75k versus 275k for Qwen4 35BA3—which could offset the speed difference in practice.

hackernews · giancarlostoro · Dec 18, 21:24 · [Discussion](https://news.ycombinator.com/item?id=50957517)

**Background**: Open-weights models are AI models whose trained parameters (weights and biases) are publicly released, allowing anyone to download, run, and fine-tune them locally. Dense models activate all parameters for every token, while mixture-of-experts (MoE) models route each token through only a subset of expert networks, trading memory and serving complexity for throughput. Vision-language models combine a language model backbone with a vision encoder to process both text and images, enabling tasks like reading screens and documents.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Open_weights">Open weights - Wikipedia</a></li>
<li><a href="https://developer.nvidia.com/blog/dense-vs-moe-models-active-parameters-throughput-and-when-to-choose-each/">Dense vs. MoE Models: Active Parameters, Throughput, and When ...</a></li>

</ul>
</details>

**Discussion**: Commenters were largely positive, with one reporting that Muse Glimmer 1.5 volunteered a sophisticated custom context menu solution in Swift that required heavy prompting with Qwen 4 35B, though it was slower. Others noted benchmark performance comparable to Mistral 5 Nano and highlighted its lower token usage per task as a potential speed advantage, while an image-to-HTML evaluation called it a huge improvement over 1.0 but still 'barely usable' for that kind of work.

**Tags**: `#open-weights`, `#LLM`, `#Meta`, `#model-release`, `#vision-language`

---

<a id="item-2"></a>
## [GTA VI Runs at 30 FPS on Linux via Community Port](https://portwatch-vi.xyz/) ⭐️ 8.0/10

A community-driven port of the leaked Xbox Series build of Grand Theft Auto VI now runs on Linux at a stable 30 FPS, just 25 days after the executable was released. Testers report achieving this performance on a budget AMD Radeon RX 9060 XT 8GB GPU paired with a Ryzen 5 5500 CPU. This achievement highlights the rapid progress of AI-assisted large-scale software reverse engineering, showing how community collaboration and LLM tools can dramatically accelerate porting complex games to new platforms. It raises questions about the future of game development and platform exclusivity, as unofficial PC versions may emerge long before official releases. The port is based on the VIctory-xmem project and runs on Linux, with testers noting higher frame rates on more powerful hardware. However, the community has pointed out that 1% low frame rates are not reported, which could hide performance drops that affect playability.

hackernews · notfried · Dec 18, 21:47 · [Discussion](https://news.ycombinator.com/item?id=50957790)

**Background**: GTA VI is a highly anticipated game developed by Rockstar Games, and its executable was recently released (or leaked) for Xbox Series consoles. Software reverse engineering involves analyzing compiled binaries to understand and recreate their functionality, traditionally a slow and labor-intensive process. AI-assisted tools like large language models (LLMs) are increasingly used to accelerate decompilation and code analysis, enabling community projects to port games to platforms like Linux much faster than before.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/NationalSecurityAgency/ghidra">GitHub - NationalSecurityAgency/ghidra: Ghidra is a software reverse ...</a></li>
<li><a href="https://openbin.ai/">OpenBin — Free AI Decompiler & Online Reverse Engineering Platform</a></li>

</ul>
</details>

**Discussion**: The community is largely impressed, with some calling it an incredible technical achievement and warning that Rockstar should accelerate an official PC release. Others criticize the LLM-generated website's visual design and request 1% low FPS metrics to better assess performance consistency, while some joke about future mods like a cycling trainer controller.

**Tags**: `#gaming`, `#linux`, `#reverse-engineering`, `#AI-assisted-development`, `#performance`

---

<a id="item-3"></a>
## [Google launches Gemini Helium for fast, high-volume workloads](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 8.0/10

Google announced Gemini Helium, a new Gemini model built for fast, cost-effective, and complex everyday tasks, available today in the Gemini API, Google AI Studio, the Gemini app, and Google Search. At the default thinking level, Helium matches Gemini 4 Hydrogen's top intelligence score while using over 40% fewer output tokens. The release strengthens Google's position in the competitive LLM market by offering a model that balances speed, intelligence, and cost for high-volume coding, document analysis, video processing, and parallel subagent workflows. It also highlights Google's shift to chemical-element naming for Gemini 4 models, which is fueling debate about how developers compare and choose among its offerings. Helium outperforms Gemini Hydrogen across configurable thinking levels while using fewer output tokens at a lower cost, and it includes strengthened safety safeguards across developer, enterprise, and consumer surfaces. It is positioned for latency-sensitive work and parallel subagent workflows, with availability across the Gemini API, Google AI Studio, the Gemini app, and Google Search.

hackernews · _hmj · Dec 18, 16:33 · [Discussion](https://news.ycombinator.com/item?id=50953587)

**Background**: Gemini is Google DeepMind's line of multimodal large language models, originally introduced in December 2023 with variants such as Gemini Pro, Deep Think, Flash, and Flash Lite. For the Gemini 4 generation, Google has moved away from version numbers to chemical-element names including Argon, Carbon, Hydrogen, and Neon, which represent different points on a tradeoff curve between capability, speed, and cost rather than a strict ranking. Helium is the latest addition to that lineup.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/">Gemini Helium: fast AI for high-volume workloads - The Keyword</a></li>
<li><a href="https://docs.cloud.google.com/gemini/platform/models/gemini/helium">Gemini Helium | Gemini platform | Google Cloud Documentation</a></li>
<li><a href="https://www.mindstudio.ai/blog/google-gemini-4-model-lineup">Google's Gemini 4 Lineup Explained: Argon, Carbon, Hydrogen ...</a></li>

</ul>
</details>

**Discussion**: Commenters on Hacker News praised Helium's speed-intelligence balance, with one reporting it as the best-performing Google model on the KradleBench multi-agent Minecraft benchmark for latency-sensitive work. However, many criticized Google's confusing model naming, saying it makes comparing Gemini models to other providers difficult, and some argued that Google's branding problem leads casual users to underestimate Gemini despite competitive performance.

**Tags**: `#AI/ML`, `#LLM`, `#Google Gemini`, `#model release`, `#benchmarks`

---

<a id="item-4"></a>
## [Redis confirms GitHub breach: hijacked accounts hit signing key](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) ⭐️ 8.0/10

Redis confirmed that attackers used stolen GitHub tokens from two engineers' accounts to push secret-dumping workflows in GitHub Actions, exposing credentials including the key used to sign Redis's Linux APT package indexes. The incident also reportedly involved the replacement of the APT signing key and the exfiltration of backups belonging to 26 customers. This breach highlights how compromised CI/CD secrets can directly undermine software supply chain integrity, since a stolen package signing key could allow attackers to distribute malicious updates to Linux users. It underscores the need for stronger secret management, multi-factor protections, and signing key safeguards across the open-source ecosystem. Public GitHub records tied the pushes to two Redis engineers' accounts, and the workflows ran in GitHub Actions where build jobs could read secrets from an environment holding the APT signing key. The incident is a follow-up to an earlier discussion and has drawn significant community attention around CI/CD secret security and supply chain defenses.

hackernews · MadrasThorn · Dec 18, 20:56 · [Discussion](https://news.ycombinator.com/item?id=50957204)

**Background**: GitHub Actions is a CI/CD platform where workflows can access repository secrets, making it a common target for attackers seeking credentials. Package signing keys are used to cryptographically verify that software packages come from a trusted source, so their compromise can enable supply chain attacks. Redis is a widely used open-source in-memory data store, and its Linux APT repositories distribute packages to many users.

<details><summary>References</summary>
<ul>
<li><a href="https://knoxcall.com/blog/article/redis-github-breach-package-signing-key">Redis Confirms GitHub Breach : Hijacked Accounts Hit Signing Key</a></li>
<li><a href="https://cisoai.au/brief/redis-confirms-attackers-used">Redis Confirms Attackers Used Stolen GitHub Tokens to Dump Build...</a></li>
<li><a href="https://tifon.dev/materia/aa06d031-97a6-49ab-818d-2085b815cc8f">Redis confirms CI/CD breach : hijacked engineer GitHub accounts...</a></li>

</ul>
</details>

**Discussion**: Commenters focused on CI/CD secrets as the recurring weak point, with several calling for a second factor for sensitive secrets and for separating CI from CD. One participant promoted an open-source multisig signing solution (Asfaload) as a mitigation, while another noted that personal GitHub accounts can have stronger security than corporate ones.

**Tags**: `#security`, `#supply-chain`, `#github`, `#ci-cd`, `#redis`

---

<a id="item-5"></a>
## [Anthropic Releases Rattle, a Verified Rust-Like Research Language](https://github.com/anthropics/rattle) ⭐️ 8.0/10

Anthropic has published Rattle on GitHub as an early-stage research programming language and compiler, a Rust-like dependently typed language whose functions carry requires/ensures contracts written in Anthropic's AnTT proof assistant. The compiler lowers MIR to x86-64 Linux executables through verified backends, aiming for 10x faster debug builds than Rust and sub-100ms incremental edit-to-binary times. Rattle is notable because it tries to prove program correctness all the way down to the bytes of the executable, a step beyond typical contract-based verification, and Anthropic frames it as a way to formally verify code written by AI. Its release signals growing industry interest in formally verified systems programming and sparked substantial debate about how far such guarantees actually reach. Anthropic cautions that Rattle has not undergone a security audit and should not be used for production deployments or for verifying untrusted or malicious code. The project is explicitly a research artifact shared to solicit feedback on the language's ideas rather than a finished product.

hackernews · guybedo · Dec 18, 16:15 · [Discussion](https://news.ycombinator.com/item?id=50953345)

**Background**: Rattle is a Rust-like, dependently typed language for low-level systems programming, from OS kernels and drivers to language runtimes and distributed systems. In contract-based verification, programmers annotate functions with preconditions (requires) and postconditions (ensures), and the compiler proves those contracts hold; Rattle extends this by requiring each backend to prove it preserves the semantics when lowering to machine code. Anthropic's AnTT proof assistant supplies the logic in which the contracts are written.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/anthropics/rattle">GitHub - anthropics/rattle</a></li>
<li><a href="https://rattle.fast/">Rattle.fast — A guide to the Rattle programming language</a></li>
<li><a href="https://xerj.org/science/rattle-language">Rattle language 2026: Anthropic's verified Rust-like language</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread (712 points, 402 comments) shows strong interest mixed with substantive critique: one commenter noted that the refinement theorem's assumptions, such as the notion of fairness, are hard to pin down from the documentation, making the verification's applicability difficult to evaluate. Others suggested a fourth design pillar of "human understanding" for AI-era languages, and several commenters shared their own contract-based language projects, including the newly announced Cinch. The Rattle authors participated directly, describing the release as an early research artifact and inviting feedback and job inquiries.

**Tags**: `#programming-languages`, `#compilers`, `#formal-verification`, `#anthropic`, `#research`

---

<a id="item-6"></a>
## [CockroachDB to close source code for new versions](https://www.cockroachlabs.com/blog/source-code-protection/) ⭐️ 8.0/10

Cockroach Labs announced that future versions of CockroachDB will no longer have their source code published publicly, ending a decade-long practice of open development. The company stated that there is no change to the CockroachDB Software License, pricing, or existing customer rights. This move marks a major shift for a flagship distributed SQL database that many organizations rely on, and it could accelerate community forks and reshape how users evaluate vendor lock-in and long-term support. It also highlights a broader industry trend of companies tightening control over source code in response to AI-driven code analysis. The change applies to new releases, while the CockroachDB Software License, pricing, and existing customer rights remain unchanged. Community members noted that the last Business Source release, 23.1.28, was re-licensed as Apache-v2 in April 2026, and that forks such as Oxide's and Cloudflare's are being maintained.

hackernews · aghuang · Dec 18, 20:50 · [Discussion](https://news.ycombinator.com/item?id=50957123)

**Background**: CockroachDB is a distributed SQL database designed for horizontal scaling and strong consistency. Cockroach Labs transitioned from open source to the Business Source License in 2019 and further consolidated its licensing model in 2024, moving toward a single enterprise model for self-hosted deployments.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/noahstho/cockroachfork">GitHub - noahstho/cockroachfork: CockroachDB — the cloud native...</a></li>

</ul>
</details>

**Discussion**: Commenters debated the business rationale, with some arguing the move is simply better for Cockroach Labs' business, while others raised security concerns that AI makes security-through-obscurity a weaker defense. Several pointed to existing forks by Oxide and Cloudflare, and one noted Cloudflare was actively hiring engineers for its CockroachDB fork.

**Tags**: `#CockroachDB`, `#open-source`, `#licensing`, `#databases`, `#AI-security`

---

<a id="item-7"></a>
## [Anthropic Blocks Claude from LLM Pretraining Research, Slows AI R&D Gains](https://www.anthropic.com/news/expanding-safeguards-ai-research) ⭐️ 8.0/10

Anthropic announced that starting with its next Opus model, Claude will block requests related to LLM pretraining research, and that since the launch of Claude Fable 5.2 it has made targeted changes to training publicly released models to slow how quickly each new model improves at LLM research and development. This is an industry-shaping policy move that could constrain how AI labs and startups use frontier models to accelerate their own model development, and it puts greater emphasis on open models and alternative research paths. It also raises competitive-dynamics questions about whether a leading lab is deliberately limiting capability growth in a sensitive domain. Anthropic says it is not blocking all AI research—coding and machine-learning work on non-LLM models are not targeted—but it is limiting how much each new model improves at developing pretraining methods, AI architectures, and kernels. The boundary of what counts as LLM pretraining research is described as vague, and the runtime blocking applies to pretraining-related requests.

hackernews · surprisetalk · Dec 19, 01:45 · [Discussion](https://news.ycombinator.com/item?id=50960304)

**Background**: LLM pretraining is the first and most resource-intensive stage of building a large language model, involving selecting, preparing, and training on massive text corpora. Anthropic frames these safeguards under its Responsible Scaling Policy, which governs how it manages safety risks as model capabilities grow. The concern motivating such limits is recursive self-improvement, where AI systems contribute to their own improvement and create feedback loops that could accelerate capability gains.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/responsible-scaling-policy">Anthropic’s Responsible Scaling Policy</a></li>
<li><a href="https://github.com/RUCAIBox/awesome-llm-pretraining">GitHub - RUCAIBox/awesome- llm - pretraining : Awesome LLM ...</a></li>

</ul>
</details>

**Discussion**: Commenters were largely skeptical, with several framing the move as pulling up the ladder behind Anthropic and noting that the vague pretraining boundary could chill legitimate research. Others offered an alternate explanation that model capability is plateauing due to data constraints, and some criticized invasive guardrails while questioning whether Anthropic would apply the same limits to the U.S. government.

**Tags**: `#AI safety`, `#Anthropic`, `#LLM pretraining`, `#AI policy`, `#open models`

---

<a id="item-8"></a>
## [OpenAI launches GPT-Live-1.2 with full-duplex video](https://openai.com/index/introducing-gpt-live-1-2/) ⭐️ 8.0/10

OpenAI announced GPT-Live-1.2, which brings full-duplex video to ChatGPT and the OpenAI API, allowing the model to see shared video while listening and responding in real time. This release pushes real-time multimodal interaction beyond audio into continuous video, which could enable more natural AI agents and live assistants for gaming, support, and other latency-sensitive applications. The capability is available in both ChatGPT and the OpenAI API, and community members have already connected it to MCP-based tools such as a PS5 gaming companion that receives an H.264 video stream; however, some users note that 'full-duplex video' does not yet include a human-like avatar or visual output from the model.

hackernews · ilkkao · Dec 18, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50953208)

**Background**: Full-duplex interaction means both sides can send and receive information simultaneously, as in a natural conversation, rather than taking turns. GPT-Live-1.2 extends this concept from audio to video, so the model can process a live video feed while it is speaking. MCP (Model Context Protocol) is a standardized framework that lets AI models connect to external tools and data sources, which developers are using to build real-time agents around the new model.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-live-1-2/">Introducing GPT-Live-1.2 with full - duplex video | OpenAI</a></li>
<li><a href="https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro">What is the Model Context Protocol (MCP)?</a></li>
<li><a href="https://aistudio.google.com/docs/live-api/duplex">Full - duplex audio and video with Gemini Live... | Google AI Studio</a></li>

</ul>
</details>

**Discussion**: Commenters were enthusiastic about practical uses, with one describing a PS5 MCP gaming companion that now receives the full H.264 stream, but several questioned the terminology, expecting 'full-duplex video' to mean a visible avatar or visual response. Others criticized OpenAI's product positioning as unclear and reported perceived performance regressions in recent audio models.

**Tags**: `#OpenAI`, `#multimodal AI`, `#real-time video`, `#MCP`, `#AI agents`

---

<a id="item-9"></a>
## [Libjpeg-Turbo Maintainer Questions Project's Future Amid Burnout and AI Strain](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959) ⭐️ 8.0/10

The libjpeg-turbo maintainer published a candid discussion post questioning the project's future, citing personal burnout, the absence of corporate support despite 17 years of work, and the growing burden of AI-driven contributions. The post explicitly asks companies that benefit from the library to decide whether that experience is worth funding. Libjpeg-turbo is a foundational JPEG codec embedded in countless operating systems, browsers, and applications, so its sustainability directly affects a vast swath of the software ecosystem. The post amplifies a broader open source crisis in which unpaid maintainers of critical infrastructure face burnout while AI-generated low-quality contributions overwhelm review capacity. The maintainer frames the issue as a call for beneficiary companies to decide whether 17 years of expertise with the codebase is worth something, and community members suggest alternatives such as SQLite-style models where code is open but tests, benchmarks, and pull requests are gated or sponsor-driven. Commenters also note that a JPEG decoder bug should at worst cause crashes or garbled images rather than severe security issues, questioning the security-driven urgency often invoked.

hackernews · Y-bar · Dec 18, 14:18 · [Discussion](https://news.ycombinator.com/item?id=50951802)

**Background**: Libjpeg-turbo is a JPEG image codec written in C and assembly that uses SIMD instructions (MMX, SSE2, NEON, AltiVec) to accelerate baseline and progressive JPEG compression and decompression on x86, x86-64, ARM, and PowerPC systems. It is licensed under the Independent JPEG Group License and a modified 3-clause BSD License and is widely used as a drop-in replacement for libjpeg. Maintainer burnout is a well-documented problem in open source, with reports indicating that a large share of maintainers experience exhaustion due to unpaid pressure and support demands. Separately, maintainers across projects such as Curl and Python have reported being flooded by low-quality AI-generated pull requests and bug reports, a phenomenon sometimes called 'AI slop'.

<details><summary>References</summary>
<ul>
<li><a href="https://www.libjpeg-turbo.org/">libjpeg - turbo | Main / libjpeg - turbo</a></li>
<li><a href="https://www.linuxlinks.com/libjpeg-turbo-jpeg-image-codec/">libjpeg - turbo - high-performance JPEG image codec - LinuxLinks</a></li>
<li><a href="https://ijonis.com/en/vibe-coding-open-source-crisis">Vibe Coding and the Open Source Crisis from AI Code | IJONIS</a></li>

</ul>
</details>

**Discussion**: Commenters largely empathized with the maintainer, with several describing the situation as one of the clearest writeups of the problem and predicting that traditional open source processes are effectively dead. Proposed responses included 'one-way open source' where contributors must be vetted and join the project, SQLite-style gating of tests and pull requests behind sponsorship, and letting forks compete rather than enduring burnout. Some pushed back on the security framing, arguing that a JPEG decoder bug should at worst cause a crash or garbled image rather than a serious vulnerability.

**Tags**: `#open-source`, `#sustainability`, `#maintainer-burnout`, `#AI-contributions`, `#community-governance`

---

<a id="item-10"></a>
## [ATor Tool Triages Anna's Archive Torrent Swarm Health](https://project-elyx.github.io/ATor/) ⭐️ 7.0/10

A community-built web dashboard called ATor (project-elyx.github.io/ATor) now provides a live health overview of Anna's Archive's torrent swarms, labeling them as healthy, critical, or dead and offering one-click magnet links for users to help seed at-risk datasets. The tool quickly gained traction on Hacker News with 1,274 points and 344 comments, and a fork by __MatrixMan__ was created to update the data every 15 minutes from a bucket. The tool gives digital preservationists and ordinary users a practical way to identify which parts of Anna's Archive's collection are at risk of disappearing and to prioritize seeding efforts, strengthening a decentralized backup of millions of books and papers. It highlights how community-driven P2P infrastructure can complement centralized archives in safeguarding open access to knowledge. The dashboard categorizes torrents as healthy, critical, or dead, but commenters note that the 'dead' label is misleading because an unseeded torrent may still be 99% complete and recoverable. A fork by __MatrixMan__ automates data refreshes every 15 minutes, and users are encouraged to pick torrents marked dead or critical that fit their available disk space.

hackernews · rendx · Dec 18, 18:06 · [Discussion](https://news.ycombinator.com/item?id=50955002)

**Background**: Anna's Archive is an open-source search engine and aggregator for shadow libraries, launched by a pseudonymous figure named Anna shortly after Z-Library was shut down in 2022; it indexes millions of ebooks, textbooks, and academic papers. BitTorrent swarms distribute files peer-to-peer, where 'seeds' hold complete copies and 'leechers' are still downloading; a swarm's health depends on the number of active seeds. Tools like ATor help the community monitor which swarms lack sufficient seeds so that volunteers can step in and preserve the data.

<details><summary>References</summary>
<ul>
<li><a href="https://project-elyx.github.io/ATor/">ATor — Torrent Swarm Triage</a></li>
<li><a href="https://news.ycombinator.com/item?id=50955002">Anna ' s Archive Torrent Swarm Triage | Hacker News</a></li>
<li><a href="https://en.wikipedia.org/wiki/Anna's_Archive">Anna's Archive - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters broadly welcomed the tool but pushed for renaming the 'dead' category to something like 'partially available' or 'sleeping' to avoid implying irreversible loss. Others discussed assembling SHA-256 hashes for all of Anna's Archive before AI can generate undetectable fakes, shared cheap seedbox deals, and offered spare NAS drives to help seed.

**Tags**: `#torrents`, `#digital-preservation`, `#anna's-archive`, `#p2p`, `#open-access`

---

<a id="item-11"></a>
## [Cyberpunk 2077 Hits 70fps on M5 Max MacBook via Aurora Linux](https://weirdware.io/aurora/cyberpunk-performance.html) ⭐️ 7.0/10

A developer demonstrated Cyberpunk 2077 running at approximately 70fps on a 16-inch M5 Max MacBook Pro using Aurora Linux, a Linux distribution adapted for Apple Silicon. The author shared the performance results and offered to answer questions about the porting and setup process. This demonstration shows that AAA games can achieve playable frame rates on Apple Silicon through Linux, offering an alternative to native macOS ports or translation layers like CrossOver. It adds momentum to the growing ecosystem of Linux-on-Apple-Silicon projects and informs purchasing decisions for users considering Macs for gaming. The test was conducted on a 16-inch M5 Max MacBook Pro running Aurora Linux, which provides kernel and graphics driver support for Apple Silicon hardware. Aurora Silicon is also developing Windows drivers for Apple Silicon, and the M5 Max GPU has been benchmarked as roughly comparable to an RTX 5070 in some workloads.

hackernews · cwaffles · Dec 19, 01:31 · [Discussion](https://news.ycombinator.com/item?id=50960211)

**Background**: Aurora Silicon is a project that builds installers for several Linux distributions and adapts the kernel and drivers so that Apple Silicon Macs can use their display, speakers, and Wi-Fi under Linux. Apple Silicon Macs use a custom ARM-based architecture, and running Linux on them has historically required significant driver work. Cyberpunk 2077 is a demanding AAA title that CD Projekt Red has also been porting natively to macOS using Apple's Metal graphics API, with recommended hardware including an M3 Pro for 1080p/60fps.

<details><summary>References</summary>
<ul>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://www.notebookcheck.net/Apple-M5-Pro-M5-Max-GPU-Analysis-M5-Max-GPU-on-par-with-the-GeForce-RTX-5070-and-faster-than-Strix-Halo.1246060.0.html">Apple M5 Pro & M5 Max GPU Analysis - M5 Max GPU on par with ...</a></li>
<li><a href="https://www.simplymac.com/apps/cyberpunk-2077-ultimate-edition-for-mac">Cyberpunk 2077: Ultimate Edition for Mac - SimplyMac</a></li>

</ul>
</details>

**Discussion**: Commenters were impressed by the technical achievement but debated whether Macs are a sensible gaming platform, noting that a sub-$2500 RTX 5070Ti laptop would outperform a $4400 M5 Max MacBook Pro. Others shared positive experiences with Aurora Linux on M4 Pro and M1 machines, including running Hogwarts Legacy and a Claude-assisted port of Selaco at over 100fps.

**Tags**: `#Apple Silicon`, `#Linux Gaming`, `#Cyberpunk 2077`, `#Performance`, `#Porting`

---

<a id="item-12"></a>
## [GitLab.com Adds Support for Post-Quantum SSH Keys](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/) ⭐️ 7.0/10

GitLab.com has begun supporting post-quantum SSH keys, making it one of the first widely used developer platforms to deploy quantum-resistant cryptography in production. The rollout allows users to authenticate and establish SSH connections using post-quantum algorithms alongside existing classical methods. This is a forward-looking security milestone because it brings quantum-resistant cryptography to a mainstream developer platform, protecting SSH access against future quantum-computer threats. It could pressure other platforms such as GitHub to follow suit and accelerate adoption of post-quantum standards across the developer ecosystem. The support is based on post-quantum and traditional hybrid key exchange using ML-KEM as defined in IETF drafts and RFC 10042 for the SSH transport layer. GitLab's recommended configuration still permits classical algorithms as fallbacks, so environments with mandatory post-quantum requirements may need to enforce them explicitly, and hardware-backed keys such as YubiKey are not yet supported.

hackernews · kuahyeow · Dec 19, 03:32 · [Discussion](https://news.ycombinator.com/item?id=50961089)

**Background**: SSH keys are used to authenticate users to servers and establish encrypted sessions. Post-quantum cryptography refers to algorithms designed to resist attacks from future quantum computers, which could break today's elliptic-curve and RSA-based schemes. Hybrid key exchange combines a quantum-resistant algorithm such as ML-KEM with a traditional ECDH exchange so that the connection remains secure even if one of the two is later broken.

<details><summary>References</summary>
<ul>
<li><a href="https://www.rfc-editor.org/info/rfc10042/">RFC 10042: Post-Quantum/Traditional Hybrid Key Exchange with ...</a></li>
<li><a href="https://www.ietf.org/archive/id/draft-ietf-sshm-mlkem-hybrid-kex-03.html">PQ/T Hybrid Key Exchange with ML-KEM in SSH - ietf.org</a></li>
<li><a href="https://en.wikipedia.org/wiki/Quantum_cryptography">Quantum cryptography - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters welcomed the move but raised practical concerns: hardware-backed keys like YubiKey cannot yet use post-quantum algorithms, and there is an important distinction between supporting and enforcing them, since recommended configurations still allow classical fallbacks. One commenter also noted that key sizes for stronger parameter sets such as ML-DSA-87 and ML-KEM-1024 are much larger than existing keys, while others pointed to a related GitHub discussion on the topic.

**Tags**: `#post-quantum cryptography`, `#SSH`, `#GitLab`, `#security`, `#cryptography`

---

<a id="item-13"></a>
## [chonk.cpp hits 107.9 tok/s on one RTX 3090 with Mistral 5 Nano](https://github.com/V3sr/chonk.cpp) ⭐️ 7.0/10

The Show HN post for chonk.cpp, an open-source C/C++ inference engine, reports 107.9 tokens per second on a single RTX 3090 running the 95B-parameter Mistral 5 Nano model. The author also released v1.1, which raised 32K-context prefill from 412.51 to 1,625.37 tok/s and decode from 67.63 to 79.33 tok/s on the same GPU. It shows that a 95B Mixture-of-Experts model can run at interactive speeds on consumer-grade hardware, which lowers the barrier for local deployment of large open-weight models. The strong community response, including reports on Strix Halo and RTX 4090 hardware, suggests practical value beyond the author's own setup. The reported benchmarks used Q8_0 quantization with MTP-2 on a prompt that repeats a paragraph and a Python function with changing record numbers, and a Q6_K run reached 1,605 tok/s prefill at 4K context. The model is a 95B-parameter MoE with roughly 6.7B active parameters and a 1M-token context window, jointly pretrained with NVIDIA through the Nemotron Coalition.

hackernews · V3sr · Dec 18, 19:57 · [Discussion](https://news.ycombinator.com/item?id=50956530)

**Background**: Mixture-of-Experts (MoE) models like Mistral 5 Nano keep a large total parameter count but activate only a small subset per token, which is why a 95B model can fit and run on a single consumer GPU. Inference has two phases: prefill, which processes the prompt in parallel, and decode, which generates output tokens one at a time; prefill is typically much faster per token. chonk.cpp joins a landscape of local inference engines such as llama.cpp and vLLM, which differ in portability, throughput, and production-serving features.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.mistral.ai/models/mistral-5-nano">Mistral 5 Nano | Mistral documentation</a></li>
<li><a href="https://mistral.ai/news/mistral-5/">Mistral 5. Nano and Flash</a></li>
<li><a href="https://huggingface.co/blog/tngtech/llm-performance-prefill-decode-concurrent-requests">Prefill and Decode for Concurrent Requests - Optimizing LLM ...</a></li>

</ul>
</details>

**Discussion**: Commenters were largely positive, with one reporting that the model makes Strix Halo shine at 2K prefill and 70-140 tok/s generation, though token speed drops sharply with multiple slots. Another got it running on an RTX 4090 at about 70 tokens/sec and asked about Linux support, while a third questioned whether Mistral 5 Nano is worth trying over Qwen3.8 and Inkling-2-Mini given its vision support and MoE offloading to system RAM.

**Tags**: `#LLM inference`, `#local LLM`, `#GPU optimization`, `#MoE`, `#open source`

---

<a id="item-14"></a>
## [Swarmholler: Offline Search and Torrent Retrieval for Book Catalogs](https://github.com/emberian/swarmholler) ⭐️ 7.0/10

Swarmholler is a new open-source tool that builds local SQLite indexes from Anna's Archive database dumps and other book and paper catalogs, allowing users to search them offline via a browser or terminal. When a file is selected, it locates the containing torrent, fetches only the necessary pieces, and verifies the result against the catalog hash; for papers with a DOI, it can also query OpenAlex for an open-access PDF. This tool addresses a key pain point for users of shadow libraries and open-access collections: searching large catalogs without relying on centralized, potentially unstable servers. By combining offline indexing with targeted torrent retrieval and hash verification, it offers a resilient, privacy-friendly way to access books and papers, which is especially relevant as Anna's Archive faces ongoing legal and operational pressures. The tool indexes catalog dumps into SQLite and uses BitTorrent piece-level fetching with SHA-1 piece hashes and catalog MD5 checks for integrity. A noted limitation is that it currently downloads an entire ZIP archive to extract a single PDF, which can waste bandwidth; the community suggests optimizing this via ZIP random access using file names or CRCs.

hackernews · rendx · Dec 18, 18:04 · [Discussion](https://news.ycombinator.com/item?id=50954980)

**Background**: Anna's Archive is an open-source search engine for shadow libraries that aggregates records from Z-Library, Sci-Hub, and Library Genesis, aiming to catalog all books and papers. OpenAlex is a free scholarly catalog indexing hundreds of millions of works, including cached open-access full texts. BitTorrent uses SHA-1 hashes per piece to verify data integrity, and tools like Swarmholler leverage this to fetch only needed pieces from large torrents.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna's_Archive">Anna's Archive - Wikipedia</a></li>
<li><a href="https://openalex.org/">OpenAlex: The open catalog to the global research system</a></li>
<li><a href="https://en.wikipedia.org/wiki/BitTorrent">BitTorrent - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters praised the tool's concept, with one calling it 'Popcorn Time for books,' while others raised practical concerns. A key technical critique was that downloading an entire ZIP for one PDF wastes bandwidth, and a suggested optimization is to use ZIP random access to fetch only relevant portions. Another user asked how results are ranked when the same book appears in multiple overlapping collections, and whether copies are merged by ISBN or kept separate to allow choosing a well-seeded copy.

**Tags**: `#search-engine`, `#torrents`, `#offline-tools`, `#sqlite`, `#open-access`

---

<a id="item-15"></a>
## [Three bugs found in Anthropic's formally verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/) ⭐️ 7.0/10

A blog post by modulovalue identifies three bugs in the parser of Anthropic's Rattle language, which is formally verified against its grammar. The bugs cause the parser to reject certain programs it was likely intended to accept, such as a file that becomes valid when a character is replaced with a number. This case study highlights the practical limits of formal verification in software: even a verified parser can have bugs if the specification or trusted frontend is flawed. It prompts the community to reconsider what guarantees formal verification actually provides and where the trust boundary lies. Rattle's README acknowledges that because the surface language lacks defined semantics, the frontend's compilation to MIR is trusted, and the threat model includes a 'Known bugs in the front end' section. The bugs are therefore in the trusted frontend rather than in the verified core, illustrating that verification only covers what is formally specified.

hackernews · modulovalue · Dec 18, 23:17 · [Discussion](https://news.ycombinator.com/item?id=50958822)

**Background**: Rattle is a Rust-like, dependently-typed research language from Anthropic that aims for end-to-end verification of programs down to executable bytes on the target processor. It uses the Lean proof assistant and the AnTT proof engine, and has been used to verify a zlib implementation and boot Linux on a formal x86 model. Formal verification means proving a system correct against a formal specification, but the specification itself must be written correctly and any trusted components remain outside the proof.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/anthropics/rattle">GitHub - anthropics/rattle</a></li>
<li><a href="https://modulovalue.com/blog/bugs-in-a-verified-parser/">Three bugs in Anthropic's verified Rattle parser | modulovalue</a></li>
<li><a href="https://en.wikipedia.org/wiki/Formal_verification">Formal verification - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters debated the boundaries of formal verification, noting that specifying program correctness is far messier and more subjective than mathematical theorems, making specification bugs easy to introduce. Others argued that generating specifications from code or prompts is validation rather than verification, and pointed out that Rattle's own documentation already lists the frontend as trusted with known bugs.

**Tags**: `#formal-verification`, `#parsers`, `#compilers`, `#software-correctness`, `#lean`

---

<a id="item-16"></a>
## [Cookie 'Reject All' Fails to Stop Tracking on 27%–87% of Popular Sites](https://opendingo.com/research/2026-11-popular-websites) ⭐️ 7.0/10

New research from OpenDingo found that when a tracking service had already loaded while a cookie banner was waiting, it loaded again after the user clicked 'Reject all' on 27% to 87% of popular websites. The study documents widespread consent compliance failures across sites that appear to offer a working rejection option. The findings show that 'Reject all' buttons often provide a false sense of privacy, leaving users exposed to tracking despite exercising their legal rights under GDPR and similar laws. This could increase regulatory scrutiny of consent management platforms and the websites that deploy them. The failure occurs specifically when a tracking service has already loaded before the banner is answered, and it reloads after rejection on 27%–87% of sites depending on the tracker. The wide range suggests inconsistent implementation of consent enforcement across frontend code, tag managers, and storage paths.

hackernews · ravipatib · Dec 19, 05:17 · [Discussion](https://news.ycombinator.com/item?id=50961743)

**Background**: Cookie consent banners are typically powered by Consent Management Platforms (CMPs), which are supposed to collect user choices and block non-essential tracking scripts until consent is granted. Under GDPR, rejecting cookies must be as easy as accepting them, and tracking must stop once consent is refused or withdrawn. However, many sites load trackers before the banner is answered or fail to enforce the rejection state across all scripts and reloads.

<details><summary>References</summary>
<ul>
<li><a href="https://scavo.ai/help/check-legal-post-reject-tracking">Tracking Continues After Cookie Rejection — GDPR Non-Compliance</a></li>
<li><a href="https://www.termsfeed.com/blog/delete-cookies-consent-withdrawn/">Do Cookies Need to Be Deleted When Consent is Withdrawn? Reducing Risk - Tip #2: Reload the Page on Consent Changes to ... 43% of Tracking Cookies Survive Reject All | ConsentStack Withdrawal of Consent: A Tactical Guide to Implementing ... GDPR Cookie Consent 2026: New Rules After the €325M Fine</a></li>
<li><a href="https://blog.getadmiral.com/faq-consent-management">A Complete Guide to Consent Management | Admiral</a></li>

</ul>
</details>

**Discussion**: Commenters expressed little surprise, with one noting that most sites misuse open-source consent managers by failing to change tracker code to prevent loading without consent. Others raised concerns about third-party tracker liability, pay-or-consent models, and the reliability of browser-based privacy tools, suggesting proxies as an alternative.

**Tags**: `#privacy`, `#tracking`, `#consent-management`, `#web-standards`, `#gdpr`

---

<a id="item-17"></a>
## [Google's LiteRT Accelerators Speed Up Gemma 4 on Desktop](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) ⭐️ 7.0/10

Google announced new LiteRT accelerators that enable Gemma 4 models to run faster and more energy-efficiently on desktop hardware, with a benchmark showing a portable Gemma 4 E2B model on the Apple Neural Engine finishing 1.5x faster and using 13.2x less energy than LiteRT's GPU path on a MacBook Pro with M4 Pro. This makes capable local LLM inference on consumer desktops and laptops more practical, reducing reliance on cloud APIs and improving privacy and cost for workloads like document summarization. It also signals that Google's on-device stack is maturing across CPU, GPU, and NPU backends, which could accelerate adoption of open Gemma models on everyday hardware. The benchmark emphasizes prefill-heavy workloads such as summarizing 16k tokens to 128, which is a sweet spot for NPUs that tend to struggle with decode performance compared to GPUs. On shared-memory devices, a hybrid approach of using the NPU for preprocessing and the GPU for decode may be viable, though power efficiency during decode remains an open question.

hackernews · xnx · Dec 18, 14:57 · [Discussion](https://news.ycombinator.com/item?id=50952346)

**Background**: LiteRT, formerly TensorFlow Lite, is Google's framework for running machine learning and generative AI models on-device with CPU, GPU, and NPU acceleration. Gemma is Google DeepMind's family of lightweight open-weight models built from the same technology behind Gemini, and Gemma 4 is positioned for advanced reasoning and agentic workflows. Running LLMs locally on consumer hardware typically depends on GPU VRAM and memory bandwidth, making efficient NPU offload an important lever for energy and speed.

<details><summary>References</summary>
<ul>
<li><a href="https://developers.google.com/edge/litert">LiteRT: High-Performance On-Device Machine Learning Framework ...</a></li>
<li><a href="https://developers.googleblog.com/litert-the-universal-framework-for-on-device-ai/">LiteRT: The Universal Framework for On-Device AI - Google ...</a></li>
<li><a href="https://deepmind.google/models/gemma/gemma-4/">Gemma 4 — Google DeepMind</a></li>

</ul>
</details>

**Discussion**: Commenters were impressed by the energy savings and saw the benchmark as a useful prefill/power-oriented test, noting that NPUs excel at prefill while GPUs handle decode better. Several argued that smaller Gemma models have been underappreciated due to a coding-centric focus on LLMs, and others expressed excitement about consumer hardware running moderately smart models at usable token rates. A few off-topic comments asked when Gemma 5 would arrive.

**Tags**: `#LLM inference`, `#on-device AI`, `#Gemma`, `#LiteRT`, `#hardware acceleration`

---

<a id="item-18"></a>
## [Wix Refunds Domain Transfer, Locks Account, Claims Ownership](https://news.ycombinator.com/item?id=50962809) ⭐️ 6.0/10

A user reported transferring a long-held .com domain to Wix, after which Wix refunded the transaction, locked the user's only account, and now claims the domain belongs to Wix because the payment was reversed. Wix also requested ID and bank card photos via insecure email and refused to provide a secure KYC upload link, even after the user submitted matching documentation. This case highlights the risk of using a hosting provider as a domain registrar, where account lockouts and payment disputes can threaten ownership of a critical digital asset. It underscores the importance of dedicated registrars, proactive KYC, and understanding ICANN transfer dispute processes for domain holders. The user filed an ICANN complaint, but responses arrive only every two to three weeks and repeatedly request additional evidence that the Auth Code was requested from Wix. The domain transfer was the only activity on the new account, and the user's ID and bank card photos matched the exact legal name of the Registered Name Holder and domain administrator.

hackernews · 0-day · Dec 19, 08:04

**Background**: Domain transfers between registrars require an EPP authorization code (Auth Code) from the losing registrar and confirmation from the gaining registrar. ICANN's Transfer Policy governs these processes, and the Registered Name Holder (RNH) is the legal owner of the domain, not the registrar. A refunded transfer does not automatically transfer ownership to the registrar; disputes can be escalated through ICANN's Transfer Dispute Resolution Policy (TDRP).

<details><summary>References</summary>
<ul>
<li><a href="https://www.icann.org/en/contracted-parties/accredited-registrars/transfer-policy-01-06-2016-en">Transfer Policy</a></li>
<li><a href="https://www.hostgator.com/help/article/what-is-my-epp-code-or-authorization-key">What is my EPP Code or Authorization Key?</a></li>
<li><a href="https://xitx.com/domain-registrar-ownership/">Who Owns Your Domain ? How to Prevent Vendor Lock-In and Secure...</a></li>

</ul>
</details>

**Discussion**: Commenters strongly advised using dedicated domain registrars like Porkbun, Dynadot, or Namecheap rather than hosting companies, and suggested voluntarily completing KYC upfront. Some noted that a refunded transfer does not make the domain Wix's property, while others speculated the issue stems from payment fraud checks or sanctions screening and recommended offering alternative payment methods.

**Tags**: `#domains`, `#registrars`, `#consumer-protection`, `#ICANN`, `#security`

---

<a id="item-19"></a>
## [Datasette Paper adds collaborative markdown documents to Datasette](https://simonwillison.net/2026/Dec/17/datasette-paper/) ⭐️ 6.0/10

Alex Garcia released Datasette Paper, a plugin that lets multiple authors edit markdown documents simultaneously inside Datasette, with embeddable filtered tables, slash-command SQL queries, and a custom embed plugin API. The release was showcased as Day 17 of the Datasette Advent video series, ending with a demo of a Leaflet-powered map embed for an earthquakes table row. This plugin turns Datasette from a read-only data exploration tool into a collaborative workspace where teams can write analysis alongside live, filtered data. It strengthens the Datasette plugin ecosystem and shows how extensible embed APIs can connect SQLite data to custom visualizations. The plugin supports real-time multi-author markdown editing, embedding any filtered table by pasting its URL, and slash commands for custom SQL queries. A custom embed plugin API allows developers to add new widget types, as demonstrated by a Leaflet map view of a specific earthquakes row.

rss · Simon Willison · Dec 17, 21:14

**Background**: Datasette is an open-source tool for exploring and publishing SQLite databases, built around a modular plugin architecture that lets developers add output formats, authentication, and visualizations. Collaborative editing of documents in real time typically relies on techniques such as operational transformation (OT) or CRDTs, which keep multiple users' edits consistent. Leaflet is a lightweight open-source JavaScript library for building interactive maps.

<details><summary>References</summary>
<ul>
<li><a href="https://datasette.io/plugins">Datasette Plugins</a></li>
<li><a href="https://arxiv.org/pdf/1905.01517">Real Differences between OT and CRDT for Co-Editors - arXiv.org</a></li>
<li><a href="https://leafletjs.com/examples/quick-start/">Leaflet Quick Start Guide</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#collaborative-editing`, `#markdown`, `#plugins`, `#sqlite`

---