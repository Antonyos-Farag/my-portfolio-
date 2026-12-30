# Antonyos Farag — Portfolio Website

A modern, dark, interaction-heavy portfolio built to be the **front door of your GitHub**.
Focus: **Network Security · AI/ML/DL · Robotics Software Engineering**.

Single HTML file. Zero dependencies. No build step. No CDN. Works offline.

---

## 📁 Files

| File | What it is |
| :--- | :--- |
| `index.html` | The entire site — inline CSS, JS, and SVG icons |
| `assets/og-image.png` | 1200×630 social preview card (what shows when the link is shared) |
| `GITHUB-PROFILE-SETUP.md` | **Read this** — how to wire the portfolio into your GitHub profile |
| `README.md` | This file |

> ⚠️ Push **`assets/` together with `index.html`**. If the OG image is missing, shared links show a blank preview.

---

## ✨ What's in it

### The interactive terminal (the centerpiece)
Section 03 is a **real command line wired into the page**. Type `help` — it responds with:

`whoami` · `skills` · `projects` · `open <n>` · `certs` · `writeups` · `contact` · `cv` · `now` · `theme <name>` · `matrix` · `clear` · `date` · `ls` · `pwd` · `sudo hire-me`

- **`Tab`** autocompletes, **`↑ ↓`** recall history, **`Ctrl+L`** clears
- **`theme green|violet|amber|ice`** changes the accent colour of the **entire page live**
- **`sudo hire-me`** — try it
- A recruiter can query your profile faster than reading a page

### Mouse
- **Custom cursor** — dot + lagging ring; grows on links, compresses on click, and shows a **"VIEW"** label over project cards
- **Magnetic buttons** — CTAs and the logo lean toward the cursor
- **3D tilt** on project cards, with a **spotlight glare** that tracks the pointer
- **Global ambient glow** following the mouse
- **Hero parallax** — the terminal tilts in 3D as you move
- **Canvas particle network** that reacts to the cursor and **pauses off-screen**

### Text & motion
- **Boot sequence** — a terminal boot on first visit (skippable, once per session)
- **Typewriter terminal** in the hero, 11 lines with a live caret
- **Role rotator** — five specialty lines typing and deleting
- **Text scramble** — section headings resolve from random glyphs
- **Glitch hover** on your name
- **Shine sweep** on buttons, **click ripples** on every interactive element
- **Staggered scroll reveals**, **ticking counters**, **infinite marquee**

### Navigation & UI
- **Command palette** — press `/` or `⌘K` anywhere to jump to any section, link, or case study
- **Scroll-spy side rail** + active nav highlighting
- **Case-study modals** — problem → what I did → what came out of it, for 3 projects
- **Live Giza clock** in the navbar
- **Copy-to-clipboard email** with a toast
- **Back-to-top** with a circular progress ring
- **Matrix rain** — Konami code `↑↑↓↓←→←→BA`, or `matrix` in the terminal

### Details most portfolios skip
- **SEO**: Open Graph + Twitter cards, canonical URL, **JSON-LD `Person` schema** (makes your name properly searchable), inline SVG favicon
- **`prefers-reduced-motion`** fully respected — animations, cursor, and boot all disable
- Custom cursor only on `pointer: fine` devices — touch devices behave normally
- **Print stylesheet** — the page prints as a clean document
- Focus-visible rings, skip link, `aria-label`s, ARIA dialog semantics, Esc-to-close
- Graceful avatar fallback (monogram) if the GitHub image fails
- Clipboard API with `execCommand` fallback

---

## 🚀 Deploy

Full instructions: **`GITHUB-PROFILE-SETUP.md`**

Short version:

```bash
# create a public repo named exactly: Antonyos-Farag.github.io
cd portfolio
git init
git add index.html assets/ README.md
git commit -m "Add modern portfolio site"
git branch -M main
git remote add origin https://github.com/Antonyos-Farag/Antonyos-Farag.github.io.git
git push -u origin main
```

Then **Settings → Pages → main / root → Save**. Live in ~1 min at
**https://antonyos-farag.github.io**

Finally: **Settings → Profile → Website** → paste that URL, so the link appears on your profile sidebar.

---

## 🔧 What to customize

| What | Where | Notes |
| :--- | :--- | :--- |
| Stat numbers | `data-count="87"` | 4 places in the stats row |
| CV link | search `Antonyos_Farag_CV.pdf` | appears in **3** places + terminal `cv` command |
| Phone | `+20 150 778 6552` / `tel:+201507786552` | 1 place, plus terminal `contact` command |
| Add a project | copy an `<article class="proj" data-cat="...">` | `data-cat` = `security` \| `ai` \| `systems`; filter counts update automatically |
| New case study | add an entry to the `CASES` object in the JS | then add `data-case="yourkey"` to a project card |
| Terminal responses | the `CMDS` object in the JS | each is a function that prints lines |
| Theme | `:root` → `--accent`, `--accent-2` | or use `theme …` in the terminal to preview live |
| Marquee items | `const items = [...]` | tech ticker |
| "Now" strip | `// now` block in the About section | keep it genuinely current — it's the first thing that goes stale |
| OG image | `assets/og-image.png` | regenerate if your title or focus changes |

---

## 🎨 Why it's built this way

- **Dark + cyan/green** reads as security operations without being a hacker-movie cliché, and matches Terminal/VS Code — it feels native to an engineer reviewing you.
- **The terminal is the thesis.** Anyone can list "Python, Splunk, Wireshark". Letting a visitor *query* your profile — and letting them turn the page green by typing `theme green` — proves you understand the environment you claim to work in.
- **Metrics over adjectives** — R² 0.9724, 12,256 log events, 3,844 ECO lines. Numbers survive a technical interview; adjectives don't.
- **Case studies, not descriptions.** The modal tells a recruiter the problem, the approach and the honest result — which is exactly the shape of a good interview answer.
- **Honest "my part" badges** on every team project keeps your own stated standard visible on the page. It's rare enough that people notice.
- **Details reward a curious reviewer** — Konami code, live clock, scramble, `sudo hire-me`. They cost nothing to anyone who ignores them and signal craft to anyone who pokes around.
