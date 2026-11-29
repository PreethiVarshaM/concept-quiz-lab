# Concept Quiz Lab

A small, static quiz site for turning your study notes and articles into interactive practice. Each concept has its own quiz page and browser-saved progress; the home page is a catalog of the available series.

## Open it

Open `index.html` in a browser, or serve this folder with any static web server. There is no build step or dependency install.

## Add another concept

1. Copy a quiz page in `quizzes/` and rename it for the new topic.
2. Update its page title, heading, chapter descriptions, and question bank.
3. Give the new page a unique `localStorage` key so its progress stays separate.
4. Add a catalog card in `index.html` with the page link and chapter/question count.

The quiz pages are intentionally plain HTML, CSS, and JavaScript, so they can be hosted on GitHub Pages or opened locally.

## Current series

- **Java Multithreading & Concurrency** — 8 chapters and 32 questions. The separate [Thread Pool Visualizer & Interview Lab](quizzes/java-concurrency-interview-lab.html) contains the interactive diagram, staged optimization workshop, and links to eight LeetCode concurrency problems.
- **Angular Caching** — 4 chapters, 16 starter questions covering general caching concepts.
- **Operating Systems** — Process Management is the first post-reading practice topic, with visual recaps, three short-answer prompts, and a five-question quiz. Concurrency is marked complete in the roadmap.
