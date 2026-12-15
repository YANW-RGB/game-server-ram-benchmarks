# Security Policy

## Supported Versions

The CoopRank Game Server Benchmarks dataset and read-only MCP endpoint (`https://cooprank.com/api/mcp`) are continuously maintained on the latest `main` branch and release tag.

| Version | Supported |
| ------- | --------- |
| Latest (`main` / `v2.x`) | :white_check_mark: |
| Older snapshots | :x: |

## Scope & Threat Model

- This repository contains static benchmark documentation, JSON datasets, and client configuration examples for the public read-only CoopRank MCP server (`https://cooprank.com/api/mcp`).
- The MCP server is **strictly read-only** (no filesystem access, no shell execution, no write operations, and no user credential storage).

## Reporting a Vulnerability

If you discover a security vulnerability in this repository, the public benchmark API, or the CoopRank MCP endpoint, please report it responsibly:

- **Email:** `contact@cooprank.com` (subject prefix: `[SECURITY]`)
- **GitHub:** Open a private security advisory via the repository **Security -> Advisories** tab (please do not disclose unpatched vulnerabilities in public issues).

### Response Timeline

- **Acknowledgement:** Within 48 hours
- **Triage & fix target:** Within 7 days for high-severity issues, or 14 days for moderate/low-severity issues

Thank you for helping keep CoopRank and the MCP ecosystem safe.
