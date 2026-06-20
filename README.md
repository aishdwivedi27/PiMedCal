# PiMedCal

Bedside screening console for four pneumonia/sepsis risk instruments, built directly
from MDCalc's published criteria:

- **SIRS, Sepsis & Septic Shock Criteria**
- **CPIS** — Clinical Pulmonary Infection Score (VAP)
- **DRIP** — Drug Resistance in Pneumonia Score
- **Shorr Score** — MRSA Pneumonia

## How to open it

This is a static web app — no install, no server, no build step.

1. Keep all four files in the same folder: `index.html`, `app.js`, `instruments.js`, `styles.css`.
2. Double-click `index.html` (or right-click → Open with → your browser).
3. It opens directly in the browser, fully offline-capable except for two
   external CDN font/style requests (Google Fonts + nothing else).

## Sharing it with others

This folder works as-is if you zip it and send it to someone — they unzip and
double-click `index.html` the same way. There's no backend and no account
needed.

If you want a single URL you can hand out instead of a file, drag this folder
onto any free static host (e.g. Netlify Drop, GitHub Pages, Vercel) — all of
them serve a folder of HTML/CSS/JS with zero configuration.

## What it does

- A shared **Patient Parameters** panel up top (age, temp, HR, RR, WBC, etc.)
  feeds every instrument tab below it, so vitals/labs are entered once.
- Five tabs: an **Index** overview plus one tab per instrument.
- Every criterion shows its point value, the exact MDCalc threshold it's
  checked against, and a link back to the source page.
- Missing or not-yet-reviewed fields are flagged **Incomplete** — distinct
  from a true negative score — so partial data never gets mistaken for a
  clean result.
- Print button produces a clinical-style summary with sources and the full
  calculation breakdown.

## Disclaimer

Clinical decision support only. Reproduces published threshold criteria for
reference — does not diagnose, recommend treatment, or replace clinical
judgment. Sources: mdcalc.com (SIRS/Sepsis #1096, CPIS #3278, DRIP #4050,
Shorr #3962).
