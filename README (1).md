# Kelly Desmond Odhiambo, CPA(K) — Finance & Analytics Portfolio

Live site: https://simplisimonthe.github.io/

A single-page portfolio for finance, FP&A, credit-risk and BI roles, and for academic and scholarship applications. It shows five case studies (problem, action, result), a core-capabilities stack, a career timeline, credentials and a research direction, each with the evidence behind the numbers.

## What's in this repository

```
index.html                                  The whole site (HTML, CSS and JavaScript in one file)
assets/Kelly_Desmond_Odhiambo_CV.pdf        CV used by the "Resume (PDF)" and "CV evidence" links
README.md                                   This file
```

There is no build step and no framework. The only outside request is Google Fonts, which falls back to system fonts if blocked.

## Page sections

| Section | Anchor | Purpose |
|---|---|---|
| Hero and key metrics | `#top` | Positioning statement plus 15+ years, KES 834M tax savings, 60% faster close, +25% collections |
| About | `#about` | Career through-line and differentiators |
| Selected work | `#work` | Five filterable case studies with charts |
| Core stack | `#stack` | Planning, BI, data engineering, governance |
| Career journey | `#journey` | Expandable timeline, 2009 to present |
| Credentials and research | `#credentials` | Qualifications and research direction |
| Contact | `#contact` | Copy email, LinkedIn, GitHub, phone, CV download |

## Deep links for applications

Make the claim in your cover letter or statement of purpose, then link the evidence. Example: "I cut month-end close from 10 days to 4; the problem, approach and result are at simplisimonthe.github.io/#close."

| Link | Best for |
|---|---|
| `/#close` | FP&A, finance manager, commercial analytics |
| `/#credit-risk` | Credit, risk, lending and applied-modelling applications |
| `/#three-way-model` | Controller, healthcare and supply-chain finance |
| `/#tax` | Tax, public-sector finance, compliance |
| `/#giving` | NGO, grants, donor compliance, scholarship essays |
| `/?filter=bi` | Opens the page pre-filtered. Values: `modeling`, `bi`, `python`, `gov` |

Each case-study card has a `#link` button that copies its deep link.

## Deploy to GitHub Pages

1. Sign in to GitHub and click **+ > New repository**.
2. Name it exactly `SimpliSimonthe.github.io`, set it to **Public**, and click **Create repository**.
3. Click **uploading an existing file**, then drag in `index.html`, `README.md` and the `assets` folder (keep the folder, so the PDF stays at `assets/Kelly_Desmond_Odhiambo_CV.pdf`).
4. Click **Commit changes** to `main`.
5. Open **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
6. Wait 1 to 2 minutes and open https://simplisimonthe.github.io/.

If you use another repository name, the site will be at `https://simplisimonthe.github.io/<repo-name>/`. In that case update the `canonical` and `og:url` lines in `index.html`.

## Update the site

- **New CV:** replace `assets/Kelly_Desmond_Odhiambo_CV.pdf`, keeping the filename.
- **New case study:** copy one `<article class="card">` inside `id="cards"`, give it a unique `id`, and set `data-c` to one or more of `modeling bi python gov`.
- **Change a number:** search `index.html` for the figure. Update it in the hero strip and in the matching case study, and in the CV.
- **USD figures:** conversions use about KES 129 per US$1 (footnote 1 on the page). Adjust them if the rate moves.
- After any change, commit to `main`. GitHub Pages republishes in about a minute.

## Before you share the link

- Open the live site on a phone and a laptop, and click Resume (PDF), LinkedIn, GitHub and Copy email.
- Charts marked "illustrative" are schematics, not client data. Case studies use sanitised figures to protect employer confidentiality.
- Only publish figures you can evidence from your CV or documents.
