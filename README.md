<p align="center">
  <img src="./assets/banner.svg" alt="HTML_CSS_WORK Animated Banner" width="100%" />
</p>

# HTML_CSS_WORK
## Multi-Page Gaming & Emulator Setup Web Portal (HTML5 + CSS3)

[![HTML5](https://img.shields.io/badge/HTML5-E34F26.svg?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6.svg?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Live Demo](https://img.shields.io/badge/Live_Site-Neocities-F97316.svg?style=flat-square)](https://loki458.neocities.org/EG_ver_2/EG_home)
[![Branch](https://img.shields.io/badge/Project_Branch-main1-EAB308.svg?style=flat-square)](https://github.com/M-logeshwaran/HTML_CSS_WORK/tree/main1)

---

## Table of Contents
1. [Executive Summary](#1-executive-summary)
2. [Site Map & Architecture](#2-site-map--architecture)
3. [Branch & Repository Structure](#3-branch--repository-structure)
4. [Complete Page & Module Inventory (`main1`)](#4-complete-page--module-inventory-main1)
5. [Local Preview Guide](#5-local-preview-guide)
6. [Status & License](#6-status--license)

---

## 1. Executive Summary

**HTML_CSS_WORK** showcases a complete multi-page static website built right after learning HTML and CSS fundamentals. The project (**`PROJ_1`** on branch **`main1`**) is a gaming showcase and emulator setup portal featuring **God of War** series pages, **Ghost of Tsushima**, **Spider-Man**, and setup guides for **PCSX2**, **RPCS3**, and **AetherSX2**.

- **Live Deployment**: https://loki458.neocities.org/EG_ver_2/EG_home

<p align="center">
  <img src="./assets/architecture.svg" alt="HTML_CSS_WORK Navigation Flow" width="100%" />
</p>

---

## 2. Site Map & Architecture

```mermaid
flowchart TD
    LOGIN["EG_login_proj1.html"] --> HOME["EG_home.html"]
    HOME --> ABOUT["EG_aboutme.html"]
    HOME --> LINKS["EG_game_link.html"]
    HOME --> EMU["EG_emulator_setup.html"]

    EMU --> PCSX2["SETUP/pcsx2.html"]
    EMU --> RPCS3["SETUP/rpcs3.html"]
    EMU --> AETHER["SETUP/athersx2.html"]

    LINKS --> GAMES["GAMES/ (Shared Style.css)
gow · gow1 · gow2 · gow3
gow_asc · gow_ch · gow_ghost
ghost_of_tsh · spiderman"]
```

---

## 3. Branch & Repository Structure

```text
HTML_CSS_WORK/
├── [branch: main]
│   ├── README.md                          # Master overview
│   └── assets/
│       ├── banner.svg                     # Animated UI hero banner
│       └── architecture.svg               # Animated site flow diagram
│
└── [branch: main1]
    ├── WEB_SITE_link                      # Live Neocities URL
    └── PROJ_1/
        ├── EG_home.html                   # Landing page
        ├── EG_login_proj1.html            # Login UI page
        ├── EG_aboutme.html                # Author / About page
        ├── EG_emulator_setup.html         # Emulator setup index
        ├── EG_game_link.html              # Game directory index
        ├── GAMES/                         # 9 game showcase pages + Style.css + image/
        ├── SETUP/                         # 3 emulator setup guides (PCSX2, RPCS3, AetherSX2)
        └── image/                         # Shared banners, backgrounds & game artwork
```

---

## 4. Complete Page & Module Inventory (`main1`)

| Section | Files | Purpose |
| :--- | :--- | :--- |
| **Core Portal** | `EG_home.html`, `EG_login_proj1.html`, `EG_aboutme.html`, `EG_emulator_setup.html`, `EG_game_link.html` | Primary navigation, entry UI, author profile, and indexes |
| **Games Showcase** | `gow.html`, `gow1.html`, `gow2.html`, `gow3.html`, `gow_asc.html`, `gow_ch.html`, `gow_ghost.html`, `ghost_of_tsh.html`, `spiderman.html`, `Style.css` | Dedicated detail & gallery pages styled with shared `Style.css` |
| **Emulator Guides** | `pcsx2.html`, `rpcs3.html`, `athersx2.html` | Step-by-step setup guides for PS2, PS3, and Android PS2 emulation |
| **Media Assets** | `PROJ_1/image/` & `PROJ_1/GAMES/image/` | Game covers, screenshots, backgrounds, and UI stickers |

---

## 5. Local Preview Guide
```bash
git clone https://github.com/M-logeshwaran/HTML_CSS_WORK.git
cd HTML_CSS_WORK && git checkout main1

# Open PROJ_1/EG_home.html in any browser, or serve locally:
python3 -m http.server 8000 --directory PROJ_1
# Then visit http://localhost:8000/EG_home.html
```

---

## 6. Status & License
> [!NOTE]
> Maintained by **M-logeshwaran** as an early web development milestone project.
