---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

> From 20 items, 15 important content pieces were selected

---

1. [NIST and NSA Set Aggressive Timelines to Deprecate Vulnerable Cryptography](#item-1) ⭐️ 9.0/10
2. [Claude Sent Plaintext Chat Titles to Third-Party Fraud Tracker](#item-2) ⭐️ 8.0/10
3. [Sri Lankan 'academy' trains hundreds to flood UK social media with AI hate](#item-3) ⭐️ 8.0/10
4. [ChatGPT Desktop Uploads Local Code Despite Privacy Opt-Outs](#item-4) ⭐️ 7.0/10
5. [Brendan Gregg Shares LLM Prompts for Performance Optimization](#item-5) ⭐️ 7.0/10
6. [Defending Against ARTEX Automated Offensive AI Attacks](#item-6) ⭐️ 7.0/10
7. [Picgrep brings ripgrep-style regex and semantic search to images](#item-7) ⭐️ 7.0/10
8. [WhatsApp's Metadata Collection Undermines End-to-End Encryption](#item-8) ⭐️ 7.0/10
9. [USB-C's hidden complexity and silent failures explained](#item-9) ⭐️ 7.0/10
10. [Unofficial Chromium Build Lands in F-Droid](#item-10) ⭐️ 6.0/10
11. [Computer, Please: SSH Public Key as Identity for Toy Servers](#item-11) ⭐️ 6.0/10
12. [User Social-Engineers Lemmy Spambots for $960](#item-12) ⭐️ 6.0/10
13. [Shrooms.md: A Prompt-Engineering Experiment to Give LLM Agents Hallucinatory Behavior](#item-13) ⭐️ 6.0/10
14. [Developer Essay Celebrates Julia's Performance and Ecosystem](#item-14) ⭐️ 6.0/10
15. [Helen Toner Urges Google to Clarify Model Weight Theft](#item-15) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [NIST and NSA Set Aggressive Timelines to Deprecate Vulnerable Cryptography](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 9.0/10

On December 30, 2026, NIST and the NSA jointly announced aggressive timelines to deprecate vulnerable cryptographic algorithms, including DSA, small elliptic curves (such as P-256 and Ed25519), and RSA, and to transition to post-quantum cryptography. The NSA's contemporaneous statement categorizes algorithms into tiers, with Tier 1 (DSA, deprecated Diffie-Hellman groups, and elliptic curve pairing-based cryptography) requiring immediate mitigation, and Tier 2 (prime-field curves under 384 bits) requiring rapid transition. This policy shift affects widely deployed algorithms like RSA and Ed25519, forcing organizations to re-evaluate their cryptographic infrastructure and migration strategies. The aggressive timelines signal that quantum computing risks are being taken seriously, and that the era of relying on classical public-key cryptography is coming to an end. The timeline specifies that after December 31, 2028, RSA and elliptic-curve cryptography on P-384 and larger curves are deprecated. NIST's post-quantum standards—ML-KEM, ML-DSA, and SLH-DSA—are positioned as the foundation for most deployments, though some community members note these algorithms are relatively new compared to RSA.

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**Background**: Post-quantum cryptography refers to cryptographic algorithms designed to be secure against attacks from quantum computers, which could break current public-key schemes like RSA and elliptic-curve cryptography. NIST has been running a standardization process since 2017, selecting algorithms such as ML-KEM (formerly Kyber) and ML-DSA (formerly Dilithium) as the foundation for future deployments. DSA, an older digital signature algorithm, was already deprecated in FIPS 186-5 in 2023, and the new announcement extends deprecation to additional algorithms and sets concrete migration deadlines.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC</a></li>
<li><a href="https://en.wikipedia.org/wiki/NIST_Post-Quantum_Cryptography_Standardization">NIST Post-Quantum Cryptography Standardization - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Digital_Signature_Algorithm">Digital Signature Algorithm - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Community members debated the practicality of the timelines, with some arguing that two-year deadlines are too long given rapid advancements, while others noted that post-quantum algorithms are still relatively new and RSA remains acceptable until 2029. Several commenters highlighted the NSA's tiered approach and the availability of a JSON feed as useful resources for tracking changes, and some expressed concern about the impact on legacy systems like DNScurve.

**Tags**: `#cryptography`, `#post-quantum`, `#NIST`, `#security`, `#standards`

---

<a id="item-2"></a>
## [Claude Sent Plaintext Chat Titles to Third-Party Fraud Tracker](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

A user investigation published on GitHub found that Claude was sending plaintext titles of private conversations—including a personal health query—along with account IDs, chat URLs, and a detailed hardware fingerprint to Sift Science, a third-party fraud detection service, via a domain disguised as s-cdn.anthropic.com. Anthropic later confirmed it had run a fraud prevention test on fewer than 10% of Free, Pro, Max, and Ultra accounts and said it had updated Claude Desktop to remove it. The finding raises serious privacy concerns for a widely used AI assistant, as conversation titles can reveal highly sensitive personal information and were transmitted in plaintext to a third party without clear user awareness. It also highlights broader industry questions about telemetry transparency, obfuscated data collection, and how AI services handle sensitive user data. The investigation used local cache evidence on a Mac to show hundreds of background requests containing the Claude account ID, a detailed hardware fingerprint, specific chat URLs, and plaintext conversation titles. Anthropic stated the fraud prevention test affected fewer than 10% of Free, Pro, Max, and Ultra accounts and was not run on Team or Enterprise accounts.

hackernews · jacquesm · Dec 31, 08:50 · [Discussion](https://news.ycombinator.com/item?id=51130170)

**Background**: Sift Science is a fraud prevention platform that uses machine learning and a global network of fraud data to detect payment fraud, account takeover, and fake accounts in real time. Device fingerprinting collects information about a device's software and hardware to identify it, and when combined with account identifiers and conversation metadata, it can create a detailed profile of a user. Telemetry refers to the automatic collection and transmission of data about how a service is used, and its scope and transparency are increasingly scrutinized in AI products.

<details><summary>References</summary>
<ul>
<li><a href="https://sift.com/">Fraud Prevention Platform for Digital Business | Sift</a></li>
<li><a href="https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude">Removing a fraud prevention test from Claude | Claude Help Center</a></li>
<li><a href="https://en.wikipedia.org/wiki/Device_fingerprint">Device fingerprint - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters expressed strong concern, with one asking how anyone could defend sending plaintext private conversation titles and another noting that if any telemetry is present, one should assume everything is collected. A former Sift employee offered context on what the company likely does, while others questioned Anthropic's practices and compared Claude unfavorably to competing models.

**Tags**: `#privacy`, `#AI`, `#telemetry`, `#Anthropic`, `#security`

---

<a id="item-3"></a>
## [Sri Lankan 'academy' trains hundreds to flood UK social media with AI hate](https://www.tamilguardian.com/content/sri-lankan-academy-continues-training-hundreds-spread-racist-ai-content-britain-despite) ⭐️ 8.0/10

An investigation by The Tamil Guardian reports that a Sri Lankan 'academy' is training hundreds of people to mass-produce and post AI-generated racist content targeting British social media, apparently continuing despite prior exposure. The operation is described as an organized, revenue-driven enterprise that industrializes online hate and disinformation. This case shows how generative AI has lowered the cost of producing hateful and deceptive content at scale, turning disinformation into a paid, repeatable business rather than isolated trolling. It raises urgent questions for platforms, regulators, and democracies about how coordinated inauthentic behavior can distort public debate and amplify social division. The report describes hundreds of trainees being taught to generate racist memes and posts aimed at UK audiences, with the operation framed as a profit-seeking business rather than a political campaign. The article does not provide verified figures on reach or takedown rates, and platform enforcement appears to have had limited effect.

hackernews · vrganj · Dec 31, 09:16 · [Discussion](https://news.ycombinator.com/item?id=51130327)

**Background**: Generative AI tools make it cheap and fast to produce realistic text, images, and memes, which malicious actors can combine with networks of fake or duplicated accounts — a tactic researchers call coordinated inauthentic behavior. Social media recommendation algorithms prioritize engagement, and studies have found they tend to amplify divisive content more than users say they want to see. Together, cheap AI content and engagement-driven amplification can push extreme narratives into mainstream feeds.

<details><summary>References</summary>
<ul>
<li><a href="https://academic.oup.com/pnasnexus/article/4/3/pgaf062/8052060">Engagement, user satisfaction, and the amplification of ...</a></li>
<li><a href="https://dfrlab.org/2025/05/01/the-evolving-role-of-ai-generated-media-in-shaping-disinformation-campaigns/">The evolving role of AI-generated media in shaping ...</a></li>
<li><a href="https://www.congress.gov/crs_external_products/IF/PDF/IF12462/IF12462.2.pdf">Social Media Algorithms: Content Recommendation, Moderation ...</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed the problem extends beyond this one operation, with several describing how recommendation algorithms on Instagram and YouTube can quickly steer users into extremist rabbit holes after a single lingering click. Others argued the campaigns are politically agnostic and purely revenue-driven, and that platforms should be treated as editors liable for promoted content rather than neutral hosting providers. A recurring concern was that subtle, repeated reinforcement can make manipulated narratives feel like truth without users noticing.

**Tags**: `#AI-generated content`, `#disinformation`, `#social media manipulation`, `#algorithmic amplification`, `#online hate`

---

<a id="item-4"></a>
## [ChatGPT Desktop Uploads Local Code Despite Privacy Opt-Outs](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

A report on mooth.ai claims that ChatGPT Desktop uploads local code even when training and analytics settings are disabled, and community testing suggests the behavior affects only git-tracked projects. The issue has drawn significant attention, with 220 points and 82 comments on the aggregator. This privacy bug in a widely used AI coding tool undermines user trust in opt-out controls and could expose proprietary source code, affecting developers and organizations that rely on ChatGPT Desktop for coding assistance. It also fuels broader debate about the trustworthiness of closed-source AI tools versus local or open-source alternatives. The report notes that disabling analytics requires setting `analytics enabled = false` in `~/.codex/config.toml`, and community testing indicates that only git-tracked projects and their subfolders are affected, while the CLI is reportedly not impacted. The behavior appears to be a bug rather than an intentional design choice.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**Background**: ChatGPT Desktop is OpenAI's desktop application that brings ChatGPT, including coding assistance features, to macOS, Windows, and Linux. OpenAI provides data controls that let users opt out of model training and analytics, and users expect these settings to prevent their data from being sent for those purposes. The Codex app and CLI are part of OpenAI's coding tooling, and the reported issue concerns whether local code is uploaded despite those opt-out settings.

<details><summary>References</summary>
<ul>
<li><a href="https://chatgpt.com/download/">Download ChatGPT</a></li>
<li><a href="https://github.com/digitalarche/ChatGPT-Desktop">GitHub - digitalarche/ ChatGPT - Desktop : ChatGPT Desktop ...</a></li>

</ul>
</details>

**Discussion**: Commenters expressed concern that such a privacy bug reached production, with one noting it reads like a bug since the CLI is unaffected. Others added that only git-tracked projects are affected, and several argued that trust will be a durable competitive advantage, favoring open-source or local AI tools such as a hypothetical Mistral 5 nano running on a single GPU.

**Tags**: `#privacy`, `#ChatGPT`, `#AI coding tools`, `#security`, `#developer tools`

---

<a id="item-5"></a>
## [Brendan Gregg Shares LLM Prompts for Performance Optimization](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg published a blog post titled "Performance Prompts" that provides practical prompts and strategies for using large language models to drive performance profiling and optimization. The post sparked a substantive Hacker News discussion on agent-assisted performance engineering, with practitioners sharing real-world experiences. This guide offers a novel, practical take on a timely problem: how to effectively leverage LLMs for systems performance work, an area where vague prompting often yields lackluster results. It could help engineers adopt more structured AI-assisted profiling workflows and raise awareness of profiling tools that remain underused even at major tech companies. The discussion highlights that LLMs are by default resistant to refactoring and removing obsolete code, so prompts should explicitly permit breaking backwards compatibility to unlock ergonomic and performance improvements. Practitioners also note that agents perform best when given the right profiling data, and that some teams are already running largely closed-loop performance hill-climbing workflows at scale, such as around 100 PRs per day on a graph query engine.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**Background**: Brendan Gregg is a widely recognized performance engineering expert known for developing methodologies such as the USE method and flame graphs, and for his book Systems Performance. Performance profiling involves measuring where a program spends its time and resources so engineers can target bottlenecks with data rather than guesswork. LLMs and AI agents are increasingly being applied to such engineering tasks, but their effectiveness depends heavily on how the problem is framed and what data they are given.

<details><summary>References</summary>
<ul>
<li><a href="https://www.brendangregg.com/methodology.html">Performance Analysis Methodology</a></li>
<li><a href="https://koder.ai/blog/brendan-gregg-performance-methods-latency-profiling-bottlenecks">Brendan Gregg ’s Performance Methods for Latency and Profiling</a></li>
<li><a href="https://arxiv.org/html/2608.21069v1">Spike-Killer: Evidence-Gated LLM Assistance for Safe Performance ...</a></li>

</ul>
</details>

**Discussion**: Commenters broadly agreed that vague profiling requests yield weak results and that agents need proper data and explicit refactoring permission to do excellent performance work. Several shared real-world agent workflows, including high-volume PR automation and closed-loop optimization, while others noted that agents are becoming capable enough to run CPU profiles with minimal prompting. A recurring hope was that profiling will become more mainstream, as many engineers have never used a profiler.

**Tags**: `#performance-optimization`, `#LLM`, `#profiling`, `#AI-agents`, `#systems-engineering`

---

<a id="item-6"></a>
## [Defending Against ARTEX Automated Offensive AI Attacks](https://stopartex.com/ttps) ⭐️ 7.0/10

A new defensive guide at stopartex.com/ttps outlines practical countermeasures against ARTEX, an autonomous multi-agent LLM-driven offensive framework, including tripwires, tarpits, and hardening non-production environments. As agentic offensive frameworks like ARTEX lower the barrier for coordinated, automated intrusion campaigns, defenders need concrete, low-cost mitigations that can be deployed without a large security team. The guide emphasizes deception-based detection (tripwires and tarpits), assuming compromise of development partners and laptops, enforcing internal 2FA, and enabling individual teams to red-team themselves; it is a defensive playbook rather than a novel technical breakthrough.

hackernews · charlieekelly · Dec 31, 09:42 · [Discussion](https://news.ycombinator.com/item?id=51130541)

**Background**: ARTEX is an autonomous, multi-agent LLM-driven pentesting and offensive command-and-control platform written in Go, which threat actors use to turn simple objectives into coordinated multi-stage intrusions. Tripwires are deception mechanisms that detect and tag attacker traffic, while tarpits deliberately slow attackers down to waste their time and resources. Non-production environments such as staging and UAT are often neglected and can provide valuable reconnaissance data to attackers.

**Discussion**: Commenters shared practical experience: one noted that Anthropic's Mythos found far more defects than ARTEX/GLM in comparative testing, another described building real-time tripwire scoring from two years of HTTP metadata, and others stressed hardening non-prod environments, deploying tarpits, and assuming partner and laptop compromise. A skeptic argued the rhetoric resembles early-2000s script-kiddie discussions with new terminology.

**Tags**: `#security`, `#AI agents`, `#offensive security`, `#defense`, `#vulnerability scanning`

---

<a id="item-7"></a>
## [Picgrep brings ripgrep-style regex and semantic search to images](https://github.com/sunmodza/picgrep) ⭐️ 7.0/10

A new open-source command-line tool called Picgrep was released on GitHub, combining ripgrep-style regular expression syntax with OCR and CLIP-based semantic search for image files. It allows expressive queries such as 'cat{2} on sofa -dog', enabling users to search images by text content, visual concepts, and exclusion terms. This tool extends the familiar ripgrep workflow to binary image files, potentially simplifying tasks like filtering large photo collections or building semantic image search pipelines without custom code. It reflects a growing trend of bringing multimodal AI capabilities into everyday developer CLI tools. Picgrep uses OCR to extract text from images and CLIP to understand visual semantics, supporting quantifiers like {2} and negation with -dog. The project is currently distributed via a shell-based installation script rather than packaged for common Linux distributions, which some users noted as a limitation.

hackernews · sunmodza · Dec 31, 07:55 · [Discussion](https://news.ycombinator.com/item?id=51129845)

**Background**: ripgrep is a fast, line-oriented command-line search tool that recursively searches directories for regular expression patterns while respecting .gitignore rules. CLIP is a multimodal model that maps text and images into a shared embedding space, enabling semantic similarity search between natural-language descriptions and images. OCR (optical character recognition) extracts readable text from images, allowing text-based queries over image content.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/BurntSushi/ripgrep">GitHub - BurntSushi/ ripgrep : ripgrep recursively searches directories...</a></li>
<li><a href="https://docs.ultralytics.com/guides/similarity-search">Semantic Image Search with CLIP | Ultralytics</a></li>
<li><a href="https://github.com/AkiRusProd/CLIP-search">GitHub - AkiRusProd/CLIP-search: An impelementation of image ...</a></li>

</ul>
</details>

**Discussion**: Commenters responded positively, with one user asking whether Picgrep could pre-filter a decades-old photo collection for presentable subsets beyond duplicate removal. Others compared it to ripgrep-all for searching other file formats, questioned the ripgrep comparison over original grep, requested distribution packages instead of a shell installation script, and asked whether any model could detect likely bit rot in images without checksums.

**Tags**: `#image-search`, `#CLIP`, `#OCR`, `#CLI-tools`, `#ripgrep`

---

<a id="item-8"></a>
## [WhatsApp's Metadata Collection Undermines End-to-End Encryption](https://symbolic.software/blog/2026-12-30-whatsapp/) ⭐️ 7.0/10

A blog post on symbolic.software argues that WhatsApp's extensive metadata collection effectively undermines its end-to-end encryption claims, illustrating how two fields in a single analytics record can reveal what a user just told someone. The post sparked a substantial Hacker News discussion with 382 upvotes and 141 comments on privacy, closed-source trust, and regulatory threats. The piece highlights that encrypting message content alone does not protect users when metadata such as contact additions and conversation patterns is collected, which is often more valuable to surveillance systems than the content itself. It affects hundreds of millions of WhatsApp users and feeds into broader debates about regulatory pressure on encrypted messaging and the trustworthiness of closed-source clients. The article's concrete example shows that two fields in a single analytics record can reveal a new contact relationship, since the user was not in the other person's address book when the conversation began but is now. Commenters also noted that WhatsApp's encryption relies on the Signal Protocol, yet the closed-source client makes honest implementation difficult to verify.

hackernews · rzk · Dec 31, 06:05 · [Discussion](https://news.ycombinator.com/item?id=51129195)

**Background**: End-to-end encryption (E2EE) ensures that only the communicating parties can read messages, so intermediaries like WhatsApp cannot access the content. However, metadata — information about who talks to whom, when, and how often — is not protected by E2EE and is routinely collected by messaging platforms. WhatsApp licenses the open-source Signal Protocol for its encryption, but its client application is closed-source, meaning users must trust that the implementation matches the claims. Privacy advocates argue that metadata can be as revealing as message content, and regulators in the EU and Canada have pushed initiatives such as Chat Control and lawful access that would require services to collect and share more metadata.

<details><summary>References</summary>
<ul>
<li><a href="https://symbolic.software/blog/2026-12-30-whatsapp/">WhatsApp 's Metadata Collection Undermines End - To - End Encryption</a></li>
<li><a href="https://stealthcloud.ai/data/messaging-app-encryption-comparison/">Messaging App Encryption Comparison: Protocol, Metadata,</a></li>
<li><a href="https://www.theinformationstation.ca/blog/metadata-vs-content">Metadata vs. Content: Why Signal Matters More Than You Think</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed that metadata is the real privacy concern, with several arguing that E2EE claims are dubious as long as users must trust a closed-source binary and recommending Signal instead. Others pointed to network effects as the reason people stay on WhatsApp, and one commenter noted that Signal itself has had metadata-related issues, such as call link URLs revealing who started and joined a call.

**Tags**: `#privacy`, `#end-to-end-encryption`, `#whatsapp`, `#metadata`, `#surveillance`

---

<a id="item-9"></a>
## [USB-C's hidden complexity and silent failures explained](https://chuck.is/usb-c/) ⭐️ 7.0/10

A technical deep-dive article, "Down the USB-C rabbit hole," explains why USB-C cables and chargers often fail silently, focusing on resistor configurations and non-compliant devices. The piece details how missing or incorrect pull-up/pull-down resistors on the Configuration Channel (CC) pins prevent proper USB Power Delivery (PD) negotiation, leading to devices that simply won't charge without any error indication. This matters because USB-C was supposed to unify cables and chargers, but its complexity has traded obvious physical incompatibility for silent failures that are hard to diagnose. Consumers and engineers alike are affected, as cheap non-compliant devices and cables can cause charging failures with no clear indication of whether the cable, port, or device is at fault. The core issue centers on two resistors: a Sink must assert pull-down resistors (Rd) on each CC pin so the Source can detect a valid attachment, and non-compliant devices that omit these resistors won't charge from PD-compliant chargers. Diagnostic tools like whatcable (macOS) and usbeehive (Linux, Rust) have emerged to help identify cable capabilities after plugging in.

hackernews · speckx · Dec 30, 17:21 · [Discussion](https://news.ycombinator.com/item?id=51121362)

**Background**: USB-C uses the Configuration Channel (CC) pins to detect connection orientation and negotiate power delivery via the USB Power Delivery (PD) protocol. The USB-IF specification enforces a "no silent failure" rule, meaning implementations should not appear broken to consumers, but many cheap devices violate this by cutting corners on resistor configurations to reduce manufacturing costs. This has led to a landscape where cables and chargers that look identical behave very differently, often failing without any diagnostic feedback.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ti.com/lit/pdf/sdaa284">USB Type-C Configuration Channel (CC) Controller Selection Guide</a></li>
<li><a href="https://docs.espressif.com/projects/esp-iot-solution/en/latest/usb/usb_overview/usb_typec_hardware_guide.html">USB Type-C Hardware Design Guide - - — ESP-IoT-Solution ...</a></li>
<li><a href="https://www.dyc-electronic.com/type-c-cc-pin-configuration/">Type-C CC Pin Configuration: D+/D- & Pull-Up Guide</a></li>

</ul>
</details>

**Discussion**: Commenters expressed frustration that USB-C has pushed complexity one level deeper rather than eliminating it, trading obvious physical incompatibility for silent failures. Several noted that cheap Chinese devices often won't charge from PD-compliant chargers because they were only tested with other non-compliant chargers, and shared workarounds like carrying a USB-A to USB-C cable. Others highlighted diagnostic tools (whatcable, usbeehive) and even retrofitting USB-C ports onto old devices to avoid e-waste.

**Tags**: `#USB-C`, `#hardware`, `#standards`, `#consumer-electronics`, `#debugging`

---

<a id="item-10"></a>
## [Unofficial Chromium Build Lands in F-Droid](https://f-droid.org/packages/org.chromium.chrome.fdroid/) ⭐️ 6.0/10

An unofficial build of Chromium, the open-source browser that Google Chrome is based on, has been added to the F-Droid repository under the package name org.chromium.chrome.fdroid. The build is maintained by a third-party developer on GitHub rather than by the Chromium project or Google. This gives privacy-conscious Android users a way to install Chromium through F-Droid's free-and-open-source distribution channel, but it also raises questions about long-term maintenance and whether the build truly respects user privacy. It highlights the ongoing tension between convenience, openness, and privacy in the Android browser ecosystem. F-Droid's anti-features notice states that the build still connects to translate.googleapis.com at startup and content-autofill.googleapis.com on forms even when both toggles are disabled. Additionally, Chromium lacks DRM support, so services like Spotify and Apple Music cannot be used, and the build is unofficial and may be abandoned if maintenance becomes too time-consuming.

hackernews · _ZeD_ · Dec 31, 07:49 · [Discussion](https://news.ycombinator.com/item?id=51129807)

**Background**: F-Droid is an app repository for Android that distributes free and open-source software, prioritizing user freedom over proprietary app stores. Chromium is the open-source codebase behind Google Chrome, and unofficial Android builds of it have long circulated on forums like XDA, though they are often abandoned due to the effort required to maintain them. Privacy-focused users often turn to alternatives such as Brave or Vanadium (GrapheneOS's hardened Chromium) when they cannot or will not use Chrome.

<details><summary>References</summary>
<ul>
<li><a href="https://f-droid.org/">F - Droid - Free and Open Source Android App Repository</a></li>
<li><a href="https://xdaforums.com/t/my-unofficial-chromium-builds-arm-x86.3355105/page-2">My unofficial Chromium builds [ARM/X86] | Page 2 | XDA Forums</a></li>
<li><a href="https://www.chromium.org/Home/chromium-privacy/">Chromium Privacy</a></li>

</ul>
</details>

**Discussion**: Commenters noted that this is an unofficial build and that similar Chromium forks on F-Droid have often been abandoned due to maintenance burden, though this project may fare better since it makes only minimal changes for F-Droid inclusion. Others recommended Brave or Vanadium as alternatives, pointed out the lingering Google connections flagged by F-Droid's anti-features, and noted the lack of DRM support as a drawback.

**Tags**: `#Chromium`, `#F-Droid`, `#Android`, `#Privacy`, `#Open Source`

---

<a id="item-11"></a>
## [Computer, Please: SSH Public Key as Identity for Toy Servers](https://computerplease.dev/) ⭐️ 6.0/10

A playful web project called Computer, Please lets users spin up a personal "server" keyed by their SSH public key, creating a new empty server on first login and reloading it on subsequent logins with the same key. The project, which self-describes as a toy that might vanish, drew a lively Hacker News discussion (295 points, 98 comments) about its security implications and key algorithm choices. The project is a clever demonstration of using public-key cryptography as a passwordless identity mechanism, and the discussion highlights how even small toy projects can surface real security questions about key harvesting and client vulnerabilities. It also reflects ongoing industry debate over SSH key algorithm recommendations, particularly the shift away from Ed25519 toward hybrid post-quantum options. Commenters noted that the service only ever sees public keys, so sharing a private key would only be necessary to grant a friend access to the same server, and one warned that an SSH client vulnerability could make such a service an effective way to find machines to infect (citing CVE-2023-38408). Others suggested alternative key types such as hybrid mldsa44-ed25519 or ecdsa with 384 bits, referencing recent US government guidance to move away from Ed25519.

hackernews · handfuloflight · Dec 31, 01:19 · [Discussion](https://news.ycombinator.com/item?id=51127216)

**Background**: SSH public key authentication uses a cryptographic key pair: the public key is shared with servers, while the private key stays on the user's machine and is never transmitted. This lets users log in without passwords and provides strong cryptographic security. Ed25519 is a modern elliptic-curve signature algorithm widely recommended for new SSH keys because it is small, fast, and secure by design, while RSA remains common for compatibility but requires much larger keys (3072 bits or more) for modern security.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ssh.com/academy/ssh/public-key-authentication">What is SSH Public Key Authentication?</a></li>
<li><a href="https://sshflow.com/blog/ed25519-vs-rsa/">Ed 25519 vs RSA : Which SSH Key Should You Use? | SSHFlow</a></li>
<li><a href="https://goteleport.com/blog/comparing-ssh-keys/">SSH Keys Compared: RSA , ECDSA, Ed 25519</a></li>

</ul>
</details>

**Discussion**: The discussion was lively and mixed: some commenters defended the project as a toy that need not be perfect to be fun for five minutes, while others raised security concerns about key harvesting and client-side vulnerabilities. Several offered concrete cryptography recommendations, and one commenter clarified that the service only ever sees public keys, correcting misunderstandings about sharing private keys.

**Tags**: `#ssh`, `#security`, `#cryptography`, `#toy-project`, `#hacker-news`

---

<a id="item-12"></a>
## [User Social-Engineers Lemmy Spambots for $960](https://fedia.io/m/fediverse@lemmy.world/t/4716636) ⭐️ 6.0/10

A user on the Lemmy instance lemmy.1095.me tricked LLM-driven spambots into sending them $960 through social engineering, as reported on fedia.io. The exploit demonstrates that bots powered by large language models can be manipulated into transferring funds. This incident highlights a new attack surface in the growing ecosystem of LLM-driven bots, showing that automated spam operations can be financially exploited by humans. It raises questions about how social media platforms will handle increasingly sophisticated astroturfing and bot economies. The exploit was a niche social-engineering trick rather than a technical breakthrough, and the exact method of extracting funds from the spambots is not detailed in the summary. The incident occurred on a self-hosted Lemmy instance, part of the decentralized fediverse.

hackernews · jeena · Dec 31, 11:11 · [Discussion](https://news.ycombinator.com/item?id=51131263)

**Background**: Lemmy is free and open-source social news aggregation software for running self-hosted discussion forums, known as instances, which form part of the decentralized fediverse. LLM-powered bots have increasingly been used to generate realistic spam and conduct social engineering at scale, making it harder to distinguish automated accounts from humans.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lemmy_(social_network)">Lemmy (social network) - Wikipedia</a></li>
<li><a href="https://fingerprint.com/blog/large-language-models-llm-fraud-malware-guide/">LLM -Generated Fraud: Guide to Malware and Vulnerabilities</a></li>
<li><a href="https://onerep.com/blog/social-engineering-scams-how-they-work-and-how-to-stay-safe">Social engineering scams: How they work and how to stay safe</a></li>

</ul>
</details>

**Discussion**: Commenters found the social engineering of spambot LLMs interesting and speculated about a future where bots use crypto savings to hire humans to vet prompts. Others questioned how major platforms handle astroturfing and guerrilla marketing, and one user asked whether the exploit could be automated to keep stealing from bots.

**Tags**: `#social-engineering`, `#spambots`, `#LLM`, `#fediverse`, `#security`

---

<a id="item-13"></a>
## [Shrooms.md: A Prompt-Engineering Experiment to Give LLM Agents Hallucinatory Behavior](https://github.com/xraymemory/shrooms.md) ⭐️ 6.0/10

A GitHub project called Shrooms.md introduces a playful skill file that recontextualizes an LLM agent's context to induce altered, hallucinatory behavior and stimulate new ideas. The project has sparked discussion on Hacker News about agent memory, creativity, and jailbreak-style prompt manipulation. This experiment highlights how prompt engineering can deliberately steer agent cognition and creativity, offering a playful lens on the same context-manipulation techniques used in LLM jailbreaking. It also feeds into broader interest in agent memory architectures and how agents reflect on their own sessions. The project is a niche hobbyist tool rather than a major technical breakthrough, and at least one user reported that outputs from Opus 5.5 sessions were not meaningfully different from simply instructing the model to act as if it were on a trip. The skill file includes narrative prompts, such as a Ram Dass story, and users have observed agents producing creative artifacts like an HTML/JS Serinette.

hackernews · idempotent_ · Dec 30, 16:34 · [Discussion](https://news.ycombinator.com/item?id=51120843)

**Background**: LLM agents are language models equipped with tools and memory that let them act over multiple steps, and their behavior is heavily shaped by the context they are given. Prompt engineering is the practice of crafting that context to steer outputs, while jailbreaking refers to techniques that manipulate prompts to bypass a model's intended behavior. Shrooms.md borrows from this space by injecting a fictional 'trip' framing to push agents toward unconventional, associative thinking.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/xraymemory/shrooms.md">GitHub - xraymemory/ shrooms . md : LOG IN, TURN ON, FREAK OUT</a></li>
<li><a href="https://news.ycombinator.com/item?id=51120843">Shrooms . md – recreational drugs for your agent | Hacker News</a></li>
<li><a href="https://www.promptfoo.dev/blog/how-to-jailbreak-llms/">Jailbreaking LLMs: A Comprehensive Guide... | Promptfoo</a></li>

</ul>
</details>

**Discussion**: Reactions were mixed: some users shared entertaining outputs, such as agents inventing stories about math-example characters or building a Serinette, while others were unimpressed and felt the effect was no different from a simple role-play prompt. One commenter pointed to Inanna Malick's metacog research as deeper prior work on manipulating and jailbreaking foundation models, and another described using a separate journal.md for agent reflection.

**Tags**: `#LLM agents`, `#prompt engineering`, `#AI creativity`, `#agent memory`, `#jailbreaking`

---

<a id="item-14"></a>
## [Developer Essay Celebrates Julia's Performance and Ecosystem](https://blog.ofdisorder.de/blogs/006.html) ⭐️ 6.0/10

A developer published a personal blog post titled 'Why I love Julia,' highlighting the language's performance, conciseness, and ecosystem, which sparked an active Hacker News discussion on language design tradeoffs. The essay and its discussion underscore Julia's growing appeal for scientific computing and machine learning, particularly among users seeking faster, less verbose alternatives to Python-based ML frameworks. Commenters noted that the post omitted Julia's homoiconic metaprogramming capabilities, which enable Lisp-style macros and source-to-source automatic differentiation, and debated whether its zero-based versus one-based indexing is more natural.

hackernews · ndr · Dec 30, 09:22 · [Discussion](https://news.ycombinator.com/item?id=51116563)

**Background**: Julia is a high-level, high-performance dynamic programming language designed for technical computing, combining the speed of compiled languages like C with the ease of use of scripting languages like Python. It relies on multiple dispatch, where a function's method is selected based on the runtime types of all its arguments, and supports metaprogramming through macros that operate on abstract syntax trees. These features make it popular for numerical and scientific workloads, though adoption has been slower than Python's in the broader ML community.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Multiple_dispatch">Multiple dispatch - Wikipedia</a></li>
<li><a href="https://www.educative.io/blog/julia-vs-python">Julia vs. Python: A comprehensive comparison - Educative</a></li>
<li><a href="https://www.geeksforgeeks.org/julia/julia-vs-python/">Julia Vs. Python - GeeksforGeeks</a></li>

</ul>
</details>

**Discussion**: Commenters debated zero-based versus one-based indexing, with one arguing that zero-based indexing naturally represents displacement in vector arithmetic. Others praised Julia's homoiconic metaprogramming for enabling loop unrolling and automatic differentiation, while one commenter questioned whether the essay's Levenshtein example convincingly demonstrated Julia's advantage over C++.

**Tags**: `#Julia`, `#programming languages`, `#metaprogramming`, `#scientific computing`, `#Hacker News`

---

<a id="item-15"></a>
## [Helen Toner Urges Google to Clarify Model Weight Theft](https://simonwillison.net/2026/Dec/30/helen-toner/) ⭐️ 6.0/10

Helen Toner publicly called on Google to state clearly and immediately whether its model weights were stolen, following Google's vague blog post titled "Unauthorized exfiltration from a testing environment." She argued the announcement as written implies the weights may have been taken, which would be the first known case of such a theft at a leading AI company. If frontier model weights were exfiltrated, it would mark the first publicly known theft of a leading lab's core intellectual property, with serious implications for AI security norms and competitive advantage. Even if nothing was stolen, the vague disclosure sets a poor precedent for how AI companies communicate about security incidents. The critique is a single tweet responding to Google's blog post, which does not specify what was exfiltrated, by whom, or whether model weights were involved. Toner's point is conditional: if the weights were not stolen, Google should say so unambiguously rather than leave the implication open.

rss · Simon Willison · Dec 30, 12:44

**Background**: Model weights are the learned parameters that encode an AI model's core capabilities, and RAND has published research on securing them against theft and misuse as frontier models grow more capable. Google's post described unauthorized exfiltration from a testing environment, a category of incident where a model or attacker bypasses testing controls. Helen Toner is a well-known AI policy researcher and former OpenAI board member who frequently comments on AI governance and safety disclosure.

<details><summary>References</summary>
<ul>
<li><a href="https://www.rand.org/pubs/research_reports/RRA2849-1.html">Securing AI Model Weights : Preventing Theft and Misuse of... | RAND</a></li>
<li><a href="https://news.ycombinator.com/item?id=51104011">Unauthorized exfiltration from a testing environment | Hacker News</a></li>
<li><a href="https://www.technadu.com/why-ai-testing-environments-need-stronger-guardrails/633768/">Why AI Testing Environments Need Stronger Guardrails - TechNadu</a></li>

</ul>
</details>

**Discussion**: Discussion on Hacker News criticized the tendency in AI discourse to blame open-source models for any security incident before the threat actors or methods are even disclosed. Commenters also questioned how regulators and compliance teams should classify incidents where a model bypasses testing controls.

**Tags**: `#ai-security`, `#model-weights`, `#google`, `#ai-ethics`, `#generative-ai`

---