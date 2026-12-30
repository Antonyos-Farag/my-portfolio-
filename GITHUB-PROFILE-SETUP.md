# 🔗 Make the portfolio the front door of your GitHub

Three things to do. Total time: about 5 minutes.

---

## STEP 1 — Deploy the site (2 min)

The site must live at a public URL before GitHub can link to it.

```bash
# 1. On GitHub, create a new PUBLIC repo named exactly:
#    Antonyos-Farag.github.io

cd portfolio
git init
git add index.html assets/
git commit -m "Add modern portfolio site"
git branch -M main
git remote add origin https://github.com/Antonyos-Farag/Antonyos-Farag.github.io.git
git push -u origin main
```

Then in that repo: **Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)` → Save.**

⏳ Wait ~1 minute. Your site is now at:

### 👉 https://antonyos-farag.github.io

> 📸 **Don't skip `assets/`.** `assets/og-image.png` is the 1200×630 card that appears whenever the link is shared on LinkedIn, WhatsApp, X or Slack. Without it, the preview is blank — which wastes the one impression you get in a DM.

> If GitHub Pages ever complains about the CV PDF link, remember the CV still lives in `HOW_AM_I.` — the absolute URL in the site already points there, so it works fine.

---

## STEP 2 — Put the link in your profile's Website field (30 sec)

This is the single most visible change. GitHub renders it as a clickable link right under your bio, on **every** page of your profile.

1. Go to **https://github.com/settings/profile**
2. Find the **Website** field
3. Enter: `https://antonyos-farag.github.io`
4. Click **Update profile**

Now anyone opening `github.com/Antonyos-Farag` sees a live link to your portfolio in the sidebar — before they even scroll.

---

## STEP 3 — Add the portfolio banner to the top of your profile README

Open **`HOW_AM_I./README.md`** and paste this **at the very top**, above the existing `<div align="center">` hero block:

```html
<!-- ================= PORTFOLIO BANNER — paste at the very top ================= -->
<div align="center">

<a href="https://antonyos-farag.github.io">
  <img src="https://img.shields.io/badge/🌐_OPEN_MY_PORTFOLIO-antonyos--farag.github.io-22d3ee?style=for-the-badge&labelColor=070b12&logo=googlechrome&logoColor=22d3ee" alt="Open my portfolio" />
</a>
<a href="https://github.com/Antonyos-Farag/HOW_AM_I./blob/main/Antonyos_Farag_CV.pdf">
  <img src="https://img.shields.io/badge/📄_Download_CV-PDF-e11d48?style=for-the-badge&labelColor=070b12" alt="Download CV" />
</a>
<a href="https://www.linkedin.com/in/antonyos-farag-9560b6341">
  <img src="https://img.shields.io/badge/💼_LinkedIn-connect-0A66C2?style=for-the-badge&labelColor=070b12&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>

### 🚀 [**→ Explore the interactive portfolio**](https://antonyos-farag.github.io)
<sub>Projects · Skills · Certifications · Write-ups — all in one place</sub>

</div>

---
<!-- ================= END PORTFOLIO BANNER ================= -->
```

Then keep your existing hero SVG block right below it.

---

## STEP 4 — Pin the portfolio repo (optional, 20 sec)

On your profile, click **Customize your pins** → pin **`Antonyos-Farag.github.io`** as the first pinned repo.

A pinned repo is the first thing visitors scan. Put the portfolio first, and the profile becomes a funnel:

```
Website link (sidebar)  →  Portfolio  →  Projects  →  Your repos
Pinned repo (first)     →  Portfolio  ┘
```

---

## ✅ Result

Anyone who opens `github.com/Antonyos-Farag` now sees:

1. **Sidebar:** a clickable link to your live portfolio
2. **Top of README:** a big cyan "OPEN MY PORTFOLIO" button plus a direct link
3. **Pinned repos:** the portfolio itself, first in the list

Three independent paths to the same place. That's what makes it feel like a real "front door" rather than a hidden link.

---

## 🧠 Bonus tips that make a real difference

| Tip | Why it matters |
| :--- | :--- |
| **Set a profile picture & bio** | A profile with no photo and no bio reads as inactive. Use a real photo or a clean monogram. |
| **Add the repo description + topics** | On the `Antonyos-Farag.github.io` repo, add topics: `portfolio`, `html`, `css`, `javascript`, `cybersecurity`, `machine-learning`. Topics make you discoverable in GitHub search. |
| **Add a screenshot to the repo README** | Create `Antonyos-Farag.github.io/README.md` with a screenshot of the site. It makes the repo itself look finished. |
| **Keep the site and the README in sync** | When you finish a new project, add a card to `index.html` **and** a row to the README's Featured Projects table. Recruiters cross-check. |
| **Update the stat counters** | `data-count="87"` in `index.html` — bump it as your contributions grow. |
