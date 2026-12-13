<div align="center">

# TeachLoop

**Train how you communicate, not just what you know.**

AI-powered communication coaching for technical professionals. Practice explaining concepts to different audiences, rehearse system design answers under pressure, sketch architectures on a whiteboard — and get scored, specific feedback on clarity, structure, and audience fit.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-teach--loop--ten.vercel.app-C2410C?style=for-the-badge)](https://teach-loop-ten.vercel.app)
[![CI](https://github.com/bmo1177/TeachLoop/actions/workflows/ci.yml/badge.svg)](https://github.com/bmo1177/TeachLoop/actions/workflows/ci.yml)
[![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=next.js)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)](https://react.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**[Try the live demo](https://teach-loop-ten.vercel.app)** · No sign-up, no API key required

</div>

---

## Table of Contents

- [Why TeachLoop?](#why-teachloop)
- [How It Works](#how-it-works)
- [Features](#features)
- [Screenshots](#screenshots)
- [Quick Start](#quick-start)
- [Scripts](#scripts)
- [Testing](#testing)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [AI Provider Chain](#ai-provider-chain)
- [Deployment](#deployment)
- [Themes](#themes)
- [Accessibility](#accessibility)
- [Browser Support](#browser-support)
- [Security](#security)
- [Contributing](#contributing)
- [Known Limitations](#known-limitations)
- [License](#license)

---

## Why TeachLoop?

Technical professionals often struggle to explain what they know. You can ace a code review but freeze when an executive asks *"what does this actually do?"* TeachLoop closes that gap:

- **Explain to real audiences** — not just other engineers. Practice with a curious 10-year-old, a non-technical recruiter, a junior developer, a C-suite executive, or a senior AI engineer.
- **Master system design answers** — tackle architecture questions under pressure with structured feedback on clarity, depth, and structure.
- **Generate custom topic sets** — practice any topic on demand (Kubernetes, GraphQL, React…) with AI-generated questions and progressive hints.
- **Sketch diagrams visually** — explain architectures on an interactive Excalidraw whiteboard with automated layout evaluation.
- **Get structured AI feedback** — scored on clarity, audience fit, analogies, vocabulary, and confidence, with an end-of-session synthesis report.
- **Track your growth** — review past sessions with sparkline score trajectories and recurring-pattern insights, all stored locally in your browser.

---

## How It Works

1. **Pick a mode & session length** — Teach, Interview, Custom, or Sketch (Whiteboard). Set the session to 3 (Quick), 5 (Standard), or 7 (Deep) questions.
2. **Spin the wheel** — a question is picked at random from the curated banks (20 teach concepts, 16 system design questions) or generated on the fly for custom topics.
3. **Answer out loud or in writing** — speak via browser-native speech recognition (with automatic transcript cleanup and optional AI polish) or type. Tap progressive hints whenever you need scaffolding.
4. **Get instant feedback** — per-question dimensional scores, a strong point, and a specific fix, followed by a session report on your communication style, recurring strengths and flaws, and a weekly practice tip.

---

## Features

### Four Practice Modes

| Mode | What You Do | Sample Topics |
|------|------------|---------------|
| **Teach** | Explain a technical concept to a chosen audience persona | Backpropagation, RAG, The Attention Mechanism, Mixture of Experts |
| **Interview** | Answer system design & architectural questions | URL Shortener, CAP Theorem, Design a Rate Limiter, Eventual Consistency |
| **Custom** | Generate AI questions on any technical domain, with progressive hints | Kubernetes, GraphQL, React Hooks, Distributed Caching |
| **Sketch** | Draw system diagrams on an interactive Excalidraw canvas | Rate Limiter Architecture, CNN Flow, DNS Resolution, Freeform |

### Five Audiences (Teach Mode)

| Audience | Coaching Focus | Their Opening Asks… |
|----------|----------------|---------------------|
| 🧒 **Curious 10-Year-Old** | Physical analogies · intuition · no math | *"Wait, so is it like teaching a puppy new tricks?"* |
| 👔 **Non-Technical Recruiter** | Business impact · pragmatism · product value | *"How did this technology improve user outcomes?"* |
| 🧑‍💻 **Junior Developer** | Mental models · fundamentals first · edge cases | *"Can you walk me through the execution flow step by step?"* |
| 🎩 **C-Suite Executive** | Risk vs. return · budget impact · high-level architecture | *"What is our competitive advantage and failure risk?"* |
| 🤖 **Senior AI Engineer** | Mathematical rigor · trade-offs · failure modes | *"Which loss function did you optimize, and why not contrastive?"* |

### Configurable Session Length

| Length | Label | Time |
|--------|-------|------|
| 3 questions | Quick | ~5–7 minutes |
| 5 questions | Standard | ~10–15 minutes |
| 7 questions | Deep | ~20+ minutes |

### Voice Input & Transcript Cleanup

Built on the Web Speech API with a two-stage cleanup pipeline (`app/lib/transcript.js` → `POST /api/polish`):

- **Local cleanup (always on)** — removes filler words ("um", "uh", "like", "you know"), deduplicates repeated words, repairs voice-fragmentation, and fixes punctuation/capitalization.
- **Optional AI polish** — one click restructures a dictated answer into clean paragraphs and lists via the `/api/polish` endpoint, preserving your vocabulary and never adding new claims. An undo bar lets you revert instantly.
- **Live word count** with ideal-range guidance (80–200 words).

### Progressive Hint System

Three levels of hints per curated question — start with a nudge, escalate only if needed:

1. **Nudge** — a gentle push in the right direction
2. **Concept Outline** — key ideas organized for clarity
3. **Full Explanation** — the complete technical breakdown

### Session Reports & Growth Tracking

After each session you'll receive an end-of-session synthesis:

- **Communication style analysis** — how you naturally express ideas
- **Recurring strengths & growth areas** — patterns across your answers
- **Weekly practice tip** — one concrete action to try next
- **Progress tracking** — up to 20 past sessions stored locally, with sparkline trends and score badges (**Strong** · **Solid** · **Growing**)

---

## Screenshots

<div align="center">
  <img src="public/screenshots/hero-home.webp" width="700" alt="TeachLoop home screen with practice mode selection" />
  <br /><br />
  <img src="public/screenshots/session-report.webp" width="700" alt="TeachLoop session report with communication style analysis" />
</div>

---

## Quick Start

### Prerequisites

- **Node.js** 18.18+ (20 or 22 recommended — CI runs on Node 22)
- **Optional AI keys** — a free NVIDIA NIM key (recommended) or an OpenRouter key, only for real AI scoring. With neither, the app runs in demo mode (see below).

### Setup

```bash
# 1. Clone the repository
git clone https://github.com/bmo1177/TeachLoop.git
cd TeachLoop

# 2. Install dependencies
npm install

# 3. Configure environment (optional — see Environment Variables below)
cp .env.local.example .env.local

# 4. Start the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

> **No API key? No problem.** Without `NVIDIA_API_KEY` or `OPENROUTER_API_KEY`, TeachLoop runs in **demo mode** with deterministic mock scoring — the full loop (teach → feedback → report → whiteboard) works with zero configuration. Every demo result is tagged `demo: true` and labeled in the UI, so it's never mistaken for real AI scoring, and no upstream LLM call is ever made without a key.

### Environment Variables

Keys are read server-side only (in the `/api/eval` and `/api/polish` routes); never expose them to the client.

| Variable | Required | Description |
|----------|----------|-------------|
| `NVIDIA_API_KEY` | No | From [build.nvidia.com](https://build.nvidia.com) — recommended provider (free endpoint, ~1–3s responses). `NVIDIA_NIM_API_KEY` is accepted as an alias. Default model: `nvidia/nemotron-3.5-bolt-e4b`, override with `NVIDIA_MODEL` |
| `OPENROUTER_API_KEY` | No | Fallback provider from [OpenRouter](https://openrouter.ai/keys), used only when no NVIDIA key is present. Default model: `nvidia/nemotron-3-super-120b-a12b:free`, override with `OPENROUTER_MODEL` |
| — | — | With **neither** key configured, the app runs in demo mode (deterministic mock evaluation, clearly labeled in the UI) |

---

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint checks |
| `npm run test` | Run the Vitest unit test suite |
| `npm run test:watch` | Run Vitest in interactive watch mode |
| `npm run test:e2e` | Run Playwright end-to-end tests |

---

## Testing

Two automated suites, plus a GitHub Actions CI gate on every push/PR to `main` (lint → unit tests → production build, on Node 22):

- **Unit tests (Vitest)** — 75 tests across 6 files covering transcript cleanup and voice-fragmentation fixes, AI polish/provider logic, API prompt builders, response schema validators, the deterministic demo mock, and session-history utilities.
  ```bash
  npm run test
  ```
- **End-to-end tests (Playwright)** — the full user journey (Teach mode, audience selection, wheel transitions, answer submission, demo badges, session report generation, past-session persistence) plus Excalidraw whiteboard flows. Excluded from CI for now; run locally:
  ```bash
  npx playwright install --with-deps chromium
  npm run test:e2e
  ```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Framework** | [Next.js 15](https://nextjs.org) (App Router) |
| **UI** | [React 19](https://react.dev) |
| **Whiteboard** | [Excalidraw](https://excalidraw.com) |
| **Animation** | [Motion](https://motion.dev) |
| **Typography** | [Geist](https://vercel.com/font) |
| **Icons** | [Phosphor Icons](https://phosphoricons.com) |
| **AI Backend** | [NVIDIA NIM](https://build.nvidia.com) → [OpenRouter](https://openrouter.ai) fallback → deterministic demo mode |
| **Voice** | Web Speech API (browser-native), with local cleanup + optional AI polish |
| **Storage** | localStorage (sessions, whiteboards, theme) |
| **PWA** | Web app manifest + service worker (`public/manifest.json`, `public/sw.js`) |

---

## Project Structure

```
app/
  page.js                           # App shell, state machine, error boundary
  layout.js                         # Root layout, fonts, metadata, theme script
  globals.css                       # Global styles and modular imports
  not-found.js · global-error.js    # Branded 404 / error pages
  opengraph-image.js                # Generated social-share card
  pricing/ · privacy/ · terms/      # Trust pages
  styles/                           # 17 modular CSS stylesheets (tokens, themes, screens…)
  api/
    eval/route.js                   # Evaluation, question generation & report endpoint
    polish/route.js                 # Dictated-transcript structuring endpoint
  components/
    screens/                        # Home, Audience, Wheel, Session, Feedback,
                                    # CustomMode, CustomReview, Whiteboard, LoadingEval
    ui/                             # Nav, Footer, LogoMark, LoopMotif, ProgressBar,
                                    # ScoreRing, Sparkline, WhiteboardCanvas,
                                    # TemplateSelector, NotesPanel, OnboardingOverlay
  data/                             # Question banks, audiences, hints, templates
  hooks/                            # useVoice, useSessionHistory,
                                    # useWhiteboardHistory, useOnboarding
  lib/                              # api.js (client + prompts), aiProviders.js,
                                    # evalSchemas.js, mockAi.js (demo mode),
                                    # transcript.js, sessionHistory.js
  providers/ThemeProvider.js        # Theme context and theme switcher

tests/                              # Vitest unit tests (6 files, 75 tests)
e2e/                                # Playwright specs (core flow, whiteboard)
.github/workflows/ci.yml            # CI: lint + test + build on Node 22
```

---

## AI Provider Chain

Both API routes resolve a provider at request time (`app/lib/aiProviders.js`):

1. **NVIDIA NIM** — if `NVIDIA_API_KEY` (or its `NVIDIA_NIM_API_KEY` alias) is set. Default model `nvidia/nemotron-3.5-bolt-e4b`, JSON mode forced, reasoning disabled.
2. **OpenRouter** — if only `OPENROUTER_API_KEY` is set.
3. **Demo mode** — if neither is set, requests are answered by a deterministic local mock (`app/lib/mockAi.js`) and tagged `demo: true`. The polish route falls back to the local transcript finalizer instead.

Every model response is validated against a schema (`app/lib/evalSchemas.js`) before it reaches the client, with a 25-second timeout and one retry (exponential backoff on 429/5xx).

---

## Deployment

TeachLoop deploys on [Vercel](https://teach-loop-ten.vercel.app) with zero required configuration (`vercel.json` declares the Next.js framework):

1. Import the repository in Vercel.
2. Optionally add `NVIDIA_API_KEY` and/or `OPENROUTER_API_KEY` (plus model overrides) in Project Settings → Environment Variables for real AI scoring — without them the deployment runs in demo mode.
3. Deploy. No database or build customizations are needed; all user state lives in the browser.

---

## Themes

Three built-in themes, persisted in localStorage:

| Theme | Vibe |
|-------|------|
| **Sunrise Studio** | Warm neutrals, burnt-orange accent — like a teacher's notebook *(default)* |
| **Chalkboard** | Dark surface, yellow accent — a warm study room |
| **Blue Hour** | Cool slate, blue accent — professional and calm |

Switch themes from the navigation bar; your choice persists across sessions.

---

## Accessibility

TeachLoop is built toward WCAG 2.1 AA goals:

- **Keyboard navigation** with visible focus indicators
- **Reduced motion** — fully respected via `prefers-reduced-motion` (including bypassing the wheel spin)
- **Screen reader support** — ARIA labels, live regions, semantic HTML
- **Voice + keyboard** — Web Speech API input with a typed fallback everywhere
- **Skip links**, **44px minimum touch targets**, **iOS safe-area insets**, and print styles for session reports

---

## Browser Support

| Browser | Voice Input | Notes |
|---------|-------------|-------|
| **Chrome** | Full support | Best experience — recommended |
| **Edge** | Full support | Same Chromium engine |
| **Safari** | Limited | Web Speech API support varies by version |
| **Firefox** | Limited | Web Speech API support varies by version |

Keyboard input works across all browsers; voice input is a progressive enhancement.

---

## Security

Applied to both `/api/eval` and `/api/polish`:

- Rate limiting: 30 requests per minute per IP
- Same-origin validation on the `Origin` header
- 25-second upstream timeout with retry + exponential backoff on 429/5xx
- Multi-tier response schema validation (evaluations, custom questions, session reports) before anything reaches the client
- Input length caps (12,000 chars for evaluation prompts, 8,000 for polish); user input is never executed server-side
- Provider keys are read only in server routes and never sent to the client
- **Demo mode** — with no API key configured, no upstream LLM call is made; responses are deterministic local mocks tagged `demo: true`
- Security headers via `next.config.mjs`: `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy: camera=(), microphone=(self), geolocation=()`
- `X-Powered-By` header disabled

---

## Contributing

Contributions, suggestions, and issue reports are very welcome!

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/my-new-feature`)
3. Make your changes, then verify locally: `npm run lint && npm run test && npm run build` (these are the CI gates)
4. Commit your changes (`git commit -m 'Add my feature'`)
5. Push to the branch (`git push origin feature/my-new-feature`)
6. Open a Pull Request

---

## Known Limitations

- **Browser-local persistence** — sessions and sketches live in localStorage; clearing browser data clears your history. Cloud accounts and sync are on the roadmap.
- **Voice recognition varies by browser** — built on the Web Speech API, which works best in Chromium browsers (Chrome, Edge). Safari and Firefox support varies; keyboard input works everywhere.
- **Free-tier AI backend** — NVIDIA NIM by default (OpenRouter free-tier fallback). Response latency and rate limits vary with upstream traffic; demo mode covers the gap when no key is configured.

---

## License

This project is licensed under the [MIT License](LICENSE) — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**Built with care for technical professionals who want to communicate as well as they code.**

</div>
