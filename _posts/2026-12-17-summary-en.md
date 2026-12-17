---
layout: default
title: "Horizon Summary: 2026-12-17 (EN)"
date: 2026-12-17
lang: en
---

> From 30 items, 17 important content pieces were selected

---

1. [DirtyWrap kTLS Flaw Gives Root on Nearly All Linux Kernels](#item-1) ⭐️ 9.0/10
2. [Canada's Bill C-22 Passes, Windscribe Exits Over Surveillance Powers](#item-2) ⭐️ 8.0/10
3. [Anna's Archive Shuts Down After Server Lockout](#item-3) ⭐️ 8.0/10
4. [Own Your Phone: Manifesto for Open Mobile Ownership](#item-4) ⭐️ 8.0/10
5. [iOS Camera Permission Bypass via sourceToken Ownership Flaw](#item-5) ⭐️ 8.0/10
6. [PgBouncer 1.26.2 patches 10 CVEs, including 'MD5' password login flaw](#item-6) ⭐️ 8.0/10
7. [80-Year-Old Non-Programmer Builds AI Wisdom Playground on iPad](#item-7) ⭐️ 7.0/10
8. [Redis confirms breach: 8.4 MB of backups from 26 customer databases stolen](#item-8) ⭐️ 7.0/10
9. [EU Fines TikTok a Record $2B Over 'Addictive Design'](#item-9) ⭐️ 7.0/10
10. [PHP Announces Critical Security Release for December 17](#item-10) ⭐️ 7.0/10
11. [AI Risks Undermining Decades of Problem-Finding Research](#item-11) ⭐️ 7.0/10
12. [Opensky: Open-source alternative to OpenAI Skydive](#item-12) ⭐️ 7.0/10
13. [Google launches Gemini Live 1 and Gemini Live Duplex 1 for real-time voice AI](#item-13) ⭐️ 7.0/10
14. [Allstate Discloses Near-Continuous AI-Powered Attacks](#item-14) ⭐️ 7.0/10
15. [Meta Releases Muse Ember 1.1: Cheap, Capable LLM for Agents](#item-15) ⭐️ 7.0/10
16. [Fly Sprites 2.0 powers sandboxed code execution for Datasette Agent](#item-16) ⭐️ 7.0/10
17. [Micron and Apple partner on first US-made LPDDR5X modem memory](#item-17) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [DirtyWrap kTLS Flaw Gives Root on Nearly All Linux Kernels](https://seclists.org/oss-sec/2026/q4/1214) ⭐️ 9.0/10

A newly disclosed Linux kernel vulnerability tracked as CVE-2026-145930, nicknamed "DirtyWrap," allows any unprivileged local user to escalate to root by overwriting the page cache of files they can only read, affecting essentially all kernels from v4.20 onward. The researcher reports escaping a default Docker container with no mounts and no added capabilities to root on the host on Ubuntu 22.04 and 24.04, and a public proof-of-concept exists with no patched kernel released at publication time. Because the flaw lives in the kernel's kTLS module and requires only read access to a target file, it is a broadly applicable local privilege escalation that also breaks container isolation on default Docker setups, putting multi-tenant servers and container hosts at serious risk. With a working exploit public and no upstream fix yet, administrators must rely on workarounds such as disabling the tls module until patched kernels ship. The bug lets the kTLS code change write permissions on a read-only page cache, so an attacker can corrupt the cached contents of files such as setuid binaries and gain root; the exploit is a single C source file of roughly 39 KiB. Mitigation is awkward: blacklisting the tls module does not stop bonded interfaces from pulling it in as a dependency, and installing tls as /bin/false also breaks bonding, so affected hosts may have to wait for a kernel update.

hackernews · MarcScott · Dec 17, 00:04 · [Discussion](https://news.ycombinator.com/item?id=50928210)

**Background**: kTLS (kernel TLS) is a Linux kernel feature that offloads TLS encryption and decryption from user-space libraries into the kernel's network stack, improving throughput for services like HTTPS servers. The page cache is the kernel's in-memory copy of file contents, and setuid binaries are programs that run with elevated privileges, which is why corrupting their cached pages yields root. The name DirtyWrap echoes Dirty COW, a 2016 Linux privilege escalation bug that abused the copy-on-write mechanism in the memory-management subsystem.

<details><summary>References</summary>
<ul>
<li><a href="https://seclists.org/oss-sec/2026/q4/1214">oss-sec: CVE-2026-145930 " Dirty Wrap ": Linux privilege escalation...</a></li>
<li><a href="https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html">New Linux ' Dirty Wrap ' Exploit Lets Unprivileged Users Gain Root...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Dirty_COW">Dirty COW - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were skeptical about how the Docker escape works, noting that a container cannot normally reach the host's setuid binaries, while others flagged practical mitigation pitfalls with bonded interfaces and questioned why the network stack and kTLS module are allowed to alter write permissions on read-only page cache at all. Several noted that Android typically does not enable kTLS, and one observed that the exploit works out of the box and affects virtually every recent Linux kernel.

**Tags**: `#linux-kernel`, `#security`, `#privilege-escalation`, `#vulnerability`, `#containers`

---

<a id="item-2"></a>
## [Canada's Bill C-22 Passes, Windscribe Exits Over Surveillance Powers](https://news.ycombinator.com/item?id=50927980) ⭐️ 8.0/10

Canada's Bill C-22, the lawful access legislation, has become law, reportedly allowing the government to secretly compel digital service providers to build surveillance capabilities without judicial authorization. In response, Canadian VPN provider Windscribe announced it is relocating its headquarters out of Canada after nearly 11 years, stating that staying would weaken the privacy protections its users rely on. The law sets a precedent for warrantless, secret surveillance mandates that could affect messaging apps, smart home devices, laptops, and phones, forcing companies to track users' locations, contacts, and app usage for up to six months. It has significant implications for software engineers, digital service providers, and civil liberties in Canada, and has already prompted at least one privacy-focused company to leave the country. According to the Canadian Civil Liberties Association, the obligations can be imposed in secret and without judicial authorization, and companies could be forced to retain collected data for up to six months. The bill was opposed by all opposing parties in Canada's legislature, and the government's own backgrounder notes that electronic service providers could be mandated through 'core provider' designations or Ministerial Orders.

hackernews · slopinthebag · Dec 16, 23:44

**Background**: Bill C-22 is Canada's lawful access legislation, split out in late 2025 from an omnibus bill amid controversy over its lawful access provisions. It aims to address gaps in Canada's lawful access regime by ensuring electronic service providers have the technical capability to provide information to law enforcement and CSIS when legally authorized. Critics argue the bill goes further by allowing secret, warrantless mandates, while the government says it upholds the Charter and protects privacy.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lawful_Access_Act">Lawful Access Act - Wikipedia</a></li>
<li><a href="https://windscribe.com/blog/windscribe-is-leaving-canada/">Windscribe is Leaving Canada</a></li>
<li><a href="https://www.canada.ca/en/public-safety-canada/news/2026/03/backgrounder--securing-access-to-information-in-bill-c-22.html">Backgrounder – Supporting Authorized Access to Information ...</a></li>

</ul>
</details>

**Discussion**: Commenters expressed strong concern, with Windscribe founder Yegor noting that C-22 moved through Parliament in virtual silence from media and the public, urging people to follow government actions and raise alarms early. Others argued that open-source, untraceable messaging apps and OSes are the ultimate solution, pointed to potential Charter challenges under Section 8, and cited the Salt Typhoon breach of CALEA wiretap systems as evidence that mandated access creates an attack surface.

**Tags**: `#privacy`, `#surveillance`, `#legislation`, `#canada`, `#civil-liberties`

---

<a id="item-3"></a>
## [Anna's Archive Shuts Down After Server Lockout](https://annas-archive.gl/) ⭐️ 8.0/10

Anna's Archive, a major shadow library search engine, announced it is shutting down after being locked out of its servers in what appears to be an enforcement action. The volunteer team remains safe, but without server access or data, operations cannot continue. The shutdown removes a key gateway to millions of books and academic papers, disproportionately affecting readers in regions with limited legal access and raising concerns about digital preservation and information inequality. It also highlights the vulnerability of shadow libraries to legal enforcement and the reliance on community archiving. Anna's Archive indexed records from Z-Library, Sci-Hub, and Library Genesis, linking users to third-party sources; its data is estimated at around 1.2 PB, and community members report that torrents remain alive but face uncertain longevity and high recreation costs (at least $52,000 upfront for storage).

hackernews · jarboot · Dec 16, 18:58 · [Discussion](https://news.ycombinator.com/item?id=50924202)

**Background**: A shadow library is an online database that provides free access to books, textbooks, and academic articles that are otherwise paywalled or restricted by copyright. Anna's Archive launched in 2022 as an open-source search engine for such libraries, emerging from the Pirate Library Mirror project, and quickly became a central hub for accessing shadow collections. Legal theories suggest that linking to infringing material could constitute contributory infringement, though few cases have been brought against such search engines.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna's_Archive">Anna's Archive - Wikipedia</a></li>
<li><a href="https://annas-archive.gd/">annas-archive.gd</a></li>
<li><a href="https://en.wikipedia.org/wiki/Shadow_library">Shadow library - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters expressed sadness and concern over increased global inequality and the loss of a valued resource for researchers and the public. Some shared personal stories of how shadow libraries enabled access to books and education, while others discussed the practical challenges of preserving the data, including high storage costs, unreliable torrent categorization, and the need for more community seeders.

**Tags**: `#shadow libraries`, `#digital preservation`, `#open access`, `#copyright`, `#information inequality`

---

<a id="item-4"></a>
## [Own Your Phone: Manifesto for Open Mobile Ownership](https://www.ownyourphone.org/) ⭐️ 8.0/10

A new manifesto-style website, ownyourphone.org, argues that users should truly own their phones through open-source operating systems and unlocked hardware. The site sparked a large Hacker News discussion with 1,494 points and 420 comments debating security, business needs, and consumer rights. The debate highlights a growing tension between user freedom and security guarantees like hardware attestation, which many businesses and banking apps rely on. It also connects to broader concerns about phone price inflation, e-waste, and the democratization of computing. The site's registration API returned HTTP 500 errors for some users, and commenters noted practical barriers such as banking apps blocking custom keyboards and the lack of alternatives to hardware attestation for enterprise security. The discussion also referenced the need for unlocked bootloaders, which most Android devices ship locked by default.

hackernews · todsacerdoti · Dec 16, 19:58 · [Discussion](https://news.ycombinator.com/item?id=50925154)

**Background**: Open-source mobile operating systems such as CyanogenMod and other Android alternatives allow users to replace proprietary software with community-developed firmware. Bootloader unlocking is the process of disabling secure boot to install custom firmware or a different OS, but most Android devices ship with locked bootloaders. Hardware attestation uses cryptographic proofs to verify that a device and its software are untampered, which is why businesses and banking apps often require it.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Bootloader_unlocking">Bootloader unlocking - Wikipedia</a></li>
<li><a href="https://source.android.com/docs/core/architecture/bootloader/locking_unlocking">Lock and unlock the bootloader | Android OS core topics ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Mobile_operating_system">Mobile operating system - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters largely supported the manifesto's goals but raised practical trade-offs: a cybersecurity engineer noted that hardware attestation is needed for enterprise security and anti-cheat, while another user shared that their bank app blocked access due to a custom keyboard. Others framed the effort as a way to democratize computing and combat phone price inflation, and one quoted Buckminster Fuller on building a new model rather than fighting the existing one.

**Tags**: `#open-source`, `#mobile`, `#digital-rights`, `#privacy`, `#hardware`

---

<a id="item-5"></a>
## [iOS Camera Permission Bypass via sourceToken Ownership Flaw](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

Security researcher ordinal0 disclosed CVE-2026-86990, an iOS camera permission bypass in which a sandboxed app with no special entitlements can obtain live camera frames even after the user taps "Don't Allow." The app exploits sequential sourceToken issuance and the camera daemon's failure to verify that the requesting app owns the token, reusing a camera source created for Apple's Measure app. This undermines the core privacy guarantee that denying camera access prevents an app from seeing through the lens, affecting all iOS users who rely on permission prompts. It also highlights that the green camera indicator is not hardware-enforced on most devices, so users may have no reliable signal that the camera is active. The attack requires the user to manually return to the malicious app, since it cannot bring itself to the foreground or read the camera while backgrounded; the PoC app's own permission status remained "Denied" throughout. Apple fixed the issue on October 26, 2026 in iOS and iPadOS 27.2, 26.7.2 and 18.7.11, macOS 27.2 and 26.7.2, and visionOS 27.2, and the researcher received a $20,000 bounty on December 10.

hackernews · MrFinch · Dec 16, 19:19 · [Discussion](https://news.ycombinator.com/item?id=50924548)

**Background**: iOS isolates camera access through a system daemon that hands out integer sourceToken values to authorized apps, with each camera source recording its owner's permission. In this bug, the daemon looked up sources by token alone and never checked that the requesting app owned the source, so a token issued to Apple's Measure app could be reused by an unauthorized app. The green camera indicator is a software-level privacy signal on most iPhones, with hardware enforcement only arriving in newer devices via Apple's Secure Exclaves.

<details><summary>References</summary>
<ul>
<li><a href="https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/">CVE -2026-86990: A Camera Permission Bypass on iOS · DBG.RE</a></li>
<li><a href="https://stacker.news/items/1632296">CVE-2026-86990: A Camera Permission Bypass on iOS \ stacker ...</a></li>
<li><a href="https://daily.steinslab.io/en/events/2026-12-17-ios-camera-permission-bypass/">Clicking "Don't Allow" Wasn't Enough: Inside the iOS Camera ...</a></li>

</ul>
</details>

**Discussion**: Commenters were surprised that the camera indicator is not hardware-driven on most devices, noting that only the iPhone 18 and Duo enforce it via Secure Exclaves. A former Apple FaceTime engineer said the green dot was historically controlled by the app using the camera, and another commenter summarized the exploit steps while stressing the manual-foreground requirement. Some also raised broader concerns about apps inferring location without permission.

**Tags**: `#iOS security`, `#CVE`, `#permission bypass`, `#Apple`, `#mobile security`

---

<a id="item-6"></a>
## [PgBouncer 1.26.2 patches 10 CVEs, including 'MD5' password login flaw](https://www.pgbouncer.org/changelog.html#pgbouncer-126x) ⭐️ 8.0/10

PgBouncer 1.26.2 has been released, fixing 10 CVEs, including a 13-year-old bug where the literal password 'MD5' could authenticate a user. The release also addresses authentication bypass issues in SCRAM and other connection-handling flaws. PgBouncer is a widely deployed PostgreSQL connection pooler, so a release fixing 10 CVEs—including a long-standing authentication bypass—is a significant security event for anyone running PostgreSQL at scale. Administrators are advised to upgrade immediately. The 'MD5' flaw originated from a NULL-handling workaround that set an impossible md5 password value, and the default auth_query's NULL return for expired passwords undermined an earlier fix (CVE-2025-2291). Other CVEs include CVE-2026-145682 and CVE-2026-145683, which highlight connection ownership and protocol state as security boundaries.

hackernews · wondersky · Dec 17, 01:12 · [Discussion](https://news.ycombinator.com/item?id=50928992)

**Background**: PgBouncer is a lightweight connection pooler for PostgreSQL that sits between applications and the database, multiplexing many client connections over a smaller pool of backend connections. PostgreSQL's MD5 password authentication is deprecated and slated for removal, and PgBouncer has previously patched authentication bypass flaws such as CVE-2025-2291 and CVE-2026-107350.

<details><summary>References</summary>
<ul>
<li><a href="https://www.pgbouncer.org/">PgBouncer - lightweight connection pooler for PostgreSQL</a></li>
<li><a href="https://www.postgresql.org/docs/current/auth-password.html">PostgreSQL: Documentation: 19: 20.5. Password Authentication</a></li>
<li><a href="https://www.sentinelone.com/vulnerability-database/cve-2025-2291/">CVE-2025-2291: PgBouncer Auth Bypass Vulnerability - SentinelOne</a></li>

</ul>
</details>

**Discussion**: Commenters dissected the architectural root causes, noting that connection ownership and protocol state are security boundaries and suggesting state-machine-based property testing. They also pointed out that the default auth_query's NULL handling for expired passwords defeated an earlier fix, and argued for centralized password validation rather than rolling one's own.

**Tags**: `#security`, `#postgresql`, `#pgbouncer`, `#cve`, `#authentication`

---

<a id="item-7"></a>
## [80-Year-Old Non-Programmer Builds AI Wisdom Playground on iPad](https://wisdomtable.ai/) ⭐️ 7.0/10

An 80-year-old former tailor, community co-founder, and Zen practitioner with no programming background built WisdomTable.ai over a few months on an iPad by conversing with Claude. The site lets users pose a question to up to ten AI-simulated voices chosen from 79 historical and cultural figures, who respond together and can be summarized. This project demonstrates that AI-assisted development can empower non-technical, older adults to create meaningful software, challenging assumptions about who can build with LLMs. It also sparks discussion about the limits of AI-generated wisdom and the practical value of such tools. The site is a single HTML page hosted on GitHub Pages with a small Cloudflare Worker calling Claude, featuring no accounts, no ads, and no data storage; the creator covers AI costs personally. Replies are explicitly labeled as AI-imagined, not quotes, and the code has not been open-sourced despite community requests.

hackernews · pmandelstein · Dec 16, 23:02 · [Discussion](https://news.ycombinator.com/item?id=50927560)

**Background**: Claude is an AI assistant developed by Anthropic, founded in 2021 by former OpenAI researchers, and is known for its focus on safety and reliability. A single-page application (SPA) loads one HTML page and dynamically updates content without full page reloads, which is the architecture used here. The project uses a serverless Cloudflare Worker to securely call the Claude API from the browser.

<details><summary>References</summary>
<ul>
<li><a href="https://apkpure.com/news/what-is-claude-ai-anthropic-assistant-explained">What Is Claude AI ? Anthropic 's AI Assistant Explained (2026 Update)</a></li>
<li><a href="https://en.wikipedia.org/wiki/Single-page_application">Single-page application - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were largely impressed and inspired, with some sharing their own AI-built projects, but several raised concerns about limited capacity and the creator covering costs, requesting the backend code be open-sourced so others can run it with their own subscriptions. Others debated whether AI can truly replicate lived, generational wisdom, citing Indigenous perspectives on knowledge that cannot be gathered as data.

**Tags**: `#AI`, `#LLM`, `#Show HN`, `#accessibility`, `#philosophy`

---

<a id="item-8"></a>
## [Redis confirms breach: 8.4 MB of backups from 26 customer databases stolen](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis confirmed a security incident in which 8.4 MB of backups from 26 customer databases were exfiltrated, with credentials exposed through a test-results service and CI workflows. The disclosure prompted a large community discussion on access-key scoping, egress restrictions, and CI credential hygiene. The incident highlights how CI/CD pipelines and test infrastructure can become a path to customer data, raising questions about least-privilege access and exfiltration controls for cloud storage. Security engineers and teams using Redis will need to review credential scoping and egress policies. The exfiltrated data totaled 8.4 MB from 26 customer databases, and the credentials involved were exposed through a test-results service and CI workflows. Community members noted that 8.4 MB is small enough that volume-based exfiltration detection may not trigger, and that servers typically need outbound port 80/443 access, complicating egress lockdown.

hackernews · wondersky · Dec 16, 18:45 · [Discussion](https://news.ycombinator.com/item?id=50923985)

**Background**: Redis is a widely used in-memory data store, and its managed cloud service stores customer database backups in cloud storage. Access keys and CI credentials are common attack surfaces: if a token is over-scoped, it can read far more data than intended, and egress controls are often hard to enforce because servers need outbound web access. Least-privilege scoping, secret management, and egress restrictions are standard defenses against data exfiltration.

<details><summary>References</summary>
<ul>
<li><a href="https://pcnmobile.com/how-to-reduce-the-blast-radius-of-leaked-api-keys-with-scoped-credentials-and-least-privilege/">Reduce Leaked API- Key Damage: Scoping , Least Privilege and...</a></li>
<li><a href="https://aviatrix.ai/learn-center/cloud-network-security/egress-and-ingress/">Ingress vs Egress in the Cloud: Definitions + Security Risks</a></li>
<li><a href="https://dirham.cloud/credential-hygiene-for-devs-preventing-password-reuse-across/">Dirham.Cloud | Credential Hygiene for Devs: Preventing Password...</a></li>

</ul>
</details>

**Discussion**: Commenters praised Redis for the clarity and transparency of the disclosure, while asking how CI and test-results credentials obtained read access to customer backups. Others proposed new permission dimensions such as data-volume limits on access keys and better egress controls to block large uploads.

**Tags**: `#security`, `#incident-response`, `#redis`, `#access-control`, `#data-exfiltration`

---

<a id="item-9"></a>
## [EU Fines TikTok a Record $2B Over 'Addictive Design'](https://www.nytimes.com/2026/12/17/business/tiktok-europe-fine-addictive-design.html) ⭐️ 7.0/10

On December 17, 2026, the European Commission fined TikTok's parent company ByteDance €1.91 billion (about $2 billion), a record penalty under the EU's Digital Services Act, for addictive design features that keep users hooked on the short-form video app. The commission ordered TikTok to modify its design, including disabling key addictive features, introducing effective screen-time breaks, and preventing minors from using the platform at night. This is the largest fine yet under the Digital Services Act and signals that EU regulators are willing to penalize product design itself, not just content moderation failures. It could set a precedent affecting how Meta, YouTube, and other large platforms design recommendation feeds and engagement features for European users. TikTok has 189 million users in the EU and must now disable key addictive features, add effective screen-time breaks, and block minors from nighttime use. The fine deepens the regulatory challenges for ByteDance, which has previously faced European penalties over its data-protection practices.

hackernews · crivabene · Dec 17, 11:25 · [Discussion](https://news.ycombinator.com/item?id=50934184)

**Background**: The Digital Services Act (DSA) is an EU regulation that entered into force in 2022, establishing a comprehensive legal framework for digital services accountability, content moderation, and platform transparency across the European Union. Under the DSA, large online platforms are required to assess the risks their services pose to users. The EU is also preparing a Digital Fairness Act, with a legislative proposal expected by the end of 2026, that would explicitly regulate addictive design and dark patterns in consumer-facing digital services.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Digital_Services_Act">Digital Services Act - Wikipedia</a></li>
<li><a href="https://www.nytimes.com/2026/12/17/business/tiktok-europe-fine-addictive-design.html">TikTok Fined a Record $2 Billion in Europe Over ‘ Addictive Design ’</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-17/europe-fines-tiktok-record-1-9-billion-for-addictive-design">Europe Fines TikTok Record €1.9 Billion for Addictive Design</a></li>

</ul>
</details>

**Discussion**: Commenters questioned who ultimately pays such fines and whether insurance would absorb the cost, and expressed skepticism about whether the penalty will actually make TikTok less addictive. Several argued that YouTube's design is equally or more distracting, citing clickbait thumbnails, Shorts, and sidebar recommendations that users must block with browser extensions.

**Tags**: `#regulation`, `#social-media`, `#tiktok`, `#platform-policy`, `#consumer-protection`

---

<a id="item-10"></a>
## [PHP Announces Critical Security Release for December 17](https://www.php.net/archive/2026.php) ⭐️ 7.0/10

The PHP security team has pre-announced a security release scheduled for Thursday, 17 December 2026, between 14:00 and 14:30 UTC, addressing vulnerabilities across all supported PHP versions as part of its regular four-week release cycle. The announcement labels the highest severity as CRITICAL, though it notes that issues rated CRITICAL require either non-default configuration or uncommon setups. This pre-announcement affects every organization running PHP, including those on self-hosted platforms like Nextcloud, and highlights the operational burden of applying monthly critical patches. It also reflects a shift in how PHP communicates security releases, with new pre-announcements and severity language that may cause confusion about whether an emergency fix is imminent. The release is part of PHP's regular four-week cycle rather than an out-of-band emergency fix, and the CRITICAL rating applies only to issues requiring non-default configuration or uncommon setups. Previous cycles have delivered point releases such as PHP 8.5.13, 8.4.28, 8.3.37, and 8.2.36 on November 19, alongside the first general-availability release of PHP 8.6.0.

hackernews · xd · Dec 16, 19:56 · [Discussion](https://news.ycombinator.com/item?id=50925121)

**Background**: PHP is a widely used server-side scripting language that powers a large share of the web, and each release branch is fully supported for two years from its initial stable release, during which bugs and security issues are fixed in regular point releases. The project has long shipped minor version patches roughly every month, but it recently began issuing pre-announcements with severity language ahead of security releases. This has led some administrators to conflate the routine cadence with emergency responses to actively exploited vulnerabilities.

<details><summary>References</summary>
<ul>
<li><a href="https://www.php.net/supported-versions.php">Supported Versions - PHP</a></li>
<li><a href="https://news-web.php.net/php.announce/520">php .announce: Upcoming Critical PHP Security Release - 17...</a></li>
<li><a href="https://cybernews.com/security/php-fixes-critical-security-vulnerabilities-again/">PHP security fixes: admins warned after PHP2Shell scramble ...</a></li>

</ul>
</details>

**Discussion**: Commenters clarified that this is not the same as the recent emergency release for RCE vulnerabilities and that PHP has always shipped monthly minor patches, with only the pre-announcements and severity wording being new. Self-hosters expressed frustration with the monthly maintenance burden, slow distribution updates from Ubuntu, and poor communication from projects like Nextcloud about when official Docker images receive fixes, while others noted that CRITICAL issues require non-default configurations and wondered how many organizations failed to mitigate the last critical flaw.

**Tags**: `#php`, `#security`, `#vulnerability`, `#release-management`, `#self-hosting`

---

<a id="item-11"></a>
## [AI Risks Undermining Decades of Problem-Finding Research](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 7.0/10

A fast.ai essay argues that current AI tools encourage users to skip the crucial problem-finding phase of problem solving, potentially eroding skills that decades of research in biology, art, and industrial design have shown to be essential. The post contrasts AI's automation-first trajectory with research showing that co-evolving the problem and solution is key to effective problem solving. This argument matters because it challenges the dominant AI trajectory of full automation and raises concerns about cognitive offloading, especially for novice learners who may lose the opportunity to develop problem-finding expertise. It affects educators, AI developers, and anyone relying on AI tools for complex work. The essay cites a study where students given one hour to sketch from 27 objects split into two groups: half quickly arranged objects and began sketching, while the other half spent up to 50 minutes exploring arrangements, switching materials, and starting over. The author argues that this exploratory problem-finding behavior is valuable and is discouraged by AI tools that jump straight to solutions.

hackernews · eigenBasis · Dec 16, 16:23 · [Discussion](https://news.ycombinator.com/item?id=50921804)

**Background**: Problem solving research distinguishes between problem finding (identifying and framing the right problem) and problem solving (finding a solution). Studies in design and creativity show that exploring and reframing problems leads to better outcomes. AI tools that generate answers instantly may encourage cognitive offloading, where users delegate thinking to the AI, potentially weakening critical thinking skills.

<details><summary>References</summary>
<ul>
<li><a href="https://www.fast.ai/posts/2026-12-09-problem-finding/">AI Undermines Decades of Research on Effective Problem Solving ...</a></li>
<li><a href="https://www.psypost.org/ai-tools-may-weaken-critical-thinking-skills-by-encouraging-cognitive-offloading-study-suggests/">AI tools may weaken critical thinking skills by encouraging cognitive ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Problem_solving">Problem solving - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters debated the distinction between determining the problem and solving it, with some arguing that problem identification is itself a problem to solve. Others noted that AI still needs human guidance to identify the right problem but can be a powerful tool when users put in the work. One commenter argued the title is backwards, suggesting the essay actually shows AI neglects decades of research rather than undermining it.

**Tags**: `#AI`, `#problem-solving`, `#education`, `#research`, `#Hacker News`

---

<a id="item-12"></a>
## [Opensky: Open-source alternative to OpenAI Skydive](https://github.com/saadkamal/opensky) ⭐️ 7.0/10

A developer released Opensky, an open-source macOS, Windows, and Linux tool that lets users control their desktop by voice or text using ChatGPT or Gemini Live, or offline via Ollama and Whisper. The project gained rapid traction with 356 commits in roughly two days and 565 points on Hacker News. Opensky demonstrates how quickly the open-source community can produce a functional alternative to a newly launched commercial AI product, and it highlights growing demand for local, privacy-preserving inference in speech-driven desktop automation. Its traction suggests users want vendor-neutral options for voice-controlled computing rather than relying solely on OpenAI. The project supports both cloud-based models (ChatGPT, Gemini Live) and fully offline operation using Ollama for language models and Whisper for speech recognition. However, the demo video is sped up—the documentation states 73 seconds while the video runs 33 seconds—and the AI voice was dubbed in afterward, raising skepticism about real-world latency.

hackernews · alfanick · Dec 16, 15:19 · [Discussion](https://news.ycombinator.com/item?id=50920909)

**Background**: OpenAI Skydive is a new interface that turns spoken or typed words into actions across apps on a Mac in real time, letting users navigate a computer and use software by voice. Opensky is an open-source reimplementation of that concept, built to run on macOS, Windows, and Linux with a choice of cloud or local models. Local inference tools such as Ollama and Whisper allow speech recognition and language generation to run on a user's own hardware without sending data to a third-party provider.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive - OpenAI</a></li>
<li><a href="https://github.com/saadkamal/opensky">GitHub - saadkamal/opensky: The best open-source alternative ...</a></li>
<li><a href="https://learn.chatgpt.com/docs/features/skydive">Skydive | ChatGPT Learn</a></li>

</ul>
</details>

**Discussion**: Commenters were impressed by the pace of development—356 non-trivial commits from multiple contributors in two days—and stressed the need for local inference to avoid dependence on OpenAI. However, several raised concerns that the sped-up demo and sequential transcription steps undermine the project's latency claims, and one noted it remains unclear whether it can compete with models that directly consume audio and video streams.

**Tags**: `#open-source`, `#AI`, `#speech-recognition`, `#OpenAI-alternative`, `#local-inference`

---

<a id="item-13"></a>
## [Google launches Gemini Live 1 and Gemini Live Duplex 1 for real-time voice AI](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google announced Gemini Live 1 and Gemini Live Duplex 1, with the latter being its first full-duplex model that can see, listen, and talk simultaneously as a real-time collaborator. Gemini Live 1 is a production real-time voice and video model supporting 70+ languages and over 2,000 preset voices, while Duplex 1 is primarily optimized for English. Full-duplex voice interaction represents a major step beyond turn-based voice assistants, enabling more natural, interruptible conversations that could reshape how users interact with AI on phones, smart speakers, and other devices. Google's move intensifies competition in real-time conversational AI, where latency and naturalness are key differentiators. Gemini Live Duplex 1 is primarily based on Gemini 3 Pro with extended capabilities from Gemini 4 Hydrogen, and it supports 2,000+ voices while being primarily optimized for English. Early hands-on reports note audio lag and feedback issues when using speakers without headphones, and the model is accessible via Google AI Studio.

hackernews · acossta · Dec 16, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50925298)

**Background**: Full-duplex voice AI refers to speech models that can listen and talk at the same time, rather than waiting for the user to finish before responding, which is how traditional voice assistants operate. This capability is considered essential for natural conversation, as it allows the AI to handle interruptions, backchanneling, and real-time reactions. Google's Gemini Live line builds on its Gemini model family, with Duplex 1 extending the concept to simultaneous audio and video understanding.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-live-duplex-1/">Gemini Live Duplex 1 - Model Card — Google DeepMind</a></li>
<li><a href="https://theresanaiforthat.com/model/gemini-live-1/">Gemini Live 1 | AI Model | There's An AI For That</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters reported mixed hands-on experiences: one noted audio lagging behind the on-screen transcript after a couple of minutes, while another found Gemini Live 1 'seems good.' Others raised concerns about Google account lockouts and data loss, and joked about feedback loops when using speakers without headphones, with some speculating that Google is a 'sleeping giant waking up.'

**Tags**: `#AI`, `#Google`, `#voice-assistant`, `#real-time`, `#LLM`

---

<a id="item-14"></a>
## [Allstate Discloses Near-Continuous AI-Powered Attacks](https://www.allstate.com/serviceupdate) ⭐️ 7.0/10

Allstate published a service update disclosing that it has been under near-continuous attack by AI-powered tools, and stated it reversed late fees and reinstated expired policies so customers would not be financially harmed or left unprotected. The disclosure sparked a large Hacker News discussion (533 points, 387 comments) about the industry-wide security implications. The disclosure highlights how AI-powered bots are becoming a persistent, adaptive threat that can bypass traditional edge defenses, affecting not just tech firms but regulated industries like insurance. It also raises questions about whether customer-protection obligations similar to airline regulations should apply when attacks disrupt essential services. Allstate said it reversed late fees and reinstated policies that had expired, and pledged to remediate any further customer losses, even when those issues were not directly caused by operational disruptions. The company did not disclose the specific attack vectors or the scale of the incident in the update.

hackernews · deroe · Dec 16, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50921788)

**Background**: AI-powered bot attacks are automated malicious actions carried out by software that uses machine learning or generative AI to imitate human behavior, adapt to defenses, and scale abuse. Such bots are increasingly used for credential stuffing and other automated attacks, making them harder to detect than earlier script-based bots. Allstate is a major U.S. insurance company, so an attack on its systems can directly affect policyholders' coverage and billing.

<details><summary>References</summary>
<ul>
<li><a href="https://nhimg.org/glossary/ai-powered-bot-attacks/">What Is AI - Powered Bot Attacks ? Definition & Examples</a></li>
<li><a href="https://www.dataendure.com/blog/when-half-the-internet-isnt-human-the-ai-powered-bot-problem/">When Half the Internet Isn’t Human: The AI - Powered Bot Problem</a></li>
<li><a href="https://tcm-sec.com/ai-automated-credential-stuffing/">AI-Automated Credential Stuffing - TCM Security</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed that near-continuous bot attacks are an industry-wide reality, with Allstate praised for being more transparent than peers. Some argued that public-facing systems have always been under constant attack and that AI is not fundamentally new, while others warned that smarter, persistent bots are already bypassing enterprise edge firewalls and predicted a shift to dynamic AI defense at runtime.

**Tags**: `#AI security`, `#cybersecurity`, `#bot attacks`, `#insurance industry`, `#Hacker News`

---

<a id="item-15"></a>
## [Meta Releases Muse Ember 1.1: Cheap, Capable LLM for Agents](https://dev.meta.ai/models/muse-ember) ⭐️ 7.0/10

Meta released Muse Ember 1.1, a minor update to its low-cost LLM, claiming it is smarter across agentic, coding, and multimodal tasks at roughly half the cost per task of the previous version. The model natively handles text, images, audio, and video, and is designed for high-volume parallel agent workloads. The extremely low pricing makes brute-force multi-agent strategies economically viable, where users can run many parallel agents on the same problem and have a stronger model review and merge their outputs. This shifts how developers think about model intelligence—capability per dollar matters as much as raw benchmark scores—and positions Meta as a serious contender in the cost-efficiency race against models like DeepSeek Flash. Users report coding performance comparable to DeepSeek Flash and strong results on defensive and offensive security benchmarks, despite a relatively low parameter count. However, the release is a minor version bump rather than a major breakthrough, and much of the early buzz stems from a week-long promotional period of unlimited free token usage.

hackernews · nthypes · Dec 16, 20:31 · [Discussion](https://news.ycombinator.com/item?id=50925648)

**Background**: Muse Ember is Meta's low-cost model line aimed at high-volume agentic work such as targeted code changes, tool calls, and document extraction. DeepSeek Flash is a competing efficiency-focused model family from DeepSeek, and multi-agent workflows involve running several LLM agents in parallel on a task, often with one model reviewing or merging the others' outputs. When inference is cheap enough, developers can trade compute for reliability by spawning many agents instead of relying on a single expensive model call.

<details><summary>References</summary>
<ul>
<li><a href="https://dev.meta.ai/models/muse-ember">Muse Ember | Meta</a></li>
<li><a href="https://research.meta.ai/blog/muse-ember-1-1">Muse Ember 1.1: Pushing the Intelligence-Efficiency Frontier</a></li>
<li><a href="https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash">deepseek-ai/DeepSeek-V4-Flash · Hugging Face</a></li>

</ul>
</details>

**Discussion**: Commenters are broadly positive, calling the model solid and unmatched in value, with one noting it is intellectually sharper than Muse Spark 1.3 at a fraction of the price. Several highlight novel brute-force multi-agent setups—such as running a dozen Ember 1.1 workers under a stronger orchestrator—while others point out the launch is a week old and the enthusiasm was fueled by a free-token promotion.

**Tags**: `#llm`, `#ai-models`, `#pricing`, `#coding-agents`, `#security`

---

<a id="item-16"></a>
## [Fly Sprites 2.0 powers sandboxed code execution for Datasette Agent](https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/) ⭐️ 7.0/10

Simon Willison released the datasette-agent-sandbox-sprites plugin, which uses Fly.io's newly launched Sprites 2.0 to give Datasette Agent a sandboxed code execution environment for tasks like importing arbitrary data and running data cleanup operations beyond SQL. The plugin is the first backend for his planned general datasette-agent-sandbox abstraction, and he published a demo video as part of Advent Day 15. Sandboxed code execution is a key capability for AI agents that need to manipulate data safely, and this integration shows how a dedicated microVM sandboxing service can be plugged into an agent framework as a backend. It offers a practical pattern for developers building agents that must run untrusted or generated code without exposing their host environment. Sprites are hardware-isolated Linux microVMs that can be persistent or disposable, support checkpoint and restore of the whole environment, and are billed by the second while free when idle. Willison notes that Fly.io has sponsored his work in the past, but he was not compensated for this video and does not do sponsored content.

rss · Simon Willison · Dec 15, 23:54

**Background**: Datasette is an open-source tool for exploring and publishing data, and Datasette Agent is an extensible AI assistant built on top of it that can use plugins as tools. Fly.io's Sprites are Linux computers designed for AI agents, dev environments, and untrusted code, providing isolated execution environments. Adding a sandbox backend lets the agent run Python or other code for data import and cleanup that SQL alone cannot handle.

<details><summary>References</summary>
<ul>
<li><a href="https://fly.io/sprites/">Sprites by Fly.io | Linux computers for agents</a></li>
<li><a href="https://docs.fly.io/sprites">Sprites Overview - Fly.io</a></li>
<li><a href="https://datasette.io/">Datasette : An open source multi-tool for exploring and publishing data</a></li>

</ul>
</details>

**Tags**: `#sandboxing`, `#datasette`, `#fly-io`, `#ai-agents`, `#code-execution`

---

<a id="item-17"></a>
## [Micron and Apple partner on first US-made LPDDR5X modem memory](https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/) ⭐️ 6.0/10

On December 16, 2026, Micron and Apple announced an $8.5 billion strategic agreement to jointly develop custom LPDDR5X memory for Apple's in-house cellular modems, to be manufactured at Micron's Fab 6 in Manassas, Virginia. Production is expected to begin in 2028 and continue beyond 2030, marking the first domestic production of LPDDR5X in the United States. The deal represents a significant step toward reshoring advanced DRAM manufacturing to the United States, reducing reliance on Asian memory suppliers and aligning with national-security-driven semiconductor policy. It also deepens Apple's vertical integration by pairing its in-house modem with domestically sourced memory, though the scope is limited to modem chips rather than the bulk of Apple's memory needs. The memory will be built on Micron's 1α (1-alpha) process technology, which Micron describes as the most advanced low-power DRAM ever manufactured domestically, and the collaboration is centered on custom LPDDR5X devices for Apple's 5G cellular modems. Notably, Micron's current LPDDR5X lineup already uses a more advanced 1γ node with speeds up to 10.7Gbps, raising questions about the 1α choice and whether LPDDR5X will still be relevant when production starts in 2028.

hackernews · frizlab · Dec 16, 14:29 · [Discussion](https://news.ycombinator.com/item?id=50920167)

**Background**: LPDDR5X is a low-power DRAM standard used in smartphones and other mobile devices, offering higher bandwidth and lower power consumption than earlier LPDDR generations. Cellular modems are the chips that handle 5G connectivity, and Apple has been developing its own modem silicon to replace Qualcomm components. The United States has been pushing to rebuild domestic semiconductor manufacturing through initiatives like the CHIPS Act, and Micron has committed tens of billions of dollars to US DRAM fabs, including a megafab in Clay, New York.

<details><summary>References</summary>
<ul>
<li><a href="https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/">Micron and Apple expand partnership with American-made memory</a></li>
<li><a href="https://investors.micron.com/news/press-release/2026/Micron-and-Apple-Expand-Partnership-with-American-made-Memory/default.aspx">Micron and Apple Expand Partnership with American-made Memory</a></li>
<li><a href="https://www.tomshardware.com/pc-components/dram/apple-to-procure-american-made-memory-from-micron-starting-in-2028-and-beyond-2030-companies-announce-usd8-5-billion-deal">Apple to procure American-made memory from Micron starting in ...</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly skeptical of Apple's framing, with one noting that the "end-to-end silicon supply chain in America" claim is absurd when the deal covers only modem chips, and another questioning why Micron would produce LPDDR5X on the older 1α node in 2028 when Apple may have moved to LPDDR6. Others welcomed more domestic memory fabs as a positive step for supply-chain decentralization and national security, while expressing surprise that such localization has taken so long since COVID-19.

**Tags**: `#semiconductors`, `#supply-chain`, `#apple`, `#micron`, `#manufacturing`

---