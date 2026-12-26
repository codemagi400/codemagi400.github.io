# Stuffatory — Product Website

Official product website for **Stuffatory**, an offline, local-first mobile inventory app with an optional BYO-key Gemini AI Butler.

**Live site:** [https://codemagi400.github.io/](https://codemagi400.github.io/)

> Update the URL above if this repository uses a project path (for example, `https://codemagi400.github.io/<repo-name>/`).

---

## Overview

Stuffatory helps solo sellers, small shops, and property operators catalog items, track storage locations and loans, manage business contacts, and draft marketplace listings from their phone—without cloud subscriptions, forced accounts, or vendor lock-in.

This repository hosts the static, single-file product website (`index.html`). All app source code and local databases live outside this repository.

## Site Contents

Built as a self-contained HTML/CSS/JS site with hash-routed navigation and zero external build steps:

- **Home** — Positioning overview and interactive 3-tab mobile app preview
- **Features** — Capture, Lookup, and Butler & Utilities workflows, dynamic product schema inspector (`GENERAL`, `CLOTHING`, `VEHICLE`, custom types), multi-location stock-split demo, and Butler verbosity slider (Levels 1–5)
- **Services** — Done-for-you schema design, inventory migration, and onboarding options
- **Early Access** — Platform selection and pre-filled early access request builder
- **Privacy Policy** — Local-first data handling overview aligned with app store review requirements

## Stuffatory App Highlights

- **Persistent 3-Tab Workspace:** Keeps active drafts, search filters, and chat context intact across **Capture**, **Lookup**, and **Butler & Utilities**.
- **Dual-Track Cataloging:** Fast **Keep** tracking with zero API calls, or **For Sale** workflows with **Run Butler Details** (research, suggested price, and one-tap clipboard ad copy).
- **Bidirectional Loan Tracking:** Tracks both outbound loans (`Loaned Out`) and borrowed items (`On Loan to Me`) with contact links and return reminder SMS drafts.
- **Hierarchical Locations & Stock Splits:** Nested storage trees (Facility → Room → Aisle → Shelf), multi-location unit counts, and optional 6-decimal GPS coordinates.
- **Business Contacts & Attachments:** Dedicated directory separated from personal phone contacts with 1-tap calling, starred recipients, and local GovID/TaxID attachment storage.
- **AI Butler + Offline Resilience:** Connects directly to Google Gemini using the user's own API key (adjustable verbosity Levels 1–5, voice dictation/speech output) with offline rule-based fallback.
- **Local Data Ownership:** Stores records on device in SQLite alongside timestamped backups and an append-only RFC-4180 CSV transaction history log.

## Platform Status

- **Android:** Standalone APK distribution
- **iOS:** Engineered and cloud-verified for iOS 15.0+ (TestFlight distribution planned)

## Brand Design System

| Token | Hex | Role |
| :--- | :--- | :--- |
| **Label Paper** | `#F6F3EE` | Light canvas and card backgrounds |
| **Workshop Slate** | `#1F2933` | Headings, primary text, and dark surfaces |
| **Packing Kraft** | `#C89B6E` | Secondary accents and catalog highlights |
| **Signal Teal** | `#1D7874` | Primary buttons, links, and active states |
| **Tape Amber** | `#D97706` | Warnings, loan alerts, and highlights |

**Typography:** Space Grotesk (Display) · Inter (Body / UI) · IBM Plex Mono (Monospace)

## Repository Structure

```text
.
├── index.html       # Self-contained Stuffatory product website
├── privacy.html     # Optional standalone Privacy Policy page for store listings
└── README.md        # Repository overview and deployment notes
```

## Deployment & Local Preview

### GitHub Pages
1. Go to **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose branch **`main`** and folder **`/ (root)`**, then click **Save**.
4. Verify the build finishes in the **Actions** tab (`pages build and deployment`).

### Local Preview
Open `index.html` directly in any modern browser, or run a lightweight local server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Contact

- **Developer / Product Owner:** Jeffrey A. Wilke (`@codemagi400`)
- **Email:** [codemagi400@gmail.com](mailto:codemagi400@gmail.com)

---

© 2026 Jeffrey A. Wilke / Stuffatory. All rights reserved.
