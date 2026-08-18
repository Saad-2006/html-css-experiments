# 🕷️ SpideySenses

A cinematic, animation-rich Spiderman fan site built with pure **HTML & CSS**. Designed to feel like a real movie promotional page — bold typography, smooth scroll animations, and a stunning hover-driven UI.

---

## 🎬 Live Preview

🔗 **[spideysenses.netlify.app](https://spideysenses.netlify.app/)**

> Or clone the repo and open `index.html` locally — no build steps, no dependencies.

---

## ✨ Features

- **Hero Landing Section** — Full-viewport layout with a giant `SPIDERMAN` heading and a cinematic zoom-in image animation on load
- **Movie Timeline List** — Scrollable list of Spiderman films (2016–2026) with hover effects that reveal villain artwork and flip the background to Spidey red
- **Infinite Marquee** — Auto-scrolling villain/character image strip using pure CSS `@keyframes`
- **Footer Gallery** — Grayscale-to-color hover transition on Miles Morales artwork with an oversized `SPIDERMAN` wordmark
- **Smooth Micro-animations** — All transitions use custom `cubic-bezier` easing for a premium feel

---

## 📁 Project Structure

```
spiderman-site/
├── index.html       # Page structure & content
├── style.css        # All styling & animations
└── README.md
```

---

## 🎨 Design Details

| Element | Value |
|---|---|
| Primary Color | `#fd1c00` (Spidey Red) |
| Background | `whitesmoke` |
| Heading Font | Google Sans |
| Body Font | Lato |
| Animation Style | CSS `@keyframes` + `cubic-bezier` easing |

---

## 🧩 Sections

| Section | Description |
|---|---|
| `.landing-page` | Hero with nav, title, and animated wallpaper |
| `.list-page` | Film timeline — hover to reveal villain art |
| `.marquee` | Infinite scrolling character image strip |
| `.footer` | Miles Morales gallery + giant wordmark |

---

## 🚀 Getting Started

No setup required. Just clone and open:

```bash
git clone https://github.com/Saad-2006/SpideySenses.git
cd SpideySenses
open index.html
```

---

## 🛠️ Tech Stack

- **HTML5** — Semantic markup
- **CSS3** — Flexbox, `@keyframes`, `cubic-bezier` transitions, CSS animations
- **Google Fonts** — Google Sans, Lato

---

## 📸 Highlights

- Landing image uses a `scale: 1.8 → 1` zoom animation on page load
- Villain images slide up from `translateY(120%)` on list item hover
- Footer images transition from `saturate(0)` to `saturate(100%)` on hover
- Infinite marquee duplicates the track for seamless looping

---

