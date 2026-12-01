# Pranav Chaudhari — Portfolio

A personal portfolio website for **Pranav Chaudhari**, a Software Engineering student
at Ontario Tech University. It's a fast, responsive, single-page site built with
plain HTML, CSS, and vanilla JavaScript — no framework, no build step required to
view it.

🔗 **Live:** _add your deployed URL here_

---

## ✨ Highlights

- **Editorial, modern design** — a light "paper" aesthetic with a mint accent,
  built on CSS custom properties (`Manrope` for text, `DM Mono` for labels).
- **Single-page layout** with sections for Home, About, Experience, Skills,
  Projects, Education, and Contact.
- **Three project case-study pages** (`project-1/2/3.html`).
- **Scroll-aware UX** — active-section nav highlighting (scrollspy) and
  on-scroll reveal animations via `IntersectionObserver`.
- **Accessible mobile menu** with `aria-expanded` / `aria-label` toggling.
- **Netlify-ready contact form**.
- **Zero runtime dependencies** — the published site is just static files.
- **Respects `prefers-reduced-motion`** and uses semantic, labelled markup.

---

## 🗂️ Project structure

```
Pranav_Chaudhari/
├── index.html            # Main single-page site
├── project-1.html        # Case study — Portfolio
├── project-2.html        # Case study — Airport Management System
├── project-3.html        # Case study — Plan Grid
├── index.js              # Menu, scrollspy, scroll-reveal, auto-year
├── css/
│   ├── style.css         # Compiled/authored stylesheet (loaded by the pages)
│   └── style.min.css     # Minified build output
├── sass/                 # Legacy Sass sources (see "SCSS note" below)
├── assets/               # png / svg / jpeg images and icons
└── package.json          # Dev scripts (optional tooling)
```

---

## 🚀 Running it locally

It's a static site, so you have a few options.

### 1. Just open it
Double-click `index.html`, or open it in your browser.

> Tip: for Google Fonts and relative asset paths to behave consistently, prefer a
> local server (below) over opening the file directly.

### 2. Local dev server (recommended)

**VS Code Live Server** — right-click `index.html` → **Open with Live Server**.

**Vite** (script already included):
```bash
npm run dev       # starts Vite with hot reload
```

**Python:**
```bash
python -m http.server 5500
# then visit http://localhost:5500
```

**Node:**
```bash
npx serve .
```

---

## 🛠️ Available npm scripts

```bash
npm run dev           # Vite dev server (hot reload)
npm run preview       # Preview a Vite build
npm run compile:scss  # Watch + compile sass/main.scss -> css/style.css
npm run prefix:css    # Run Autoprefixer over css/style.css
npm run compress:css  # Minify -> css/style.min.css
npm run build         # prefix:css + compress:css
```

Install the (dev-only) tooling first if you want to use them:
```bash
npm install
```

> ⚠️ **SCSS note:** the current `css/style.css` is authored/compiled directly and
> does **not** match the older templates in `sass/`. Running `npm run compile:scss`
> will overwrite `css/style.css` from the Sass sources and change the design. Only
> run it if you intend to work from the Sass pipeline, and keep the two in sync.

---

## 🧰 Tech

- **HTML5**, **CSS3** (custom properties, grid, flexbox)
- **Vanilla JavaScript** (`IntersectionObserver`, no libraries)
- **Fonts:** Manrope + DM Mono (Google Fonts)
- Optional tooling: **Sass**, **PostCSS/Autoprefixer**, **Vite**

---

## 📬 Contact

- **LinkedIn:** https://www.linkedin.com/in/pranav-chaudhari-swe/
- **GitHub:** https://github.com/classicpc
- **Instagram:** https://www.instagram.com/_classic_pc_/

The contact form is wired for **Netlify Forms** (`data-netlify="true"`); deploy on
Netlify to receive submissions, or point the `<form>` at your own handler.

---

## 📄 License

Licensed under **GPL-3.0** (see `package.json` / `LICENSE`).
