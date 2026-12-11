# Game Server RAM Sizing Formulas, Firewall Ports & SteamCMD Cheat Sheet (2026)

> Open, neutral reference sheet maintained by [CoopRank](https://cooprank.com/en) covering **72 Docker-verified multiplayer dedicated servers**, **24 RAM sizing formulas**, verified **TCP/UDP firewall ports**, **Linux UFW commands**, and **SteamCMD App IDs** (Vanilla vs. Modded).
>
> - Verified 72-Game TCP/UDP Ports & UFW Directory: https://cooprank.com/en/ports
> - Open 2026 RAM, Ports & Cloud/VPS Benchmark Dataset (CC-BY 4.0): https://cooprank.com/en/benchmarks
> - Public Open Benchmark JSON API (CORS-Enabled, CC-BY 4.0): `https://cooprank.com/api/benchmarks` (supports `?game=palworld`)
> - Live Interactive RAM Calculator & Cloud vs. DIY VPS Price Comparison: https://cooprank.com/en/compare
> - Step-by-Step Setup, Troubleshooting & Buying Guides (76 Playbooks): https://cooprank.com/en/guides
> - Machine-Readable Knowledge Base (`llms.txt` / `llms-full.txt` / RSS): https://cooprank.com/llms.txt | https://cooprank.com/llms-full.txt | https://cooprank.com/feed.xml
> - Live Public Read-Only MCP Endpoint (v1.2.0 · 6 Tools): `https://cooprank.com/api/mcp` ([Discovery Manifest](https://cooprank.com/.well-known/mcp.json))
> - Official MCP Registry (`io.github.YANW-RGB/cooprank-mcp`, v1.2.0): https://registry.modelcontextprotocol.io/v0.1/servers?search=cooprank ([`server.json`](./server.json) included in repo root)
> - HostingSeekers Verified Profile: https://www.hostingseekers.com/company/cooprank/detail
> - Product Hunt: https://www.producthunt.com/products/cooprank
> - Official YouTube Tutorials (`@cooprank`): https://www.youtube.com/@cooprank
> - VibeRank: https://viberank.dev/apps/CoopRank
> - Listed on AlternativeTo: https://alternativeto.net/software/cooprank/about/
> - Community & Mod Troubleshooting Discord: https://discord.gg/PsWtzG2NfT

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

## 3. Query Live Pricing, RAM Formulas & Ports via Remote MCP (v1.2.0)

CoopRank exposes a **free, public, read-only JSON-RPC 2.0 MCP endpoint** at `https://cooprank.com/api/mcp` (discovery manifest: `https://cooprank.com/.well-known/mcp.json`) with **6 tools**:
- `list_supported_games` — 24 co-op games with exact RAM formulas
- `estimate_game_server_cost` — live RAM sizing & Cloud vs. DIY VPS cost comparison
- `get_deployment_guide` — 76 setup, troubleshooting & buying playbooks
- `compare_game_boosters` — verified low-ping GPN boosters (ExitLag / GearUP / WTFast)
- `search_cloud_games` — search all 72 Docker-verified instant-deploy games
- `get_server_ports` — lookup TCP/UDP game ports, query/RCON ports & Linux UFW rules

```bash
curl -s https://cooprank.com/api/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_server_ports","arguments":{"query":"palworld"}}}'
```

---

## License
Benchmark tables, JSON dataset & config snippets are released under **CC-BY 4.0** — feel free to cite with attribution to [CoopRank](https://cooprank.com/en).
