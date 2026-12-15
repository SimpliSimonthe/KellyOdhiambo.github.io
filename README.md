# Kelly Desmond Odhiambo, CPA(K) — Portfolio

Zero-build static site: `index.html` plus `assets/Kelly_Desmond_Odhiambo_CV.pdf`. No frameworks, no build step. Only Google Fonts load from the web (with system fallbacks).

## Deploy (GitHub Pages)
1. Create a public repo named `SimpliSimonthe.github.io`.
2. Upload `index.html`, `README.md` and the `assets` folder to the repo root, commit to `main`.
3. Settings > Pages > Deploy from a branch > `main` / `(root)` > Save.
4. Live at `https://simplisimonthe.github.io/` after 1-2 minutes. If you use another repo name, update `canonical` and `og:url` in `index.html`.

## Update
- New CV: replace `assets/Kelly_Desmond_Odhiambo_CV.pdf` (same filename).
- New case study: copy an `<article class="card">` in `#cards`, give it a unique `id`, set `data-c` (modeling, bi, python, gov).
- USD figures use ~KES 129/US$ (footnote ¹); adjust in the page if the rate moves.

## Citing it in applications
Make the claim in the letter or SOP, link the evidence: "I cut month-end close by 60%; the problem, approach and outcome are at simplisimonthe.github.io/#close."

| Link | Use for |
|---|---|
| `/#credit-risk` | Credit, risk, lending, applied-modelling SOPs |
| `/#close` | FP&A, finance manager, commercial analytics |
| `/#three-way-model` | Controller, healthcare and supply-chain finance |
| `/#tax` | Tax, public-sector finance, compliance |
| `/#giving` | NGO, grants, scholarship essays |
| `/?filter=bi` | Opens the page pre-filtered (modeling, bi, python, gov) |
