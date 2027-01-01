<div align="center">

<img src="./assets/hc_hero.svg" alt="HTML_CSS_WORK Animated Banner" width="100%" />

# 🌐 HTML_CSS_WORK

**A 17-page gaming showcase & emulator setup website built with pure HTML5 and CSS3 — zero JavaScript, zero frameworks.**

[![Live Demo](https://img.shields.io/badge/Live%20Site-Neocities-ec4899?style=for-the-badge)](https://loki458.neocities.org/EG_ver_2/EG_home)
[![HTML5](https://img.shields.io/badge/HTML5-17%20Pages-f97316?style=for-the-badge&logo=html5&logoColor=white)](./PROJ_1/README.md)
[![CSS3](https://img.shields.io/badge/CSS3-Pure%20Styling%20%280%20JS%29-38bdf8?style=for-the-badge&logo=css3&logoColor=white)](./PROJ_1/GAMES/README.md)

[Quick Start](#-quick-start) • [Site Map](#-site-navigation-map) • [CSS Architecture](#-css--asset-design) • [Repository Map](#-repository-map) • [Improve & Extend](#-how-to-use--improve-it-for-yourself)

</div>

---

## What is this?
A hand-crafted **multi-page static website** for browsing retro console games (*God of War* series, *Ghost of Tsushima*, *Spider-Man*) and step-by-step setup guides for **AetherSX2 (Android PS2)**, **PCSX2 (PC PS2)**, and **RPCS3 (PC PS3)** — hosted live on **Neocities**.

**Live Website:** https://loki458.neocities.org/EG_ver_2/EG_home

## Which folder do I need?
- I want to **open the main website locally** → open [`PROJ_1/EG_home.html`](./PROJ_1/README.md) in any browser
- I want to **explore the 9 game showcase pages & `Style.css`** → [open `PROJ_1/GAMES/`](./PROJ_1/GAMES/README.md)
- I want to **read the 3 emulator setup guides** → [open `PROJ_1/SETUP/`](./PROJ_1/SETUP/README.md)

---

## ⚡ Quick Start

### Get the code
```bash
git clone https://github.com/M-logeshwaran/HTML_CSS_WORK.git
cd HTML_CSS_WORK
```

Open **`PROJ_1/EG_home.html`** directly in Chrome, Edge, Firefox, or Brave — no build step, server, or Node.js required!

---

## 🗺 Site Navigation Map

<img src="./assets/hc_sitemap.svg" alt="PROJ_1 Site Navigation Map" width="100%" />

---

## 🎨 CSS & Asset Design

<img src="./assets/hc_assets_flow.svg" alt="Pure CSS Styling Pattern" width="100%" />

- **Zero JavaScript:** Smooth infinite image galleries run purely with CSS `@keyframes` and custom properties (`--speed`, `--img-width`, `--gap`) inside [`PROJ_1/GAMES/Style.css`](./PROJ_1/GAMES/README.md).
- **Modern image formats:** Uses `.jpg`, `.png`, `.webp`, and `.avif` assets for fast static hosting on Neocities.

---

## 📂 Repository Map

```text
HTML_CSS_WORK/
├── README.md                    ← You are here
├── LICENSE                      ← MIT License (HTML/CSS code only)
├── WEB_SITE_link                ← Live Neocities deployment URL
├── assets/                      ← 3 fresh animated SVGs ([README](./assets/README.md))
└── PROJ_1/                      ← Main 17-page static website ([README](./PROJ_1/README.md))
    ├── EG_home.html             ← Home entry page
    ├── EG_game_link.html        ← Game hub (links to all 9 game pages)
    ├── EG_emulator_setup.html   ← Emulator hub (links to all 3 setup guides)
    ├── EG_aboutme.html          ← Creator profile page
    ├── EG_login_proj1.html      ← Static demo login UI
    ├── GAMES/                   ← 9 game pages + shared Style.css ([README](./PROJ_1/GAMES/README.md))
    │   └── image/               ← 86 game screenshots & artwork ([README](./PROJ_1/GAMES/image/README.md))
    ├── SETUP/                   ← AetherSX2, PCSX2 & RPCS3 guides ([README](./PROJ_1/SETUP/README.md))
    └── image/                   ← 34 shared home/card/console images ([README](./PROJ_1/image/README.md))
```

---

## 🔧 How to Use & Improve It for Yourself

- **Clean up missing stylesheet link:** `PROJ_1/EG_login_proj1.html` references `styles.css` (not present in the repo — it currently relies on its inline `<style>` block). Removing that `<link>` tag eliminates a 404 in browser DevTools.
- **Deduplicate shared images:** Several covers/console icons appear in both `PROJ_1/image/` and `PROJ_1/GAMES/image/` — pointing game pages at `../image/` cuts repo size significantly.
- **Add responsive media queries:** Adding `@media (max-width: 768px)` rules makes the multi-column showcase grids look crisp on phones too.

---

> The MIT License covers my HTML/CSS code only. Game titles, screenshots, and artwork belong to their respective publishers.

Released under the [MIT License](./LICENSE).
