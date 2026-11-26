# SuperDave Lab

Tools and platforms built by **[Dave Koons](https://davekoons.com)** — a staff software engineer in Atlanta with 15+ years in telecom backends, distributed systems, and field-operations software.

Most of what's here shares one bias: **your data stays on your machine.** No accounts, no upload step, no server round-trip for things that don't need one.

## Projects

| | What it is | Stack |
|---|---|---|
| **[LedgerSprout](https://ledgersprout.superdavelab.com/)** | Commercial desktop app that turns bank and credit card statement PDFs into clean CSV, XLSX, JSON, and OFX/QFX — entirely offline. Plugin-style parser registry with auditable auto-detection. *(source private)* | Electron · Node |
| **[GridDock](https://griddock.superdavelab.com/)** | Drag in a spreadsheet, get a database table. Infers and lets you edit the schema, then emits a portable `CREATE TABLE` or imports over the database's native connection — no ODBC/OLE-DB driver stack. SQL Server, Postgres, MySQL/MariaDB, SQLite. *(source private)* | Electron · TypeScript |
| **[Ebb](https://ebb.superdavelab.com)** | Local-first period tracker with notifications and notes. | Flutter |
| **[Nexpill](https://nexpill.superdavelab.com)** | Local-first medication tracker with precise timing logic, taper support, and fully offline persistence. | Flutter |
| **[Countersink](https://countersink.superdavelab.com)** | Local-first tally counter that keeps every count with its time: per-day counters, goals and streaks, a home-screen widget, and no internet permission. | Flutter · Kotlin |
| **[SiteTrackr](https://github.com/SuperDaveOrg/SiteTrackr)** | Open-source field-operations maintenance platform: dynamic ticket templates, site metadata, visit logging, attachments, role-based permissions. | Fastify · React PWA |
| **[LogSmith](https://github.com/SuperDaveOrg/LogSmith)** | Fast local log analyzer — summarizes delimited logs, groups recurring error patterns, filters by level and time window. | C# · .NET |
| **[fingerdrag](https://github.com/SuperDaveOrg/fingerdrag)** | macOS-style three-finger drag for Linux touchpads. Rebuilds your distro's own libinput with the gesture switched on, for desktops that offer no setting for it — KDE Plasma, Cinnamon, and other X11 desktops. Keeps the stock packages for rollback and warns when a system upgrade undoes it. Debian, Ubuntu, Mint. | Bash · C |

## Elsewhere

- **[davekoons.com](https://davekoons.com)** — background, selected work, and résumé
- **[LinkedIn](https://www.linkedin.com/in/dave-koons-bba37917b/)**

Everything public here is MIT or GPL-3.0 licensed.
