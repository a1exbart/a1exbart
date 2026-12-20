### Alex Kolodchenko (`@a1exbart`)

Systems & Information Security Engineer (14+ years, M.S. in Information Security) building small, predictable infrastructure tools, VPN/router daemons, AI-agent bridges, and air-gap utilities in **Go**, **Python**, and **.NET 10**.

**Engineering approach:** static or self-contained binaries, measured RAM footprints, explicit non-goals, and keyless release supply chains (Sigstore Cosign, SPDX SBOM, SLSA Provenance).

#### Open-Source Projects

- **[Nezia](https://github.com/NeziaProject/nezia)** (`v1.2.0`, AGPL-3.0) + **[Nezia Helper](https://github.com/NeziaProject/nezia-helper)** (`v1.0.0`) — Single-binary, zero-exposure VPN control plane & security auditor for `AmneziaWG 3.1+ Mode A` and `Xray Reality` (`~19–25 MiB` RAM, embedded Svelte 5 PWA, SQLite WAL, `Safe-Merge` over AmneziaVPN, portable desktop SSH helper, [Docs](https://neziaproject.github.io/nezia/)).
- **[Amnis](https://github.com/AmnisProject/amnis)** (`v1.2.2`, AGPL-3.0) — Policy-based `AmneziaWG 3.1+ Mode A` routing and DoH/Split-DNS micro-proxy daemon for Keenetic (Entware) and OpenWrt routers (`12–19 MB` RAM, optional `75.8 KB` Svelte 5 WebUI, [Docs](https://amnisproject.github.io/amnis/)).
- **[agy-tg](https://github.com/FornaxProject/agy-tg)** (`v1.2.0`, AGPL-3.0) — Interactive Telegram bridge for Google Antigravity ACP with multi-host SSH backends, Bubblewrap multi-user isolation, 5h/7d quota shares, EN/RU i18n, and local Whisper voice STT ([Docs](https://fornaxproject.github.io/agy-tg/)).
- **[offline-av-mirror](https://github.com/a1exbart/offline-av-mirror)** (`v2.0.0`, Apache-2.0) — Portable single-file `.NET 10 + Avalonia` GUI/CLI mirror for **Kaspersky** (`KESL` / `KES Windows`, 16-stream parallel + pause/resume) and **Dr.Web** antivirus updates in air-gapped networks.
- **Upcoming OSS:** *Gantry* (zero-trust Docker Compose & systemd control plane with 3-scope HITL MCP), *Belfry* (self-hosted on-call alerting in SQLite WAL), and *Fornax* (multi-agent Go appliance).

#### Elsewhere

- Site & articles: [a1go.dev](https://a1go.dev) (EN & [RU](https://a1go.dev/ru/))
- Engineering & InfoSec notes (RU): [Hardened Stack on Telegram](https://t.me/hardened_stack) · [Habr](https://habr.com/ru/users/AlexBart/) · [ITProStore](https://itprostore.ru/user/40)
- Global: [LinkedIn](https://www.linkedin.com/in/a1exbart/) · [Medium](https://medium.com/@a1exbart)
