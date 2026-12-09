# HandleVault · `civDial`

![HandleVault civDial Hero Banner](https://raw.githubusercontent.com/handlevault-official/civDial/main/assets/civdial.svg)

[![Open Live View on GitHub Pages](https://img.shields.io/badge/Open_Live_View-GitHub_Pages-b45309?style=for-the-badge&logo=github)](https://handlevault-official.github.io/civDial/)
[![License: MIT](https://img.shields.io/badge/License-MIT-1d4ed8?style=for-the-badge)](LICENSE)
[![Support on Ko-fi](https://img.shields.io/badge/Support-Ko--fi-b45309?style=for-the-badge&logo=ko-fi)](https://ko-fi.com/handlevaultofficial)

> Double-wheel pacing and workflow dial for **Civil & Construction Engineering** — plan and pace site & material prep, phase builds, safety & quality inspections, and project turnover/handover from a single local-first interface.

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

1. **Outer Stage Dial** — Drag the outer wheel (or use arrow keys, `-1 Day` / `+1 Day` buttons, or the date input) to shift your target milestone date (`15°` per day).
2. **Inner Checkpoint & Buffer Ring** — Displays live calculated checkpoint dates around the dial and lets you drag the inner ring to flex your **Weather, Cure & Inspection Buffer** (`-7d` to `+14d`).
3. **Center Tap Hub** — Shows the active engineering mode, anchor date, and readout; tap the hub to step forward `+1` day.
4. **Copyable Site & Engineering Brief** — Formats dated checkpoints into a ready-to-paste summary for site logs, contractor updates, RFI threads, or field reports.

---

## Workflow Modes & Checkpoint Profiles

| Mode | Pacing Focus | Computed Checkpoints |
| :--- | :--- | :--- |
| **01 Site & Material Prep** | Site mobilization, layout & material staging | Site Clearing & Survey · Material & Rebar Staging · Submittal & Permit Check · Mobilization Ready |
| **02 Phase Build** | Structural, civil & MEP execution windows | Formwork & Layout · Pour / Phase Execution · Cure & Mid-Phase Check · Phase Milestone Target |
| **03 Safety & Quality Inspection** | QA/QC testing, safety audits & punchlist prep | Safety & Toolbox Audit · Material / Field Testing · QA/QC Buffer Close · Inspection Sign-Off |
| **04 Turnover & Handover** | Punchlist closeout, as-builts & client handover | Punchlist & Walkdown · As-Built & O&M Docs · Final Clearance · Turnover & Handover |

---

## Key Capabilities

- **Zero-Backend, Local-First:** All state, dial positions, buffer offsets, and preferences stay local in your browser (`localStorage`).
- **Self-Contained Static App:** `index.html` runs directly in modern browsers or over GitHub Pages with no Node.js or build step required.
- **PWA Ready:** Includes `manifest.json` and app icons (`152x152`, `192x192`, `512x512`) for home-screen installation on field devices.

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
civDial/
├── .github/
│   ├── FUNDING.yml                  # Ko-fi funding configuration (handlevaultofficial)
│   └── workflows/
│       └── static.yml               # GitHub Actions Static HTML deployment workflow
├── assets/
│   └── civdial.svg                  # Hero banner graphic
├── .nojekyll                        # Serves static files on GitHub Pages without Jekyll
├── icon-152.png                     # PWA icon (152x152)
├── icon-192.png                     # PWA icon (192x192)
├── icon-512.png                     # PWA icon (512x512)
├── index.html                       # Self-contained civDial application
├── LICENSE                          # MIT License
├── manifest.json                    # Web App Manifest configuration
└── README.md                        # Project documentation

Troubleshooting
GitHub Pages shows 404: Confirm Settings → Pages → Build and deployment → Source is set to GitHub Actions and that the Deploy static content to Pages workflow succeeded on the main branch.
Icon or manifest not showing: Hard-refresh (Ctrl+F5 or Cmd+Shift+R) and check Application → Manifest in browser DevTools to confirm icon-152.png, icon-192.png, icon-512.png, and manifest.json return 200 OK.
License & Support
Copyright & License: © 2026 HandleVault. Released under the MIT License.
Support: Support HandleVault tools on Ko-fi (see also .github/FUNDING.yml).

