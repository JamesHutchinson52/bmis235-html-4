# BMIS 235 · HTML-4 · Your Site, Your Path

**Name:** James Hutchinson
**GU username:** jhutchinson
**Path:** Path 2 · Full build

Live site (Cloudflare): https://bmis235-html-4-ep9.pages.dev/

Instructions: https://gu-27.github.io/html-module/html-4.html

## The problem

- **The problem:** Macroeconomic graphs and any questions that go along with them, in Chapters 15–16 (my final).
- **How I know it's real:** I have gotten low C's on all my tests.
- **What "fixed" looks like:** Getting an A on my final.

## What's in this folder

- `index.html`: home page with the problem at the top, tool links in the middle and "Did it work?" at the bottom
- `ad-as-lab.html`: **AD–AS Shift Lab**. Read an event, predict which curve shifts (AD, SRAS or LRAS) and which way, then watch the graph animate and see what happens to the price level and real GDP.
- `graph-quiz.html`: **Macro Graph Quiz**. 57 questions. It opens on the final exam's material: Chapter 15 (federal budgets: outlays, transfer payments, mandatory vs. discretionary spending, progressive taxes, tax bill calculations, deficits and debt) and Chapter 16 (fiscal policy, the multiplier, time lags, automatic stabilizers, crowding out, supply-side policy). A menu also offers each chapter alone, graphs only, or all topics, including the money market, foreign exchange and the Phillips curve.
- `styles.css`: shared styles for every page

## Deploying with Cloudflare

1. Log in to the Cloudflare dashboard and go to **Workers & Pages → Create → Pages → Connect to Git**.
2. Pick the `bmis235-html-4` repo.
3. Framework preset: **None**. Build command: leave blank. Build output directory: `/`.
4. Click **Save and Deploy**. Every push to `main` will redeploy automatically.

## Checking the tools against class material

Checked against my Chapter 15 (Federal Budgets) and Chapter 16 (Fiscal Policy) notes. The Chapter 15 questions use the definitions, tax bracket example and debt facts from those slides. For Chapter 16, the fiscal policy, multiplier, deficit, time lag, automatic stabilizer, crowding out, savings adjustment and supply-side questions follow the examples and definitions in those slides, and government borrowing is treated as a demander of loanable funds, as in class. The money market, foreign exchange and Phillips curve questions come from other chapters and still need checking against those notes.

## How AI helped

I wrote the problem statement myself. Claude helped with the "how": it built the two tools, the page layout and the styles from that problem statement.
