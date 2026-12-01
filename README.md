# Md Faiz Alam · AI/ML Engineer

**Live site: https://md-faiz-alam.github.io**

[![Portfolio preview](og-image.png)](https://md-faiz-alam.github.io)

I build AI systems end to end, from data and models to tested, deployed apps. Every project is live, and every claim comes with a number you can check.

Open to **AI/ML Engineer, GenAI Engineer and Data Scientist** roles · Graduating Jan 2027 · Based in Patna, India, open to relocation.

## Projects

| Project | Area | Live demo | Code |
|---|---|---|---|
| VeriSight | Generative AI | [Open](https://verisight.gentleglacier-2ae961c6.uaenorth.azurecontainerapps.io) | [GitHub](https://github.com/Md-Faiz-Alam/verisight) |
| DocQ&A | Generative AI | [Open](https://docqna-lake.vercel.app) | [GitHub](https://github.com/Md-Faiz-Alam/docqna) |
| Chest X-ray Triage | Computer Vision | [Open](https://gentle-mushroom-0e5d3d800.3.azurestaticapps.net) | [GitHub](https://github.com/Md-Faiz-Alam/Lungs-Disease-Diagnosis) |
| RideSafe AI | Computer Vision | [Open](https://ashy-wave-07c0e0600.8.azurestaticapps.net) | [GitHub](https://github.com/Md-Faiz-Alam/helmet-violation-detection) |
| E-commerce Insights | Data & ML | [Open](https://ecommerce-sales-customer-insights-ha9hk9da8dbakzagrp9td9.streamlit.app/) | [GitHub](https://github.com/Md-Faiz-Alam/ecommerce-sales-customer-insights) |
| Credit Risk Scoring | Data & ML | [Open](https://credit-scoring-ui-yjbu.onrender.com) | [GitHub](https://github.com/Md-Faiz-Alam/Credit_scoring_model) |
| Heart Disease Predictor | Data & ML | [Open](https://heart-disease-app-c427.onrender.com) | [GitHub](https://github.com/Md-Faiz-Alam/heart-disease-predictor) |

Some demos run on free hosting and may take up to a minute to wake up.

## Resumes

- [AI/ML Engineer resume (PDF)](Md_Faiz_Alam_AI_ML_Engineer_Resume.pdf)
- [Data Scientist resume (PDF)](Md_Faiz_Alam_Data_Scientist_Resume.pdf)

## Contact

- Email: mdfaiz3388@gmail.com
- LinkedIn: [linkedin.com/in/alammdfaiz](https://www.linkedin.com/in/alammdfaiz/)
- GitHub: [github.com/Md-Faiz-Alam](https://github.com/Md-Faiz-Alam)

---

## How to update this site

The whole site is one file, `index.html`, with no build step. Edit it, push to `main`, and GitHub Pages updates in a minute or two.

| Files | What it is |
|---|---|
| `index.html` | The whole site: styles, content and code |
| `Md_Faiz_Alam_*_Resume.pdf` | The two resumes. **Keep these exact filenames**, or the download buttons break. |
| `og-image.png` | The 1200×630 picture LinkedIn/WhatsApp show when the link is shared |

### Where each piece of text lives

Use **Ctrl+F** in `index.html` to search for the text in the right column.

| To change… | Search for |
|---|---|
| Projects (cards, numbers, links, Details overlay) | `const PROJECTS` |
| Rotating results box at the top | `const EVALS` |
| Skills | `const SKILLS` |
| GitHub / LinkedIn / Email icons | `const SOCIALS` |
| Resume file names and menu labels | `const RESUMES` |
| Job titles that type out under the name | `const words=` |
| Green badge, name, intro, buttons | `HERO` |
| The four number boxes (7, 9.2, 497, 0/28) | `STATS` (change both `data-to="…"` and the number inside the tag) |
| About text | `ABOUT` |
| Education, internship, certificates | `EXPERIENCE` |
| Contact heading and text | `CONTACT` |
| Colours (dark and light theme) | `Theme tokens` |

To **add a project**, copy one `{ id:"…", name:"…", … }` block inside `const PROJECTS`, give it a new `id`, and edit it. The card, filter counts and overlay update by themselves.

### Facts written in more than one place

Change **all** places together, or the site will contradict itself:

- **CGPA (9.2):** `STATS`, `ABOUT`, `EXPERIENCE`, both resumes
- **Graduation (Jan 2027):** `HERO` badge, `ABOUT`, `EXPERIENCE`, `CONTACT` ("early 2027"), both resumes, `og-image.png`
- **Email:** `CONTACT` button, `Copy email` script, `const SOCIALS`
- **LinkedIn:** `CONTACT` button, `const SOCIALS`
- **Number of projects (7 / "Seven"):** `STATS`, the Projects heading, `og-image.png`
- **Project numbers:** `const PROJECTS` and `const EVALS` (and the resumes)
- **GitHub contributions (497):** `STATS`. It counts "this year", so update it every January.

### Effects (no need to touch)

**3D aurora look:** moving aurora light at the back, a 3D particle sphere ([three.js](https://threejs.org), loaded from cdnjs) in the middle that follows the mouse and scatters as you scroll, and frosted-glass panels in front. To change its colours, search `Theme tokens`: `--sky1/2/3` colour the aurora and `--p1/2/3` colour the particles, separately for dark and light. If three.js can't load, the page still works and just shows the aurora.

Smooth scrolling ([Lenis](https://github.com/darkroomengineering/lenis), loaded from unpkg), word-by-word heading reveal, magnetic buttons and custom cursor (desktop with a mouse only), and a full-screen project overlay (Esc closes it, ← → switch projects). All effects turn off automatically for visitors with "reduce motion" turned on, and the content stays readable if scripts fail to load.
