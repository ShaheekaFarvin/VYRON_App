# VYRON — Master Yourself. Build Your Legacy.

> **A dark-gold, mobile-first discipline, focus, and personal growth Progressive Web App (PWA) crafted with architectural boxy UI, luminous data visualizations, and interactive workflows.**

---

## Overview

**VYRON** transforms a luxury dark-and-gold productivity concept into a fully interactive, multi-screen web application. Built around a cohesive *obsidian and solar eclipse gold* visual identity, it combines a Pomodoro focus engine, daily habit tracking, interactive analytics, journaling, achievements, and profile progression—all persisted directly in the browser via `localStorage`.

---

## Screens & Features

| Screen | Highlights |
| :--- | :--- |
| **Splash Screen** | Full-bleed 2K hooded warrior & golden eclipse hero with geometric gold **V** emblem, tagline, and animated loader ring (auto-transitions or tap to enter). |
| **Login / Sign Up** | Segmented Login/Sign Up toggle, password visibility toggle, social sign-in triggers, and dark atmospheric warrior backdrop. |
| **Home Dashboard** | Powerful 2K warrior hero banner, personalized greeting, live **Today's Focus** card (`25:00` Pomodoro), and 2×2 quick-access boxes (`Habits`, `Journal`, `Progress`, `Achievements`). |
| **Focus Timer** | Mountain-peak eclipse backdrop with live countdown ring, `15 / 25 / 50 / 90 min` presets, Start/Pause/Skip/Reset controls, and Web Audio completion chime. |
| **Habits Tracker** | Interactive `Mon–Sun` day pills, checkable daily habits (`Drink Water`, `Exercise`, `Read Book`, `No Phone After 10PM`, `Meditate`), custom habit creation, and animated glowing **Habit Streak** bars. |
| **Analytics** | `This Week / This Month / This Year` filters, overall progress ring, smooth golden line chart, KPI cards, and a luminous animated **Your Growth** bar chart. |
| **Achievements** | 3D winged gold **V** crest centerpiece, interactive **Claim Reward** (`+100 XP`), and unlockable milestone badges. |
| **Journal** | Create, view, and delete daily reflections to capture wins and lessons. |
| **My Profile** | Glowing eclipse avatar with inline name editor, live `Level`, `Streak`, and `XP` stats, and quick navigation hub. |

---

## Visual Design System

- **Palette:** Deep Obsidian (`#050608` / `#060709`), Matte Charcoal (`#121214`), Eclipse Gold (`#E8B647` / `#F2C963`), Champagne Highlight (`#FDEBB7`).
- **Typography:** `Cinzel` for luxury display branding and `Inter` for clean UI legibility.
- **UI Geometry:** Sharp architectural boxy cards (`0px` border radius) with fine amber hairline borders (`rgba(232, 182, 71, 0.24)`).
- **Motion:** Luminous gold gradient flow animations on streak and growth bar charts with smooth screen transitions.

---

## Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+)
- **Styling:** Tailwind CSS (CDN)
- **Data Visualizations:** Chart.js (`line` & glowing gradient `bar` charts)
- **Icons:** Lucide Icons
- **Audio Feedback:** Web Audio API synthesized chime
- **Persistence:** Browser `localStorage`
- **Installability:** PWA `manifest.json` (Add to Home Screen support)

---

## Project Structure

```text
vyron-exact-app/
├── index.html          # Complete multi-screen interactive VYRON app
├── manifest.json       # Progressive Web App configuration
├── README.md           # Project documentation
└── assets/
    ├── splash-warrior.jpg   # 2K Splash & Login warrior artwork
    ├── home-warrior.jpg     # 2K Home page hero artwork
    ├── focus-eclipse.jpg    # Focus Timer mountain peak eclipse backdrop
    ├── crest-v.jpg          # Winged gold V achievements emblem
    ├── avatar.jpg           # Profile robot helmet eclipse avatar
    ├── warrior-city.jpg     # Alternate dark city hero artwork
    └── citadel.jpg          # Dark obsidian mountain ridge backdrop
```

---

## Getting Started

1. **Run Locally:** Extract `vyron-exact-app.zip` and open `index.html` in any modern browser.
2. **Deploy Online:** Upload the folder directly to **Netlify**, **Vercel**, or **GitHub Pages**.
3. **Install on Mobile (PWA):** Open your deployed HTTPS URL in Chrome or Safari and tap **Add to Home Screen**.
4. **Package as Android APK (Optional):** Wrap the folder using **Capacitor** (`npx cap init` → `npx cap add android`) to generate a native Android build.

---

## Ready-to-Post LinkedIn Caption

> **Excited to share my latest UI-to-App build: VYRON** ⚡
>
> I turned a dark-and-gold productivity concept into a fully interactive, mobile-first web app designed around one goal: **Focus. Discipline. Growth.**
>
> **What I built:**
> - **9 interactive screens:** Splash, Login/Sign Up, Home, Focus Timer, Habits, Analytics, Achievements, Journal & Profile
> - **Sharp obsidian-and-gold UI** with custom 2K eclipse artwork & boxy architectural cards
> - **Live Pomodoro Focus Timer** with `15/25/50/90 min` presets & Web Audio chime
> - **Dynamic Analytics** with glowing animated gold bar charts & Chart.js visualizations
> - **Client-side persistence** via `localStorage` + PWA support for Home Screen installation
>
> **Tech Stack:** HTML5 · Tailwind CSS · JavaScript · Chart.js · Lucide Icons · Web Audio API · PWA
>
> Would love your thoughts and feedback on the design and flow! 🚀
>
> `#WebDevelopment` `#UIUXDesign` `#FrontendDevelopment` `#JavaScript` `#TailwindCSS` `#PWA` `#ProductivityApp` `#BuildInPublic` `#PortfolioProject`

---

## Roadmap

- [ ] Backend authentication & cloud sync (Node.js, Express, MongoDB)
- [ ] Push notifications & daily habit reminders
- [ ] Native Android / iOS build via Capacitor or React Native
- [ ] Customizable themes & data export/import

---

*Designed & built with focus by **Shaheeka Farvin**.*
