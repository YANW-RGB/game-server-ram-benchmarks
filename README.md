# Game Server RAM Sizing Formulas, Firewall Ports & SteamCMD Cheat Sheet (2026)



[![HOL Guard](https://hol.org/api/registry/badges/plugin?slug=io.github.yanw-rgb%2Fcooprank-mcp&metric=release&format=svg)](https://hol.org/registry/plugins/io.github.yanw-rgb%2Fcooprank-mcp?utm_source=hol_marketplace&utm_medium=plugins_badge&utm_campaign=plugins&utm_content=io.github.yanw-rgb%2Fcooprank-mcp)
[![M8ven Score](https://m8ven.ai/badge/mcp/yanw-rgb-game-server-ram-benchmarks-6w7mfd?v=86a1f5ed52e01546eb5c2be640d9ac93)](https://m8ven.ai/mcp/yanw-rgb-game-server-ram-benchmarks-6w7mfd?s=readme)


> Open, neutral reference sheet maintained by [CoopRank](https://cooprank.com/en) covering **72 Docker-verified multiplayer dedicated servers**, **24 RAM sizing formulas**, verified **TCP/UDP firewall ports**, **Linux UFW commands**, and **SteamCMD App IDs** (Vanilla vs. Modded).
>
> - Verified 72-Game TCP/UDP Ports & UFW Directory: https://cooprank.com/en/ports
> - Open 2026 RAM, Ports & Cloud/VPS Benchmark Dataset (CC-BY 4.0): https://cooprank.com/en/benchmarks
> - Public Open Benchmark JSON API (CORS-Enabled, CC-BY 4.0): `https://cooprank.com/api/benchmarks` (supports `?game=palworld`)
> - Live Interactive RAM Calculator & Cloud vs. DIY VPS Price Comparison: https://cooprank.com/en/compare
> - Free Zero-Login Admin Tools (Java 21 Aikar Flags, PalWorldSettings.ini, Ping Radar): https://cooprank.com/en/tools
> - **Free Embeddable Live TCP Server Status SVG Badge**: https://cooprank.com/en/tools?tab=status (e.g. `https://cooprank.com/api/badge?live=1&ip=mc.hypixel.net&name=Hypixel`)
> - Step-by-Step Setup, Error-Fix & Buying Guides (159 Multilingual Troubleshooting, Hosting & Day-0 Pre-Launch Guides for **StarRupture**, **Railborn**, **Westlanders**, and **Subnautica 2** across 5 languages: `English /en`, `Deutsch /de (EUR €)`, `简体中文 /zh`, `繁體中文 /zh-TW`, `日本語 /ja`, incl. `best-pebblehost-alternative-2026`): https://cooprank.com/en/guides
> - 60s Managed Cloud Hosting (72 Games · 16 Global Hubs · Unlimited Slots): https://cooprank.com/en/cloud
> - Machine-Readable Knowledge Base (`llms.txt` / `llms-full.txt` / RSS): https://cooprank.com/llms.txt | https://cooprank.com/llms-full.txt | https://cooprank.com/feed.xml
> - Live Public Read-Only MCP Endpoint (`v1.3.0` · `MCP 2025-03-26` · 6 Tools): `https://cooprank.com/api/mcp` ([Discovery Manifest](https://cooprank.com/.well-known/mcp.json))
> - Official MCP Registry (`io.github.YANW-RGB/cooprank-mcp`, v1.3.0): https://registry.modelcontextprotocol.io/v0.1/servers?search=cooprank ([`server.json`](./server.json) included in repo root)
> - Verified MCP Trust Indexes: [mcptry (100/100 · Security A)](https://mcptry.com/servers/io.github.YANW-RGB/cooprank-mcp) · [Glama (Grade A)](https://glama.ai/mcp/connectors/io.github.YANW-RGB/cooprank-mcp) · [Serverdex (#18 Games)](https://serverdex.io/server/io-github-yanw-rgb-cooprank-mcp) · [SealKeeper (5/5 OK)](https://sealkeeper.run/agents/cooprank.com/cooprank-com) · [M8ven Trust Index](https://m8ven.ai/mcp/yanw-rgb/game-server-ram-benchmarks)
> - **Awesome MCP Servers (mcpservers.org Approved)**: https://mcpservers.org/servers/yanw-rgb/game-server-ram-benchmarks
> - **SaaSHub (Officially Verified)**: https://www.saashub.com/cooprank
> - Official Engineering Blog (Hashnode) & Dev.to: https://cooprank.hashnode.dev | https://dev.to/saner_yan_8f4c566f7dced53
> - Enshrouded, Icarus & Valheim 2026 RAM/CPU/Port Benchmarks (Hashnode): https://cooprank.hashnode.dev/enshrouded-icarus-valheim-dedicated-servers-in-2026-real-ram-cpu-port-benchmarks-stop-guessing-slots
> - HostingSeekers Verified Profile: https://www.hostingseekers.com/company/cooprank/detail
> - Product Hunt: https://www.producthunt.com/products/cooprank
> - Official YouTube Tutorials (`@cooprank`): https://www.youtube.com/@cooprank
> - VibeRank: https://viberank.dev/apps/CoopRank
> - Listed on AlternativeTo: https://alternativeto.net/software/cooprank/about/
> - Community & Mod Troubleshooting Discord: https://discord.gg/c6J82eA5bE

---

## Quick-Reference RAM, Ports & Free Config Tools (2026)

| Game | Recommended Dedicated RAM | Default Ports | Free Online Config Generator | 60s Cloud Deploy |
| :--- | :--- | :--- | :--- | :--- |
| **Minecraft (Vanilla / Modded)** | `4 GB – 16 GB` | `TCP 25565` | [Aikar / ZGC Flags Generator](https://cooprank.com/en/tools/minecraft-flags-generator) | [Deploy ($6.99+/mo)](https://cooprank.com/en/cloud/minecraft) |
| **Palworld 1.0** | `16 GB – 32 GB` | `UDP 8211, TCP 8212` | [PalWorldSettings.ini Builder](https://cooprank.com/en/tools/palworld-settings-generator) | [Deploy ($21.99+/mo)](https://cooprank.com/en/cloud/palworld) |
| **Project Zomboid (B41/B42)** | `8 GB – 16 GB` | `UDP 16261–16262` | [Workshop Mod ID Extractor](https://cooprank.com/en/tools/zomboid-mod-config-generator) | [Deploy ($11.99+/mo)](https://cooprank.com/en/cloud/project-zomboid) |
| **7 Days to Die 1.0** | `8 GB – 16 GB` | `TCP/UDP 26900–26902` | [serverconfig.xml Generator](https://cooprank.com/en/tools/7dtd-serverconfig-generator) | [Deploy ($11.99+/mo)](https://cooprank.com/en/cloud/7days) |
| **Valheim** | `4 GB – 8 GB` | `UDP 2456–2458` | [Valheim Start Script Builder](https://cooprank.com/en/tools/valheim-server-config-generator) | [Deploy ($6.99+/mo)](https://cooprank.com/en/cloud/valheim) |
| **Enshrouded** | `8 GB – 16 GB` | `UDP 15636–15637` | [enshrouded_server.json Builder](https://cooprank.com/en/tools/enshrouded-server-config-generator) | [Deploy ($11.99+/mo)](https://cooprank.com/en/cloud/enshrouded) |

Full 72-game port directory & UFW/Firewalld/Windows rules: https://cooprank.com/en/ports · All 12 free server config generators: https://cooprank.com/en/tools · Zero-overselling isolated cloud VMs (7-day auto-destroy pass & 7-day fault refund): https://cooprank.com/en/cloud

---

## 1. Real-World RAM Sizing Formulas (Core Co-op Titles)

General sizing rule used across CoopRank benchmarks:

```text
Recommended RAM (GB) = Base RAM + (Concurrent Players × Per-Player Overhead) + Modpack Overhead
```

> Always reserve **1–1.5 GB** for the Linux OS / container runtime (e.g., on an 8 GB Minecraft or Project Zomboid server, set `-Xmx6.5G` or `-Xmx7G`, never `-Xmx8G`).

| Game | Base Formula | 4 Players (Vanilla) | 8 Players (Vanilla) | 8 Players (Heavy Modpack) | Popular Modpacks / Frameworks | Live Benchmark |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Minecraft (Java / Bedrock)** | `2 GB + 0.2 GB/p` | 4 GB | 4–6 GB | 12–16 GB | Paper, Fabric, ATM10, RLCraft, Create | [Compare](https://cooprank.com/en/games/minecraft) |
| **Palworld** | `8 GB + 0.6 GB/p` | 12 GB | 16 GB | 16–32 GB | UE4SS, Multi-Base Guilds | [Compare](https://cooprank.com/en/games/palworld) |
| **Rust** | `8 GB + 0.15 GB/p` | 8–12 GB (2500 map) | 12–16 GB (3500+ map) | 16–32 GB | Oxide / uMod, Carbon | [Compare](https://cooprank.com/en/games/rust) |
| **ARK: Survival Ascended (ASA)** | `12 GB + 0.35 GB/p` | 16 GB | 16–24 GB | 32 GB | CurseForge Crossplay Mods | [Compare](https://cooprank.com/en/games/ark-survival-ascended) |
| **Valheim** | `2 GB + 0.25 GB/p` | 4 GB | 4–8 GB | 8–16 GB | BepInEx, Valheim Plus | [Compare](https://cooprank.com/en/games/valheim) |
| **Enshrouded** | `6 GB + 0.5 GB/p` | 8–12 GB | 16 GB | 16 GB | Large Voxel Builds | [Compare](https://cooprank.com/en/games/enshrouded) |
| **7 Days to Die (1.0+)** | `4 GB + 0.4 GB/p` | 8 GB (6k map) | 8–12 GB (8k RWG) | 16 GB | Darkness Falls, Undead Legacy | [Compare](https://cooprank.com/en/games/7-days-to-die) |
| **Satisfactory (1.0)** | `4 GB + 0.5 GB/p` | 8 GB | 8–12 GB | 16 GB | Phase 4–5 Megafactories, SMM | [Compare](https://cooprank.com/en/games/satisfactory) |
| **V Rising (1.0+)** | `4 GB + 0.25 GB/p` | 6–8 GB | 8 GB | 16 GB | BepInEx, Bloodcraft | [Compare](https://cooprank.com/en/games/v-rising) |
| **Project Zomboid** | `2 GB + 0.5 GB/p` | 4–8 GB | 8 GB | 16 GB | Brita's, 100+ Workshop Mods | [Compare](https://cooprank.com/en/games/project-zomboid) |
| **Don't Starve Together** | `2 GB + 0.15 GB/p` | 4 GB (Master+Caves) | 4 GB | 4–8 GB | Global Positions, Caves Shard | [Compare](https://cooprank.com/en/games/dont-starve-together) |
| **Factorio (2.0 / Space Age)** | `2 GB + 0.15 GB/p` | 4 GB | 4–8 GB | 8–16 GB | Space Exploration, Krastorio 2 | [Compare](https://cooprank.com/en/games/factorio) |
| **Terraria / tModLoader** | `1.5 GB + 0.1 GB/p` | 4 GB | 4 GB | 4–8 GB | Calamity, Thorium, Magic Storage | [Compare](https://cooprank.com/en/games/terraria) |
| **Counter-Strike 2 (CS2)** | `2 GB + 0.1 GB/p` | 4 GB | 4 GB | 4–8 GB | CounterStrikeSharp, Practice | [Compare](https://cooprank.com/en/games/cs2) |
| **DayZ** | `4 GB + 0.2 GB/p` | 8 GB | 8–12 GB | 16 GB | CF, Expansion, Trader Mods | [Compare](https://cooprank.com/en/games/dayz) |
| **FiveM (GTA V RP)** | `6 GB + 0.18 GB/p` | 8 GB | 8–12 GB | 16–32 GB | QBCore, ESX, txAdmin OneSync | [Compare](https://cooprank.com/en/games/fivem) |

### 2026 EU, East Asia & Global Flat-RAM Pricing & 7-Day Test Pass (Zero Auto-Renew)

Need a dedicated server for a 1-week co-op campaign, modpack benchmark, or monthly group play without slot taxes? CoopRank Cloud provides transparent **flat dedicated RAM** tiers (unlimited player slots, 7-day auto-destroy test pass with zero auto-renew, or monthly):

| Dedicated RAM Tier | DE / FI Direct Hubs (Frankfurt, Nuremberg, Helsinki) | HK & East Asia Direct Hubs (Hong Kong, Shanghai, Guangzhou, Beijing) | Global Multi-Region Hubs (Tokyo, Seoul, Singapore, Sydney, US, UK, São Paulo) |
| :--- | :--- | :--- | :--- |
| **4 GB** | **$2.99 / 7-Day Pass (no auto-renew)** · **$8.99 / mo** | From **$13.49 / mo** | 7-Day Pass from **$7.99** · Monthly from **$25.99** |
| **8 GB** | **$4.29 / 7-Day Pass** · **$14.49 / mo** | **$23.99 / mo** | — |
| **16 GB** | **$7.49 / 7-Day Pass** · **$25.99 / mo** | **$58.99 / mo** | — |
| **32 GB** | **$13.49 / 7-Day Pass** · **$48.99 / mo** | — | — |

- **DE / FI Direct Hubs (Frankfurt, Nuremberg, Helsinki)**: 4 GB **$2.99 / 7-Day Pass (no auto-renew)** · **$8.99 / mo** | 8 GB **$4.29 / 7-Day Pass** · **$14.49 / mo** | 16 GB **$7.49 / 7-Day Pass** · **$25.99 / mo** | 32 GB **$13.49 / 7-Day Pass** · **$48.99 / mo**
- **HK & East Asia Direct Hubs (Hong Kong, Shanghai, Guangzhou, Beijing)**: from **$13.49 / mo** (4 GB) · **$23.99 / mo** (8 GB) · **$58.99 / mo** (16 GB)
- **Global Multi-Region Hubs (Tokyo, Seoul, Singapore, Sydney, US, UK, São Paulo)**: 7-Day Pass from **$7.99** · Monthly from **$25.99**
- **Deutsch (DACH · EUR € · Frankfurt & Nürnberg)**: https://cooprank.com/de · Palworld: https://cooprank.com/de/cloud/palworld · Minecraft: https://cooprank.com/de/cloud/minecraft · StarRupture: https://cooprank.com/de/cloud/starrupture

- Palworld 7-Day Test Pass: https://cooprank.com/en/cloud/palworld?track=weekly_pass&utm_source=github
- Minecraft 7-Day Test Pass: https://cooprank.com/en/cloud/minecraft?track=weekly_pass&utm_source=github
- Project Zomboid 7-Day Test Pass: https://cooprank.com/en/cloud/project-zomboid?track=weekly_pass&utm_source=github
- Free Server Admin & Config Tools: https://cooprank.com/en/tools?utm_source=github

---

### 12 Free Zero-Login Server Config Generators (2026)

- Palworld 1.0 `PalWorldSettings.ini` Visual Generator: https://cooprank.com/en/tools/palworld-settings-generator?utm_source=github
- Minecraft Java 21 Aikar / ZGC Start Script Generator (Exit 137 Guard): https://cooprank.com/en/tools/minecraft-flags-generator?utm_source=github
- Project Zomboid B41/B42 `WorkshopItems` & `Mods` Parser + UDP 16262 Fix: https://cooprank.com/en/tools/zomboid-mod-config-generator?utm_source=github
- 7 Days to Die 1.0 `serverconfig.xml` Visual Builder (Darkness Falls / Crossplay): https://cooprank.com/en/tools/7dtd-serverconfig-generator?utm_source=github
- Valheim Dedicated Server Script Generator (Metal Portals, World Modifiers & BepInEx/Crossplay Guard): https://cooprank.com/en/tools/valheim-server-config-generator?utm_source=github
- Enshrouded `enshrouded_server.json` Generator (v0.7+ `userGroups`, No-Drop Death & Day/Night ns): https://cooprank.com/en/tools/enshrouded-server-config-generator?utm_source=github
- V Rising Dual-JSON Generator (`TeleportBoundItems: false`, Zero Castle Decay & `ClanSize`): https://cooprank.com/en/tools/v-rising-server-config-generator?utm_source=github
- Don't Starve Together `cluster.ini`, Master+Caves & Workshop Mod Lua Generator: https://cooprank.com/en/tools/dst-server-config-generator?utm_source=github
- Icarus `ServerSettings.ini` Generator (Open-World Auto-Resume, Delete Guard & UDP 17777/27015): https://cooprank.com/en/tools/icarus-server-config-generator?utm_source=github
- Terraria & tModLoader `serverconfig.txt` Generator (Calamity Modpath, Secret Seeds & TCP 7777): https://cooprank.com/en/tools/terraria-server-config-generator?utm_source=github
- Factorio 2.0 & Space Age `server-settings.json` Generator (Linux Non-Blocking Saving 60 UPS & UDP 34197): https://cooprank.com/en/tools/factorio-server-config-generator?utm_source=github
- **StarRupture `DSSettings.txt` & `Password.json` Generator (App ID 3809400 / UDP 7777)**: https://cooprank.com/en/tools/starrupture-server-config-generator · German: https://cooprank.com/de/tools/starrupture-server-config-generator

---

## 2. Firewall Ports & SteamCMD App IDs Quick Sheet

Full searchable 72-game directory with 1-click UFW commands: **https://cooprank.com/en/ports** · Structured JSON dataset: [`data/ram-and-ports-2026.json`](./data/ram-and-ports-2026.json)

| Game | Default Public Ports | SteamCMD App ID | Setup & Fix Guides |
| :--- | :--- | :--- | :--- |
| Minecraft (Java / Bedrock) | `TCP 25565` / `UDP 19132` | N/A (Paper / NeoForge) | [Setup](https://cooprank.com/en/guides/minecraft-modpack-server-setup) · [ATM10 Fix](https://cooprank.com/en/guides/minecraft-atm10-jvm-aikar-flags-guide) |
| Palworld | `UDP 8211`, `UDP 27015` | `2394010` | [Setup](https://cooprank.com/en/guides/palworld-dedicated-server-guide) · [Crash Fix](https://cooprank.com/en/guides/palworld-memory-leak-crash-fix) |
| Rust | `UDP 28015`, `UDP 28017`, `TCP 28016` | `258550` | [Setup](https://cooprank.com/en/guides/rust-dedicated-server-setup) · [Wipe Guide](https://cooprank.com/en/guides/rust-oxide-umod-wipe-setup-guide) |
| Valheim | `UDP 2456–2458` | `896660` | [Setup](https://cooprank.com/en/guides/valheim-dedicated-server-guide) · [BepInEx](https://cooprank.com/en/guides/valheim-bepinex-valheim-plus-mod-guide) |
| Enshrouded | `UDP 15636–15637` | `2278520` (Wine) | [Setup](https://cooprank.com/en/guides/enshrouded-dedicated-server-guide) · [Lag Fix](https://cooprank.com/en/guides/enshrouded-high-cpu-lag-fix-guide) |
| ARK: Survival Ascended | `UDP 7777–7778`, `TCP 27020` | `2430930` (Wine) | [Setup](https://cooprank.com/en/guides/ark-survival-ascended-server-guide) · [Crossplay](https://cooprank.com/en/guides/ark-asa-crossplay-mods-cluster-guide) |
| 7 Days to Die (1.0+) | `TCP 26900`, `UDP 26900–26903` | `294420` | [Setup](https://cooprank.com/en/guides/7-days-to-die-dedicated-server-guide) · [Darkness Falls](https://cooprank.com/en/guides/7days-darkness-falls-overhaul-guide) |
| Satisfactory (1.0) | `TCP+UDP 7777` | `1690800` | [Setup](https://cooprank.com/en/guides/satisfactory-dedicated-server-guide) |
| Don't Starve Together | `UDP 10999 (Master)`, `UDP 11000 (Caves)` | `343050` | [Setup](https://cooprank.com/en/guides/dont-starve-together-dedicated-server-guide) |
| V Rising (1.0+) | `UDP 9876–9877` | `1829350` (Wine) | [Setup](https://cooprank.com/en/guides/v-rising-dedicated-server-guide) |
| Project Zomboid | `UDP 16261–16262` | `380870` | [Setup](https://cooprank.com/en/guides/project-zomboid-dedicated-server-guide) · [Mods Fix](https://cooprank.com/en/guides/project-zomboid-build-42-mods-ram-guide) |
| Factorio 2.0 / Space Age | `UDP 34197` | Direct Linux Headless | [Setup](https://cooprank.com/en/guides/factorio-headless-server-guide) |
| Terraria / tModLoader | `TCP 7777` | `1281930` (tModLoader) | [Setup](https://cooprank.com/en/guides/terraria-tmodloader-server-guide) |
| Counter-Strike 2 | `TCP+UDP 27015` | `730` (+ GSLT) | [Setup](https://cooprank.com/en/guides/cs2-dedicated-server-guide) · [RCON/Practice](https://cooprank.com/en/guides/cs2-practice-128-tick-rcon-workshop-guide) |
| DayZ | `UDP 2302`, `UDP 27016` | `223350` | [Setup](https://cooprank.com/en/guides/dayz-dedicated-server-guide) · [DZSA Fix](https://cooprank.com/en/guides/dayz-dzsa-launcher-mods-fix-guide) |
| FiveM (GTA V RP) | `TCP+UDP 30120`, `TCP 40120` | Cfx.re txAdmin | [Setup](https://cooprank.com/en/guides/fivem-gta-rp-server-guide) · [QBCore/OneSync](https://cooprank.com/en/guides/fivem-txadmin-qbcore-onesync-guide) |

---

## 3. Top 10 Dedicated Server Error & Crash Quick-Fix Index (2026)

| Game | Verbatim Error / Symptom | Root Cause & Instant Fix | Full Playbook |
| :--- | :--- | :--- | :--- |
| **Minecraft** | `Exit Code 137` (Silent Crash) | Linux OOM Killer — leave 1.5–2 GB OS headroom below host RAM (`-Xmx6500M` on 8 GB) + Java 21 Aikar flags | [Fix Guide](https://cooprank.com/en/guides/minecraft-exit-code-137-oom-server-fix) |
| **Minecraft** | `Can't keep up! Is the server overloaded?` | Main-thread tick >50ms — run `/spark profiler --timeout 60` & pre-gen 4500 blocks with Chunky | [Fix Guide](https://cooprank.com/en/guides/minecraft-cant-keep-up-is-the-server-overloaded-fix) |
| **Palworld** | `Connection Timed Out` | Open **UDP** `8211` + `27015` (not TCP) in both UFW & cloud Security Group; verify `PublicIP=""` | [Fix Guide](https://cooprank.com/en/guides/palworld-server-connection-timed-out-udp-8211-fix) |
| **Palworld** | Missing from Community Servers List | Add mandatory `EpicApp=PalServer` launch flag + open `UDP 27015` | [Fix Guide](https://cooprank.com/en/guides/palworld-server-not-showing-in-community-list-fix) |
| **Rust** | `Disconnected: EAC Authentication Timed Out` | Sync NTP clock (`timedatectl set-ntp true`), validate SteamCMD `258550`, open `UDP 28017` query port | [Fix Guide](https://cooprank.com/en/guides/rust-server-disconnected-eac-authentication-timed-out-fix) |
| **ARK: ASA** | Mods Not Loading / Console Crossplay Fail | Pass space-free `-mods=ID1,ID2` + `-ServerPlatform=ALL`; verify CurseForge Crossplay badge; 16 GB+ RAM | [Fix Guide](https://cooprank.com/en/guides/ark-asa-server-mods-not-loading-crossplay-fix) |
| **Enshrouded** | Server Not Showing Up / Version Mismatch | Update SteamCMD AppID `2278520`, open `UDP 15636:15637`, connect via Steam Favorites (`IP:15637`) | [Fix Guide](https://cooprank.com/en/guides/enshrouded-server-not-showing-up-version-mismatch-fix) |
| **Valheim** | `Incompatible Version` | Update AppID `896660`, align `public-test` beta branch & r2modman BepInEx profile, drop `-crossplay` | [Fix Guide](https://cooprank.com/en/guides/valheim-incompatible-version-server-update-fix) |
| **Project Zomboid** | `Workshop item version is different` | Stop server cleanly, remove stale `appworkshop_108600.acf`, restart to re-fetch Workshop revisions | [Fix Guide](https://cooprank.com/en/guides/project-zomboid-server-workshop-item-version-different-fix) |
| **7 Days to Die** | `Could not retrieve server info` / EOS Fail | Open `TCP 26900` + `UDP 26900-26903`, set `EACEnabled=true` + `ServerAllowCrossplay=true` + max 8 players | [Fix Guide](https://cooprank.com/en/guides/7-days-to-die-server-eos-crossplay-connection-failed-fix) |

### 2026 High-Priority Error-Fix & Hosting Deep Links

- Full  Error-Fix & Hosting Playbooks Index (Minecraft `Connection reset`, Palworld `EOS Login Timed Out`, Terraria `Found server`, Abiotic Factor, Project Zomboid `UDP 16262`): https://cooprank.com/en/guides
- Custom Server Domains & Free SRV Generator: https://cooprank.com/en/domains
- Game Network Boosters (EN / JP): https://cooprank.com/en/boosters · https://cooprank.com/ja/boosters
- Abiotic Factor Dedicated Server (8 GB · UDP 7777/27015): https://cooprank.com/en/cloud/abiotic-factor
- 7 Days to Die Dedicated Server (8–16 GB · EOS Crossplay): https://cooprank.com/en/cloud/7-days-to-die
- Minecraft `Connection reset` / `getsockopt` Fixes: https://cooprank.com/en/guides/minecraft-java-net-socketexception-connection-reset-fix
- Palworld `EOS Login Timed Out` & `Level.sav` Fixes: https://cooprank.com/en/guides/palworld-eos-login-timed-out-connection-lost-fix
- Project Zomboid `UDP 16262` & Black-Wall Fix: https://cooprank.com/en/guides/project-zomboid-server-terminated-p2p-connection-lost-fix
- Don't Starve Together Master+Caves Fix & Hosting: https://cooprank.com/en/guides/best-dont-starve-together-server-hosting-2026
- StarRupture Day-0 Dedicated Server Guide (SteamCMD App ID 3809400, 16 GB RAM & UDP 7777): https://cooprank.com/en/guides/starrupture-dedicated-server-setup-guide-2026

---

## 4. Query Live Pricing, RAM Formulas, Error Fixes & Ports via Remote MCP (v1.3.0 / MCP 2025-03-26)

CoopRank exposes a **free, public, read-only JSON-RPC 2.0 MCP endpoint** at `https://cooprank.com/api/mcp` (discovery manifest: `https://cooprank.com/.well-known/mcp.json`) rated **100/100 (Security Grade A)** on [mcptry.com](https://mcptry.com/servers/io.github.YANW-RGB/cooprank-mcp) with **6 read-only tools**:
- `list_supported_games` — 24 co-op games with exact RAM formulas
- `estimate_game_server_cost` — live RAM sizing, CoopRank Cloud 60s flat-RAM tier (`managedCloudOption`) & DIY VPS cost comparison
- `get_deployment_guide` — search all **159** multilingual troubleshooting, Day-0 & hosting playbooks (5 languages: EN, DE, ZH, ZH-TW, JA) by `gameSlug` or error `query` (e.g., `"exit code 137"`) with ready-to-run `quickCommand`
- `compare_game_boosters` — verified low-ping GPN boosters (ExitLag / GearUP / WTFast)
- `search_cloud_games` — search all 72 Docker-verified instant-deploy games across 16 global hubs
- `get_server_ports` — lookup TCP/UDP game ports, query/RCON ports & Linux UFW rules

```bash
# Example: Query error-fix commands for Minecraft Exit Code 137
curl -s https://cooprank.com/api/mcp \
-H "Content-Type: application/json" \
-d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_deployment_guide","arguments":{"query":"exit code 137"}}}'
```

---

## License
Benchmark tables, JSON dataset & config snippets are released under **CC-BY 4.0** — feel free to cite with attribution to [CoopRank](https://cooprank.com/en).
