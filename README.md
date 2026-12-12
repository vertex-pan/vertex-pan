# Hi there, I'm Irvan Prastyo 👋

<p align="left">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&color=C6F432&width=480&lines=Fullstack+%26+Game+Server+Developer;C%2B%2B+ARK+Plugin+Engineer;Laravel+%26+Go+Realtime+Backend;Flutter+%26+Tauri+v2+Builder;Web3+%26+On-Chain+Game+Developer" alt="Typing SVG" />
  </a>
</p>

![Profile Views](https://komarev.com/ghpvc/?username=vertex-pan&color=84cc16&style=flat-square)

I build end-to-end digital products and high-traffic server ecosystems, spanning **C++ game server plugins (ARK: Survival Evolved)**, **Laravel & Go real-time backends**, **Flutter mobile & desktop apps**, **Tauri v2 (Rust)** desktop tools, and **Web3 / on-chain applications**.

---

### 🌐 Live Portfolio & Deployed Products

[![Portfolio](https://img.shields.io/badge/Portfolio-kodebapak.com-C6F432?style=for-the-badge&logo=svelte&logoColor=090B0E)](https://kodebapak.com/)
[![LokaWeb](https://img.shields.io/badge/LokaWeb-ark.lokagamers.com-orange?style=for-the-badge&logo=laravel)](https://ark.lokagamers.com/)
[![SapaJalan](https://img.shields.io/badge/SapaJalan-sapajalan.web.id-10B981?style=for-the-badge&logo=go&logoColor=white)](https://sapajalan.web.id/)
[![RangeDrift](https://img.shields.io/badge/RangeDrift-drift.woundcare.fun-6366F1?style=for-the-badge&logo=solana&logoColor=white)](https://drift.woundcare.fun/)
[![Ironhearth Raid](https://img.shields.io/badge/Ironhearth_Raid-game.woundcare.fun-EF4444?style=for-the-badge&logo=gamepad&logoColor=white)](https://game.woundcare.fun/)

---

### 🚀 Active Projects (Synced with kodebapak.com)

| Domain | Project | Stack | Live / Repo |
| --- | --- | --- | --- |
| **Lokagamers & ARK** | **LokaWeb** | Laravel 13, PHP 8.3, Tailwind 4, Redis, Steam/Discord OAuth | [ark.lokagamers.com](https://ark.lokagamers.com) |
| **Lokagamers & ARK** | **Loka ASE C++ Plugin Suite** | 17+ Native C++ Plugins (LokaShop, LokaCrossChat, LokaCloud, LokaPVP, etc.) | Private Cluster |
| **Lokagamers & ARK** | **ARK-Loka-BOT** | Node.js, discord.js 14, Sapphire, RCON, Gemini AI | Private |
| **Lokagamers & ARK** | **LokaGamers App v2** | Flutter, Dart, Riverpod, GoRouter | Private |
| **SapaJalan** | **SapaJalan Mobile & Desktop** | Flutter, Dart, Maps & Routing, East Java Regions | [sapajalan.web.id](https://sapajalan.web.id) |
| **SapaJalan** | **SapaJalan Go Realtime Engine** | Go 1.27, WebSocket, SQLite | Private |
| **SapaJalan** | **SapaJalan Indonesia Backend** | Laravel 13, PHP 8.3 | [sapajalan.web.id](https://sapajalan.web.id) |
| **Mobile & Business** | **Woundcare Operational App** | Flutter, Dart, Firebase Firestore, Provider | [laporan-woundcare](https://github.com/vertex-pan/laporan-woundcare) |
| **Mobile & Business** | **InventGoldenGroup** | Flutter, Dart, Multi-branch Windows Desktop | Private |
| **Desktop & Tauri** | **HongMuse** | Tauri v2, Rust, TypeScript, Vite | Private |
| **Desktop & Tauri** | **Kodebapak** | Tauri v2, Rust, Svelte 5, Tailwind CSS 4, Threlte 3D | [kodebapak.com](https://kodebapak.com) |
| **Hackathon & Web3** | **RangeDrift** | Next.js 15, TypeScript, Solana Web3.js, CLMM Backtester | [drift.woundcare.fun](https://drift.woundcare.fun) · [Repo](https://github.com/vertex-pan/rangedrift) |
| **Hackathon & Web3** | **Ironhearth Raid** | Gno.land (`onyx-1`), TypeScript, WebAudio, 2D Arena | [game.woundcare.fun](https://game.woundcare.fun) · [Repo](https://github.com/vertex-pan/ironhearth-raid) |
| **Hackathon & Web3** | **TavernBounty** | Gno.land (`onyx-1`), Native GNOT Escrow Quest Board | [Repo](https://github.com/vertex-pan/tavernbounty) |
| **Hackathon & Web3** | **Raenest Global Bounty** | Remotion 4, React, TypeScript (16:9 & 9:16) | Superteam Earn |

---

### 🏛️ System Architecture (Game Cluster & Web Ecosystem)

```mermaid
graph TD
    classDef default fill:#1e1e24,stroke:#444,stroke-width:2px,color:#fff;
    classDef highlight fill:#f59e0b,stroke:#d97706,stroke-width:2px,color:#000;
    classDef storage fill:#2563eb,stroke:#1d4ed8,stroke-width:2px,color:#fff;

    subgraph Infrastructure [Server Nodes Layout]
        MainNode[Main Server: Intel Xeon]
        TestNode[Tester Server: AMD EPYC]
        SupportNode[Support Server: Intel Xeon VM]
    end

    subgraph Game_Cluster [ARK Game Server Node]
        ASM[ARK Server Manager - ASM] -->|Administers & Deploys| GameServer[ARK Game Process]
        GameServer <-->|Low-Level Hooks| Plugins[C++ Plugins: LokaCrossChat, LokaCloud, LokaShop, LokaPVP]
    end

    subgraph Data_Extraction [Asset Extraction Pipeline]
        Assets[(ARK Game Files .uasset)] -->|Reads Assets| Purlovia[Purlovia Python Extractor]
        Purlovia -->|Generates JSON & Rates Config| Configs[Static Configs & rates.ini]
    end

    subgraph Database [Database Layer]
        MySQL[(MySQL Databases)]
    end

    subgraph Web_Services [Web Backend & Management]
        Laravel[LokaWeb Laravel 13 Dashboard]
        Gateways[PayPal & Sociabuzz APIs] -->|Automated Webhooks| Laravel
    end

    subgraph Clients [User Interfaces]
        Flutter[Flutter Mobile Client]
        Discord[ARK-Loka-BOT Discord]
    end

    Configs -->|Served by Web / Whitelisted URL| Laravel
    GameServer -->|Downloads rates.ini| Configs
    Plugins <-->|Live SQL Stacking & Player Data| MySQL
    Laravel <-->|Eloquent ORM & Web State DB| MySQL
    Laravel -->|RCON Command Delivery| GameServer
    Flutter <-->|REST API & WebView Session Bridge| Laravel
    Discord <-->|RCON Status Polling & Chat Broadcast| GameServer

    class Laravel,Flutter,Plugins highlight;
    class MySQL,Assets storage;
```

---

### 🛠️ Languages & Technologies

- **Systems & Game Plugins:** C++, Rust (Tauri v2), Gno.land
- **Backend & Real-Time:** PHP 8.3 (Laravel 13), Go 1.27 (WebSocket / SQLite), Node.js, Python
- **Frontend & Mobile:** TypeScript, Svelte 5, Next.js / React, Flutter / Dart, Tailwind CSS
- **Databases & Infra:** MySQL, Redis, SQLite, Firebase Firestore, Cloudflare Tunnel

---

### 🖥️ Infrastructure & Cluster Specs

| Server Node | Operating System | CPU Processor | Installed RAM | Hardware / Motherboard |
| --- | --- | --- | --- | --- |
| **Main Production** | Windows Server 2022 Std | Intel Xeon E-2388G @ 3.20GHz (8C/16T) | 64.0 GB | ASRockRack E3C252D4U-2T/OVH |
| **Tester & Dev** | Windows Server 2022 Std | AMD EPYC 4344P @ 3.80GHz (8C/16T) | 64.0 GB | ASRockRack B650D4U |
| **Support & Utility** | Windows 10 Pro | Intel Xeon E5-2698 v4 @ 2.20GHz (8 Cores) | 32.0 GB | VMware Virtual Machine |

---

### 📲 Connect

[![Portfolio](https://img.shields.io/badge/Portfolio-kodebapak.com-C6F432?style=for-the-badge&logo=google-chrome&logoColor=090B0E)](https://kodebapak.com/)
[![LokaGamers](https://img.shields.io/badge/LokaGamers-ark.lokagamers.com-orange?style=for-the-badge&logo=laravel)](https://ark.lokagamers.com/)
[![Discord](https://img.shields.io/badge/Discord-Join_Hub-7289DA?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/lokagamers)
[![YouTube](https://img.shields.io/badge/YouTube-@lokagamersofficial-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@lokagamersofficial)
[![Instagram](https://img.shields.io/badge/Instagram-lokagamers-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](http://instagram.com/lokagamers)
[![X](https://img.shields.io/badge/X-lokagamers-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/lokagamers)
[![TikTok](https://img.shields.io/badge/TikTok-@lokagamers-000000?style=for-the-badge&logo=tiktok&logoColor=white)](https://www.tiktok.com/@lokagamers)

---

### 📈 GitHub Stats

<p align="left">
  <img src="https://github-stats-extended.vercel.app/api?username=vertex-pan&show_icons=true&theme=material-palenight" height="195" alt="GitHub Stats" />
  <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=vertex-pan&layout=compact&theme=material-palenight&langs_count=6" height="195" alt="Top Languages" />
</p>

<p align="left">
  <img src="https://streak-stats.demolab.com/?user=vertex-pan&theme=material-palenight" height="195" alt="GitHub Streak Stats" />
</p>
