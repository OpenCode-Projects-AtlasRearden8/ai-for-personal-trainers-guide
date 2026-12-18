# Client Check-Ins and Progress Tracking

The best program is useless if you can’t track whether it’s working. Most trainers either spend hours in spreadsheets or skip tracking entirely. This chapter shows how AI can help you write efficient check-in messages, parse client responses into structured data, and maintain progress records without a single spreadsheet formula.

## The Check-In Cadence

A sustainable rhythm for most clients:

- **Weekly (text/email):** 3–5 questions, 5 minutes to complete
- **Bi-weekly (video/voice):** 15-minute call to review form, discuss barriers
- **Monthly (written report):** Progress summary, program adjustments, next-block preview

AI can draft the weekly questions, summarize bi-weekly call notes, and generate the monthly report from your raw inputs.

## Copy-Paste Prompt: Weekly Check-In Template

````
**Prompt:** Write a weekly check-in template for a strength/hypertrophy client. Include:
1. Training adherence (0–7 sessions completed)
2. Sleep quality (1–5 scale)
3. Stress level (1–5 scale)
4. Joint pain/soreness (body map with 1–10 pain scale)
5. Motivation (1–5 scale)
6. One open-ended question about barriers or wins
Keep it under 200 words. Friendly, non-judgmental tone. Format so the client can reply with numbers and short answers.
````

Run this, save the output as your master template, and customize the questions per client (e.g., add “morning heart rate” for clients doing cardio, or “calorie adherence” for fat-loss clients).

## Parsing Client Responses

Clients rarely reply in perfect structure. They might say: “Did 3 sessions this week, sleep was terrible (woke up 3x/night), stress is 8/10 because of work deadline, left knee is achy after lunges maybe 4/10, motivation dropped to 2.”

You can feed that raw text into AI and get structured output:

````
**Prompt:** Parse this client check-in response into structured JSON:
{
  "sessions_completed": integer,
  "sleep_quality": integer (1-5),
  "stress_level": integer (1-5),
  "pain_notes": [{"body_part": string, "pain_level": integer (1-10), "notes": string}],
  "motivation": integer (1-5),
  "barriers": string
}

Response: "Did 3 sessions this week, sleep was terrible (woke up 3x/night), stress is 8/10 because of work deadline, left knee is achy after lunges maybe 4/10, motivation dropped to 2."
````

This gives you structured data you can append to a local file (JSON, CSV, or plain text) — no spreadsheet needed. You maintain a running log file per client on your own device, fully offline.

## Monthly Progress Report

At the end of each mesocycle, you want to show the client what changed. AI can write the narrative from your raw numbers:

````
**Prompt:** Write a monthly progress summary for a client. Input data:
- Month: 1 (weeks 1–4)
- Bench press: 135×8 → 145×8
- Row: 110×8 → 120×8
- Bodyweight: 162 → 160 lb
- Waist: 33 → 32 in
- Sessions completed: 11/12
- Average sleep: 3.2/5
- Average stress: 3.8/5
- Noted left shoulder discomfort week 3, resolved with substitution

Tone: encouraging, objective, 200–300 words. Highlight wins, acknowledge challenges, preview next month’s focus. No medical claims.
````

The output is a professional-looking report you can email or print. It takes 2 minutes to generate instead of 30 minutes to write.

## Local Progress Log (No Spreadsheet Required)

Create a folder on your computer: `/Clients/Initials_ProgramName/`

Inside, keep three files:
- `checkins.md` — weekly responses (raw + parsed)
- `metrics.txt` — key numbers (date, exercise, weight, reps, RPE)
- `reports.md` — monthly summaries

Example `metrics.txt`:
```
2026-01-07 | Bench Press | 135 | 8 | RPE 8
2026-01-09 | Row | 110 | 8 | RPE 7
2026-01-14 | Bench Press | 140 | 8 | RPE 8
```

You can ask AI to analyze this log at any time:

````
**Prompt:** Analyze this training log and summarize strength trends, volume trends, and any red flags (pain, missed sessions, RPE creep). Log content: [paste metrics.txt]
````

This is your “spreadsheet” — a plain text file you own, version, and control. No cloud, no subscription, no vendor lock-in.

## Check-In Automation (If You Want It)

If you use a local AI (like Ollama, LM Studio, or a self-hosted model), you can write a simple script that:
1. Sends the weekly check-in template via email/SMS
2. Receives the reply
3. Parses it with the JSON prompt above
4. Appends to the client’s `checkins.md` and `metrics.txt`

This is optional. Many trainers prefer the manual copy-paste approach because it keeps them connected to the client’s voice. Do what fits your workflow — the goal is recovered time, not maximum automation.

## Red Flags to Watch For

AI can help you catch patterns you might miss. Monthly, prompt:

````
**Prompt:** Review this client’s last 4 weeks of check-ins and metrics. Flag any of:
- >2 missed sessions per week
- Sleep average <2.5/5
- Stress average >4/5
- Any joint pain >5/10 on 2+ consecutive weeks
- RPE consistently >9 on main lifts
- Motivation <2/5 for 2+ weeks

Return a bullet list of concerns and one recommended action per concern.
````

This is your early-warning system. It doesn’t replace your coaching judgment — it ensures you don’t miss signals buried in a month of scattered messages.

---

*Copyright (c) 2026 Asdale Dynamics, LLC. This guide is free to read and share non-commercially. Commercial redistribution requires permission.*