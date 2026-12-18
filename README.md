# AI for Personal Trainers Guide

A substantive beginner manual for personal trainers and fitness coaches using AI to build periodized programs, write client check-ins, draft social content, and track progress — without spreadsheets.

**Published by Asdale Dynamics, LLC** — beginner-friendly AI education, books, and practical tools.

> "Explain AI like a friend would: plain English, step by step, never condescending." — Dylan Asdale, founder of Asdale Dynamics, LLC

---

## What This Guide Covers

| Chapter | Topic | Key Deliverables |
|---------|-------|------------------|
| 1 | Getting Started | Why this guide exists, first AI session, privacy-first workflow |
| 2 | Building Periodized Programs | 12-week mesocycle prompt, undulating periodization, RPE auto-regulation |
| 3 | Client Check-Ins & Progress | Weekly check-in template, AI parsing, monthly reports, local text-file logs |
| 4 | Social Media Content | Content repetition principle, Reels scripts, tone checks, content bank |
| 5 | Privacy-First Templates | Intake form, printable program cards, progress tracker, privacy notice, deletion form |

All content is **plain English**, **printable**, and **privacy-first** — your client data never leaves your device unless you choose.

---

## Usage

```bash
# Read the Markdown docs locally
cat /workspace/opencode-lab/ai-for-personal-trainers-guide/docs/01-getting-started.md

# View the static HTML site (open in browser)
open /workspace/opencode-lab/ai-for-personal-trainers-guide/site/index.html
# Or: firefox site/index.html
# Or: python3 -m http.server 8000 --directory site && open http://localhost:8000

# Print program cards for clients (from Chapter 5)
lpr docs/05-privacy-templates.md  # then print the card section
```

### Quick Start (2 minutes)

1. Open `site/index.html` in your browser
2. Read Chapter 1 → run your first AI prompt
3. Copy the 12-week mesocycle prompt from Chapter 2
4. Paste into your AI tool, adjust for your client
5. Print the program card template from Chapter 5

---

## Project Structure

```
ai-for-personal-trainers-guide/
├── idea.md                 # Quality gate: VERDICT: BUILD
├── LICENSE                 # MIT License
├── README.md               # This file
├── STATUS.md               # Build verification
├── docs/                   # 5 Markdown chapters (~4,356 words)
│   ├── 01-getting-started.md
│   ├── 02-periodized-programs.md
│   ├── 03-client-checkins-progress.md
│   ├── 04-social-content.md
│   └── 05-privacy-templates.md
├── site/                   # 6 static HTML files (index + 5 chapters)
│   ├── index.html
│   ├── 01-getting-started.html
│   ├── 02-periodized-programs.html
│   ├── 03-client-checkins-progress.html
│   ├── 04-social-content.html
│   └── 05-privacy-templates.html
└── templates/              # (Referenced in Chapter 5)
```

---

## Key Features

- **No subscriptions, no cloud, no vendor lock-in** — all prompts and templates work with any AI (ChatGPT, Claude, Llama, local models)
- **Privacy-first by design** — client initials only, local text-file logs, no PHI collection
- **Print-ready** — program cards and progress trackers formatted for paper
- **Substantive** — 5 chapters, 4,356+ words, zero placeholder content
- **Beginner-accessible** — no technical jargon, step-by-step prompts, "friend" tone

---

## License

MIT License — **Copyright (c) 2026 Asdale Dynamics, LLC**

See [LICENSE](LICENSE) for full terms.

---

## About Asdale Dynamics, LLC

Founded October 2026 in Indiana by Dylan Asdale (registered nurse, AI author, creator of *The Massive AI Manual* and dylanasdale.github.io). The LLC publishes beginner-friendly AI education, books, guides, and practical tools — including open-source apps, templates, and small-business utilities.

This guide reflects the LLC's core style: **clear, warm, polished, tested, local-first, no secrets or personal data**.

---

*Built with Git. No CI/CD pipelines, no secrets, no co-author trailers.*