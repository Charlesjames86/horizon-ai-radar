---
layout: default
title: "Horizon Summary: 2026-12-09 (EN)"
date: 2026-12-09
lang: en
---

> From 25 items, 23 important content pieces were selected

---

1. [HashiCorp Discloses Unauthorized Access to HCP Terraform CI Systems](#item-1) ⭐️ 9.0/10
2. [Theta: A Variational Autoencoder Trained on Neural Network Weights](#item-2) ⭐️ 8.0/10
3. [Backblaze tracking pixel leaked user file names to LinkedIn](#item-3) ⭐️ 8.0/10
4. [UK AISI finds Kimi K3.1 Pro matches Claude Mythos 5 on cyber ranges](#item-4) ⭐️ 8.0/10
5. [France bill would jail Monero and crypto-mixer users for five years](#item-5) ⭐️ 8.0/10
6. [Earshot: On-Device Speech-to-Text in the Browser via 4-bit Quantized ONNX](#item-6) ⭐️ 8.0/10
7. [Blog argues NSA should not pick new internet cryptographic locks](#item-7) ⭐️ 7.0/10
8. [Olo: A New BeOS-Inspired Linux Desktop Environment](#item-8) ⭐️ 7.0/10
9. [Oakland Classroom Air Purifiers Linked to Reduced Student Absences](#item-9) ⭐️ 7.0/10
10. [Elm Blog Post Argues Type Systems Provide 'Proofs for Free'](#item-10) ⭐️ 7.0/10
11. [Anthropic CEO Dario Amodei Allegedly Approved Pirated Books for AI Training](#item-11) ⭐️ 7.0/10
12. [Quantum attack on ECC could break crypto within block times, paper claims](#item-12) ⭐️ 7.0/10
13. [Asterisk Essay Explores 'Main Character' and NPC Thinking in Modern Life](#item-13) ⭐️ 7.0/10
14. [dbshare.town publishes SQLite databases via AT Protocol and Bluesky](#item-14) ⭐️ 7.0/10
15. [Anthropic bans using Claude for novel cryptanalysis](#item-15) ⭐️ 7.0/10
16. [Claude Code v2.1.340 adds enterprise admin controls and Vertex AI sign-in](#item-16) ⭐️ 6.0/10
17. [Zed's GPUI Rust UI framework moves to its own repository](#item-17) ⭐️ 6.0/10
18. [LibreOffice downloads and donations surge amid European unease with US tech](#item-18) ⭐️ 6.0/10
19. [SwiftCrossUI: Cross-Platform Swift UI Framework Gains Attention](#item-19) ⭐️ 6.0/10
20. [Ask HN: Best Resources for Writing Well in the AI Era](#item-20) ⭐️ 6.0/10
21. [Datasette 1.0a48 adds autocomplete filter form and web-based trusted queries](#item-21) ⭐️ 6.0/10
22. [Datasette 1.0 Alpha JSON API Walkthrough with Scoped API Keys](#item-22) ⭐️ 6.0/10
23. [Simon Willison demos LLM CLI reasoning and OpenAI endpoint features](#item-23) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [HashiCorp Discloses Unauthorized Access to HCP Terraform CI Systems](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844) ⭐️ 9.0/10

HashiCorp disclosed on December 9, 2026, that it identified unauthorized access within its HCP Terraform environment (formerly Terraform Cloud) and suspended the service to contain the activity. The company also restricted new software releases after detecting potentially malicious activity in its continuous integration systems on December 5, 2026. HCP Terraform is a widely used infrastructure-as-code platform, so a breach could have unpredictable downstream consequences for many organizations' cloud infrastructure. The incident has already prompted some customers to urgently migrate to alternatives like Spacelift and AWS Secrets Manager, raising broader questions about vendor trust and cloud security. HashiCorp has urged users to temporarily avoid automated upgrades of Terraform, providers, and other software until the investigation is complete and potentially affected signing credentials have been rotated. Self-managed Vault and Terraform are reportedly not affected, and no malicious release has been found yet.

hackernews · jbrunclik · Dec 9, 17:01 · [Discussion](https://news.ycombinator.com/item?id=50825254)

**Background**: HCP Terraform (formerly Terraform Cloud) is HashiCorp's hosted service for provisioning infrastructure using Terraform, offering shared state, access controls, and policy controls. Terraform is a popular infrastructure-as-code tool that lets teams define and manage cloud resources declaratively. The incident involves unauthorized access to CI systems that build and sign software releases, raising supply-chain concerns.

<details><summary>References</summary>
<ul>
<li><a href="https://breachnews.com/cyber-attacks/hashicorp-hcp-terraform-unauthorized-access/">HashiCorp Suspends HCP Terraform After Unauthorized Access</a></li>
<li><a href="https://thehackernews.com/2026/12/hashicorp-urges-users-to-pause.html">HashiCorp Urges Users to Pause Automated Terraform and Vault...</a></li>
<li><a href="https://developer.hashicorp.com/terraform/cloud-docs">What is HCP Terraform? - HashiCorp Developer</a></li>

</ul>
</details>

**Discussion**: Community reaction is strongly negative, with multiple customers reporting they are urgently migrating off Terraform Cloud and Vault due to poor communication and handling of the incident. Some commenters feel vindicated in preferring self-hosted solutions, while others ask for clarity on whether secrets stored as Terraform variables or OIDC trust connections are at risk.

**Tags**: `#security`, `#terraform`, `#hashicorp`, `#cloud`, `#incident`

---

<a id="item-2"></a>
## [Theta: A Variational Autoencoder Trained on Neural Network Weights](https://weightspacelabs.ai/theta/) ⭐️ 8.0/10

Weight Space Labs released Theta, a variational autoencoder (VAE) trained directly on neural network weights, aiming to generate functional networks by sampling from a latent space of weights. If successful, this approach could enable faster neural network training by optimizing in a compressed latent weight space rather than training from scratch, potentially impacting how models are developed and deployed. Theta currently achieves only 0.5x compression and imperfect decompression, and has not been tested on models larger than 3B parameters, raising questions about scalability and practical utility.

hackernews · goatley · Dec 9, 14:59 · [Discussion](https://news.ycombinator.com/item?id=50823377)

**Background**: A variational autoencoder is a generative model that learns a probabilistic latent space by encoding inputs into distributions and decoding samples back to the original space. Weight space refers to the high-dimensional parameter space of neural networks, where each point represents a complete set of weights. Theta applies this idea to weights themselves, learning a latent representation of neural networks that can be sampled to produce new networks.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Variational_autoencoder">Variational autoencoder</a></li>
<li><a href="https://en.wikipedia.org/wiki/Foundation_model">Foundation model - Wikipedia</a></li>
<li><a href="https://www.emergentmind.com/topics/weight-space-understanding-wsu">Weight Space Understanding (WSU)</a></li>

</ul>
</details>

**Discussion**: Commenters questioned the 'foundation model' label, noting that a VAE is not typically considered a foundation model, and raised concerns about scalability beyond 3B parameters. Some expressed optimism about the potential for faster training if scaling laws emerge, while others were skeptical about the practical impact given current limitations.

**Tags**: `#neural networks`, `#weight space`, `#variational autoencoder`, `#foundation models`, `#AI research`

---

<a id="item-3"></a>
## [Backblaze tracking pixel leaked user file names to LinkedIn](https://arstechnica.com/information-technology/2026/12/backblaze-customer-found-a-tracking-pixel-that-sent-user-file-names-to-linkedin/) ⭐️ 8.0/10

A Backblaze customer discovered that a tracking pixel on Backblaze's website was sending user file names to LinkedIn, according to an Ars Technica report. The incident raises concerns about data exfiltration through third-party scripts and Backblaze's response. This incident highlights the privacy risks of third-party tracking scripts, which can inadvertently leak sensitive user data to external platforms. It affects Backblaze users and raises broader questions about transparency and accountability in how companies handle customer information. The tracking pixel, typically a 1x1 transparent image, silently sends requests to a third-party server when a page loads. In this case, it transmitted file names to LinkedIn, and Backblaze reportedly directed the customer to a Reddit thread for updates, raising doubts about a formal post-incident report.

hackernews · mikestew · Dec 9, 21:12 · [Discussion](https://news.ycombinator.com/item?id=50828924)

**Background**: A tracking pixel is a tiny, invisible image embedded in websites or emails that collects user behavior data for analytics and marketing. Backblaze is a cloud storage and backup service, and third-party tracking scripts are common but can pose privacy risks if they capture more data than intended.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cookiebot.com/en/pixel-tracking/">What Is Pixel Tracking? Definition & How It Works</a></li>
<li><a href="https://www.backblaze.com/">High-Performance Cloud Storage for AI Workloads | Backblaze</a></li>
<li><a href="https://almanac.httparchive.org/en/2024/privacy">Privacy | 2024 | The Web Almanac by HTTP Archive</a></li>

</ul>
</details>

**Discussion**: Commenters expressed alarm, with some recommending using Backblaze as 'dumb storage' via restic to avoid such issues. Others criticized Backblaze's opaque response, questioning the lack of a proper incident report and the benefits of sharing personal information.

**Tags**: `#privacy`, `#security`, `#tracking`, `#Backblaze`, `#data-leak`

---

<a id="item-4"></a>
## [UK AISI finds Kimi K3.1 Pro matches Claude Mythos 5 on cyber ranges](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges) ⭐️ 8.0/10

The UK AI Safety Institute (AISI) published a blog post reporting that Kimi K3.1 Pro, an open-weight model from Moonshot AI, performs comparably to Anthropic's Claude Mythos 5 on its newly developed cybersecurity evaluation ranges. The comparison was conducted on internal cyber ranges that simulate real-world enterprise intrusions, marking a notable public benchmark of a Chinese open model against a frontier proprietary model. This is significant because a reputable national AI safety institute is publicly benchmarking an open-weight Chinese model against a frontier Anthropic model on offensive/defensive cyber tasks, highlighting both the rapid closing of capability gaps and the dual-use risks of AI in cybersecurity. It also adds a credible, closed internal evaluation to a landscape dominated by open benchmarks, which could influence how governments and enterprises assess AI cyber threats. The evaluation used AISI's proprietary cyber ranges, such as 'The Last Ones' (32 steps, four subnets, roughly twenty hosts, estimated 20 hours for a human), which model enterprise intrusions; Kimi K3.1 Pro is described as an open-weight, natively multimodal agentic model post-trained from Kimi K3 with large-scale reinforcement learning. Claude Mythos 5 is the same model as Claude Fable 5, offered to organizations verified through Anthropic's Cyber Verification Program for defensive cybersecurity work.

hackernews · giuliomagnifico · Dec 9, 18:24 · [Discussion](https://news.ycombinator.com/item?id=50826435)

**Background**: The UK AI Safety Institute (AISI) regularly tests the cyber capabilities of frontier AI models using cyber ranges—controlled, simulated networks that mimic real-world systems—to assess risks such as automated intrusion and social engineering. Kimi K3.1 Pro is an open-weight model from Moonshot AI, while Claude Mythos 5 is a restricted Anthropic model available to vetted organizations for defensive cybersecurity. Benchmarks like these aim to measure how well AI models can perform offensive and defensive cyber tasks, informing policy and safety discussions.

<details><summary>References</summary>
<ul>
<li><a href="https://openrouter.ai/anthropic/claude-mythos-5">Claude Mythos 5 - API Pricing & Providers | OpenRouter</a></li>
<li><a href="https://huggingface.co/moonshotai/Kimi-K3.1-Pro">moonshotai/Kimi-K3.1-Pro · Hugging Face</a></li>

</ul>
</details>

**Discussion**: Commenters expressed both concern and skepticism: one compared the situation to nuclear weapons, warning that a swarm of models could paralyze average companies, while another questioned the validity of LLM benchmarks and noted interest in closed internal evaluations from reputable sources. Others discussed hardware-accelerated inference (e.g., Cerebras at ~1500 tokens/s) as a potential defensive advantage, and some speculated that Kimi K3.1 Pro might be a Claude distillation, with mixed experiences on context handling.

**Tags**: `#AI safety`, `#LLM benchmarks`, `#cybersecurity`, `#model evaluation`, `#Kimi`

---

<a id="item-5"></a>
## [France bill would jail Monero and crypto-mixer users for five years](https://www.msn.com/en-us/money/general/france-bill-would-jail-monero-and-crypto-mixer-users-for-five-years/ar-AA2jdC1s) ⭐️ 8.0/10

A new French bill proposes five-year prison terms for users of Monero and cryptocurrency mixers, sparking debate over privacy and regulatory consistency. This bill could set a precedent for criminalizing privacy-enhancing technologies in Europe, affecting civil liberties and the broader cryptocurrency ecosystem. The bill notably excludes Zcash, another privacy-focused cryptocurrency, which some suggest is due to its selective disclosure feature; critics argue it targets data minimization rather than addressing root causes of crypto crime.

hackernews · privacyishuman · Dec 9, 18:48 · [Discussion](https://news.ycombinator.com/item?id=50826852)

**Background**: Monero is a privacy-oriented cryptocurrency that uses ring signatures and stealth addresses to obscure transaction details, making it difficult to trace. Crypto mixers, also known as tumblers, combine and redistribute multiple users' funds to further obscure the trail. France has seen a rise in crypto-related robberies, often facilitated by data breaches from centralized exchanges.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Monero">Monero - Wikipedia</a></li>
<li><a href="https://www.investopedia.com/terms/m/monero.asp">What Is Monero? Privacy Features and How This Cryptocurrency ...</a></li>

</ul>
</details>

**Discussion**: Commenters debated the effectiveness of the bill, with some arguing that data minimization through privacy coins prevents attacks, while others noted that money mule laws already cover such activities. The exclusion of Zcash was highlighted as inconsistent, and skepticism was expressed about the bill's approach to privacy.

**Tags**: `#privacy`, `#cryptocurrency`, `#regulation`, `#monero`, `#civil-liberties`

---

<a id="item-6"></a>
## [Earshot: On-Device Speech-to-Text in the Browser via 4-bit Quantized ONNX](https://simonwillison.net/2026/Dec/8/earshot/) ⭐️ 8.0/10

Robert Wittams ported Cohere Transcribe 2 Nano to ONNX and quantized it to 4 bits, shrinking the model from 933MB to about 290MB. This enabled real-time speech-to-text transcription entirely in the browser via WebAssembly, as demonstrated on Hugging Face Spaces and even running on Mobile Safari on an iPhone. This demonstrates practical, private on-device speech-to-text that requires no server, keeping audio data local and enabling real-time transcription on everyday devices including mobile phones. It highlights how model quantization and WebAssembly can bring capable AI models to the browser, broadening access and improving privacy for end users. The model was quantized to 4 bits, achieving roughly a 3x size reduction from 933MB to ~290MB, which makes it feasible to load and run in WebAssembly within browser memory constraints. The demo runs real-time transcription in Mobile Safari on an iPhone, showing that the approach works on mobile hardware, though performance may vary by device.

rss · Simon Willison · Dec 8, 22:38

**Background**: ONNX is an open format for representing machine learning models, allowing them to be exported from training frameworks and run on various runtimes and hardware. Quantization reduces the precision of model weights (e.g., to 4-bit integers), dramatically shrinking model size and speeding up inference with minimal accuracy loss. WebAssembly (WASM) is a binary instruction format that enables near-native performance in web browsers, making it possible to run complex computations like ML inference directly on the client side without plugins.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Open_Neural_Network_Exchange">Open Neural Network Exchange - Wikipedia</a></li>
<li><a href="https://www.emergentmind.com/topics/4-bit-model-quantization">4 - Bit Model Quantization</a></li>
<li><a href="https://reintech.io/blog/webassembly-machine-learning-running-ml-models-browser">WebAssembly for Machine Learning: Run ML Models in Browser ...</a></li>

</ul>
</details>

**Tags**: `#speech-to-text`, `#on-device-ml`, `#model-quantization`, `#onnx`, `#webassembly`

---

<a id="item-7"></a>
## [Blog argues NSA should not pick new internet cryptographic locks](https://soghoian.net/blog/internet-needs-new-locks/) ⭐️ 7.0/10

A blog post by soghoian.net argues that the internet needs new cryptographic locks and that the NSA should not be trusted to select them, sparking a Hacker News discussion with 171 comments on post-quantum cryptography standards and practical adoption. The debate highlights growing tension over trust in standards bodies as NIST's post-quantum algorithms (ML-KEM, ML-DSA, SLH-DSA) move toward deployment, affecting anyone relying on TLS, messaging apps, and cryptocurrency wallets. Commenters raised technical points such as using Bitcoin's secp256k1 as a canary for cryptographic breaks, Falcon's throughput advantages in benchmarks, and the theoretical option of information-theoretic security via large one-time pads, while noting that mainstream tools like Let's Encrypt do not yet offer post-quantum options.

hackernews · charlieok · Dec 9, 18:16 · [Discussion](https://news.ycombinator.com/item?id=50826306)

**Background**: Post-quantum cryptography refers to algorithms designed to resist attacks from future quantum computers. NIST has standardized several such algorithms (ML-KEM for key encapsulation, ML-DSA and SLH-DSA for signatures) after a multi-year international process, but the NSA has historically participated in standards development, raising concerns about potential backdoors or influence. The blog's argument echoes debates over trust in government agencies following revelations about past NSA interference in cryptographic standards.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC - NIST Computer Security ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/NSA_Cryptography">NSA cryptography - Wikipedia</a></li>
<li><a href="https://postquantum.com/post-quantum/post-quantum-pqc-challenges/">Post-Quantum Cryptography PQC Challenges</a></li>

</ul>
</details>

**Discussion**: Commenters were divided: some questioned the author's independence and argued that academic consensus supports NIST's picks, while others proposed hybrid schemes like ML-DSA + secp256k1 and pointed to Falcon's benchmark lead; a practical concern was raised that Let's Encrypt does not yet offer post-quantum encryption.

**Tags**: `#post-quantum-cryptography`, `#security`, `#NSA`, `#standards`, `#privacy`

---

<a id="item-8"></a>
## [Olo: A New BeOS-Inspired Linux Desktop Environment](https://olo-desktop.com/) ⭐️ 7.0/10

Olo is a newly announced Linux desktop environment that draws inspiration from BeOS, featuring a distinctive user interface and automatically switching dark mode screenshots that have caught the attention of the Hacker News community. This project adds to the diversity of Linux desktop environments and sparks nostalgia for 1990s UI design, while also raising discussions about the sustainability and long-term support of AI-assisted ('vibecoded') open-source projects. The project's website features marketing copy that some commenters found confusing, possibly generated by AI, and the desktop environment's long-term maintenance remains uncertain as it appears to be a niche, possibly AI-assisted effort.

hackernews · akka47 · Dec 9, 21:29 · [Discussion](https://news.ycombinator.com/item?id=50829167)

**Background**: BeOS was a discontinued operating system developed by Be Inc. in the 1990s, known for its multitasking and graphical user interface. Haiku is an open-source continuation of BeOS that aims for binary compatibility. Linux desktop environments like GNOME and KDE provide the graphical interface for Linux distributions, and new projects like Olo seek to offer alternative user experiences.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Be_Operating_System">Be Operating System</a></li>
<li><a href="https://en.wikipedia.org/wiki/Haiku_OS">Haiku OS</a></li>
<li><a href="https://en.wikipedia.org/wiki/Linux_desktop_environment">Linux desktop environment</a></li>

</ul>
</details>

**Discussion**: Commenters praised the visual design and nostalgia for 1990s UI, but criticized the confusing marketing copy and raised concerns about long-term support for AI-assisted projects. Some also mentioned alternative projects like Aizome/Sekka and the Haiku OS, highlighting a vibrant niche community.

**Tags**: `#linux`, `#desktop-environment`, `#beos`, `#haiku`, `#open-source`

---

<a id="item-9"></a>
## [Oakland Classroom Air Purifiers Linked to Reduced Student Absences](https://oaklandside.org/2026/12/04/after-oakland-installed-classroom-air-purifiers-kids-missed-less-school/) ⭐️ 7.0/10

A report from Oaklandside highlights that Oakland schools which installed classroom air purifiers saw reduced student absences, prompting discussion on Hacker News about air quality, ventilation, and immune development. This real-world evidence suggests that a relatively simple and scalable intervention—classroom air purification—can measurably improve attendance, which is linked to academic outcomes and public health. It could influence school districts and policymakers to invest in indoor air quality improvements. The discussion noted that the purifiers used were from Protect/ED, and commenters were surprised that small units with limited CFM could have such an impact, suggesting schools may be dirtier than assumed. Others raised concerns about reduced immune system development from less exposure to pathogens, and about CO2 and oxygen levels in poorly ventilated classrooms.

hackernews · ceejayoz · Dec 9, 21:16 · [Discussion](https://news.ycombinator.com/item?id=50828982)

**Background**: Indoor air quality in schools is a known factor in student health and performance, with ventilation reducing pollutants like CO2 and particulate matter. Air purifiers with HEPA filters can capture airborne particles, and studies in other countries have also linked their use to reduced absenteeism. The hygiene hypothesis suggests that early exposure to microbes helps immune system development, raising trade-offs with excessive cleanliness.

<details><summary>References</summary>
<ul>
<li><a href="https://smartairfilters.com/en/blog/how-air-purifiers-reduced-student-absences-in-italian-schools/">How Air Purifiers Reduced Student Absences in Italian Schools...</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC8007786/">The Hygiene Hypothesis – Learning From but Not Living in the Past...</a></li>

</ul>
</details>

**Discussion**: Commenters generally found the results impressive but debated the mechanism: some were surprised that low-CFM units worked, implying schools are very polluted; others worried about stunting immune development by reducing exposure to germs. There was also frustration that institutions are resistant to adopting such known-effective measures, and anecdotes about poor ventilation affecting health.

**Tags**: `#air-quality`, `#public-health`, `#HVAC-ventilation`, `#education`, `#science`

---

<a id="item-10"></a>
## [Elm Blog Post Argues Type Systems Provide 'Proofs for Free'](https://elm-lang.org/news/proofs-for-free) ⭐️ 7.0/10

An Elm blog post titled 'Proofs for Free' argues that well-designed functional languages like Elm can provide correctness guarantees automatically through their type systems, sparking a nuanced Hacker News discussion with 137 points and 40 comments. This matters because it touches on a long-standing debate in software engineering about whether strong static type systems can reduce the need for extensive testing and formal verification, affecting how developers choose languages and design systems for reliability. The article's title likely references Philip Wadler's 1989 paper 'Theorems for Free', and commenters noted that the arguments are similar: a powerful type system implicitly proves properties when a program typechecks. However, critics argue that the post oversells 'correctness'—type systems guarantee safety (e.g., no runtime type errors) rather than full functional correctness.

hackernews · benrutter · Dec 9, 18:22 · [Discussion](https://news.ycombinator.com/item?id=50826406)

**Background**: Elm is a purely functional programming language for building web user interfaces, known for its strong type system and emphasis on usability and robustness. In type theory, a well-typed program can be seen as a proof of certain properties, a concept popularized by Wadler's 'Theorems for Free'. Formal verification, in contrast, uses mathematical methods to prove full correctness of software, which is more rigorous but often more labor-intensive than relying on type systems alone.

<details><summary>References</summary>
<ul>
<li><a href="https://elm-lang.org/news/proofs-for-free">Proofs for Free</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elm_(programming_language)">Elm ( programming language ) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Formal_verification">Formal verification - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters pushed back on the article's framing: cvoss argued that the post oversells 'correct' and that functional languages provide 'safety' (e.g., 'bad thing X can never happen') rather than full correctness, while whage shared a positive real-world experience using Elm for a production UI component. neilellis suggested that with high PR volumes, better 'confidence checkers' than unit tests are needed, and raphlinus noted the title's reference to Wadler's 'Theorems for Free'.

**Tags**: `#Elm`, `#type systems`, `#functional programming`, `#formal verification`, `#software correctness`

---

<a id="item-11"></a>
## [Anthropic CEO Dario Amodei Allegedly Approved Pirated Books for AI Training](https://twitter.com/i/trending/2130681329087906197) ⭐️ 7.0/10

A trending report alleges that Dario Amodei, now CEO of Anthropic, approved torrenting pirated books for AI training while he was working at OpenAI. The claim has sparked debate over the legality and ethics of acquiring training data through unauthorized file-sharing. The revelation implicates a major AI CEO in pirated data acquisition, intensifying scrutiny of how leading AI labs source training data and potentially influencing ongoing copyright lawsuits and regulatory debates. It also raises questions about personal liability for executives who authorize such practices. The alleged incident occurred while Amodei was at OpenAI, before Anthropic existed, so labeling him 'Anthropic CEO' in the headline is anachronistic. The community also raised the 'fruit of the poisonous tree' legal doctrine, questioning whether models trained on pirated data could face derivative liability.

hackernews · bigwheels · Dec 9, 18:43 · [Discussion](https://news.ycombinator.com/item?id=50826766)

**Background**: AI training requires massive datasets, and books are highly valued for their long-form, high-quality text. Companies like Meta have faced lawsuits after court documents revealed they torrented pirated books from sources like LibGen for AI training. The legality of using copyrighted works without permission remains a contentious issue, with ongoing debates over fair use and data mining exceptions.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Dario_Amodei">Dario Amodei - Wikipedia</a></li>
<li><a href="https://www.pcgamer.com/gaming-industry/court-documents-show-not-only-did-meta-torrent-terabytes-of-pirated-books-to-train-ai-models-employees-wouldnt-stop-emailing-each-other-about-it-torrenting-from-a-corporate-laptop-doesnt-feel-right/">Court documents show not only did Meta torrent terabytes of pirated ...</a></li>
<li><a href="https://www.maginative.com/article/tech-giants-push-boundaries-to-access-ai-training-data/">Tech Giants Push Boundaries to Access AI Training Data</a></li>

</ul>
</details>

**Discussion**: Commenters debated personal liability, with one wondering if courts would hold Amodei as responsible as any individual who torrented. Others corrected the headline's anachronism, noted the 'fruit of the poisonous tree' risk, and invoked the memory of Aaron Swartz.

**Tags**: `#AI ethics`, `#copyright`, `#AI training data`, `#Anthropic`, `#OpenAI`

---

<a id="item-12"></a>
## [Quantum attack on ECC could break crypto within block times, paper claims](https://arxiv.org/abs/2612.13694) ⭐️ 7.0/10

A new arXiv paper (2612.13694) proposes a quantum attack on elliptic curve cryptography (ECC) that could be completed within the block times of most cryptocurrencies, requiring 39 million Toffoli gates on 1457 logical qubits. The paper has sparked a Hacker News discussion with 112 comments critically evaluating its practical relevance. If realized, such an attack could allow an adversary to steal funds from cryptocurrency wallets by deriving private keys from public keys before a transaction is confirmed, threatening the security of Bitcoin and other ECC-based blockchains. However, the attack requires a cryptographically relevant quantum computer (CRQC) far beyond current capabilities, making it a theoretical concern rather than an immediate threat. The attack specifically targets P-256 and requires 1457 logical qubits, which translates to millions of physical qubits, whereas today's quantum computers have at most 8 logical qubits (most have 1 or 2). The paper's "classical networking" refers to networking between quantum computers, not a classical attack.

hackernews · fbrusch · Dec 9, 12:34 · [Discussion](https://news.ycombinator.com/item?id=50821821)

**Background**: Elliptic curve cryptography (ECC) is a public-key cryptography approach based on the algebraic structure of elliptic curves over finite fields, widely used in cryptocurrencies like Bitcoin for digital signatures (ECDSA). Block time is the average time it takes for a new block to be added to a blockchain, which for Bitcoin is about 10 minutes. A cryptographically relevant quantum computer (CRQC) is a quantum computer powerful enough to break current public-key cryptography, such as by running Shor's algorithm.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2612.13694">[2612.13694] Quantum attacks on elliptic curve cryptography within...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic - curve cryptography - Wikipedia</a></li>
<li><a href="https://www.investopedia.com/terms/b/block-time-cryptocurrency.asp">Block Time in Cryptocurrency: What It Measures, Examples</a></li>

</ul>
</details>

**Discussion**: Commenters like tptacek and layer8 emphasize that the attack is immaterial for cryptocurrency because it presupposes a CRQC, which is an existential threat to all non-post-quantum cryptography and is not imminent. jameskilton highlights the huge gap between 1457 logical qubits and today's 8, while theturtletalks raises concerns about Satoshi's wallet being drained and its implications for Bitcoin.

**Tags**: `#quantum-computing`, `#cryptography`, `#cryptocurrency`, `#security`, `#research`

---

<a id="item-13"></a>
## [Asterisk Essay Explores 'Main Character' and NPC Thinking in Modern Life](https://asteriskmag.com/issues/16/we-are-all-playable-characters) ⭐️ 7.0/10

Asterisk Magazine published an essay titled 'We Are All Playable Characters' that examines how game-derived concepts like 'main character syndrome' and 'NPC' have permeated social identity and everyday thinking. The piece sparked a lively Hacker News discussion with 96 points and 78 comments debating its arguments. The essay highlights how gaming metaphors increasingly shape self-perception and social dynamics, reflecting a broader cultural shift toward 'ludic thinking' where life is framed as a game. This matters because such framing influences identity, mental health, and interpersonal behavior in digital-age society. The article traces ludic thinking back to Plato while also discussing modern games, and it examines terms like 'soy boy' and 'main character' as cultural signifiers. Commenters noted that the essay does not mention Tony Tulathimutte's novella 'Main Character' from his collection Rejection.

hackernews · theanonymousone · Dec 9, 08:25 · [Discussion](https://news.ycombinator.com/item?id=50820041)

**Background**: Main character syndrome is a slang term describing overconfidence and a false sense of importance, where individuals see themselves as the protagonist of their life story. NPC (non-player character) is used as an insult for people perceived as blindly following trends without critical thought, originating from video games where NPCs have preset behaviors. The essay explores how these game-derived metaphors have become common in social media and everyday discourse.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Main_character_syndrome">Main character syndrome - Wikipedia</a></li>
<li><a href="https://socialbu.com/social-media-glossary/non-player-character">What Does "Non-Player Character" Mean? | Social Media ... | SocialBu</a></li>
<li><a href="https://spectator.com/article/why-is-npc-an-insult/">Why is ‘ NPC ’ an insult? | The Spectator</a></li>

</ul>
</details>

**Discussion**: Commenters debated the article's framing, with some noting the omission of Tony Tulathimutte's novella 'Main Character' and others questioning the link between ancient ludic thinking and modern games. A key point was that the memefied NPC theory misunderstands NPCs as the environment or rules of the game rather than passive individuals, and one commenter suggested a shift from traditional power to gamified power based on self-optimization.

**Tags**: `#culture`, `#games`, `#psychology`, `#media-analysis`, `#essay`

---

<a id="item-14"></a>
## [dbshare.town publishes SQLite databases via AT Protocol and Bluesky](https://simonwillison.net/2026/Dec/9/dbshare-town/) ⭐️ 7.0/10

Alex Garcia launched dbshare.town, a platform that lets users publish public and private SQLite databases directly to their AT Protocol Personal Data Server (PDS) on Bluesky. Public databases are stored as blobs on the user's PDS, while private databases leverage the new Spaces mechanism, which entered public beta on December 1st. This demonstrates a creative extension of a social protocol beyond its intended use, showing how AT Protocol's PDS can host arbitrary file types and support novel data-sharing applications. It could inspire other developers to build decentralized data tools on top of Bluesky's infrastructure. The platform provides stable URLs for retrieving database files from the PDS, using a DID for identity and a CID for content hash, and leverages Bluesky's PDS open CORS headers to enable browser-based access. The 'name' parameter in the URL is not documented in the getBlob specification and may exist to ensure the URL ends with '.db'.

rss · Simon Willison · Dec 9, 04:01

**Background**: AT Protocol is an open, decentralized social networking protocol developed by Bluesky, where users store data in personal repositories hosted on Personal Data Servers (PDS). The PDS handles repository hosting, authentication, and blob storage, and can serve files of various types. Spaces is a new AT Protocol feature for private data, currently in public beta, that enables encrypted and access-controlled content sharing.

<details><summary>References</summary>
<ul>
<li><a href="https://atproto.com/guides/self-hosting">Self-hosting - AT Protocol</a></li>
<li><a href="https://atproto.com/docs">AT Protocol - AT Protocol</a></li>
<li><a href="https://proglib.io/p/kak-opublikovat-sqlite-bazu-v-at-protocol-bez-svoego-servera-2026-12-09">Как опубликовать SQLite -базу в AT Protocol без своего сервера</a></li>

</ul>
</details>

**Tags**: `#sqlite`, `#at-protocol`, `#bluesky`, `#distributed-systems`, `#data-sharing`

---

<a id="item-15"></a>
## [Anthropic bans using Claude for novel cryptanalysis](https://simonwillison.net/2026/Dec/8/anthropic/) ⭐️ 7.0/10

Anthropic updated its Usage Policy to prohibit using Claude to develop novel or improved methods to break widely used cryptography, or to solve the mathematical problems its security relies on. This policy change is a notable AI governance and safety development with real implications for security research, as it restricts how LLMs can be used in cryptanalysis and could set a precedent for AI usage policies in sensitive domains. The prohibition specifically targets developing novel or improved methods to break widely used cryptography and solving the underlying mathematical problems, rather than all cryptographic work; Anthropic's safeguards team enforces the policy through detection and monitoring.

rss · Simon Willison · Dec 8, 19:17

**Background**: Cryptanalysis is the study of techniques for defeating cryptographic systems, often involving solving mathematical problems like integer factorization that underpin algorithms such as RSA and ECC. Widely used cryptography secures digital communications, and AI models like Claude could potentially assist in discovering weaknesses. Anthropic's Usage Policy sets rules for acceptable use of its AI products, and this update adds cryptanalysis to prohibited activities.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Cryptanalysis">Cryptanalysis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic-curve cryptography - Wikipedia</a></li>
<li><a href="https://www.anthropic.com/news/updating-our-usage-policy">Updating our Usage Policy \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#ai-ethics`, `#ai-safety`, `#cryptography`, `#llm-policy`, `#anthropic`

---

<a id="item-16"></a>
## [Claude Code v2.1.340 adds enterprise admin controls and Vertex AI sign-in](https://github.com/anthropics/claude-code/releases/tag/v2.1.340) ⭐️ 6.0/10

Claude Code v2.1.340 introduces a `lockedEffortLevel` managed setting that lets administrators lock the effort level for their organization, and adds Google sign-in via `/login` for organizations using Vertex AI that are managed in Anthropic's Enterprise Admin Console. The release also includes gateway features such as `managed.require_loaded_settings` and audit events for sign-ins and request metadata, along with numerous bug fixes. These enterprise-focused additions give administrators tighter control over how Claude Code is used within their organizations, improving security and compliance. The Vertex AI sign-in simplifies access for organizations already using Google Cloud, potentially increasing adoption in enterprise environments. The gateway now includes sign-ins and each request's IP address and user agent in audit events, and `managed.require_loaded_settings` refuses requests from users whose Claude Code hasn't loaded the organization's settings. Additionally, startup warnings are added for four settings that Claude Desktop will stop accepting on December 17, 2026, such as `chatTabEnabled`.

github · claude-code-publisher[bot] · Dec 8, 22:05

**Background**: Claude Code is Anthropic's terminal-based AI coding agent that can read codebases, edit files, run commands, and manage git through natural language. Managed settings allow organizations to deploy configuration to developers' machines, and gateways provide centralized control over model access and usage. The effort level controls how much computation Claude Code uses for tasks, and locking it helps enforce cost or performance policies.

<details><summary>References</summary>
<ul>
<li><a href="https://code.claude.com/docs/en/managed-settings">Deploy managed settings - Claude Code Docs</a></li>
<li><a href="https://code.claude.com/docs/en/gateways">Run Claude Code through a gateway - Claude Code Docs</a></li>

</ul>
</details>

**Tags**: `#claude-code`, `#release-notes`, `#developer-tools`, `#enterprise`, `#ai-coding`

---

<a id="item-17"></a>
## [Zed's GPUI Rust UI framework moves to its own repository](https://zed.dev/blog/gpui-own-repository) ⭐️ 6.0/10

Zed announced on its blog that GPUI, the GPU-accelerated Rust UI framework powering the Zed editor, now lives in its own dedicated repository instead of being bundled inside the Zed codebase. Splitting GPUI into its own repository signals that Zed intends to position it as a standalone framework for the broader Rust desktop ecosystem, making it easier for outside projects to adopt, contribute to, and version independently of the editor. GPUI is described as a fast, hybrid immediate and retained mode, GPU-accelerated UI framework, and the gpui crate provides views, elements, state, and rendering while gpui_platform selects the platform implementation; the announcement itself is an organizational change rather than a new release.

hackernews · vquemener · Dec 9, 19:05 · [Discussion](https://news.ycombinator.com/item?id=50827147)

**Background**: GPUI is the Rust UI framework that Zed built to render its high-performance, multiplayer code editor, using the GPU for fast drawing. Zed was created by the makers of Atom and Tree-sitter, and GPUI has already attracted interest from other open-source Rust projects. Moving a framework out of an application monorepo is a common step toward treating it as a general-purpose library.

<details><summary>References</summary>
<ul>
<li><a href="https://gpui.rs/">GPUI</a></li>
<li><a href="https://www.phoronix.com/news/Zed-Splits-Out-GPUI">Zed Editor Splits Out Its GPUI Rust UI Framework - Phoronix</a></li>

</ul>
</details>

**Discussion**: Commenters asked when one should choose GPUI over Swift and native Mac components for a native Mac app, and questioned why gpui.rs has no hosted examples despite GPUI running on the web; others found the related Delta pitch confusing and linked a previous HN discussion.

**Tags**: `#gpui`, `#rust`, `#ui-frameworks`, `#zed`, `#desktop-development`

---

<a id="item-18"></a>
## [LibreOffice downloads and donations surge amid European unease with US tech](https://www.theregister.com/software/2026/12/08/libreoffice-downloads-and-donations-surge-as-europe-grows-wary-of-us-tech/5315394) ⭐️ 6.0/10

LibreOffice has seen a surge in downloads and donations as Europe grows wary of US technology, according to a report by The Register. The news sparked a Hacker News discussion with 259 points and 78 comments debating the political framing and open-source adoption. The surge highlights growing momentum for open-source alternatives in Europe, where digital sovereignty and reducing reliance on US vendors like Microsoft are becoming policy priorities. If sustained, it could reshape the office software market and strengthen the open-source ecosystem. Community members noted that 99% of downloads are by individuals and the reasons are unknown, so the political motivation may be overstated. Others recalled a recent incident where automated tools like ChatGPT were installing LibreOffice as a package, potentially inflating download numbers.

hackernews · gsky · Dec 9, 19:55 · [Discussion](https://news.ycombinator.com/item?id=50827884)

**Background**: LibreOffice is a free and open-source office suite developed by The Document Foundation, created in 2010 as a fork of OpenOffice.org. It offers compatibility with Microsoft Office file formats and is positioned as a private, no-AI alternative. The European Union has been advancing open-source policies, including the Open Source Strategy 2020-2023 and the upcoming Open Digital Ecosystems Strategy, to boost digital sovereignty.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/LibreOffice">LibreOffice - Wikipedia</a></li>
<li><a href="https://www.libreoffice.org/">Free and private office suite , no forced AI — LibreOffice</a></li>
<li><a href="https://commission.europa.eu/about/departments-and-executive-agencies/digital-services/open-source-software-strategy_en">Open source software strategy - European Commission</a></li>

</ul>
</details>

**Discussion**: Commenters were skeptical of the article's political framing, pointing out that most downloads are individual and motivations unclear. Some lamented that open source didn't replace MS Office a decade ago, while others noted that the best technology doesn't always win and that LibreOffice is 'good enough' and improving.

**Tags**: `#LibreOffice`, `#open-source`, `#tech-policy`, `#Europe`, `#Microsoft Office`

---

<a id="item-19"></a>
## [SwiftCrossUI: Cross-Platform Swift UI Framework Gains Attention](https://swiftcrossui.dev/) ⭐️ 6.0/10

SwiftCrossUI, a cross-platform Swift UI framework that lets developers build native apps for macOS, Windows, and Linux, was featured on Hacker News, sparking a discussion with 43 comments about its approach and SwiftUI compatibility. This framework could enable Swift developers to reuse code across desktop platforms, potentially increasing Swift's adoption beyond Apple's ecosystem and offering an alternative to existing solutions like Skip. SwiftCrossUI does not attempt to perfectly replicate SwiftUI's API, which some commenters argue could limit its appeal to existing iOS developers; the website is also described as bare-bones, lacking detailed documentation on supported features.

hackernews · frizlab · Dec 9, 13:57 · [Discussion](https://news.ycombinator.com/item?id=50822639)

**Background**: SwiftUI is Apple's declarative UI framework for building apps across its platforms. SwiftCrossUI is an open-source project inspired by SwiftUI that aims to bring similar declarative UI development to other platforms like Windows and Linux, using Swift. It is developed by moreSwift, which also works on other cross-platform Swift tools.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/moreSwift/swift-cross-ui">GitHub - moreSwift/swift-cross-ui: A cross-platform ...</a></li>
<li><a href="https://swiftcrossui.dev/">SwiftCrossUI — SwiftUI-style native apps for every platform</a></li>
<li><a href="https://moreswift.dev/">moreSwift — Native Swift apps, everywhere</a></li>

</ul>
</details>

**Discussion**: Commenters raised questions about the framework's ability to handle custom UIs, with some doubting it could replicate complex apps like GitHub's mobile app. Others compared it to Skip and criticized the decision not to closely follow SwiftUI's API, arguing that existing iOS developers are the main audience. Some also noted missing features like Liquid Glass APIs and suggested providing a list of unsupported SwiftUI features.

**Tags**: `#swift`, `#cross-platform`, `#ui-framework`, `#swiftui`, `#native-apps`

---

<a id="item-20"></a>
## [Ask HN: Best Resources for Writing Well in the AI Era](https://news.ycombinator.com/item?id=50820868) ⭐️ 6.0/10

An Ask HN thread asked for the best books, courses, and sites to learn good writing—especially technical writing—in an age when AI-generated text makes search results less reliable. The discussion drew 219 points and 163 comments, with commenters recommending classic writing guides and sharing practical advice. As AI-generated content floods the web, finding authentic, high-quality writing examples becomes harder, affecting engineers and professionals who need to communicate clearly. The community-curated list of timeless resources offers a trusted alternative to algorithmically polluted search results. Top recommendations include William Zinsser's 'On Writing Well', Verlyn Klinkenborg's 'Several Short Sentences About Writing', the U.S. Federal Plain Language Guidelines, and Steven Pinker's 'The Sense of Style'. Commenters also emphasized interrogating what makes a piece of writing effective and reading novels to improve sentence flow.

hackernews · mobiuscog · Dec 9, 10:29

**Background**: Ask HN is a Hacker News section where users pose questions to the community, often yielding curated advice and resource lists. Technical writing—aimed at engineers, stakeholders, and general readers—requires clarity and precision, and many professionals turn to established style guides and books to learn these skills. The rise of large language models like Claude has made it harder to distinguish human-written from AI-generated text, prompting renewed interest in foundational writing resources.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Claude_(AI)">Claude (AI) - Wikipedia</a></li>
<li><a href="https://claude.com/resources/articles/claude-models-explained-choosing-the-best-model-for-your-use-case">Claude models explained: choosing the best model for your use ...</a></li>

</ul>
</details>

**Discussion**: Commenters enthusiastically shared book recommendations, with 'On Writing Well' appearing multiple times, and offered practical tips such as varying sentence length and reading novels to improve flow. The overall sentiment was positive and collaborative, with a focus on developing taste and meta-awareness through active reading.

**Tags**: `#writing`, `#technical-writing`, `#communication`, `#books`, `#ask-hn`

---

<a id="item-21"></a>
## [Datasette 1.0a48 adds autocomplete filter form and web-based trusted queries](https://simonwillison.net/2026/Dec/9/datasette/) ⭐️ 6.0/10

Datasette 1.0a48 introduces a new table filter form with autocomplete search against foreign keys and common values, an improved UI for creating restricted API tokens, and the ability for users with the trust-query permission to create trusted stored queries through the web UI. It also adds drag-and-drop CSV/TSV/JSON import and configurable CORS domains. This release significantly improves usability for data exploration and administration, making it easier for non-technical users to filter data and for administrators to manage API tokens and trusted queries without editing configuration files. It reflects Datasette's ongoing evolution toward a more polished, web-first data publishing tool. Trusted stored queries allow anyone to execute predefined queries even without permission to access underlying tables, and previously could only be defined in static configuration. The new filter form includes a video demo in PR #3174, and drag-and-drop import is demonstrated in PR #3184.

rss · Simon Willison · Dec 9, 05:52

**Background**: Datasette is an open-source tool for exploring and publishing data, treating SQLite databases as read-only and immutable, which allows safe exposure of SELECT queries via a web interface and API. It supports authentication via API tokens and plugins, and trusted queries are a mechanism to share specific query results without granting broader table access.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/simonw/datasette">GitHub - simonw/ datasette : An open source multi-tool for exploring and...</a></li>
<li><a href="https://docs.datasette.io/en/stable/sql_queries.html">Running SQL queries - Datasette documentation</a></li>
<li><a href="https://docs.datasette.io/en/latest/authentication.html">Authentication and permissions - Datasette documentation</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#release`, `#open-source`, `#data-exploration`, `#sqlite`

---

<a id="item-22"></a>
## [Datasette 1.0 Alpha JSON API Walkthrough with Scoped API Keys](https://simonwillison.net/2026/Dec/8/the-datasette-json-api/) ⭐️ 6.0/10

Simon Willison published a video tutorial on Day 8 of the Datasette Advent series demonstrating the Datasette 1.0 alpha JSON API for both reading and modifying data. The video highlights the new interface for creating scoped API keys that grant all or a subset of a user's permissions for write operations. This tutorial makes it easier for Datasette users to adopt the upcoming 1.0 API, especially the new scoped API key system that enables secure, permission-limited write access. It signals that Datasette is maturing into a full-fledged data platform with authenticated write capabilities, which could broaden its use cases beyond read-only data exploration. The JSON API mirrors the Datasette UI, allowing any UI action to be performed via JSON endpoints, and write operations require API keys that can be scoped to a subset of the account's permissions. The video is part of the Datasette Advent series and focuses on the 1.0 alpha version, so features may still change before the final release.

rss · Simon Willison · Dec 8, 23:58

**Background**: Datasette is an open-source tool for exploring and publishing SQLite databases, providing both a web UI and a JSON API. The 1.0 alpha series introduces major features like scoped API keys for write access, building toward a stable 1.0 release. API keys are tokens that authenticate requests and can be restricted to specific actions, improving security for programmatic data modification.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.datasette.io/en/latest/json_api.html?highlight=pagination">JSON API - Datasette documentation</a></li>
<li><a href="https://github.com/simonw/datasette">GitHub - simonw/ datasette : An open source multi-tool for exploring and...</a></li>
<li><a href="https://datasette.io/">Datasette: An open source multi-tool for exploring and ...</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#json-api`, `#api-keys`, `#tutorial`, `#sqlite`

---

<a id="item-23"></a>
## [Simon Willison demos LLM CLI reasoning and OpenAI endpoint features](https://simonwillison.net/2026/Dec/7/llm/) ⭐️ 6.0/10

Simon Willison released a video for Datasette Advent Day 7 demonstrating LLM 0.32's reasoning token display and the new `llm openai endpoint` command, along with a datasette-llm feature for managing model purposes. The video shows running prompts against a local Qwen 4 35B-A3B model via llama-server using a single command with uvx. These features make LLM more powerful for developers working with reasoning models and self-hosted OpenAI-compatible APIs, simplifying local model experimentation and integration with the Datasette ecosystem. The ability to display reasoning tokens and log them via Python API enhances transparency and debugging for AI applications. Reasoning tokens are displayed as grey text on standard error and are logged and accessible via the Python API. The `llm openai endpoint` command can run prompts against any OpenAI-compatible API endpoint without prior configuration, and thanks to uvx, LLM does not need to be installed first.

rss · Simon Willison · Dec 7, 23:57

**Background**: LLM is a command-line tool and Python library by Simon Willison for interacting with large language models, supporting many providers and local models via plugins. Datasette is an open-source tool for exploring and publishing data, and datasette-llm integrates LLM capabilities into Datasette. Reasoning models generate intermediate 'thinking' tokens that can improve multi-step problem solving but add cost and latency.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/simonw/llm">GitHub - simonw/llm: Access large language models from the ...</a></li>
<li><a href="https://datasette.io/">Datasette: An open source multi-tool for exploring and ...</a></li>
<li><a href="https://aifree.dev/explain/reasoning">Why Do AI Models “Think” Before Answering? Reasoning in 5</a></li>

</ul>
</details>

**Tags**: `#llm`, `#cli-tools`, `#datasette`, `#openai`, `#reasoning-models`

---