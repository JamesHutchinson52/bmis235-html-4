# BMIS 235 · HTML-4 · Your Site, Your Path

**Name:** James Hutchinson
**GU username:** jhutchinson
**Path:** Path 2 · Full build

Live site (Cloudflare): https://bmis235-html-4-ep9.pages.dev/

Instructions: https://gu-27.github.io/html-module/html-4.html

## The problem

- **The problem:** Macroeconomic graphs.
- **How I know it's real:** I have gotten low C's on all my tests.
- **What "fixed" looks like:** Getting an A on my final.

## What's in this folder

- `index.html`: home page with the problem at the top, tool links in the middle and "Did it work?" at the bottom
- `ad-as-lab.html`: **AD–AS Shift Lab**. Read an event, predict which curve shifts (AD, SRAS or LRAS) and which way, then watch the graph animate and see what happens to the price level and real GDP.
- `graph-quiz.html`: **Macro Graph Quiz**. 12 scenario questions across the money market, loanable funds, foreign exchange, AD–AS and the Phillips curve. Each answer draws its graph, and the end screen lists which graphs to review.
- `styles.css`: shared styles for every page

## Deploying with Cloudflare

1. Log in to the Cloudflare dashboard and go to **Workers & Pages → Create → Pages → Connect to Git**.
2. Pick the `bmis235-html-4` repo.
3. Framework preset: **None**. Build command: leave blank. Build output directory: `/`.
4. Click **Save and Deploy**. Every push to `main` will redeploy automatically.

## Checking the tools against class material

Every scenario and explanation needs to be checked against my class notes and textbook, especially the loanable funds deficit question, because textbooks draw that one two different ways.

## How AI helped

I wrote the problem statement myself. Claude helped with the "how": it built the two tools, the page layout and the styles from that problem statement.
