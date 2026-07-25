# Feed the Future Challenge — Judge Scoring Sheet

A single-file, offline-capable scoring tool for judging the Zakat Foundation of America
**Feed the Future Challenge** youth case competition (Middlesex County, NJ).

**Live:** https://muddaqureshi.github.io/zf-judge-scoring/

## What it does
- Scores each team 1–5 on the five official rubric criteria; weights are applied automatically.
- Weighted total out of 100, live at the bottom of the screen.
- 11-slide deck checklist taken from the case brief.
- Rubric, constraints, dataset and framework reference.
- Question bank grouped by which criterion looked weak.
- 7-minute pitch timer that auto-flips to a 3-minute Q&A.
- Leaderboard, CSV export, and a merge view that combines all three judges' scores.

## How judges use it
1. Open the link and enter your name in the header.
2. Add each team, score it, then press **Save & next team**.
3. Keyboard: press <kbd>1</kbd>–<kbd>5</kbd> to score and advance.
4. At deliberation, each judge clicks **Copy my score code** and sends it to the lead judge,
   who pastes them into the merge box for a combined panel ranking.

## Privacy
Scores are stored only in your own browser (`localStorage`). Nothing is uploaded or transmitted —
there is no server or database. Each judge scores independently; the merge is done by pasting codes.

## Offline
Save the page (or download `index.html`) and open it directly. It has no external dependencies.
