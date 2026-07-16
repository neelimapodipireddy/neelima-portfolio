# 🚀 Neelima — Personal Portfolio

A fully animated, single-page personal portfolio built using pure HTML, CSS, and JavaScript — no frameworks, no build tools.

---

## 📌 Overview

This portfolio showcases my skills, projects, and experience through a modern dark UI with rich animations — including a live particle network, custom glowing cursor, scroll reveals, 3D hero card, and interactive tech chip cloud with devicon logos.

---

## 📁 Project Structure

```
neelima-portfolio/
│
├── index.html                # Main HTML entry point
│
├── css/
│   ├── variables.css         # Global styles, CSS variables, scroll reveal, buttons
│   ├── loader.css            # Loading screen + custom cursor
│   ├── navbar.css            # Fixed frosted-glass navbar + hamburger menu
│   ├── hero.css              # Hero section, 3D card, marquee band
│   ├── sections.css          # Skills bars, chip cloud, experience timeline, projects grid
│   └── education-contact.css # Education cards, certifications, contact section, footer
│
├── js/
│   ├── main.js               # Loader fade-out + hamburger toggle
│   ├── particles.js          # Live particle network canvas animation
│   ├── cursor.js             # Glowing dot cursor + trailing ring
│   └── animations.js         # Scroll reveal (IntersectionObserver) + skill bar fill
│
├── resume.pdf                # Resume (opens in new tab via navbar)
└── assets/                   # Images, icons
```

---

## ⚡ How to Run

**Option 1 — Direct Run (Simplest)**
Just double-click `index.html` — opens instantly in any browser. No setup needed.
> ⚠️ Requires internet for Google Fonts and Devicons CDN

**Option 2 — Live Server in VS Code (Recommended for development)**
1. Install the **Live Server** extension in VS Code
2. Right-click `index.html` → **"Open with Live Server"**
3. Auto-reloads on every file save — great for editing

---

## ✨ Key Features

**UI & Animations**
- Loading screen with animated initials and progress bar
- Custom glowing cursor with trailing ring
- Smooth scroll reveal (fade-up, slide-left, slide-right)
- Noise texture overlay + custom scrollbar

**Hero Section**
- Gradient shimmer text animation
- 3D floating card with spinning dashed ring
- Infinite marquee band

**Interactive Elements**
- Skill bars with dynamic fill and shimmer sweep on scroll
- Tech chip cloud — hover any chip to reveal its devicon logo
- Timeline-based experience section
- Animated project and contact cards

**Navbar**
- Frosted-glass fixed navbar with slide-down animation
- Resume button — opens `resume.pdf` in a new tab
- Mobile hamburger menu

**Responsiveness**
- Fully responsive design
- Adaptive layouts for mobile and tablet

---

## 🎨 Design System

| Token | Value |
|---|---|
| Primary | `#4f46e5` (Indigo) |
| Accent | `#ec4899` (Pink), `#06b6d4` (Cyan) |
| Highlight | `#f59e0b` (Amber) |
| Background | `#050510` |
| Heading Font | Syne (Google Fonts) |
| Body Font | DM Sans (Google Fonts) |

---

## 🛠 Customization Guide

| What | Where |
|---|---|
| Personal info & content | `index.html` |
| Colors & theme | `css/variables.css` |
| Skill bar levels | `data-pct="90"` attributes in `index.html` |
| Particle effects | `js/particles.js` |
| Animation speed | `transition` / `animation` durations in CSS files |
| Resume file | Replace `resume.pdf` in root folder |

---

## 📦 Dependencies

- ✅ No frameworks
- ✅ No npm packages
- ✅ Fully vanilla HTML + CSS + JavaScript

External CDN resources (require internet):
- [Google Fonts](https://fonts.google.com/) — Syne + DM Sans
- [Devicons](https://devicon.dev/) — Tech stack logos in chip cloud

---

## 📬 Contact

| Platform | Link |
|---|---|
| LinkedIn | [neelima-podipireddy](https://www.linkedin.com/in/neelima-podipireddy) |
| GitHub | [neelimapodipireddy](https://github.com/neelimapodipireddy) |
| Email | podipireddyneelima@gmail.com |
| Phone | +91 9491511515 |

---

> Designed & built by **Neelima** · © 2025 · All rights reserved.
