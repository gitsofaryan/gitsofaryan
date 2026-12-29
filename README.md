# Hi, I'm Aryan Jain 👋

📍 **Jabalpur, India** | **Software Engineer** | ⚡ **Summer of Bitcoin ’25** | **Protocol Labs PLDG ’26** | [**arien.vercel.app**](https://arien.vercel.app/)

> **I build real-time systems and tools that help developers figure out what went wrong.**
>
> I’ve built a live graph of Lightning messages, a Node.js memory debugger and regression tests that catch incomplete fixes from AI coding agents.

## Start here

- **Read the code** · [How a Lightning test becomes a live message graph](https://github.com/gitsofaryan/lightning-event-viewer/blob/main/lightning-events/model.py)
- **Watch the demo** · [Streaming data and resuming PyTorch training with Akave O3](https://www.youtube.com/watch?v=5zSXCAVBs64)
- **Try an app** · [Norby](https://norbee.vercel.app/) lets you organize a local meetup and join a voice chat.

## ⚡ Summer of Bitcoin

A Lightning test sends a `ping`. The expected `pong` never appears. Did the peer fail to reply, or did the viewer drop the event?

I built **[Lightning Event Viewer](https://github.com/gitsofaryan/lightning-event-viewer)** for **lnprototest** to make that sequence visible. A Python runner streams events through Flask-SocketIO. React Flow draws the exchange between peers as the test runs.

[Windows crash fix and WebSocket logging](https://github.com/gitsofaryan/lightning-event-viewer/commit/0611b51bc95422067304334e6e22393192db3d5d) · [Backend walkthrough](https://medium.com/%40arien7/building-the-backend-for-ln-protocol-test-from-rest-apis-to-real-time-websockets-001714f99a4c) · [Frontend walkthrough](https://medium.com/%40arien7/building-a-real-time-lightning-network-visualizer-frontend-b14111e8d66f)

## Projects and experiments

### AI agents and machine learning

- 🧠 **[AgentDB](https://github.com/gitsofaryan/AgentDB)** · Persistent memory for agents on IPFS, with UCAN permissions for sharing context. [npm](https://www.npmjs.com/package/@arienjain/agent-db)
- 🔎 **[Duo Strace](https://devpost.com/software/duo-strace-auditing-ai-agents)** · Records tool calls, file reads and failed attempts so a reviewer can retrace a coding agent’s decisions.
- 🤝 **[Agent Commerce](https://github.com/gitsofaryan/Agent-Commerce)** · Agents bid on a task, Gemini ranks the bids and the winner receives a payment on Solana Devnet via x402. [Demo](https://agenticommerce.vercel.app/)
- 🖐️ **[SignSarthi](https://github.com/gitsofaryan/ISL)** · A camera-based prototype that translates Indian Sign Language gestures into text and speech.
- 🎙️ **[Interview Room](https://github.com/gitsofaryan/interview-room)** · A voice interview simulator that turns a practice session into a feedback report.

### Bitcoin, Web3 and distributed systems

- 🧱 **[Akave O3 for PyTorch](https://github.com/gitsofaryan/akave-pytorch-o3)** · Our four-person PLDG team built a dataset loader with memory and disk caching, plus checkpoints you can recover by content ID.
- ⛏️ **[P2Pool Simulator](https://github.com/gitsofaryan/p2pool-ns3-sim)** · A C++ simulation of how mining shares travel between peers and how often they become orphans.
- 🔑 **[UCAN Visualizer](https://github.com/gitsofaryan/UCANs-for-Agentic-AI)** · An interactive graph of how agents delegate access to each other.
- 🌐 **[IPFS Lens](https://github.com/gitsofaryan/IPFS-Lens)** · A 3D map of IPFS nodes with simulated gateway performance metrics.

### Backend and developer tools

- 🔬 **[Memory Leak Debugger](https://github.com/gitsofaryan/memory-leak-debugger)** · Compare Node.js heap snapshots and follow the references keeping an object alive.
- 📦 **[Weploy](https://github.com/gitsofaryan/Weploy)** · Fetch a GitHub repository, store it in S3 and queue the next processing step in SQS.
- 🛠️ **[urunc CI Dashboard](https://github.com/gitsofaryan/urunc-ci-dashboard)** · See which tests keep failing across GitHub Actions runs.
- 🗃️ **[QueryForge](https://github.com/gitsofaryan/QueryForge)** · A Vue and CodeMirror SQL playground with sample tables, query history and basic `SELECT` support.

### Real-time and web applications

- 📍 **[Norby](https://github.com/gitsofaryan/Norby)** · Start a neighborhood chess game, approve join requests and talk over WebRTC. WebSockets and Redis keep the map in sync.
- ✍️ **[Collaborative Editor](https://github.com/gitsofaryan/collab-p2p)** · Synchronize edits between browsers with Yjs and WebRTC.
- 🎥 **[Cueframe](https://github.com/gitsofaryan/cueframe)** · Record a video while following a word-by-word teleprompter in the browser.
- 📄 **[ATS100](https://github.com/gitsofaryan/ats100)** · Upload a PDF résumé for section-by-section feedback and an ATS compatibility estimate. [Demo](https://ats100x.vercel.app/)
- 🇮🇳 **[MGNREGA Dashboard](https://github.com/gitsofaryan/MNREGA)** · Explore district employment data in Hindi or English, with cached results for unreliable connections.

[Browse the full project index ↓](#project-index)

## Open source contributions

- **OpenSRE** · [Made CLI commands available inside the interactive shell](https://github.com/Tracer-Cloud/opensre/pull/1531) and [added tests for the Lambda client](https://github.com/Tracer-Cloud/opensre/pull/1028).
- **Cove** · [Automated mobile binding generation](https://github.com/bitcoinppl/cove/pull/704) and [covered nested multisig descriptors in wallet tests](https://github.com/bitcoinppl/cove/pull/692).
- **CircuitVerse** · [Refactored simulator code for TypeScript](https://github.com/CircuitVerse/cv-frontend-vue/pull/477) and [added a Tauri release workflow](https://github.com/CircuitVerse/cv-frontend-vue/pull/503).
- **Storacha** · [Reworked the space management interface and onboarding flow](https://github.com/storacha/console-toolkit/pull/14).
- **Cilium** · [Documented a missing routing configuration option](https://github.com/cilium/cilium/pull/40873).
- **Open Source Society** · [Automated contributor greetings and issue labels for NotesVault](https://github.com/opensource-society/notesvault/pull/264).

[Browse merged pull requests across other repositories →](https://github.com/pulls?q=is%3Apr+author%3Agitsofaryan+is%3Amerged+is%3Apublic+-user%3Agitsofaryan)

## Engineering experience

- **Protocol Labs (PLDG Cohort 6)** · Worked on the Akave PyTorch integration, from [the initial proposal](https://github.com/akave-ai/akave-pldg/pull/4) through [testing and integration](https://medium.com/%40arien7/week-9-10-at-pldg-taking-decentralized-ml-from-prototype-to-merge-ready-system-eb4024a435fb).
- **micro1** · Turned screen recordings and bug reports into coding tasks. I wrote regression tests to check both the reported bug and features a fix might break.
- **GoQuant** · Worked on Bitget REST and WebSocket feeds in C# during backend training, keeping a local order book in sync with market updates.

## Writing

- [Getting a PyTorch data pipeline ready for review](https://medium.com/%40arien7/week-9-10-at-pldg-taking-decentralized-ml-from-prototype-to-merge-ready-system-eb4024a435fb)
- [How we built the Akave O3 integration](https://medium.com/%40arien7/week-7-8-at-pldg-completing-the-pytorch-akave-o3-integration-be5a3e141b51)
- [My first experiments with IPFS at Protocol Labs](https://medium.com/%40arien7/week-2-exploring-ipfs-with-protocol-labs-5610c8cd10e8)
- [From REST APIs to real-time WebSockets in lnprototest](https://medium.com/%40arien7/building-the-backend-for-ln-protocol-test-from-rest-apis-to-real-time-websockets-001714f99a4c)
- [Building the Lightning visualizer frontend](https://medium.com/%40arien7/building-a-real-time-lightning-network-visualizer-frontend-b14111e8d66f)
- [How I got into Summer of Bitcoin](https://medium.com/%40arien7/how-i-yolod-my-way-into-summer-of-bitcoin-chaotic-but-glorious-journey-717f57e7a99b)

[More writing on Medium →](https://medium.com/@arien7)

## Hackathons and recognition

- 🥇 **[Deepfake Detection](https://devpost.com/software/df-detection)** · First place at InnovateHacks 2.0.
- 🌍 **[EarthView AI](https://devpost.com/software/earthview-ai)** · Our team won the [Ethical AI Data Solutions hackathon](https://ethicalaisolutions.devpost.com/updates) with a dashboard for exploring regional climate change.
- 🥉 **[EthicalAI Solutions](https://devpost.com/software/ai-usage-tracker)** · Third place at DiverseHacks for an AI usage tracker.
- 🏅 **[Hope.ai](https://devpost.com/software/hope-pfsz2u)** and **[To-The-Mars](https://devpost.com/software/hivefive5)** · Both earned Top 25 recognition at Bridging The Gap.
- 🚀 **[Stellar-Sender](https://devpost.com/software/stellar-sender)** · Won a domain and an Interview Cake license at Learn 2 Build 2024.

<details>
<summary><strong>All 24 Devpost projects</strong> · individual and team submissions</summary>

**Developer tools and learning**<br>
[Duo Strace](https://devpost.com/software/duo-strace-auditing-ai-agents) · [CodeSpace](https://devpost.com/software/codespace-mau6s9) · [CodeBoard](https://devpost.com/software/codeboard-enycth) · [AI Cloud Resource Management](https://devpost.com/software/informatica)

**AI and accessibility**<br>
[ATS 100](https://devpost.com/software/ats-100) · [Echo](https://devpost.com/software/echo-wi8bya) · [InSignia](https://devpost.com/software/insignia-s5vftq) · [Hope.ai](https://devpost.com/software/hope-pfsz2u) · [AI Draw](https://devpost.com/software/ai-draw-7lfvt2) · [Deepfake Detection](https://devpost.com/software/df-detection) · [EthicalAI Solutions](https://devpost.com/software/ai-usage-tracker)

**Space, environment and sensors**<br>
[EarthView AI](https://devpost.com/software/earthview-ai) · [SeismoShield](https://devpost.com/software/seismoshield) · [Stellar-Sender](https://devpost.com/software/stellar-sender) · [To-The-Mars](https://devpost.com/software/hivefive5)

**Finance and Web3**<br>
[Impact Ledger](https://devpost.com/software/impact-ledger) · [BitQuine](https://devpost.com/software/bitquine-lightning-fast-bitcoin-trading-ai) · [AI-NFT Hub](https://devpost.com/software/ai-nft-hub) · [PatentChain](https://devpost.com/software/patentchain)

**Data, media and everyday tools**<br>
[AI & Jobs](https://devpost.com/software/ai-jobs-oecd-wellbeing-impact-dashboard) · [SpeakUp](https://devpost.com/software/speakup-cwat5i) · [YouTube Video Chaptering](https://devpost.com/software/youtube-video-chaptering) · [WardrobeWhiz](https://devpost.com/software/wardrobewhiz) · [MoodMapper](https://devpost.com/software/moodmapper)

[Hackathon history](https://devpost.com/gitsofaryan/challenges) · [Devpost achievements](https://devpost.com/gitsofaryan/achievements)

</details>

<details>
<summary><strong>More competitions and programs</strong></summary>

- **Eureka! 2024, E-Cell IIT Bombay** · Reached the semifinal round with my team.
- **Cisco thingQbator Hackathon 7.0** · Our team placed in the Top 20.
- **Amazon ML Summer School 2025** · Selected for the program.
- **HackByte** · Contributed [repository analysis](https://github.com/Sujal942/Talk-to-Code/pull/6) and [summaries](https://github.com/Sujal942/Talk-to-Code/pull/5) to [Talk2Code](https://github.com/Sujal942/Talk-to-Code).
- **HackByte 4.0** · Submitted [Agent Commerce](https://github.com/gitsofaryan/Agent-Commerce) with my team.
- **GitLab AI Hackathon** · Built [Duo Strace](https://devpost.com/software/duo-strace-auditing-ai-agents) to trace an agent’s tool calls and failed attempts.
- **Other submissions** · Google Solution Challenge 2024 and [Informatica Data Engineering Hackathon 2024](https://github.com/gitsofaryan/Informatica).

</details>

## Campus and community

I grew up in Panagar, near Jabalpur, and studied Computer Science and Business Systems at **Gyan Ganga Institute of Technology and Sciences, Jabalpur** (B.Tech, 2022–2026).

- **GDG on Campus, GGITS** · Led the chapter in 2024–25. My team organized [Build With AI](https://github.com/gitsofaryan/buildwithai) and Tech Winter Break. I also built a [certificate generator](https://github.com/gitsofaryan/BuildWithAI-Certificates) for the event.
- **XoR** · Founded the community and helped run [Season of XoR](https://github.com/opensource-society/Season-of-XoR), where students picked a track, built a prototype and presented it to peers and mentors.
- **Mentoring** · Served as a project owner and mentor for Gyan Ganga Winter of Code 2025 and mentored a team at [FOSS Hack Jabalpur 2026](https://www.linkedin.com/posts/itsmeaadeesh_fosshack2026-teamdevcore-opensource-activity-7443667740076281856-nxi_).

<details>
<summary><strong>Other community roles</strong></summary>

- Google Cloud Arcade Facilitator, 2025
- UiPath Student Developer Champion, 2025–26
- Outdefine Student Advocate, later promoted to Web3 Champion

</details>

### From participant to judge

In **2023**, my NASA Space Apps team, Magnetic Marvels, [analyzed spacecraft measurements](https://github.com/gitsofaryan/IMF-Magnetic-Reconnection-Analysis) to study magnetic reconnection near Earth. In **2025**, I returned as a **Universal Event Judge**. I was also selected as a Space Apps Navigator in 2025 and 2026.

## Project index

<details>
<summary><strong>Browse 139 repositories across 12 topics</strong> · projects, team submissions and early experiments</summary>

### AI agents and evaluation

[RevisionBench](https://github.com/gitsofaryan/RevisionBench) · [AgentDB](https://github.com/gitsofaryan/AgentDB) · [Agent-Commerce](https://github.com/gitsofaryan/Agent-Commerce) · [rsi-agent](https://github.com/gitsofaryan/rsi-agent) · [llm-court](https://github.com/gitsofaryan/llm-court) · [aegis-ai-runtime](https://github.com/gitsofaryan/aegis-ai-runtime) · [UCANs-for-Agentic-AI](https://github.com/gitsofaryan/UCANs-for-Agentic-AI) · [DS-Star-Mini](https://github.com/gitsofaryan/DS-Star-Mini) · [relevance.ai](https://github.com/gitsofaryan/relevance.ai)

### AI applications

[ats100](https://github.com/gitsofaryan/ats100) · [interview-room](https://github.com/gitsofaryan/interview-room) · [shipyou.dev](https://github.com/gitsofaryan/shipyou.dev) · [Echo](https://github.com/gitsofaryan/Echo) · [eaten](https://github.com/gitsofaryan/eaten) · [naomi](https://github.com/gitsofaryan/naomi) · [tripy](https://github.com/gitsofaryan/tripy) · [rio](https://github.com/gitsofaryan/rio) · [Astrotarot](https://github.com/gitsofaryan/Astrotarot) · [Pdf-Gpt](https://github.com/gitsofaryan/Pdf-Gpt) · [Shorts-SaaS](https://github.com/gitsofaryan/Shorts-SaaS) · [ImagineCup2024](https://github.com/gitsofaryan/ImagineCup2024) · [Immedicure_assignment](https://github.com/gitsofaryan/Immedicure_assignment) · [LegalBot](https://github.com/gitsofaryan/LegalBot)

### Machine learning and computer vision

[akave-pytorch-o3](https://github.com/gitsofaryan/akave-pytorch-o3) · [ISL](https://github.com/gitsofaryan/ISL) · [FitBytes](https://github.com/gitsofaryan/FitBytes) · [Awesome-Hand-Gestures](https://github.com/gitsofaryan/Awesome-Hand-Gestures) · [DF-Detection](https://github.com/gitsofaryan/DF-Detection) · [dd](https://github.com/gitsofaryan/dd) · [Deepface](https://github.com/gitsofaryan/Deepface) · [Customer-Satisfaction-MLOPS](https://github.com/gitsofaryan/Customer-Satisfaction-MLOPS) · [img](https://github.com/gitsofaryan/img)

### Bitcoin, Web3 and distributed storage

[lightning-event-viewer](https://github.com/gitsofaryan/lightning-event-viewer) · [p2pool-ns3-sim](https://github.com/gitsofaryan/p2pool-ns3-sim) · [SOB-25](https://github.com/gitsofaryan/SOB-25) · [IPFS-Lens](https://github.com/gitsofaryan/IPFS-Lens) · [blockchain-wallet](https://github.com/gitsofaryan/blockchain-wallet) · [Solcarbondapp](https://github.com/gitsofaryan/Solcarbondapp) · [Impact-Ledger](https://github.com/gitsofaryan/Impact-Ledger) · [carbon0](https://github.com/gitsofaryan/carbon0) · [GoGreen](https://github.com/gitsofaryan/GoGreen) · [OnChain-HFT](https://github.com/gitsofaryan/OnChain-HFT) · [Dakar-Bitcoin-Hack](https://github.com/gitsofaryan/Dakar-Bitcoin-Hack) · [StellerSender](https://github.com/gitsofaryan/StellerSender) · [cove-t](https://github.com/gitsofaryan/cove-t)

### Backend, infrastructure and developer tools

[memory-leak-debugger](https://github.com/gitsofaryan/memory-leak-debugger) · [Weploy](https://github.com/gitsofaryan/Weploy) · [urunc-ci-dashboard](https://github.com/gitsofaryan/urunc-ci-dashboard) · [copa-wiz](https://github.com/gitsofaryan/copa-wiz) · [opensre-whatsapp-bridge](https://github.com/gitsofaryan/opensre-whatsapp-bridge) · [Duptime](https://github.com/gitsofaryan/Duptime) · [QueryForge](https://github.com/gitsofaryan/QueryForge) · [Rest_Api](https://github.com/gitsofaryan/Rest_Api) · [renovate-playground](https://github.com/gitsofaryan/renovate-playground) · [migpqc](https://github.com/gitsofaryan/migpqc) · [Hacktoberfest-Projects-2025](https://github.com/gitsofaryan/Hacktoberfest-Projects-2025) · [FeedDetox.ext](https://github.com/gitsofaryan/FeedDetox.ext) · [Github-Search-App](https://github.com/gitsofaryan/Github-Search-App) · [WedDCompiler](https://github.com/gitsofaryan/WedDCompiler)

### Real-time collaboration and social apps

[Norby](https://github.com/gitsofaryan/Norby) · [collab-p2p](https://github.com/gitsofaryan/collab-p2p) · [codespace](https://github.com/gitsofaryan/codespace) · [gitLive](https://github.com/gitsofaryan/gitLive) · [Xeditor](https://github.com/gitsofaryan/Xeditor) · [CodeBoard](https://github.com/gitsofaryan/CodeBoard) · [MessageBoard](https://github.com/gitsofaryan/MessageBoard) · [CHATMOUS](https://github.com/gitsofaryan/CHATMOUS) · [Duo](https://github.com/gitsofaryan/Duo) · [Vichaar](https://github.com/gitsofaryan/Vichaar)

### Data science and space

[IMF-Magnetic-Reconnection-Analysis](https://github.com/gitsofaryan/IMF-Magnetic-Reconnection-Analysis) · [IMF-Vector-Analysis](https://github.com/gitsofaryan/IMF-Vector-Analysis) · [To-The-Mars](https://github.com/gitsofaryan/To-The-Mars) · [Informatica](https://github.com/gitsofaryan/Informatica) · [Data-Analysis](https://github.com/gitsofaryan/Data-Analysis) · [21days](https://github.com/gitsofaryan/21days) · [WeatherForecast](https://github.com/gitsofaryan/WeatherForecast) · [Analyzer](https://github.com/gitsofaryan/Analyzer) · [meta_analyzer](https://github.com/gitsofaryan/meta_analyzer)

### Finance and business software

[shop-telemetry](https://github.com/gitsofaryan/shop-telemetry) · [PMS-Accounts](https://github.com/gitsofaryan/PMS-Accounts) · [BillBook](https://github.com/gitsofaryan/BillBook) · [Fin-Litera](https://github.com/gitsofaryan/Fin-Litera) · [quanta-trade-insight](https://github.com/gitsofaryan/quanta-trade-insight) · [trade_mcp](https://github.com/gitsofaryan/trade_mcp) · [CryptoPrice-FrontEndWEB-](https://github.com/gitsofaryan/CryptoPrice-FrontEndWEB-) · [onlineshop](https://github.com/gitsofaryan/onlineshop) · [mandi.ai](https://github.com/gitsofaryan/mandi.ai) · [ColdPlay](https://github.com/gitsofaryan/ColdPlay)

### Civic tech and community

[MNREGA](https://github.com/gitsofaryan/MNREGA) · [RescueRelief](https://github.com/gitsofaryan/RescueRelief) · [QuickRsescue](https://github.com/gitsofaryan/QuickRsescue) · [SIH23](https://github.com/gitsofaryan/SIH23) · [sambhidhaan](https://github.com/gitsofaryan/sambhidhaan) · [buildwithai](https://github.com/gitsofaryan/buildwithai) · [BuildWithAI-Certificates](https://github.com/gitsofaryan/BuildWithAI-Certificates) · [EventSite](https://github.com/gitsofaryan/EventSite) · [mh-hackThePlan](https://github.com/gitsofaryan/mh-hackThePlan) · [student_portal_webD.](https://github.com/gitsofaryan/student_portal_webD.)

### Creative tools and personal apps

[cueframe](https://github.com/gitsofaryan/cueframe) · [moments](https://github.com/gitsofaryan/moments) · [witty](https://github.com/gitsofaryan/witty) · [Sketch-Me](https://github.com/gitsofaryan/Sketch-Me) · [Pomodoro](https://github.com/gitsofaryan/Pomodoro) · [VueNotes](https://github.com/gitsofaryan/VueNotes) · [MiniDocs](https://github.com/gitsofaryan/MiniDocs) · [blog-Website](https://github.com/gitsofaryan/blog-Website) · [my-gym-diet](https://github.com/gitsofaryan/my-gym-diet) · [FW26](https://github.com/gitsofaryan/FW26) · [Who-Cares](https://github.com/gitsofaryan/Who-Cares) · [SnapView](https://github.com/gitsofaryan/SnapView) · [Quotify](https://github.com/gitsofaryan/Quotify) · [Movies-Hub](https://github.com/gitsofaryan/Movies-Hub) · [TextViewer](https://github.com/gitsofaryan/TextViewer)

### Portfolio and web experiments

[arien.dev](https://github.com/gitsofaryan/arien.dev) · [PortFolio](https://github.com/gitsofaryan/PortFolio) · [PORTFOLIO1](https://github.com/gitsofaryan/PORTFOLIO1) · [twitter](https://github.com/gitsofaryan/twitter) · [LOGIN_PAGE](https://github.com/gitsofaryan/LOGIN_PAGE) · [IndependenceDay](https://github.com/gitsofaryan/IndependenceDay) · [HNY2023](https://github.com/gitsofaryan/HNY2023) · [hny_2023](https://github.com/gitsofaryan/hny_2023) · [Happy-holi](https://github.com/gitsofaryan/Happy-holi) · [valentine-week](https://github.com/gitsofaryan/valentine-week) · [Todo-React](https://github.com/gitsofaryan/Todo-React) · [Todo-Next](https://github.com/gitsofaryan/Todo-Next) · [Todo-vue3](https://github.com/gitsofaryan/Todo-vue3) · [todo-app](https://github.com/gitsofaryan/todo-app) · [git_tutorial](https://github.com/gitsofaryan/git_tutorial) · [games](https://github.com/gitsofaryan/games) · [Lottery-Game-](https://github.com/gitsofaryan/Lottery-Game-) · [Cannon](https://github.com/gitsofaryan/Cannon)

### Learning, proposals and other experiments

[DSA-Core](https://github.com/gitsofaryan/DSA-Core) · [C-PROGRAMS](https://github.com/gitsofaryan/C-PROGRAMS) · [TCS_Python](https://github.com/gitsofaryan/TCS_Python) · [Mini_python_projects](https://github.com/gitsofaryan/Mini_python_projects) · [LFX](https://github.com/gitsofaryan/LFX) · [gsoc-proposals](https://github.com/gitsofaryan/gsoc-proposals) · [Freelance](https://github.com/gitsofaryan/Freelance) · [freelancing](https://github.com/gitsofaryan/freelancing)

</details>

## Connect

[![Portfolio](https://img.shields.io/badge/Portfolio-arien.vercel.app-134e4a?style=flat-square)](https://arien.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Aryan_Jain-0A66C2?style=flat-square)](https://www.linkedin.com/in/aryan-jain07/)
[![Devpost](https://img.shields.io/badge/Devpost-gitsofaryan-003E54?style=flat-square)](https://devpost.com/gitsofaryan)
[![Medium](https://img.shields.io/badge/Medium-arien7-24292f?style=flat-square)](https://medium.com/@arien7)

[Email me](mailto:mail.aryan.jain07@gmail.com) · [Résumé](https://arien.vercel.app/resume) · [All repositories](https://github.com/gitsofaryan?tab=repositories)
