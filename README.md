---
title: Prompt Studio
emoji: 🪄
colorFrom: indigo
colorTo: purple
sdk: static
pinned: false
license: mit
short_description: Create, test, and manage AI prompts
---

# Prompt Studio

Interactive **educational simulation** for learning prompt engineering.  
Fully static · no API keys · no backend · works offline after the first load.

Every score, risk rating, and reasoning trace is a **client-side heuristic** designed for teaching — not a live model call.

## Features

| Module | What you get |
|--------|----------------|
| **Anatomy Linter** | Role highlighting, quality scores (clarity / specificity / structure / length), anti-patterns & tips |
| **Few-Shot Builder** | Example pairs, task templates, live assembled prompt + copy |
| **CoT Reasoning Lab** | Zero-shot vs few-shot CoT, simulated step traces (incl. bat-and-ball) |
| **Guardrails Checker** | Jailbreak / injection / toxicity / PII heuristics, risk meter, rewrite suggestions |
| **Template Library** | 10 production-style templates with `{{variables}}`, render, before/after |
| **Learning Center** | Concept cards + **two** interactive quizzes (Fundamentals & Applied) |

## Tech

- HTML5 + CSS3 + Vanilla JS (ES modules)
- Chart.js, Font Awesome, Google Fonts (Inter, JetBrains Mono) via CDN
- Dark indigo / purple studio UI, responsive, reduced-motion friendly
- No build step

## Run locally

```bash
npx serve .
# or
python -m http.server 7860
```

Open `http://localhost:7860`.  
Use a local HTTP server — `file://` may block ES modules in some browsers.

**Offline:** after the first visit, CDN assets are cached by the browser; core logic runs entirely client-side with no network required for analysis.

## Hugging Face Space

Ready for a **Static** Space (`sdk: static` in the YAML frontmatter above).

## Honesty / Educational note

Prompt Studio is a teaching tool. Outputs are deterministic browser heuristics, not language-model predictions, not production safety filters, and not a substitute for evaluation or red-teaming.

## License

MIT
