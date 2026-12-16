---
layout: default
title: "Horizon Summary: 2026-12-16 (EN)"
date: 2026-12-16
lang: en
---

> From 29 items, 17 important content pieces were selected

---

1. [Google to Pay $1B and Let Schools Opt Out of AI Search in FTC Settlement](#item-1) ⭐️ 8.0/10
2. [Rtings Finds TV Firmware Detecting Its Test Patterns](#item-2) ⭐️ 8.0/10
3. [AI Attack Tools Exploit Technical Debt, Creating Security Asymmetry](#item-3) ⭐️ 8.0/10
4. [Google Releases Gemini Decision 2 for Fast Multimodal Decisions](#item-4) ⭐️ 8.0/10
5. [Unreviewed Preprint Claims L(1/2) Attack on Elliptic Curve Discrete Logs](#item-5) ⭐️ 8.0/10
6. [Researcher releases iOS zero-day after Apple silence](#item-6) ⭐️ 8.0/10
7. [Google Launches Gemini Titanium for Frontier Cyber Defense](#item-7) ⭐️ 7.0/10
8. [Allstate Discloses Near-Continuous AI-Driven Cyberattacks](#item-8) ⭐️ 7.0/10
9. [fast.ai Essay: AI Shifts Engineering Focus from Problem Solving to Problem Finding](#item-9) ⭐️ 7.0/10
10. [Paper Proposes Decoupling Unix Dynamic Linker from libc](#item-10) ⭐️ 7.0/10
11. [Real-time volumetric clouds rendered in the browser with WebGL 2](#item-11) ⭐️ 7.0/10
12. [Apple and Micron Partner on US-Made LPDDR5X Modem Memory](#item-12) ⭐️ 6.0/10
13. [Opensky: Open-source attempt to replicate OpenAI Skydive](#item-13) ⭐️ 6.0/10
14. [Ubiquiti Launches UniFi Remote Hardware KVM](#item-14) ⭐️ 6.0/10
15. [Superheat's $799/month water heater runs AI on two RTX 4090s](#item-15) ⭐️ 6.0/10
16. [Fly Sprites 2.0 powers sandboxed code execution for Datasette Agent](#item-16) ⭐️ 6.0/10
17. [Sarah Drasner: AI Has Changed the Calculus for WebAssembly](#item-17) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Google to Pay $1B and Let Schools Opt Out of AI Search in FTC Settlement](https://www.reuters.com/business/google-pay-1-billion-let-schools-opt-out-ai-mode-ftc-settlement-2026-12-16/) ⭐️ 8.0/10

Google agreed to pay $1 billion and allow schools and parents to opt out of AI Mode in Search, settling a U.S. Federal Trade Commission case announced on December 16, 2026. Schools can now switch to a version of Google Search without AI features, reversing Google's earlier claim that AI and Search were too deeply integrated to separate. The settlement sets a precedent that regulators can force AI features to be separable from core products, with direct consequences for how AI is deployed in K-12 classrooms and for corporate accountability in the AI era. It also affects millions of student accounts and could influence how other tech companies design opt-out mechanisms for AI features. Google had previously argued that AI and Search were too deeply integrated to disable AI features without losing Search access, and earlier reports indicated Google planned to turn off Search, Gemini, and Classroom AI for K-12 students by default in 2027, requiring schools to opt in. The settlement requires Google to let schools switch to a non-AI search version, though the exact implementation timeline and scope of the opt-out remain to be clarified.

hackernews · malshe · Dec 16, 15:54 · [Discussion](https://news.ycombinator.com/item?id=50921426)

**Background**: Google Search has increasingly embedded AI-generated answers and an AI Mode, which raised concerns among parents and educators about students relying on AI-generated content instead of doing their own research. The FTC investigated whether Google's bundling of AI features with Search violated consumer protection rules, particularly for school-managed accounts used by minors. The settlement follows months of reporting that Google was pressuring K-12 schools to accept AI tools or lose access to Google Search entirely.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/16/google-will-let-schools-switch-off-ai-in-search-after-1b-ftc-settlement/">Google will let schools switch off AI in Search after $1B FTC ...</a></li>
<li><a href="https://apnews.com/article/ai-schools-classroom-students-google-7ba4219e505db1c11d672f6eefe7155a">Google will require schools opt into AI tools to keep search ...</a></li>
<li><a href="https://www.nbcnews.com/tech/tech-news/google-ai-search-student-devices-schools-can-disable-features-1b-ftc-s-rcna614970">Google to let schools turn off AI search results in $1B FTC ...</a></li>

</ul>
</details>

**Discussion**: Commenters debated Google's strategic motives, with one arguing that Google is fighting to keep AI in Search because students will otherwise turn to ChatGPT or Claude and see Google as obsolete. Others questioned whether executives face consequences for such large fines, confirmed that their child's school account had Gemini disabled that morning, and one called for banning Chromebooks from American schools.

**Tags**: `#AI regulation`, `#Google`, `#FTC settlement`, `#education technology`, `#privacy`

---

<a id="item-2"></a>
## [Rtings Finds TV Firmware Detecting Its Test Patterns](https://www.youtube.com/watch?v=1Lka-hNXP74) ⭐️ 8.0/10

Rtings discovered that TV firmware contained code referencing its name and detecting its test patterns to alter performance specifically during testing. LG later issued firmware version 43.22.38 on December 1st, which removed the Rtings references from the judder function, though SDR brightness and white balance functions still reference Rtings. This finding raises serious questions about benchmark integrity and consumer trust, as manufacturers appear to have gamed third-party review scores rather than improving real-world performance. It could prompt stricter scrutiny of testing methodologies and disclosure practices across the consumer electronics industry. Rtings decompiled firmware from multiple major brands and found references to its tests in Samsung, TCL, and Hisense sets as well as LG, with the LG G6 OLED apparently recognizing when it was being reviewed. LG's update fixed judder for real-world content, but Rtings plans to retest affected TVs and update its reviews accordingly.

hackernews · zdw · Dec 16, 00:26 · [Discussion](https://news.ycombinator.com/item?id=50912948)

**Background**: Rtings is a well-known independent review site that quantitatively benchmarks TVs and monitors on metrics such as brightness, color accuracy, motion handling, and judder. Benchmark gaming—designing hardware or software to detect and optimize for specific test patterns—has precedent in the smartphone industry, where chipmakers were caught inflating benchmark scores. Firmware is the low-level software embedded in a TV that controls picture processing and other hardware functions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.techpowerup.com/355861/rtings-suspects-some-tv-makers-are-tricking-its-tests">RTINGS Suspects Some TV Makers Are Tricking Its... | TechPowerUp</a></li>
<li><a href="https://www.tomshardware.com/news/oled-burn-in-testing-10-months">Ten-month burn-in testing reveals all OLED monitors and TVs suffer...</a></li>

</ul>
</details>

**Discussion**: Commenters debated whether this constitutes fraud, with some noting manufacturers never explicitly claimed benchmark results and questioning how many metrics have been secretly gamed across industries. Others argued the tests themselves may be flawed, while one commenter offered context that vendors often create dedicated R&D branches to address field-reported issues, so routines named after Rtings are not necessarily malicious.

**Tags**: `#benchmark-gaming`, `#consumer-electronics`, `#firmware`, `#hardware-testing`, `#ethics`

---

<a id="item-3"></a>
## [AI Attack Tools Exploit Technical Debt, Creating Security Asymmetry](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/) ⭐️ 8.0/10

Krebs on Security published an analysis arguing that AI-powered attack tools are rapidly exploiting accumulated technical debt, creating an urgent security asymmetry that defenders are struggling to match. The piece highlights how automated AI attackers can iterate on vulnerabilities using feedback, while defensive responses remain largely manual. This matters because the gap between automated, AI-driven attacks and manual defenses could force organizations to rethink internet exposure, cloud reliance, and third-party trust. Security teams and CISOs will face growing pressure to quantify and remediate technical debt before it becomes an exploitable attack surface. The analysis emphasizes that AI attack tools can autonomously reason about the next vulnerability based on feedback from previous attempts, while defenders still rely on manual firefighting. Community members also noted that closed-source frontier security models limit automated defense research, and that attack volume is easier to quantify than technical debt.

hackernews · notfried · Dec 16, 03:26 · [Discussion](https://news.ycombinator.com/item?id=50914441)

**Background**: Technical debt in cybersecurity refers to accumulated shortcuts, legacy systems, unpatched software, and misconfigurations that create latent vulnerabilities. AI-powered attack tools, such as agentic exploitation frameworks, can scan, reason about, and weaponize these weaknesses at machine speed. The security asymmetry concept describes how AI can benefit attackers more than defenders because offensive iteration is faster and less constrained than defensive change in production environments.

<details><summary>References</summary>
<ul>
<li><a href="https://www.microsoft.com/en-us/security/blog/2026/12/11/beyond-patching-protecting-your-business-against-ai-enabled-attacks-like-artex/">Beyond patching: Protecting your business against AI -enabled attacks ...</a></li>
<li><a href="https://cloudsecurityalliance.org/artifacts/core-collapse-the-mathematics-of-ai-security-asymmetry">The Mathematics of AI Security Asymmetry | CSA</a></li>
<li><a href="https://bloo.io/blog/ai-asymmetry-defender-attacker">The AI Asymmetry Problem: Why Attackers Benefit More Than... | Bloo</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed with the asymmetry thesis, with one practitioner reporting real firefighting incidents caused by such tools. Several questioned whether reducing internet exposure and air-gapping sensitive systems is the only viable long-term strategy, while others asked why automated defense tools and AI-driven technical debt reduction are not emerging as quickly as attacks.

**Tags**: `#security`, `#AI`, `#technical-debt`, `#cybersecurity`, `#vulnerability-management`

---

<a id="item-4"></a>
## [Google Releases Gemini Decision 2 for Fast Multimodal Decisions](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) ⭐️ 8.0/10

Google announced Gemini Decision 2, a new decision-focused model that scores text, images, audio, video, and PDFs in a single prefill pass and returns calibrated probabilities for each option. It succeeds Gemini Decision 1 with faster speeds and higher accuracy across native multimodal and long-context tasks, and it generates zero output tokens. Decision models represent a new category that answers structured questions in one call rather than generating free text, which could cut latency and output-token costs for classification, routing, ranking, and extraction workloads. Google's entry into this space, backed by strong community engagement, signals growing competition around specialized, cost-efficient inference APIs. The model is designed for closed-set decisions and returns calibrated probabilities without text generation, so there are no output-token fees. Community testers reported about 93% accuracy on a coin type and year extraction task, though one noted it cost roughly twice as much as a comparable Gemini model.

hackernews · ravenical · Dec 15, 22:07 · [Discussion](https://news.ycombinator.com/item?id=50911482)

**Background**: Decision models are a new category of AI models that answer a typed question in a single call with a probability for each option, rather than producing a generated text response. The Artificial Analysis Decision Index benchmarks these models across document decisions and extraction, tool calling, knowledge, reasoning, and invariance. Gemini Decision 2 is Google's second-generation model for its Decisions API, succeeding Gemini Decision 1.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/">Gemini Decision 2 : A frontier decision model</a></li>
<li><a href="https://artificialanalysis.ai/evaluations/artificial-analysis-decision-index">Artificial Analysis Decision Index v2.1</a></li>
<li><a href="https://openrouter.ai/google/gemini-decision-2">Gemini Decision 2 - API Pricing & Benchmarks | OpenRouter</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were largely positive, praising better tail latency and quality, with one saying Google is "killing it lately." Others shared real-world tests, including Latin grammar case analysis, pixel-art evolution, and coin identification, while one raised concerns that some competing models may be overfit to benchmarks and underperform on out-of-distribution tasks.

**Tags**: `#AI/ML`, `#Google Gemini`, `#LLM evaluation`, `#multimodal AI`, `#model release`

---

<a id="item-5"></a>
## [Unreviewed Preprint Claims L(1/2) Attack on Elliptic Curve Discrete Logs](https://github.com/kzoacn/math/tree/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026) ⭐️ 8.0/10

An unreviewed preprint by Kaiyi Zhang, posted on GitHub, claims an algorithm that solves the elliptic curve discrete logarithm problem in L[1/2] subexponential time. The paper has not been peer-reviewed, but it was shared by Yu Yu, a former IACR editorial board member, which has lent it some attention. If verified, a subexponential-time algorithm for the elliptic curve discrete logarithm problem would undermine the hardness assumption behind elliptic-curve cryptography, which secures key agreement and digital signatures across much of the internet. Even a theoretical result of this kind could accelerate the push toward post-quantum cryptography and force a reassessment of ECC deployments. The preprint itself states that neither time bound predicts a practical crossover, suggesting it may be a 'galactic algorithm' that is asymptotically superior but unusable at real-world key sizes. The work is unreviewed and has not been independently verified, so its correctness remains an open question.

hackernews · vedanshbhartia · Dec 16, 03:48 · [Discussion](https://news.ycombinator.com/item?id=50914594)

**Background**: Elliptic-curve cryptography (ECC) is a public-key approach based on the algebraic structure of elliptic curves over finite fields, offering smaller keys for equivalent security compared with RSA and other modular-exponentiation systems. Its central hardness assumption is the elliptic curve discrete logarithm problem (ECDLP): given a public base point and its scalar multiple, recovering the scalar is believed to be computationally infeasible. L[1/2] refers to L-notation, a way of expressing subexponential running time as a function of the input size, commonly used to describe the complexity of factoring and discrete-log algorithms.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Elliptic_curve_discrete_logarithm_problem">Elliptic curve discrete logarithm problem</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic - curve cryptography - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were cautiously skeptical, noting the paper is unreviewed and may describe a galactic algorithm with no practical crossover, while one pointed out that sharing by a former IACR editorial board member lends some credence. Others expressed broader unease about the pace of AI-driven cryptographic claims and the shift toward more complex mathematical primitives.

**Tags**: `#cryptography`, `#elliptic-curves`, `#discrete-logarithms`, `#algorithms`, `#research`

---

<a id="item-6"></a>
## [Researcher releases iOS zero-day after Apple silence](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

Security researcher lostfnm publicly released a GitHub repository containing a zero-day exploit dubbed "hotd0g" that allows iOS apps to bypass sandbox restrictions and read or write data belonging to other apps, after Apple reportedly failed to respond to the report. The disclosure highlights growing frustration with Apple's bug bounty and vulnerability response process, and raises concerns that any app on an iPhone could potentially access data from other apps or default apps like Photos and Files without special permissions. According to community analysis, the exploit requires no permissions or entitlements, and neither Lockdown Mode nor disabling Siri or the Shortcuts app mitigates it; it is also unclear whether a malicious app using this technique would be caught by App Store review checks.

hackernews · edent · Dec 15, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50906571)

**Background**: A zero-day is a vulnerability unknown to the vendor, giving attackers or researchers an advantage until a patch is issued. Responsible disclosure norms generally ask researchers to privately notify vendors and allow time for a fix before going public, while bug bounty programs offer recognition or compensation for reported flaws. When vendors are slow to respond, researchers sometimes escalate to public disclosure to pressure for action.

<details><summary>References</summary>
<ul>
<li><a href="https://cyberinsider.com/hotd0g-ios-sandbox-escape-zero-day-exploit/">iOS zero-day lets apps escape sandbox and access private data</a></li>
<li><a href="https://cybernews.com/security/apple-zero-day-vulnerability-ios-apps/">iOS zero-day vulnerability hotd0g lets apps bypass Apple ...</a></li>
<li><a href="https://www.bugcrowd.com/blog/vulnerability-disclosure-policy-what-is-it-why-is-it-important/">Vulnerability Disclosure Policy : What is It & Why is it... | @Bugcrowd</a></li>

</ul>
</details>

**Discussion**: Commenters largely sided with the researcher: a disclosure recipient urged vendors to take reports seriously and communicate, while lostfnm defended not sending follow-ups, arguing Apple has ample resources for its bug bounty program. Others drew historical parallels to the 1983 Berkeley Unix keylogger disclosure and criticized Apple's silence given its scale.

**Tags**: `#security`, `#iOS`, `#zero-day`, `#vulnerability-disclosure`, `#Apple`

---

<a id="item-7"></a>
## [Google Launches Gemini Titanium for Frontier Cyber Defense](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 7.0/10

Google announced Gemini Titanium, a frontier AI model built for cybersecurity tasks including vulnerability discovery, patching, and red teaming, alongside a companion effort called Fairwind Beacon. Google says the model is being used internally and with selected security researchers rather than being broadly released. The release signals that major AI labs are now shipping purpose-built models for defensive security, a domain where model capability can shift the balance between attackers and defenders. It also adds momentum to a broader industry trend of gating powerful cyber-capable models behind vetting processes, which could widen the gap between large enterprises and smaller teams. Google frames the model around end-to-end frontier defense, covering vulnerability discovery, patching, and red teaming, but the announcement offers little concrete technical detail such as benchmarks or model size. Access appears restricted to Google itself and vetted security researchers, and the post does not specify how organizations can apply.

hackernews · acossta · Dec 16, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50921547)

**Background**: Frontier AI models are the most capable systems labs produce, and cybersecurity is one of the domains where their dual-use nature is most acute: the same model that finds a vulnerability can help exploit it. As a result, labs increasingly release cyber-focused models under gated access with application and vetting requirements. Governments are also moving in this direction, with the Five Eyes nations formalizing screening of frontier AI and the EU drafting plans to evaluate frontier models before market entry.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://labs.cloudsecurityalliance.org/research/csa-research-note-five-eyes-frontier-model-scrutiny-20260911/">Five Eyes Nations Formalize Screening of Frontier AI – Lab Space</a></li>
<li><a href="https://breached.company/eu-action-plan-cybersecurity-ai-frontier-testing-2026/">Brussels Moves to Vet Frontier AI Before It... | Breached.Company</a></li>

</ul>
</details>

**Discussion**: Commenters pushed back on the gated-access model, arguing that restricting cyber-capable AI to vetted "trusted customers" leaves ordinary developers and small startups unable to keep up. Several also questioned the policy framing, noting it is odd to treat reverse engineering as more dangerous than penetration testing when decoding malicious scripts quickly is a core defensive need.

**Tags**: `#AI`, `#cybersecurity`, `#Google Gemini`, `#model release`, `#access control`

---

<a id="item-8"></a>
## [Allstate Discloses Near-Continuous AI-Driven Cyberattacks](https://www.allstate.com/serviceupdate) ⭐️ 7.0/10

Allstate publicly disclosed in a regulatory filing that suspicious network activity detected last month stemmed from AI-driven cyberattacks, forcing the insurer to take several applications offline and restrict access to certain systems. The disclosure temporarily disrupted customer service, insurance agent support, and other operations, and Allstate's shares fell about 2% in after-hours trading. This is an unusually direct and transparent disclosure by a major insurer attributing a service disruption to AI-enabled attacks, a level of candor that most companies avoid by citing vague 'system upgrades.' It signals that AI-automated attack tools are now a mainstream corporate risk affecting critical customer-facing infrastructure across the insurance and financial sectors. Allstate said it reversed late fees and reinstated expired policies so customers would not be financially harmed or left unprotected, and pledged to remediate any further losses. The company did not publicly explain how it attributed the activity to AI, a point community members immediately questioned.

hackernews · deroe · Dec 16, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50921788)

**Background**: AI-powered cyberattacks use AI or machine learning algorithms to automate, accelerate, or enhance various phases of an attack, making them more sophisticated, narrowly targeted, and harder to detect than traditional tactics. Allstate is a major U.S. insurer, and its disclosure comes amid growing concern about advanced AI tools being used against large companies and government agencies. Regulatory filings of this kind are closely watched by investors because they can signal material operational and financial risk.

<details><summary>References</summary>
<ul>
<li><a href="https://www.forbes.com/sites/siladityaray/2026/12/16/allstate-reports-suspected-ai-driven-cyberattacks-were-behind-major-service-disruptions/">Allstate Discloses Suspected AI-Driven Cyberattacks Behind ...</a></li>
<li><a href="https://www.barrons.com/articles/allstate-ai-cyberattack-corporate-risk-93628fcf">Allstate Discloses AI-Driven Cyberattacks. Corporate America ...</a></li>
<li><a href="https://www.crowdstrike.com/en-us/cybersecurity-101/cyberattacks/ai-powered-cyberattacks/">Most Common AI-Powered Cyberattacks | CrowdStrike</a></li>

</ul>
</details>

**Discussion**: Commenters largely praised Allstate for transparency, with one noting that all major companies are seeing the same thing and Allstate is simply being more honest than others. Others raised skepticism about how the company determined the attacks were AI-driven, and one cited a Polish cybersecurity expert's claim that attack scale has grown by two orders of magnitude in two months. A separate thread drew a parallel to airline regulations that require carriers to uphold obligations when travel is disrupted.

**Tags**: `#cybersecurity`, `#AI`, `#incident-response`, `#corporate-transparency`, `#hackernews`

---

<a id="item-9"></a>
## [fast.ai Essay: AI Shifts Engineering Focus from Problem Solving to Problem Finding](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 7.0/10

fast.ai published an essay arguing that AI's strength at solving well-defined problems undermines decades of research on problem-solving methodology and shifts the critical human skill toward identifying the right problems. The piece sparked a substantive Hacker News discussion (84 points, 35 comments) where practitioners shared concrete experiences of discovery-heavy workflows. This analysis matters because it reframes how software engineers and consultants should invest their effort: as AI handles more implementation and design, the bottleneck moves to requirements gathering, research, and validating which problems are worth solving. It affects anyone whose work depends on problem-solving methodology, from individual developers to consulting firms. The essay is a conceptual argument rather than a technical breakthrough, and commenters note that AI still needs human guidance to identify the correct problems rather than operating fully autonomously. One practitioner reported that discovery and research now take more effort than design and development, while another cautioned that the issue reflects how people use AI rather than AI's capabilities.

hackernews · eigenBasis · Dec 16, 16:23 · [Discussion](https://news.ycombinator.com/item?id=50921804)

**Background**: fast.ai is a well-known organization focused on making deep learning and AI accessible through courses and research, and its blog often publishes reflective essays on AI's practical impact. The essay builds on the long-standing distinction in engineering and design between problem solving (finding a solution to a defined problem) and problem finding (discovering which problem is worth solving). Large language models (LLMs) have become increasingly capable at coding and analytical tasks, prompting debate about which human skills remain most valuable.

**Discussion**: Commenters largely confirmed the shift toward discovery-heavy work, with one consultant saying research and requirements gathering have ballooned while design and development have shrunk. Others pushed back, arguing that AI still needs human guidance to identify the right problems and that the essay is more an indictment of how people use AI than of AI's capabilities.

**Tags**: `#AI`, `#software-engineering`, `#problem-solving`, `#LLM`, `#productivity`

---

<a id="item-10"></a>
## [Paper Proposes Decoupling Unix Dynamic Linker from libc](https://arxiv.org/abs/2612.23815) ⭐️ 7.0/10

An arXiv paper (2612.23815) proposes decoupling the Unix dynamic linker from the C library, aiming to separate the loader's responsibilities from libc and improve binary portability and static linking. The proposal has sparked technical discussion on Hacker News about prior art, symbol lookup performance, and portable executables. If adopted, this decoupling could make it easier to produce portable executables that run across different Unix-like operating systems and distributions, potentially reducing reliance on containerization or packaging systems like Flatpak. It also touches on static linking and dlopen support, which are long-standing pain points for systems programmers. The paper's timeline only goes back to 1999, which critics note omits Windows NTDLL/Native API as directly analogous prior work on low coupling between loader and higher-level libraries. Discussion also raised that symbol lookup within a single shared library is already fast via gnu_hash, but resolving symbols across all loaded libraries requires a linear scan that could be optimized by encoding library indices.

hackernews · mfrw · Dec 16, 14:01 · [Discussion](https://news.ycombinator.com/item?id=50919789)

**Background**: The Unix dynamic linker (ld.so on Linux) is responsible for loading shared libraries and resolving symbols at runtime, and it is traditionally tightly coupled with the C library (libc). Windows takes a different approach: NTDLL.DLL exports the Native API (Rtl and Ldr functions), and Win32 layers on top of it, separating low-level loader responsibilities from higher-level libraries. Symbol resolution in ELF binaries typically uses hash tables such as gnu_hash to speed up lookups within a library.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Dynamic_linker">Dynamic linker - Wikipedia</a></li>
<li><a href="https://deepwiki.com/ROCm/GOTCHA/6.3-elf-and-symbol-operations">ELF and Symbol Operations | ROCm/GOTCHA | DeepWiki</a></li>

</ul>
</details>

**Discussion**: Commenters broadly found the problem interesting but raised a notable critique that the paper fails to acknowledge NTDLL/Native API as prior art, since Win32 layering over Rtl/Ldr functions is directly analogous. Others suggested practical optimizations like encoding library indices to avoid linear scans during symbol lookup, and noted related work on supporting dlopen from statically built binaries (e.g., ClickHouse for CUDA). Some questioned how much load time is spent on address fixups in large modern applications.

**Tags**: `#dynamic-linker`, `#systems-programming`, `#unix`, `#binary-compatibility`, `#libc`

---

<a id="item-11"></a>
## [Real-time volumetric clouds rendered in the browser with WebGL 2](https://cloud-lab-lovis.vercel.app/) ⭐️ 7.0/10

A developer released Cloud Lab, a browser-based demo that renders volumetric clouds in real time using WebGL 2 shaders, and the project drew 379 points and 74 comments on Hacker News. The source code is publicly available on GitHub under the account lovisdotio. It shows that convincing volumetric cloud rendering, historically limited to offline film production or high-end game engines, can now run in a standard web browser without plugins. This lowers the barrier for web-based games, simulations, and interactive visualizations that need atmospheric effects. The demo relies on WebGL 2 fragment shaders and ray marching through a noise-based density field, a common approach for real-time volumetric clouds. Commenters asked whether the clouds are fully dynamic or hand-picked, and whether the implementation uses the classic Perlin-Worley noise setup, but no technical breakdown has been published yet.

hackernews · Ericuka · Dec 16, 10:14 · [Discussion](https://news.ycombinator.com/item?id=50917360)

**Background**: Volumetric rendering displays a 2D projection of a 3D scalar field, and for clouds this usually means sampling a procedurally generated density field along camera rays. WebGL 2 brought features such as more capable shaders and GPU compute-like workflows to the browser, making real-time ray marching feasible on consumer hardware. Performance techniques like half-resolution rendering, temporal accumulation, and importance sampling are commonly used to keep volumetric passes fast.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Volume_rendering">Volume rendering - Wikipedia</a></li>
<li><a href="https://www.daydreamsoft.com/blog/real-time-ray-marching-for-volumetric-worlds-and-next-gen-visual-effects">Real - time ray marching is reshaping volumetric rendering by...</a></li>
<li><a href="https://game-developers.org/volumetric-lighting-explained">Volumetric Lighting Explained: The Complete Developer's guide</a></li>

</ul>
</details>

**Discussion**: Reaction was largely positive, with one commenter calling it very impressive and asking for a technical breakdown of the noise and simulation approach. A paraglider pilot offered domain-expert critique that the cloud physics are non-existent, missing thermals, dew-point condensation, downwind decay, and vortices, while another user flagged off-topic bot spam in the thread.

**Tags**: `#WebGL`, `#graphics`, `#volumetric-rendering`, `#real-time`, `#shaders`

---

<a id="item-12"></a>
## [Apple and Micron Partner on US-Made LPDDR5X Modem Memory](https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/) ⭐️ 6.0/10

Apple and Micron announced an expanded partnership to manufacture LPDDR5X memory for cellular modems in the United States, with production expected to begin in 2028 and continue beyond 2030. Micron will build the memory on its 1α (1-alpha) process technology, which the companies describe as the first US production of LPDDR5X and the most advanced low-power DRAM ever made domestically. The deal is a symbolic step toward rebuilding a domestic US semiconductor supply chain for memory, a segment where American manufacturing has been largely absent. However, because it covers only modem memory rather than the main system memory used across Apple's devices, its practical impact on supply-chain dependence is limited. Production is slated to start in 2028 and run past 2030, and the announcement specifies only cellular modem memory, not the LPDDR used for application processors. By 2028, Apple devices may already be moving toward newer memory generations such as LPDDR6, raising questions about how long the commitment remains relevant.

hackernews · frizlab · Dec 16, 14:29 · [Discussion](https://news.ycombinator.com/item?id=50920167)

**Background**: LPDDR (Low-Power Double Data Rate) is a type of SDRAM designed for lower power consumption, widely used in smartphones, tablets, and laptops where battery life matters; LPDDR5X is a newer, faster variant of the LPDDR5 standard. Cellular modems rely on baseband processors, which typically use their own dedicated RAM and firmware to handle radio communications. The US has been pushing to onshore semiconductor manufacturing through incentives, but memory production—dominated by Asian suppliers—remains a notable gap in the domestic ecosystem.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/LPDDR">LPDDR - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Baseband_processor">Baseband processor - Wikipedia</a></li>
<li><a href="https://www.investopedia.com/semiconductors-supply-chain-7367716">Understanding the Semiconductor Supply Chain and Its Importance</a></li>

</ul>
</details>

**Discussion**: Commenters were largely skeptical, arguing that Apple is taking credit for Micron's investment and that calling a modem-only deal an "end-to-end silicon supply chain in America" is an absurd overstatement. Others welcomed the move toward localized supply chains as a national-security priority, though some questioned the 2028 timeline, noting Micron's current LPDDR5X status and the likelihood Apple will have moved to LPDDR6 by then.

**Tags**: `#semiconductors`, `#supply-chain`, `#apple`, `#micron`, `#manufacturing`

---

<a id="item-13"></a>
## [Opensky: Open-source attempt to replicate OpenAI Skydive](https://github.com/saadkamal/opensky) ⭐️ 6.0/10

A new open-source project called Opensky has appeared on GitHub, aiming to replicate OpenAI's Skydive real-time multimodal voice and vision capabilities. The repository drew rapid community attention, accumulating 356 commits in roughly two days from multiple contributors. It signals how quickly the open-source community can now assemble a plausible competitor to a proprietary real-time multimodal product, which matters for developers who want local, provider-independent voice and vision interfaces. Whether it can actually match Skydive's streaming performance remains an open question. Critics note that the pipeline processes transcription and subsequent steps sequentially rather than consuming continuous audio and video streams, and that the demo video is sped up (33 seconds shown versus 73 seconds reported in the docs) with AI voice dubbed in later. The project also lacks local inference, a key demand from accessibility-focused users.

hackernews · alfanick · Dec 16, 15:19 · [Discussion](https://news.ycombinator.com/item?id=50920909)

**Background**: OpenAI's Skydive lets ChatGPT see and operate a Mac in real time, accepting typed or voice instructions while the user guides it as it works. Opensky is an independent open-source effort to reproduce that kind of real-time voice-and-vision computer interaction using publicly available models and tooling.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive - OpenAI</a></li>
<li><a href="https://techcrunch.com/2026/12/14/openais-skydive-offers-high-speed-voice-controlled-computer-use/">OpenAI's Skydive offers high-speed voice-controlled computer ...</a></li>

</ul>
</details>

**Discussion**: Commenters were impressed by the pace of development—356 non-trivial commits in two days from multiple people—and grateful for open-source alternatives, but several raised concerns about sped-up demos, sequential processing latency, and the absence of local inference. One accessibility-focused user said they would not rely on OpenAI or other providers and consider local inference essential.

**Tags**: `#open-source`, `#AI`, `#multimodal`, `#speech-recognition`, `#OpenAI-alternative`

---

<a id="item-14"></a>
## [Ubiquiti Launches UniFi Remote Hardware KVM](https://blog.ui.com/article/introducing-unifi-remote) ⭐️ 6.0/10

Ubiquiti announced UniFi Remote, a hardware KVM-over-IP device that lets administrators control machines remotely from a web interface, including at the BIOS level. The announcement drew 217 points and 86 comments on Hacker News, with discussion centering on pricing, vendor lock-in, and open-source alternatives. The product extends Ubiquiti's UniFi ecosystem into out-of-band remote management, a niche currently served by enterprise iDRAC/iLO and open-source projects like JetKVM and PiKVM. Its success depends on whether users value centralized UniFi integration enough to accept higher prices and deeper dependence on a single vendor. Hardware KVM-over-IP devices provide keyboard, video, and mouse control over a network even when the target machine is powered off or its OS is unresponsive, which is why they are used for BIOS-level troubleshooting. Community members noted that UniFi Remote's pricing is steep compared with open-source options such as JetKVM Mini and ESPKVM, and that it grants root-level access to machines through a Ubiquiti account.

hackernews · reimertz · Dec 16, 12:02 · [Discussion](https://news.ycombinator.com/item?id=50918356)

**Background**: KVM over IP (also called IP KVM or remote KVM) lets an administrator control a computer's keyboard, display, and mouse over a network, working even if the operating system is unresponsive or not yet installed. Ubiquiti's UniFi line is known for tightly integrated networking, Wi-Fi, and security hardware managed through a central UniFi Site Manager, and UniFi Remote brings that same centralized approach to remote machine management. Open-source alternatives such as JetKVM, PiKVM, and ESPKVM offer similar browser-based control at lower cost, though without UniFi's unified management.

<details><summary>References</summary>
<ul>
<li><a href="https://www.intel.com/content/www/us/en/learn/what-is-kvm-over-ip.html">What Is KVM Over IP? – Intel</a></li>
<li><a href="https://tinypilotkvm.com/pages/guide-to-kvm-over-ip">KVM over IP Guide: How IP KVM Works and How to Choose - TinyPilot</a></li>
<li><a href="https://help.ui.com/hc/en-us/articles/115012240067-Enabling-UniFi-Remote-Management">Enabling UniFi Remote Management - Ubiquiti Help Center</a></li>

</ul>
</details>

**Discussion**: Commenters were split: some praised the polish and UniFi integration, while others questioned the steep price and the risk of giving a Ubiquiti account root access to every machine. Several pointed to cheaper open-source options like JetKVM Mini and ESPKVM, and one commenter struggled to identify the target audience beyond Apple Mac Studio users without iDRAC/iLO.

**Tags**: `#hardware`, `#kvm`, `#ubiquiti`, `#remote-management`, `#open-source`

---

<a id="item-15"></a>
## [Superheat's $799/month water heater runs AI on two RTX 4090s](https://www.techspot.com/news/114988-799-month-water-heater-uses-two-rtx-4090s.html) ⭐️ 6.0/10

Superheat has unveiled a prototype I2C water heater that houses two Nvidia RTX 4090 GPUs and a 50-gallon tank, heating water up to 60 °C while running AI inference workloads. Subscribers pay $799 per month, and the company estimates that renting out the GPUs through its software platform could earn users up to $600 per month, bringing the effective cost down to $199. The product tests whether waste heat from AI compute can be productively reused for household heating, a concept that could reshape how distributed GPU capacity and residential energy are paired. It also highlights the growing tension between GPU-as-a-Service rental economics and the real cost of owning depreciating AI hardware. The heater is a prototype expected to be shown ahead of CES 2027, and Superheat's pricing, efficiency claims, and $600/month earnings estimate remain unverified. The $799 monthly fee is offset only if the GPUs are actually rented out, meaning the homeowner bears the utilization risk.

hackernews · speckx · Dec 16, 16:24 · [Discussion](https://news.ycombinator.com/item?id=50921838)

**Background**: Waste-heat reuse from computing hardware is an established idea: crypto miners have long used GPU rigs to heat homes and pools, and data centers increasingly explore heat recovery for district heating. GPU-as-a-Service models let owners rent out compute capacity, but GPU hardware depreciates quickly and inference demand is variable, making fixed residential installations a risky bet. Superheat's concept combines both trends by embedding rentable AI accelerators inside a household appliance.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/superheat-touts-prototype-ai-server-that-creates-home-hot-water-by-generating-inference-tokens-with-two-rtx-4090s-subscribers-pay-usd799-monthly-fee-offset-by-selling-tokens-through-companys-software-platform">Superheat touts prototype AI server that creates home hot ...</a></li>
<li><a href="https://www.techspot.com/news/114988-799-month-water-heater-uses-two-rtx-4090s.html">This $799-a-month water heater uses two RTX 4090s to heat ...</a></li>
<li><a href="https://www.gadgetreview.com/this-15000-water-heater-uses-nvidia-gpus-to-run-ai-and-heat-your-shower">This $15,000 Water Heater Uses Nvidia GPUs to Run AI and Heat ...</a></li>

</ul>
</details>

**Discussion**: Commenters largely rejected the economics, noting that $799/month (or even the $199 effective rate) far exceeds the cost of buying a top-tier heat pump water heater or several conventional electric units, and that the $600 earnings are an offset rather than profit. Others found the underlying idea worthwhile, citing a grandfather's RTX 1070 mining rigs used for winter heating and NYC bathhouses that heat pools with miners, while lamenting the waste of paying for cooling in one place and heating in another.

**Tags**: `#GPU-compute`, `#waste-heat-reuse`, `#AI-hardware`, `#energy-efficiency`, `#product-economics`

---

<a id="item-16"></a>
## [Fly Sprites 2.0 powers sandboxed code execution for Datasette Agent](https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/) ⭐️ 6.0/10

Simon Willison released the datasette-agent-sandbox-sprites plugin (version 0.1a0) alongside a demo video for Advent Day 15, showing Datasette Agent executing code inside Fly.io's newly launched Sprites 2.0 sandbox. The plugin is the first backend for a planned general datasette-agent-sandbox abstraction. Sandboxed code execution lets AI agents handle tasks that SQL alone cannot express, such as importing arbitrary data and running data cleanup operations, while keeping untrusted code isolated from the host. This plugin gives Datasette Agent users a practical, hardware-isolated execution path and establishes a pluggable sandbox interface that other backends can implement. Sprites are persistent, hardware-isolated Linux microVMs billed by the second and free when idle, with checkpoint and restore for the whole environment. The plugin is an early alpha (0.1a0), and Willison notes that Fly.io has sponsored his work in the past but that this video was not compensated.

rss · Simon Willison · Dec 15, 23:54

**Background**: Datasette is an open-source tool for exploring and publishing data, and Datasette Agent extends it with an AI agent that can query and manipulate datasets. Fly.io's Sprites product provides disposable or persistent Linux computers designed for AI agents and untrusted code, and Sprites 2.0 is an upgraded version of that sandboxing service. Sandboxed code execution is a common pattern in agent systems because it lets the model write and run code adaptively rather than relying on pre-built tools for every task.

<details><summary>References</summary>
<ul>
<li><a href="https://fly.io/sprites/">Sprites by Fly.io | Linux computers for agents</a></li>
<li><a href="https://docs.fly.io/sprites">Sprites Overview - Fly.io</a></li>
<li><a href="https://simonwillison.net/2026/Dec/15/datasette-agent-sandbox-sprites/">Release: datasette-agent-sandbox-sprites 0.1a0</a></li>

</ul>
</details>

**Tags**: `#sandboxing`, `#datasette`, `#fly-io`, `#ai-agents`, `#code-execution`

---

<a id="item-17"></a>
## [Sarah Drasner: AI Has Changed the Calculus for WebAssembly](https://simonwillison.net/2026/Dec/14/sarah-drasner/) ⭐️ 6.0/10

In a blog post titled "Recalculating How We Use WebAssembly," Sarah Drasner argues that AI now absorbs much of the toolchain and FFI/binding friction that previously kept teams from targeting WASM, while simultaneously creating a large new demand for fast, portable sandboxes. She contends that teams no longer need a Google-sized platform team to justify WASM, and that anyone building plugin systems, edge compute, multi-client shared logic, or sandboxes for agent-generated code should take a fresh look. The argument reframes WebAssembly's adoption barrier as an economic and tooling problem rather than a technical one, suggesting that AI-assisted development could unlock WASM for a much broader set of teams. It also positions WASM as a natural isolation layer for the growing volume of AI agent-generated code, a concern that containers and microVMs handle less efficiently. Drasner's claim is a qualitative argument rather than a benchmarked result, and it rests on the premise that AI tooling can reliably handle WASM toolchains and FFI bindings. The post is a short opinion piece with no accompanying data, and it targets specific use cases: plugin systems, edge compute, multi-client shared logic, and agent-code sandboxes.

rss · Simon Willison · Dec 14, 23:01

**Background**: WebAssembly (WASM) is a portable binary instruction format originally designed to run near-native code in browsers, and it is increasingly used outside the browser for serverless and edge functions, plugin systems, and sandboxed execution. Historically, teams were deterred by the complexity of compiling languages to WASM and by FFI/binding work needed to interoperate with host environments, which often required dedicated platform engineering resources. WASI, the system interface standard for WASM outside the browser, remains less mature than container runtimes, so WASM is generally positioned as a complement to containers rather than a replacement.

<details><summary>References</summary>
<ul>
<li><a href="https://sarah.dev/blog/recalculating-how-we-use-webassembly/">Recalculating How We Use WebAssembly - sarah.dev</a></li>
<li><a href="https://thenewstack.io/webassembly-sandboxing-ai-agents/">WebAssembly could solve AI agents' most dangerous security ...</a></li>
<li><a href="https://codeoxi.com/blog/webassembly-beyond-the-browser">WebAssembly in 2026: Wasm Beyond the Browser Guide — CodeOxi</a></li>

</ul>
</details>

**Tags**: `#webassembly`, `#sandboxing`, `#ai-agents`, `#edge-compute`, `#plugin-systems`

---