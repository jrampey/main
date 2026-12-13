# Joseph Rampey — Project Portfolio

A central directory of my software projects, home technology, and experiments. Each project maintains its own source code and detailed documentation.

_Last reviewed: December 12, 2026._

## Project directory

| Project | Focus | Status | Visibility |
| --- | --- | --- | --- |
| [MiSTer Audit](https://github.com/jrampey/MiSTer-Audit) | FPGA ROM library management | Active — v1.4 | Public |
| [Picross Mobile](https://github.com/jrampey/Picross_mobile) | Mobile nonogram game | In development; server package available | Private |
| [Cheer Assistant](https://github.com/jrampey/cheerassistant) | Sports season dashboard | Early development | Private |
| [RampeyServer](https://github.com/jrampey/RampeyServer) | Home infrastructure | Active | Private |
| [Telos](https://github.com/jrampey/Telos) | Structured personal context | Active | Public |
| [Zaparoo Core](https://github.com/jrampey/zaparoo-core) | Physical-media game launching | Upstream development repository | Public |
| [Shop With Purpose](https://github.com/jrampey/Shop-With-Purpose) | Shopping/web experiment | Historical | Public |
| [main](https://github.com/jrampey/main) | Project portfolio | Active | Public |

## Gaming and entertainment

### MiSTer Audit

Audit, identify, organize, and safely clean up MiSTer FPGA ROM libraries using No-Intro hashes and MiSTer-aware metadata.

- Fast Audit and Full Verification modes, configurable regional completion policies, duplicate detection, save pairing, and canonical naming.
- Read-only auditing followed by guarded Preview / Apply / Rollback workflows with integrity checks.
- MiSTer Update All integration and library intelligence reports.
- **Technology:** MiSTer FPGA, Bash, Python, GitHub Actions.
- **Documented release:** v1.4.

[Repository](https://github.com/jrampey/MiSTer-Audit) · [Releases](https://github.com/jrampey/MiSTer-Audit/releases) · [Issues](https://github.com/jrampey/MiSTer-Audit/issues)

### Picross Mobile

A touch-first nonogram game designed for mobile screens, with offline play and optional self-hosted profile synchronization.

- Classic and multicolor Extreme puzzles, size and difficulty filters, completion tracking, Daily mode, timers, and marking tools.
- Browser-local saves and optional server-backed profiles and imported puzzles.
- Installable progressive web app with a packaged Docker deployment; original SwiftUI prototype retained.
- **Technology:** JavaScript, Node.js, SQLite, Caddy, Docker Compose, SwiftUI prototype.

[Private repository](https://github.com/jrampey/Picross_mobile) · [Server package](https://github.com/jrampey/Picross_mobile/releases/tag/server-package-1)

### Zaparoo Core

Repository for the upstream Zaparoo Core project, which enables physical-media and token-driven game launching across supported platforms. Listed as an upstream project rather than an original creation.

[Repository](https://github.com/jrampey/zaparoo-core) · [Upstream project](https://zaparoo.org/)

## Home and family technology

### RampeyServer

Documentation and configuration for a Windows-based home server and network environment.

- Self-hosted media, DNS filtering, storage, backups, and remote administration.
- Service configuration and infrastructure documentation.
- **Technology:** Windows 11, PowerShell, Docker, Jellyfin, Pi-hole, SMB, Tailscale.

[Private repository](https://github.com/jrampey/RampeyServer)

### Cheer Assistant

A self-hosted cheerleading season dashboard for tracking competitions and reviewing public-source updates.

- Event schedules, scores, placements, and opponent information.
- Periodic source-change monitoring with human review rather than automatic score attribution.
- Persistent season data and container-based deployment.
- **Technology:** Web dashboard, JSON, Docker Compose.
- **Status:** Deployment instructions available; target-server runtime not yet verified in repository documentation.

[Private repository](https://github.com/jrampey/cheerassistant)

## Personal knowledge and productivity

### Telos

A personal application of Daniel Miessler's open-source Telos framework for structured context, mission, goals, challenges, and strategies. Intended to support continuity across personal planning and AI-assisted workflows.

- Markdown-based context documentation.
- **Technology:** Markdown, Git.

[Repository](https://github.com/jrampey/Telos) · [Upstream framework](https://github.com/danielmiessler/Telos)

## Earlier projects and experiments

### Shop With Purpose

Earlier shopping/web-development experiment. The current README does not document implementation details.

[Repository](https://github.com/jrampey/Shop-With-Purpose)

### Family Home Page

Previously documented child-first dashboard for daily activities, family calendars, independent learning, and Bible recaps.

- Previously documented technology: static web app, JavaScript, GitHub Pages, GitHub Actions.
- **Status:** Repository not present in the current accessible inventory; current availability and development status unverified.

### MiSTer Maintenance

Previously documented standalone collection of MiSTer and MiSTer Pi maintenance utilities, separate from MiSTer Audit.

- **Status:** Repository not present in the current accessible inventory; current availability and development status unverified.

## About this portfolio

This repository is an index, not a replacement for individual project documentation. Status reflects the accessible repository inventory and available README files at the review date. Private projects are summarized at a high level; internal configuration, credentials, network addresses, and personal records are intentionally excluded. Private links require authorized access.

New standalone projects should be added here with their purpose, capabilities, technology, status, and repository link.
