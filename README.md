# Game Server RAM Sizing Formulas, Firewall Ports & SteamCMD Cheat Sheet (2026)

> Open, neutral reference sheet maintained by [CoopRank](https://cooprank.com/en) covering **32 multiplayer dedicated servers**, verified **TCP/UDP firewall ports**, **SteamCMD App IDs**, and **real-world RAM sizing formulas** (Vanilla vs. Modded).
>
> - Open 2026 Benchmarks Dataset (CC-BY 4.0): https://cooprank.com/en/benchmarks
> - Live Interactive RAM Calculator & 24-Host Price Comparison: https://cooprank.com/en/compare
> - Step-by-Step Linux & Game Panel Setup Guides (32 Playbooks): https://cooprank.com/en/guides
> - Machine-Readable Knowledge Base (`llms.txt` / `llms-full.txt`): https://cooprank.com/llms.txt | https://cooprank.com/llms-full.txt
> - Live Public Read-Only MCP Endpoint: `https://cooprank.com/api/mcp`
> - Community & Mod Troubleshooting Discord (32 Game Channels): https://discord.gg/PsWtzG2NfT

---

## 1. Real-World RAM Sizing Formulas (14 Core Titles)

General sizing rule used across CoopRank benchmarks:

```text
Recommended RAM (GB) = Base RAM + (Concurrent Players × Per-Player Overhead) + Modpack Overhead
```

> Always reserve **1–1.5 GB** for the Linux OS / container runtime (e.g., on an 8 GB Minecraft or Project Zomboid server, set `-Xmx6.5G` or `-Xmx7G`, never `-Xmx8G`).

| Game | Base Formula | 4 Players (Vanilla) | 8 Players (Vanilla) | 8 Players (Heavy Modpack) | Popular Modpacks / Frameworks | Live Benchmark |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Minecraft (Java / Bedrock)** | `2 GB + 0.25 GB/p` | 4 GB | 4–6 GB | 12–16 GB | Paper, Fabric, ATM10, RLCraft, Create | [Compare](https://cooprank.com/en/games/minecraft) |
| **Palworld** | `6 GB + 0.75 GB/p` | 10–12 GB | 16 GB | 16–32 GB | UE4SS, PalSchema, Multi-Base Guilds | [Compare](https://cooprank.com/en/games/palworld) |
| **Rust** | `6 GB + 0.15 GB/p` | 8 GB (2500 map) | 12–16 GB (3500+ map) | 16–32 GB | Oxide / uMod, Carbon | [Compare](https://cooprank.com/en/games/rust) |
| **ARK: Survival Ascended (ASA)** | `10 GB + 0.5 GB/p` | 16 GB | 16–24 GB | 32 GB | CurseForge Crossplay Mods | [Compare](https://cooprank.com/en/games/ark-survival-ascended) |
| **Valheim** | `2 GB + 0.25 GB/p` | 4 GB | 4–8 GB | 8–16 GB | BepInEx, Valheim Plus, Epic Loot | [Compare](https://cooprank.com/en/games/valheim) |
| **Enshrouded** | `6 GB + 0.5 GB/p` | 8–12 GB | 16 GB | 16 GB | Large Voxel Builds | [Compare](https://cooprank.com/en/games/enshrouded) |
| **7 Days to Die (1.0+)** | `4 GB + 0.4 GB/p` | 8 GB (6k map) | 8–12 GB (8k RWG) | 16 GB | Darkness Falls, Undead Legacy | [Compare](https://cooprank.com/en/games/7-days-to-die) |
| **Satisfactory (1.0)** | `4 GB + 0.5 GB/p` | 8 GB | 8–12 GB | 16 GB | Phase 4–5 Megafactories, SMM | [Compare](https://cooprank.com/en/games/satisfactory) |
| **V Rising (1.0+)** | `4 GB + 0.25 GB/p` | 6–8 GB | 8 GB | 16 GB | BepInEx, Bloodcraft | [Compare](https://cooprank.com/en/games/v-rising) |
| **Project Zomboid** | `2 GB + 0.5 GB/p` | 4–8 GB | 8 GB | 16 GB | Brita's, 100+ Workshop Vehicle/Map Packs | [Compare](https://cooprank.com/en/games/project-zomboid) |
| **Don't Starve Together** | `2 GB + 0.15 GB/p` | 4 GB (Master+Caves) | 4 GB | 4–8 GB | Global Positions, Caves Shard | [Compare](https://cooprank.com/en/games/dont-starve-together) |
| **Terraria / tModLoader** | `1.5 GB + 0.1 GB/p` | 4 GB | 4 GB | 4–8 GB | Calamity, Thorium, Magic Storage | [Compare](https://cooprank.com/en/games/terraria) |
| **Counter-Strike 2 (CS2)** | `2 GB + 0.1 GB/p` | 4 GB | 4 GB | 4–8 GB | CounterStrikeSharp, Retake / Practice | [Compare](https://cooprank.com/en/games/cs2) |
| **DayZ** | `4 GB + 0.2 GB/p` | 8 GB | 8–12 GB | 16 GB | CF, Expansion, Trader Mods | [Compare](https://cooprank.com/en/games/dayz) |

---

## 2. Verified Firewall Ports & SteamCMD App IDs (28 Dedicated Servers)

| Game | Default Public Ports | SteamCMD App ID | Setup Guide |
| :--- | :--- | :--- | :--- |
| Minecraft (Java / Bedrock) | `TCP 25565` / `UDP 19132` | N/A (Paper / NeoForge) | [Guide](https://cooprank.com/en/guides/minecraft-modpack-server-setup) |
| Palworld | `UDP 8211`, `UDP 27015` | `2394010` | [Guide](https://cooprank.com/en/guides/palworld-dedicated-server-guide) |
| Rust | `UDP 28015`, `TCP 28016 (RCON)` | `258550` | [Guide](https://cooprank.com/en/guides/rust-dedicated-server-setup) |
| Valheim | `UDP 2456–2457` | `896660` | [Guide](https://cooprank.com/en/guides/valheim-dedicated-server-guide) |
| Enshrouded | `UDP 15636–15637` | `2278520` (Wine) | [Guide](https://cooprank.com/en/guides/enshrouded-dedicated-server-guide) |
| ARK: Survival Ascended | `UDP 7777–7778`, `UDP 27015` | `2430930` (Wine) | [Guide](https://cooprank.com/en/guides/ark-survival-ascended-server-guide) |
| ARK: Survival Evolved | `UDP 7777–7778`, `UDP 27015` | `376030` | [Guide](https://cooprank.com/en/guides/ark-survival-evolved-server-guide) |
| 7 Days to Die (1.0+) | `TCP 26900`, `UDP 26900–26902` | `294420` | [Guide](https://cooprank.com/en/guides/7-days-to-die-dedicated-server-guide) |
| Satisfactory (1.0) | `TCP+UDP 7777` | `1690800` | [Guide](https://cooprank.com/en/guides/satisfactory-dedicated-server-guide) |
| Don't Starve Together | `UDP 10999 (Master)`, `UDP 11000 (Caves)` | `343050` | [Guide](https://cooprank.com/en/guides/dont-starve-together-dedicated-server-guide) |
| V Rising (1.0+) | `UDP 9876–9877` | `1829350` (Wine) | [Guide](https://cooprank.com/en/guides/v-rising-dedicated-server-guide) |
| Project Zomboid | `UDP 16261–16262` | `380870` | [Guide](https://cooprank.com/en/guides/project-zomboid-dedicated-server-guide) |
| Factorio 2.0 / Space Age | `UDP 34197` | Official Linux Tar | [Guide](https://cooprank.com/en/guides/factorio-headless-server-guide) |
| Terraria / tModLoader | `TCP 7777` | `1281930` | [Guide](https://cooprank.com/en/guides/terraria-tmodloader-server-guide) |
| Counter-Strike 2 | `TCP+UDP 27015` | `730` (+ GSLT) | [Guide](https://cooprank.com/en/guides/cs2-dedicated-server-guide) |
| Core Keeper 1.0 | Game ID Relay | `1963720` | [Guide](https://cooprank.com/en/guides/core-keeper-dedicated-server-guide) |
| Soulmask | `UDP 8777`, `UDP 27015` | `3017300` | [Guide](https://cooprank.com/en/guides/soulmask-dedicated-server-guide) |
| Sons of the Forest | `UDP 8766`, `27016`, `9700` | `2465200` (Wine) | [Guide](https://cooprank.com/en/guides/sons-of-the-forest-dedicated-server-guide) |
| Abiotic Factor | `UDP 7777`, `UDP 27015` | `2857200` (Wine) | [Guide](https://cooprank.com/en/guides/abiotic-factor-dedicated-server-guide) |
| Vintage Story | `TCP 42420` | Official .NET Tar | [Guide](https://cooprank.com/en/guides/vintage-story-dedicated-server-guide) |
| Conan Exiles | `UDP 7777–7778`, `UDP 27015` | `443030` (Wine) | [Guide](https://cooprank.com/en/guides/conan-exiles-dedicated-server-guide) |
| FiveM (GTA V RP) | `TCP+UDP 30120`, `TCP 40120` | FXServer + txAdmin | [Guide](https://cooprank.com/en/guides/fivem-gta-rp-server-guide) |
| DayZ | `UDP 2302–2305`, `UDP 27016` | `223350` | [Guide](https://cooprank.com/en/guides/dayz-dedicated-server-guide) |
| Garry's Mod | `TCP+UDP 27015` | `4020` | [Guide](https://cooprank.com/en/guides/gmod-dedicated-server-guide) |
| Left 4 Dead 2 | `TCP+UDP 27015` | `222860` | [Guide](https://cooprank.com/en/guides/l4d2-dedicated-server-guide) |
| Space Engineers | `UDP 27016` | `298740` (Wine) | [Guide](https://cooprank.com/en/guides/space-engineers-dedicated-server-guide) |
| Eco | `UDP 3000`, `TCP 3001` | `739590` | [Guide](https://cooprank.com/en/guides/eco-dedicated-server-guide) |
| BeamMP | `TCP+UDP 30814` | Official Linux Binary | [Guide](https://cooprank.com/en/guides/beammp-dedicated-server-guide) |

---

## 3. Query Live Pricing & RAM Formulas via Remote MCP (Claude / Cursor / Agents)

CoopRank exposes a **free, public, read-only JSON-RPC 2.0 MCP endpoint** at `https://cooprank.com/api/mcp` with 4 tools:
- `list_supported_games`
- `estimate_game_server_cost`
- `get_deployment_guide`
- `compare_game_boosters`

```bash
curl -s https://cooprank.com/api/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"estimate_game_server_cost","arguments":{"game":"palworld","players":6,"modLevel":"vanilla"}}}'
```

---

## License
Benchmark tables & config snippets are released under **CC-BY 4.0** — feel free to cite with attribution to [CoopRank](https://cooprank.com/en/benchmarks).
