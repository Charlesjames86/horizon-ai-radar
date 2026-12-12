---
layout: default
title: "Horizon Summary: 2026-12-12 (EN)"
date: 2026-12-12
lang: en
---

> From 19 items, 16 important content pieces were selected

---

1. [OpenAI preprint claims proof of abc conjecture with Lean formalization](#item-1) ⭐️ 10.0/10
2. [OpenAI claims proof of Schanuel's conjecture in transcendental number theory](#item-2) ⭐️ 10.0/10
3. [MediaTek Wi-Fi AP drivers vulnerable to WPA2/WPA3 bypass and SAE key recovery](#item-3) ⭐️ 9.0/10
4. [Casey Handmer uses GPU image matching to find duplicated images in Alzheimer's papers](#item-4) ⭐️ 8.0/10
5. [Cryptographer Matthew Green Opposes STOP CSAM Act Over Encryption Risks](#item-5) ⭐️ 8.0/10
6. [OpenAI releases GPT-6.3 Astra with strong benchmarks and 3x usage limits](#item-6) ⭐️ 8.0/10
7. [Trail of Bits Discloses Unpatched Critical orjson Vulnerabilities](#item-7) ⭐️ 8.0/10
8. [TableTop-Beamer: Open-Source Projection Mapping for Board Games](#item-8) ⭐️ 7.0/10
9. [Asterisk Magazine Explores How Diplomats See the World](#item-9) ⭐️ 7.0/10
10. [Ptolemy: 3D-Accelerated Mac OS 9 and X Emulator for Apple Silicon](#item-10) ⭐️ 7.0/10
11. [Acorn Computers co-founder Chris Curry dies at 80](#item-11) ⭐️ 6.0/10
12. [Hacker News Users Share Favorite Niche Books](#item-12) ⭐️ 6.0/10
13. [Show HN: New Peer-to-Peer 'Internet' Project Sparks Debate on Decentralized Networks](#item-13) ⭐️ 6.0/10
14. [Interactive Map Visualizes Global Population Density](#item-14) ⭐️ 6.0/10
15. [Blog Post on Rewind Deterministic VM Sparks Debate Over Misleading QEMU Title](#item-15) ⭐️ 6.0/10
16. [datasette-graphql 3.2a0 adds Datasette Agent support for AI-assisted GraphQL queries](#item-16) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [OpenAI preprint claims proof of abc conjecture with Lean formalization](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI has released a preprint on GitHub claiming a proof of the abc conjecture, accompanied by a large Lean formalization of approximately 100,000 lines of code. The preprint reportedly also includes proofs of several other major conjectures, including the Extended Riemann Hypothesis. If verified, this would be a groundbreaking result in mathematics, as the abc conjecture is one of the most important open problems in number theory, and a proof of the Extended Riemann Hypothesis would resolve a central question about the distribution of prime numbers. The use of Lean for formal verification adds significant credibility and could accelerate the adoption of formal methods in mathematical research. The Lean formalization is about 100,000 lines of code in total, with roughly 27,000 lines for the abc conjecture and 70,000 lines for transcendence results, excluding the Mathlib library. The preprint also notes that on December 7, 2026, Levent Alpöge announced that he and a colleague had used Claude to obtain results on several related problems by sharing formal problem statements in Lean.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**Background**: The abc conjecture is a famous open problem in number theory stating that for coprime positive integers a, b, c with a + b = c, the product of the distinct prime factors of abc is rarely much smaller than c. The Riemann Hypothesis is a conjecture about the zeros of the Riemann zeta function, and the Extended Riemann Hypothesis generalizes it to Dedekind zeta functions of number fields. Lean is a proof assistant and programming language used to formally verify mathematical proofs, with Mathlib as its library of formalized mathematics.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis</a></li>

</ul>
</details>

**Discussion**: Commenters highlighted that this release includes a proof of the Extended Riemann Hypothesis independent of Levent Alpöge's earlier GRH proof, resulting in two distinct proofs of the Riemann Hypothesis within three weeks. Some questioned why Alpöge pre-announced his result but never released it, while others noted the connection between number theory and the Euclidean geometry of tensors in recent breakthroughs.

**Tags**: `#mathematics`, `#abc-conjecture`, `#Riemann-hypothesis`, `#Lean`, `#formal-verification`

---

<a id="item-2"></a>
## [OpenAI claims proof of Schanuel's conjecture in transcendental number theory](https://github.com/openai/math/blob/main/preprints/Schanuels-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI has released a preprint on GitHub claiming a proof of Schanuel's conjecture, a longstanding open problem in transcendental number theory. The proof reportedly relies on a separate manuscript on monodromy to show that certain integrals are transcendental, and it also implies that zeta(n) for odd n are transcendental and algebraically independent. If verified, this would be a major breakthrough in number theory, settling a central conjecture and resolving related open problems about the transcendence of zeta values. It also intensifies the debate about AI's growing role in mathematical discovery and the future of mathematical research. The proof's key contribution is a separate manuscript on monodromy that determines certain integrals are transcendental, which is then used to settle Schanuel's conjecture and establish that zeta(n) for odd n are transcendental and algebraically independent. The claim is currently a preprint and has not yet been peer-reviewed or formally verified.

hackernews · ColinWright · Dec 12, 21:35 · [Discussion](https://news.ycombinator.com/item?id=50869920)

**Background**: Schanuel's conjecture is a central open problem in transcendental number theory that gives a lower bound on the transcendence degree of a field generated by a set of linearly independent complex numbers and their exponentials. It generalizes many known results about transcendental numbers, such as the Lindemann–Weierstrass theorem, and has implications for the algebraic independence of values like e and π. A proof would be a landmark achievement in mathematics.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Schanuel's_conjecture">Schanuel ' s conjecture - Wikipedia</a></li>
<li><a href="https://openproblemgarden.org/op/schanuels_conjecture">Schanuel ' s Conjecture | Open Problem Garden</a></li>
<li><a href="https://www.datacamp.com/blog/openai-math-breakthroughs-what-the-latest-results-mean">OpenAI 's AI Math Breakthroughs: What the Latest Results... | DataCamp</a></li>

</ul>
</details>

**Discussion**: Commenters expressed a mix of optimism and concern: some see AI as a tool that could usher in a golden age of mathematical progress, while others worry that mathematics may become dominated by AI faster than programming. Several noted that the key technical contribution is a separate manuscript on monodromy, and one commenter marveled at how much foundational work by past mathematicians enabled machines to assemble these proofs.

**Tags**: `#mathematics`, `#AI`, `#number theory`, `#research`, `#OpenAI`

---

<a id="item-3"></a>
## [MediaTek Wi-Fi AP drivers vulnerable to WPA2/WPA3 bypass and SAE key recovery](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 9.0/10

A security researcher disclosed multiple pre-authentication vulnerabilities in MediaTek's mt_wifi access point driver, including WPA2/WPA3 authentication bypass, SAE key recovery, and a pre-auth denial-of-service that can reboot routers. The flaws affect a wide range of routers using MediaTek chipsets, including those supported by OpenWrt. MediaTek is one of the most common suppliers of Wi-Fi chips for consumer and prosumer routers worldwide, so these pre-auth flaws could expose a vast number of networks to attackers without requiring credentials. The vulnerabilities undermine core WPA2/WPA3 protections and may force widespread firmware updates across many router brands. The SAE key recovery attack exploits a WPS shortcut that skips more than just a check: it also skips copying MAC addresses into the handshake state and omits the master key, which on WPA3 is only written at the end of a real SAE exchange. The pre-authentication denial-of-service can cause the router to reboot, and the authentication bypass can reuse a stale SAE login from a previously connected WPA3 client.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**Background**: WPA2 and WPA3 are Wi-Fi security protocols; WPA3 uses Simultaneous Authentication of Equals (SAE) to provide stronger protection against offline dictionary attacks. MediaTek's mt_wifi driver is widely used in access points and routers, and OpenWrt, a popular open-source router firmware, supports many devices based on MediaTek chips. WPS (Wi-Fi Protected Setup) is a convenience feature that has historically introduced authentication bypass vulnerabilities, even when disabled.

<details><summary>References</summary>
<ul>
<li><a href="https://subjective.work/blog/saenguine/en.html">SAEnguine: Wifi Auth Bypass (and more) on Mediatek Routers</a></li>

</ul>
</details>

**Discussion**: Commenters expressed alarm at the severity, noting that MediaTek is almost the standard supplier for APs and routers worldwide and that OpenWrt loves their SoCs. One commenter recalled a similar WPS authentication bypass from 15 years ago that worked even when WPS was disabled, while another asked whether prosumer gear from Ubiquiti, TP-Link Omada, Firewalla, or MikroTik is affected.

**Tags**: `#security`, `#wifi`, `#mediatek`, `#vulnerability`, `#wpa3`

---

<a id="item-4"></a>
## [Casey Handmer uses GPU image matching to find duplicated images in Alzheimer's papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

Casey Handmer applied GPU-accelerated image matching to compare every image region from the same researcher across different Alzheimer's papers, detecting re-used images that had been cropped, rescaled, rotated, mirrored, recoloured, or contrast-inverted. The work was published on his blog and sparked discussion on research integrity and the amyloid hypothesis. This demonstrates a scalable AI/GPU approach to exposing image duplication in scientific literature, which could deter fraud and improve research integrity across fields. It also fuels the debate about the amyloid hypothesis and the role of AI in auditing science. The method matches every image region against every other region from the same researcher, allowing for transformations like cropping and rotation; however, retracted papers often lose their figure files, and many NIH author manuscripts never had them, limiting the scope. The article's AI-generated writing style was also criticized.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**Background**: The amyloid hypothesis posits that accumulation of amyloid-beta peptide in the brain is the primary cause of Alzheimer's disease, and it has been a dominant focus of research for decades. Image forensics in scientific publishing involves detecting manipulated or duplicated images to protect research integrity, and AI tools are increasingly used to scale this process.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Amyloid_beta">Amyloid beta - Wikipedia</a></li>
<li><a href="https://www.statnews.com/2025/02/11/amyloid-hypothesis-alzheimers-research-lecanemab-aduhelm/">Who is benefiting from the amyloid hypothesis of Alzheimer ’ s ? | STAT</a></li>
<li><a href="https://www.kwglobal.com/image-forensics/">Image Forensics | KnowledgeWorks Global Ltd</a></li>

</ul>
</details>

**Discussion**: A cited Alzheimer's researcher corrected the misconception that a few falsified papers led the field down the amyloid path, emphasizing that amyloid's role is one of the most replicated findings in medicine. Others noted that AI will increasingly expose low-integrity research, criticized the AI-generated writing style, and suggested expanding image matching to all papers regardless of authorship.

**Tags**: `#research-integrity`, `#image-forensics`, `#alzheimers`, `#AI-for-science`, `#scientific-fraud`

---

<a id="item-5"></a>
## [Cryptographer Matthew Green Opposes STOP CSAM Act Over Encryption Risks](https://blog.cryptographyengineering.com/2026/12/11/stop-the-stop-csam-act/) ⭐️ 8.0/10

Johns Hopkins cryptographer Matthew Green published a blog post arguing against the STOP CSAM Act, warning that its liability provisions could undermine end-to-end encryption. The bill, now folded into the FY2027 NDAA, has drawn scrutiny from Hacker News commenters who debate whether its encryption carve-outs are sufficient. The STOP CSAM Act could impose crippling liability on providers that store encrypted data, potentially forcing them to weaken or abandon end-to-end encryption for cloud backups and messaging. This affects a wide range of services and sets a precedent for how legislation balances child safety with privacy and security. The bill includes an 'actual knowledge' standard and explicit encryption carve-outs in subsection (g), which some commenters argue are reasonable, while Green describes them as minimal. Critics worry that liability fears could lead providers to avoid storing encrypted data altogether, as seen with geofence warrants and location history changes.

hackernews · matthewdgreen · Dec 11, 15:49 · [Discussion](https://news.ycombinator.com/item?id=50854703)

**Background**: The STOP CSAM Act aims to combat child sexual abuse material online by holding service providers liable for hosting such content. End-to-end encryption ensures only communicating users can read messages, but it also prevents providers from scanning content, creating tension with content moderation laws. Similar bills like the EARN IT Act have raised concerns about undermining encryption.

<details><summary>References</summary>
<ul>
<li><a href="https://engineering.jhu.edu/faculty/matthew-green/">Matthew Green - Johns Hopkins Whiting School of Engineering</a></li>
<li><a href="https://www.wired.com/story/earn-it-act-sneak-attack-on-encryption/">The EARN IT Act Is a Sneak Attack on Encryption | WIRED</a></li>

</ul>
</details>

**Discussion**: Commenters are divided: some argue the bill text includes adequate encryption carve-outs and an 'actual knowledge' standard, contradicting Green's characterization, while others share concerns about second-order effects like providers avoiding encrypted storage. Several call for a lawyer's perspective to clarify the bill's actual implications.

**Tags**: `#encryption`, `#privacy`, `#legislation`, `#security-policy`, `#content-moderation`

---

<a id="item-6"></a>
## [OpenAI releases GPT-6.3 Astra with strong benchmarks and 3x usage limits](https://simonwillison.net/2026/Dec/11/gpt-63-astra/) ⭐️ 8.0/10

OpenAI released GPT-6.3 Astra, its latest flagship model, which scores higher than Gemini 4 Neon and Claude Fable 5.2 on Terminal-Bench 4.1 at one-tenth of Fable's cost per task. ChatGPT Plus, Pro, and Business subscribers get 3x the usage limits compared to GPT-6.2 Astra, and API speeds for both standard and fast modes increase by 25%. This release combines top-tier benchmark performance with significant cost efficiency and expanded access, making a frontier model more practical for everyday work. The 3x usage boost and faster API could shift competitive dynamics among leading AI providers. Artificial Analysis still rates Claude Fable 5.2 Max one point ahead of GPT-6.3 Astra Max, but notes that Fable spends about 230k more output tokens per task for that lead. The model also supports audio input, tool-based video understanding, and a persistent reasoning mode that can run for up to 24 hours.

rss · Simon Willison · Dec 11, 22:30

**Background**: Terminal-Bench is an open-source benchmark that measures how well an AI agent can complete long, realistic tasks in a sandboxed terminal environment. Artificial Analysis is an independent platform that ranks LLMs by intelligence and cost, helping users compare models beyond vendor-reported benchmarks.

<details><summary>References</summary>
<ul>
<li><a href="https://www.vals.ai/benchmarks/terminal-bench-4-1">Terminal - Bench 4 . 1 Leaderboard and Methodology | Vals AI</a></li>
<li><a href="https://llmbenchmark.ai/benchmarks/aa-terminal-bench-4">Terminal - Bench 4 .0 (Artificial Analysis run) Leaderboard</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#GPT-6.3 Astra`, `#LLM`, `#benchmarks`, `#AI release`

---

<a id="item-7"></a>
## [Trail of Bits Discloses Unpatched Critical orjson Vulnerabilities](https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/) ⭐️ 8.0/10

Trail of Bits disclosed critical unpatched vulnerabilities in the orjson Python JSON library and, after failing to get the maintainer to release a patched version, urged users to remove orjson or switch to the new meteorjson fork. The vulnerabilities were independently found by Trail of Bits and OpenAI, both of which demonstrated code execution. orjson is the 155th most popular PyPI package with 227 million monthly downloads and is depended on by major projects like vLLM, AutoGPT, Streamlit, and DSPy, so the lack of a patch creates widespread exposure for anyone parsing untrusted JSON. The maintainer's refusal to patch raises significant ecosystem concerns about supply-chain security in open-source dependencies. The meteorjson fork is a drop-in replacement that keeps an orjson 3.13.0 API stability guarantee, supports CPython 3.10 through 3.15, and Trail of Bits commits to maintaining it only through May 31, 2027. Trail of Bits also advises developers to consider switching to pydantic_core or Python's built-in json module as alternatives.

rss · Simon Willison · Dec 11, 08:30

**Background**: orjson is a fast, correct JSON library for Python that natively serializes dataclasses, datetimes, numpy arrays, and UUID instances, making it popular for high-performance applications. JSON parsing libraries are often used on untrusted input such as API responses or user-submitted data, so memory-safety bugs in them can lead to remote code execution. A fork like meteorjson allows the community to continue using the API while receiving security fixes independently of the original maintainer.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of Bits Blog</a></li>
<li><a href="https://github.com/trailofbits/meteorjson">GitHub - trailofbits/ meteorjson : Efficient JSON parsing library · GitHub</a></li>
<li><a href="https://nrb.bg/en/trail-of-bits-and-openai-expose-five-unpatched-python-flaws/">Trail of Bits and OpenAI expose five unpatched Python flaws — NRB</a></li>

</ul>
</details>

**Discussion**: Commenters linked related discussions on the underlying orjson bug and on Home Assistant security advisories, with some noting that Home Assistant is easy to upgrade and that users behind WireGuard were mostly protected. One commenter questioned whether monolithic platforms like Home Assistant still make sense given AI-assisted modular alternatives, while others emphasized inertia and existing user bases.

**Tags**: `#security`, `#vulnerabilities`, `#python`, `#json`, `#open-source`

---

<a id="item-8"></a>
## [TableTop-Beamer: Open-Source Projection Mapping for Board Games](https://github.com/McFredward/TableTop-Beamer) ⭐️ 7.0/10

TableTop-Beamer is an open-source project that combines a projector and camera to add atmospheric projection mapping effects to physical tabletop board games, dynamically overlaying visuals onto game components. This project demonstrates a practical, low-cost approach to spatial augmented reality for tabletop gaming, potentially enhancing immersion and aiding learning for complex games, and it has sparked community discussion about the future of hybrid physical-digital play. The system uses computer vision to track game components and project interactive effects, but it requires a projector and camera setup, which may add cost and complexity for home use.

hackernews · coconutrandom · Dec 12, 17:02 · [Discussion](https://news.ycombinator.com/item?id=50867196)

**Background**: Projection mapping is a technique that uses video projectors to overlay digital content onto irregular surfaces, turning objects into interactive displays. In the context of board games, it can bring static components to life with dynamic visuals, similar to augmented reality but without requiring head-mounted displays.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Projection_mapping">Projection mapping</a></li>
<li><a href="https://www.researchgate.net/publication/317049986_A_Projector-Camera_System_for_Augmented_Card_Playing_and_a_Case_Study_with_the_Pelmanism_Game">(PDF) A Projector - Camera System for Augmented Card Playing and...</a></li>

</ul>
</details>

**Discussion**: Community members compared the project to DynamicLand/Realtalk and Tilt Five AR, noting its potential for enhancing games, while some expressed concerns that such technology might burden game masters and detract from the imaginative 'theatre of the mind' aspect of tabletop gaming.

**Tags**: `#projection-mapping`, `#board-games`, `#computer-vision`, `#DIY-hardware`, `#interactive-media`

---

<a id="item-9"></a>
## [Asterisk Magazine Explores How Diplomats See the World](https://asteriskmag.com/issues/15/how-diplomats-see-the-world) ⭐️ 7.0/10

Asterisk Magazine published a long-form feature explaining how diplomats are recruited, rotated every two to three years, and how they perceive global affairs, which sparked a rich Hacker News discussion with 618 points and 159 comments. The article offers a rare inside look at the institutional design of diplomatic corps, highlighting counterintuitive practices like rotation that prevent entrenchment, and it resonates with broader debates on public service, labor economics, and government institutions. The piece details that diplomatic assignments change every two to three years to prevent entrenchment, and it touches on tangential topics like data annotation wages in Kenya, which commenters noted as surprising and thought-provoking.

hackernews · jdjxicndkso · Dec 12, 01:09 · [Discussion](https://news.ycombinator.com/item?id=50861500)

**Background**: Diplomats are typically recruited through competitive exams and serve in foreign ministries, with rotation systems designed to prevent officers from becoming too close to host countries and to build broad expertise. Institutional design in diplomacy refers to how rules and structures shape diplomatic practices and outcomes.

<details><summary>References</summary>
<ul>
<li><a href="https://law.by/news_en/detail.php?ID=83337">Ryzhenkov announces major rotation in diplomatic corps</a></li>
<li><a href="https://www.polsoz.fu-berlin.de/en/polwiss/forschung/international/aib/forschung/abgeschlossene-forschungsprojekte/design-IOs-diplomatic-deliberation/index.html">The Design of International Organizations. Fostering Diplomatic ...</a></li>

</ul>
</details>

**Discussion**: Commenters praised the article for its digestible insight into recruiting safeguards and rotation, with some expressing surprise that rotation prevents deep local expertise, while others shared personal anecdotes about the sacrifices of Foreign Service officers and debated tangential issues like fair wages in local contexts.

**Tags**: `#diplomacy`, `#institutions`, `#long-form journalism`, `#career`, `#geopolitics`

---

<a id="item-10"></a>
## [Ptolemy: 3D-Accelerated Mac OS 9 and X Emulator for Apple Silicon](https://github.com/dadanobel/ptolemy) ⭐️ 7.0/10

A new open-source project called Ptolemy has been released on GitHub, providing a 3D-accelerated emulator for Mac OS 9 and Mac OS X that runs natively on Apple Silicon Macs. The project's developer used AI assistance to build the emulator, which sparked a discussion on Hacker News about AI in passion projects and retro-computing use cases. This project matters because it enables owners of modern Apple Silicon Macs to run classic Mac OS 9 and early Mac OS X software with hardware-accelerated 3D graphics, which was previously difficult or impossible without older hardware. It also highlights the growing trend of using AI tools to accelerate complex emulation projects, potentially lowering the barrier for retro-computing development. Ptolemy specifically targets Apple Silicon and includes 3D acceleration, which is a notable feature since many existing Mac OS 9 emulators lack full graphics acceleration. The developer's open letter acknowledges the use of AI in development, and community members note that Mac OS 9 does not support the G5 processor, explaining why emulation typically starts with G4.

hackernews · ranger_danger · Dec 12, 14:46 · [Discussion](https://news.ycombinator.com/item?id=50866006)

**Background**: Mac OS 9 was Apple's final classic Mac OS, released in 1999, and Mac OS X is its Unix-based successor introduced in 2001. Emulators like Ptolemy allow modern computers to run software written for these older systems by translating instructions and providing virtual hardware. Apple Silicon refers to Apple's custom ARM-based chips introduced in 2020, which require emulators to be specifically ported or rewritten to run natively.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/MacOS">macOS - Wikipedia</a></li>
<li><a href="https://www.vogons.org/viewtopic.php?t=77777">DingusPPC - Mac Emulator In Progress \ VOGONS | Forum</a></li>
<li><a href="https://emulation.gametechwiki.com/index.php/Emulators_on_macOS">Emulators on macOS - Emulation General Wiki</a></li>

</ul>
</details>

**Discussion**: Commenters largely support the developer's use of AI for a passion project, with one saying 'Go for it, lean into the AI, explore, have fun.' Others share practical use cases, such as down-converting modern web content for a Mac OS 9 G4, and express excitement about running Leopard on modern Macs. A side note clarifies that Mac OS 9 did not support the G5, explaining the choice of G4 emulation.

**Tags**: `#emulation`, `#Apple Silicon`, `#Mac OS 9`, `#retro-computing`, `#AI-assisted development`

---

<a id="item-11"></a>
## [Acorn Computers co-founder Chris Curry dies at 80](https://www.bbc.co.uk/news/articles/cw62p1pevy79o) ⭐️ 6.0/10

Chris Curry, co-founder of Acorn Computers, has died at the age of 80, as reported by the BBC. His death has prompted an outpouring of reminiscences about the BBC Micro and Acorn's role in the early personal computing era. Curry co-founded Acorn, the company behind the BBC Micro that introduced a generation of British schoolchildren to computing, and whose engineers later developed the ARM architecture that now powers most smartphones. His passing highlights the foundational role Acorn played in both computing education and the global semiconductor industry. Acorn was founded in 1978 by Curry and Hermann Hauser, and its BBC Micro (launched in 1981) sold over 1.5 million units and was adopted by 85% of UK primary schools in a government computing project. Acorn's engineers used the BBC Micro as a development platform for the ARM architecture, which became one of the most widely deployed CPU designs worldwide.

hackernews · ninjascotsman · Dec 12, 01:44 · [Discussion](https://news.ycombinator.com/item?id=50861722)

**Background**: Acorn Computers was a British company founded in Cambridge in 1978. Its BBC Micro, created for the BBC's Computer Literacy Project, became a fixture in British schools in the 1980s and was known for its build quality and expandability. The ARM architecture, developed by Acorn engineers, is now used in the vast majority of mobile devices.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Acorn_Computers">Acorn Computers - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/BBC_Microcomputer">BBC Microcomputer</a></li>
<li><a href="https://en.wikipedia.org/wiki/Christopher_Curry_(businessman)">Christopher Curry (businessman) - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters shared nostalgic memories of using BBC Micros and Acorn machines in school and at home, praising their capabilities and impact on their careers. Some highlighted Acorn's role in creating the original ARM chips and recommended the BBC film 'Micro Men' for a dramatized account of Curry's story.

**Tags**: `#acorn-computers`, `#obituary`, `#computing-history`, `#bbc-micro`, `#retro-computing`

---

<a id="item-12"></a>
## [Hacker News Users Share Favorite Niche Books](https://news.ycombinator.com/item?id=50865757) ⭐️ 6.0/10

A Hacker News 'Ask HN' thread solicited users' favorite niche books, attracting 183 points and 237 comments with diverse recommendations across domains like science, history, and cooking. The thread provides a curated list of intellectually stimulating but overlooked books, valuable for readers seeking fresh perspectives beyond mainstream bestsellers. Recommendations include 'First Contact' by Bob Connolly and Robin Anderson about 1930s Papua New Guinea, Phillip Ball's 'Beautiful Experiments' on experimental science, and Harold McGee's 'On Food and Cooking' on kitchen science.

hackernews · Rocka24 · Dec 12, 14:19

**Background**: Hacker News is a popular forum for technology and startup discussions, and its 'Ask HN' threads often solicit community wisdom on non-technical topics. Niche books are those that are relatively unknown but highly regarded by a small audience.

**Discussion**: Commenters shared personal anecdotes about how specific books impacted their careers or thinking, with enthusiasm for topics like experimental science and food science. The overall sentiment is positive and appreciative of the diverse recommendations.

**Tags**: `#books`, `#recommendations`, `#hacker-news`, `#reading`, `#curation`

---

<a id="item-13"></a>
## [Show HN: New Peer-to-Peer 'Internet' Project Sparks Debate on Decentralized Networks](https://github.com/plainprince/pwb) ⭐️ 6.0/10

A Show HN post introduced a new peer-to-peer 'internet' project hosted on GitHub under the repository plainprince/pwb. The project aims to create a decentralized network, but the post itself provides few technical details, with the community discussion focusing on comparisons to existing systems. This project adds to the ongoing conversation about decentralized alternatives to the traditional internet, which is relevant as concerns about privacy, censorship, and centralization grow. However, its impact may be limited given the mature competition from established networks like I2P, Freenet, and ZeroNet. The project's GitHub repository is at plainprince/pwb, but the content is not detailed in the provided information. Community comments highlight technical considerations such as the need for signature type upgrades and the challenge of governance and security in open P2P networks.

hackernews · plainprince · Dec 12, 10:35 · [Discussion](https://news.ycombinator.com/item?id=50864434)

**Background**: Peer-to-peer networks allow computers to communicate directly without centralized servers, offering potential benefits in privacy and resilience. Existing decentralized networks like I2P (an anonymous overlay network), Freenet (a censorship-resistant distributed data store), and ZeroNet (a decentralized web platform) have explored similar goals, each with different trade-offs in anonymity, performance, and usability.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=42056434">Show HN : Peer - to - Peer Direct Connections | Hacker News</a></li>
<li><a href="https://en.wikipedia.org/wiki/Decentralization">Decentralization - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters debated the viability of an open anonymous P2P internet, with one noting it would inevitably host illegal activity and suggesting closed VPNs with a web of trust as a more realistic future. Others pointed to existing alternatives like I2P, Freenet, ZeroNet, and Reticulum, questioning the need for a new project, while one raised a technical suggestion to include signature type for future upgrades.

**Tags**: `#peer-to-peer`, `#decentralized-networks`, `#Show HN`, `#privacy`, `#networking`

---

<a id="item-14"></a>
## [Interactive Map Visualizes Global Population Density](https://wherewelive.bogachev.fr/) ⭐️ 6.0/10

A new web-based visualization called 'Where we live, and where we don't' maps global population density, showing which areas are inhabited and which are empty. It has sparked discussion on Hacker News about land use, urban planning, and the limitations of density metrics. The visualization helps people intuitively grasp how unevenly the world's population is distributed, which is relevant for urban planning, resource allocation, and environmental conservation. It also highlights the difference between population density and actual land use, a common source of confusion. The map uses a 1 km² grid and classifies a cell as inhabited if at least one person lives there, which can overstate inhabited area compared to land-use classifications. For example, 66% of UK grid squares have at least one resident, while only 8% of England's land is developed.

hackernews · jonbaer · Dec 12, 15:10 · [Discussion](https://news.ycombinator.com/item?id=50866224)

**Background**: Population density is typically calculated as total population divided by total area, but this arithmetic density blends dense urban cores with empty rural regions. Land-use classification systems, such as the USGS system, categorize land by its use (e.g., residential, agricultural) and are distinct from mere population presence. Visualizations like this often use fine-grained grid data to show where people actually live, revealing patterns that averages hide.

<details><summary>References</summary>
<ul>
<li><a href="https://www.albert.io/blog/population-density-ap-human-geography-crash-course/">Population Density : AP® Human Geography Crash Course | Albert.io</a></li>
<li><a href="https://pubs.usgs.gov/pp/0964/report.pdf">A Land Use and Land Cover Classification</a></li>
<li><a href="https://www.urbaneyes.in/blog/urban-density-explained">Urban Density Explained: FAR, Ground Coverage... | UrbanEyes</a></li>

</ul>
</details>

**Discussion**: Commenters shared striking comparisons, such as a UK report showing that central Siena and a Houston highway interchange are the same size but house 30,000 people versus none. Others clarified that the map shows population presence per square kilometer, not land use, and pointed out apparent inconsistencies like France's low percentage of fields and pasture. Some reminisced about densely populated areas like Mira Road in Mumbai.

**Tags**: `#data-visualization`, `#population-density`, `#urban-planning`, `#geography`, `#hacker-news`

---

<a id="item-15"></a>
## [Blog Post on Rewind Deterministic VM Sparks Debate Over Misleading QEMU Title](https://fzakaria.com/2026/12/11/qemu-is-wasting-your-time) ⭐️ 6.0/10

A blog post titled 'QEMU is wasting your time' actually discusses Rewind, a deterministic VM tool that uses a virtual clock to speed up test reproduction by making the guest perceive time differently. The post gained attention on Hacker News, where commenters criticized the misleading title and debated the tool's practical value. Deterministic execution is a holy grail for debugging and testing, as it allows developers to reproduce failures exactly and step through execution. Tools like Rewind could significantly reduce debugging time for complex systems, but skepticism remains about whether true determinism is achievable in practice. Rewind runs Linux commands inside a deterministic KVM virtual machine, allowing users to scrub back to any step, attach gdb, and fork the execution with a new seed. However, commenters noted that achieving full determinism is extremely challenging, as highlighted by Antithesis's years of work on the problem.

hackernews · ingve · Dec 12, 17:52 · [Discussion](https://news.ycombinator.com/item?id=50867684)

**Background**: QEMU is a generic open-source machine emulator and virtualizer that runs operating systems on various architectures. Nix is a purely functional package manager that enables reproducible builds and system configurations, often used with QEMU for testing. Deterministic hypervisors aim to provide reproducible execution by controlling all sources of non-determinism, such as timing and scheduling.

<details><summary>References</summary>
<ul>
<li><a href="https://rewindvm.dev/">Rewind VM : deterministic Linux VMs you can scrub, rewind and fork</a></li>
<li><a href="https://antithesis.com/blog/deterministic_hypervisor/">So you think you want to write a deterministic hypervisor? | Antithesis</a></li>
<li><a href="https://www.qemu.org/">QEMU</a></li>

</ul>
</details>

**Discussion**: Commenters criticized the misleading title, noting the article is about Rewind, not QEMU. Some expressed skepticism about the 'deterministic' claim, citing Antithesis's long-standing work, while others complained about QEMU's broken drivers and the complexity of the Nix ecosystem.

**Tags**: `#virtualization`, `#testing`, `#deterministic-systems`, `#QEMU`, `#Nix`

---

<a id="item-16"></a>
## [datasette-graphql 3.2a0 adds Datasette Agent support for AI-assisted GraphQL queries](https://simonwillison.net/2026/Dec/11/adding-graphql-support-to-datasette/) ⭐️ 6.0/10

The datasette-graphql plugin's latest release, version 3.2a0, adds support for Datasette Agent, enabling AI assistance when constructing GraphQL queries. A video demonstrates the plugin and agent in action, including GPT-6.3 Astra working around a mistakenly denormalized pelican dataset. This update lowers the barrier to writing GraphQL queries for Datasette users by letting an AI agent generate and refine them, which could make GraphQL more accessible to those unfamiliar with its syntax. It also shows how AI assistants are being integrated into developer tools to streamline data exploration workflows. The release is an alpha version (3.2a0), so it may not be stable for production use. The demo highlights GPT-6.3 Astra's ability to creatively handle a denormalized dataset, but the AI assistance depends on the Datasette Agent plugin being installed and configured.

rss · Simon Willison · Dec 11, 23:52

**Background**: Datasette is an open-source tool for exploring and publishing data, typically stored in SQLite. The datasette-graphql plugin adds a GraphQL endpoint to Datasette, allowing users to query SQLite data using GraphQL instead of SQL. Datasette Agent is an AI assistant plugin that can write and run SQL queries to answer questions about data, and now it can also help with GraphQL queries.

<details><summary>References</summary>
<ul>
<li><a href="https://agent.datasette.io/">Datasette Agent : an AI assistant for Datasette to help explore and...</a></li>
<li><a href="https://github.com/datasette/datasette-agent">GitHub - datasette / datasette - agent : An LLM-powered agent for...</a></li>
<li><a href="https://openai.com/index/introducing-gpt-6-3-astra/">Introducing GPT ‑ 6 . 3 Astra | OpenAI</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#graphql`, `#sqlite`, `#ai-assistance`, `#developer-tools`

---