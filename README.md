# HandleVault · `civDial`

![HandleVault civDial Hero Banner](assets/civdial.svg)

[![Open Live View on GitHub Pages](https://img.shields.io/badge/Open_Live_View-GitHub_Pages-4338ca?style=for-the-badge&logo=github)](https://handlevault-official.github.io/civDial/)
[![License: MIT](https://img.shields.io/badge/License-MIT-1d4ed8?style=for-the-badge)](LICENSE)
[![Support on Ko-fi](https://img.shields.io/badge/Support-Ko--fi-b45309?style=for-the-badge&logo=ko-fi)](https://ko-fi.com/handlevaultofficial)

> Double-wheel pacing and workflow dial for **Civic, Public Services & Community Operations** — plan and pace public filings, community consultations, permitting/compliance windows, and program reviews from a single local-first interface.

## 🌐 Open Live View

- **Live View (`index.html`):** [https://handlevault-official.github.io/civDial/](https://handlevault-official.github.io/civDial/)
- **Icon `152x152`:** [https://handlevault-official.github.io/civDial/icon-152.png](https://handlevault-official.github.io/civDial/icon-152.png)
- **Icon `192x192`:** [https://handlevault-official.github.io/civDial/icon-192.png](https://handlevault-official.github.io/civDial/icon-192.png)
- **Icon `512x512`:** [https://handlevault-official.github.io/civDial/icon-512.png](https://handlevault-official.github.io/civDial/icon-512.png)
- **Web App Manifest (`manifest.json`):** [https://handlevault-official.github.io/civDial/manifest.json](https://handlevault-official.github.io/civDial/manifest.json)

> **GitHub Pages:** Deployed via GitHub Actions (**Static HTML** workflow in `.github/workflows/static.yml`) directly from the `main` branch with `.nojekyll` at the root.

---

## Table of Contents

- [How the Double-Wheel Dial Works](#how-the-double-wheel-dial-works)
- [Workflow Modes & Checkpoint Profiles](#workflow-modes--checkpoint-profiles)
- [Key Capabilities](#key-capabilities)
- [Quick Start](#quick-start)
- [Project Structure](#project-structure)
- [Troubleshooting](#troubleshooting)
- [License & Support](#license--support)

---

## How the Double-Wheel Dial Works

1. **Outer Stage Dial** — Drag the outer wheel (or use arrow keys, `-1 Day` / `+1 Day` buttons, or the date input) to shift your target anchor date (`15°` per day).
2. **Inner Checkpoint & Buffer Ring** — Displays live calculated checkpoint dates around the dial and lets you drag the inner ring to flex your review, clearance, or buffer window (`-7d` to `+14d`).
3. **Center Tap Hub** — Shows the active mode, anchor date, and readout; tap the hub to step forward `+1` day.
4. **Copyable Brief** — Formats dated checkpoints into a ready-to-paste summary for notes, updates, or reports.

---

## Workflow Modes & Checkpoint Profiles

| Mode | Sub-Profiles | Default Anchor | Computed Checkpoints |
| :--- | :--- | :--- | :--- |
| **01 Filings & Permits** | `Standard Filing` · `Multi-Step Review` | Today `+7d` | Intake & Checklist · Draft & Review · Submission & Log · Target Milestone |
| **02 Public & Outreach** | `Town Hall` · `Notice Window` | Today `+10d` | Notice & Prep · Outreach & Sessions · Feedback Window · Summary & Next Step |
| **03 Compliance & Check** | `Routine Audit` · `Document Sync` | Today `+5d` | Record Pull · Verification Pass · Buffer Close · Sign-Off & Archive |
| **04 Program Review** | `Cycle Wrap` · `Quarterly Sync` | Today `+7d` | Data & Outcomes · Findings & Notes · Action Plan · Review Complete |

---

## Key Capabilities

- **Zero-Backend, Local-First:** All state, dial positions, buffer offsets, and preferences stay local in your browser (`localStorage`).
- **Self-Contained Static App:** `index.html` runs directly in modern browsers or over GitHub Pages with no Node.js or build step required.
- **PWA Ready:** Includes `manifest.json` and app icons (`152x152`, `192x192`, `512x512`) for home-screen installation where supported.

---

## Quick Start

### Option 1: Open Live on GitHub Pages
Open [https://handlevault-official.github.io/civDial/](https://handlevault-official.github.io/civDial/) in any modern browser and optionally install it via your browser's **Install / Add to Home Screen** option.

### Option 2: Direct Local Browser Open
Clone or download this repository and open `index.html` directly in your browser.

```bash
git clone [https://github.com/handlevault-official/civDial.git](https://github.com/handlevault-official/civDial.git)
cd civDial

Project Structure
Troubleshooting
GitHub Pages shows 404: Confirm Settings → Pages → Build and deployment → Source is set to GitHub Actions and that the Deploy static content to Pages workflow succeeded on the main branch.
Icon or manifest not showing: Hard-refresh (Ctrl+F5 or Cmd+Shift+R) and check Application → Manifest in browser DevTools to confirm icon-152.png, icon-192.png, icon-512.png, and manifest.json return 200 OK.
License & Support
Copyright & License: © 2026 HandleVault. Released under the MIT License.
Support: Support HandleVault tools on Ko-fi (see also .github/FUNDING.yml).
