# Terminal Portfolio

A terminal/CRT-themed personal portfolio built as a single self-contained HTML file. Amber-on-dark-brown aesthetic inspired by vintage computer terminals.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

## Features

- **Boot Sequence** — Simulated system initialization with character-by-character typing animation (skippable)
- **Shell Header** — Sticky top bar with live clock, breadcrumb navigation, and blinking cursor
- **Sidebar Navigation** — Fixed left panel with keyboard shortcuts `[1]`–`[8]` for quick section jumps
- **Section Type-in Effect** — Headers type themselves out when scrolled into view (fires once)
- **Dynamic GitHub Repos** — Fetches public repositories from the GitHub API and renders clickable cards
- **Mobile Responsive** — Sidebar collapses into a full-screen `[MENU]` overlay below 768px
- **Status Bar** — Fixed bottom bar showing scroll percentage and active section
- **CRT Scanlines** — Subtle scanline overlay for authentic terminal feel

## Sections

| Section | Description |
|---------|-------------|
| Home | System ready message with last login timestamp |
| About | ASCII art initials, bio, and contact links |
| Experience | Work history in tree-branch format |
| Education | Academic background with CGPA metrics |
| Projects | 6 featured project cards + live GitHub repo feed |
| Publications | Conference paper citations |
| Skills | Categorized terminal-style skill listing |
| Contact | `$ cat` command-style contact info |

## Tech Stack

- **Zero dependencies** — Pure HTML, CSS, and vanilla JavaScript
- **Single file** — Everything lives in `index.html`
- **Google Fonts** — JetBrains Mono (monospace, weights 400 & 500)
- **GitHub API** — Public repos fetched from `api.github.com` at runtime
- **No build step** — Works directly via `file://` protocol or any static host

## Color Palette

| Token | Hex | Usage |
|-------|-----|-------|
| Background | `#1A1208` | Page background |
| Primary | `#F0A500` | Main text |
| Dim | `#8A5E00` | Metadata, labels |
| Border | `#3D2800` | Borders, rules |
| Accent | `#FFD166` | Highlights, metrics, active states |

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `1`–`8` | Jump to section (Home, About, Experience, Education, Projects, Publications, Skills, Contact) |
| Any key | Skip boot sequence (after first line appears) |

## Run Locally

No server needed — just open the file:

```
# Option 1: Open directly
open index.html

# Option 2: Local server (for GitHub API fetch)
npx -y http-server . -p 8080
```

## Deploy

This is a single static HTML file. Deploy anywhere:

- **GitHub Pages** — Push to repo → Settings → Pages → Deploy from `main`
- **Netlify** — Drag and drop the folder at [app.netlify.com/drop](https://app.netlify.com/drop)
- **Vercel** — Import repo at [vercel.com](https://vercel.com)
- **Cloudflare Pages** — Connect repo at [pages.cloudflare.com](https://pages.cloudflare.com)

## Project Structure

```
terminal-portfolio/
├── index.html    # Entire app (HTML + CSS + JS inline)
└── README.md     # This file
```

## License

All rights reserved.
