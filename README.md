# 💻 DSA Tracker — Coding Interview Prep

A single-file web app to track your **Data Structures & Algorithms** practice — the skill that decides most IT interviews, placements, and starting packages.

![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen) ![Single file](https://img.shields.io/badge/single--file-HTML%2FCSS%2FJS-blue)

## 🎯 Why this project?

For BCA / B.Tech students aiming at software engineering roles, DSA is the biggest filter:

- **Product companies** (Google, Microsoft, Amazon, Flipkart, Adobe…) run 3–5 DSA rounds before anything else. No DSA = no offer, regardless of CGPA or projects.
- **Package difference is huge:** service-company roles often start around ₹3–5 LPA, while product companies commonly offer ₹12–40+ LPA to freshers who clear DSA rounds. The same degree, a very different outcome — decided mostly by problem-solving practice.
- **Consistency beats cramming.** Solving 2–3 problems daily for a year (~700+ problems, with revision) builds pattern recognition that a last-month panic cannot. This tracker turns that habit into visible progress: topics, streaks, and levels.

## ✨ Features

- **12-topic roadmap** with curated target counts (315 problems total): Arrays (40), Strings (30), Linked List (25), Stack (20), Queue (15), Trees (35), Graphs (30), Dynamic Programming (40), Sorting (15), Searching (20), Recursion & Backtracking (25), Hashing (20)
- **Per-topic progress** — `+1 Solved` counter, progress bar, % complete, and a ✓ badge when a topic target is finished
- **Learned / Revised checkboxes** per topic — because revision is what makes patterns stick before interviews
- **Overall progress ring** showing total % complete and problems solved
- **🔥 Daily streak** with last-7-days dots, best streak, and total practice days — solving any problem or ticking a milestone counts the day automatically
- **Difficulty split** — Easy / Medium / Hard counters with goals (95 / 160 / 60) and live % share, targeting the interview-realistic ~30/50/20 mix
- **Levels** from Beginner → Explorer → Practitioner → Problem Solver → Interview Ready → DSA Pro
- **Problems-today counter** (goal: 3+ a day)
- **localStorage persistence** — progress saves automatically in the browser, no account or server needed
- Dark modern UI, fully mobile responsive, zero external dependencies

## 🚀 How to run

Just open `index.html` in any browser — that's it. No build step, no server, no installation.

Or host it free on GitHub Pages: push this folder to a repo → Settings → Pages → Deploy from branch `main`.

## 🛠️ Tech

- HTML5 + CSS3 (grid, custom properties, SVG progress ring)
- Vanilla JavaScript (ES6) — state management, streak/date logic, rendering
- `localStorage` for persistence

## 📅 Suggested plan

| Phase | Focus | Pace |
|---|---|---|
| Months 1–2 | Arrays, Strings, Hashing, Searching, Sorting | 2 Easy + 1 Medium / day |
| Months 3–4 | Linked List, Stack, Queue, Recursion | 3 problems / day |
| Months 5–7 | Trees, Graphs | 2–3 Medium / day |
| Months 8–10 | Dynamic Programming + revision of weak topics | 2 Medium + 1 Hard / day |
| Final months | Mock interviews, timed contests, revise everything | 1 mock / week |

Tick **Learned** after studying a topic's theory, **Revised** after solving its problems a second time. When the ring hits ~80%+ with a long streak, you are genuinely interview-ready.

## 📁 Structure

```
dsa-tracker/
├── index.html   # the whole app (HTML + CSS + JS)
└── README.md
```
