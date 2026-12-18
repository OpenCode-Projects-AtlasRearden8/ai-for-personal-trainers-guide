# Privacy-First Templates and Printable Program Cards

This chapter gives you ready-to-use templates: privacy policies, client intake forms, printable program cards, and progress trackers. Every template is plain text or Markdown — copy it into your local files, customize it, print it, and own it. No SaaS platform required.

## Client Intake Form (Privacy-Aware)

Collect only what you need. Avoid protected health information (PHI) unless you’re a licensed healthcare provider operating within scope. For fitness professionals, stick to:

- Training history
- Goals
- Injuries/limitations (self-reported, not diagnosed)
- Availability
- Preferences

````
# Client Intake — [Initials] [Date]

**Training History**
- Years training consistently: ___
- Current frequency: ___ days/week
- Favorite training style: ________________
- Least favorite: ________________

**Goals (rank top 3)**
☐ Strength gain
☐ Muscle gain
☐ Fat loss
☐ Mobility/flexibility
☐ Athletic performance
☐ General health/energy
☐ Other: ________________

**Limitations & Injuries (self-reported)**
- Past injuries: _________________________________
- Current pain/discomfort: _______________________
- Movements that aggravate: ______________________
- Healthcare provider clearance: ☐ Yes  ☐ No

**Availability**
- Preferred days: _________________________________
- Session length: ________________________________
- Equipment access: ______________________________

**Preferences**
- Communication style: ☐ Text  ☐ Email  ☐ App  ☐ Voice note
- Feedback frequency: ☐ Daily  ☐ Weekly  ☐ Bi-weekly
- Program format: ☐ Spreadsheet  ☐ Printed cards  ☐ App
- Data sharing consent: I consent to anonymized data use for program improvement ☐ Yes  ☐ No

**Signature:** _________________________  **Date:** _______________
````

Save this as a `.md` file in `/Clients/Initials_ProgramName/intake.md`. You own it. It never leaves your device unless you choose to share it.

## Printable Program Card (One Page Per Session)

Print these on cardstock or regular paper. Clients love having a physical card to check off during the session — no phone in the gym.

````
┌─────────────────────────────────────────────────────────────┐
│  PROGRAM: [Program Name]  │  WEEK: [1-12]  │  DAY: [A/B/C]  │
├─────────────────────────────────────────────────────────────┤
│  CLIENT: [Initials]    DATE: ___________    SESSION: ___/___ │
├─────────────────────────────────────────────────────────────┤
│  WARM-UP (5 min)                                            │
│  ☐ ______________________________________________________  │
│  ☐ ______________________________________________________  │
│  ☐ ______________________________________________________  │
├─────────────────────────────────────────────────────────────┤
│  MAIN WORK                                                   │
│  Exercise          │ Sets × Reps   │ Weight   │ RPE  │ ✓   │
│  1. _____________  │ ___ × ___     │ _______  │ ___  │ ☐   │
│  2. _____________  │ ___ × ___     │ _______  │ ___  │ ☐   │
│  3. _____________  │ ___ × ___     │ _______  │ ___  │ ☐   │
│  4. _____________  │ ___ × ___     │ _______  │ ___  │ ☐   │
├─────────────────────────────────────────────────────────────┤
│  ACCESSORY / CONDITIONING                                    │
│  5. _____________  │ ___ × ___     │ _______  │ ___  │ ☐   │
│  6. _____________  │ ___ × ___     │ _______  │ ___  │ ☐   │
├─────────────────────────────────────────────────────────────┤
│  NOTES / PAIN LOG / SUBSTITUTIONS                            │
│  _________________________________________________________  │
│  _________________________________________________________  │
│  _________________________________________________________  │
└─────────────────────────────────────────────────────────────┘
````

Generate these with AI for each mesocycle:

````
**Prompt:** Create 12 printable program cards (one per week) for a 12-week upper-body mesocycle. Client: 32F, intermediate, training Mon/Wed/Fri. Use the printable card template format above. Include exercise, sets, reps, RPE targets, and space for weight entry. Vary exercises slightly weeks 1–4 (hypertrophy), 5–8 (strength), 9–12 (peak). Output as plain text I can copy into a file and print.
````

## Progress Tracker (Client-Facing)

A simple one-page tracker the client keeps at home or in their gym bag.

````
┌─────────────────────────────────────────────────────────────┐
│  PROGRESS TRACKER — [Program Name]  │  START: _______       │
├─────────────────────────────────────────────────────────────┤
│  KEY LIFTS — TEST WEEK 1 vs WEEK 12                          │
│  Exercise    │ Wk 1 (wt×reps) │ Wk 12 (wt×reps) │ Δ         │
│  Bench Press │ ______ × ___   │ ______ × ___    │ ________  │
│  Row         │ ______ × ___   │ ______ × ___    │ ________  │
│  Squat       │ ______ × ___   │ ______ × ___    │ ________  │
│  Deadlift    │ ______ × ___   │ ______ × ___    │ ________  │
│  OHP         │ ______ × ___   │ ______ × ___    │ ________  │
├─────────────────────────────────────────────────────────────┤
│  BODY MEASURES (optional)                                    │
│  Date      │ BW   │ Waist │ Hip   │ Chest  │ Arm (R) │ Arm (L)│
│  Start     │ ___  │ ____  │ ____  │ ____   │ _____   │ _____  │
│  Month 1   │ ___  │ ____  │ ____  │ ____   │ _____   │ _____  │
│  Month 2   │ ___  │ ____  │ ____  │ ____   │ _____   │ _____  │
│  Month 3   │ ___  │ ____  │ ____  │ ____   │ _____   │ _____  │
├─────────────────────────────────────────────────────────────┤
│  CONSISTENCY SCORE                                           │
│  Week 1: ☐☐☐☐☐☐☐  Week 2: ☐☐☐☐☐☐☐  ...  Week 12: ☐☐☐☐☐☐☐  │
│  (Shade one box per completed session)                       │
├─────────────────────────────────────────────────────────────┤
│  PERSONAL RECORDS THIS BLOCK                                 │
│  _________________________________________________________  │
│  _________________________________________________________  │
└─────────────────────────────────────────────────────────────┘
````

## Privacy Policy Template (Client-Facing)

If you collect any data, you need a privacy statement. This is a plain-English template — not legal advice. Have a lawyer review it for your jurisdiction.

````
# Privacy Notice — [Your Business Name]

**What I collect:** Training logs, check-in responses, progress photos (with consent), session notes.

**Why:** To design your program, track progress, and communicate with you.

**Where it lives:** On my personal devices (computer, phone). Not uploaded to cloud coaching platforms unless you explicitly request it.

**Who sees it:** Only me. No third parties, no advertisers, no data brokers.

**Your rights:** You can ask to see your data, correct it, or have it deleted at any time. I will comply within 30 days.

**Retention:** I keep records for 3 years after our last session, then securely delete them.

**Contact:** [Your email] for any data questions.

Effective: [Date]
````

Save as `privacy-notice.md` in your business folder. Give a copy to every new client.

## Data Deletion Request Template

When a client leaves, honor deletion requests promptly:

````
# Data Deletion Confirmation

Client: [Initials]
Request date: ____________
Data deleted:
☐ Intake form
☐ Check-in logs
☐ Progress photos
☐ Program files
☐ Communication history
☐ Payment records (if not legally required)

Deleted by: ________________  Date: ____________
Method: Secure erase / shred / other: ________________
````

## Emergency Quick-Reference Card

Print and keep in your gym bag:

````
┌─────────────────────────────────────────────────────────────┐
│  TRAINER QUICK REFERENCE                                     │
├─────────────────────────────────────────────────────────────┤
│  RPE SCALE: 7=3 left │ 8=2 left │ 9=1 left │ 10=fail        │
│  VOLUME PROGRESSION: +5–10% weekly max                       │
│  DELLOAD: Every 4–6 weeks, cut volume 40–50%, keep intensity │
│  PAIN RULE: >4/10 joint pain = modify or stop               │
│  SLEEP/STRESS: If both <3/5 for 1 week = deload             │
├─────────────────────────────────────────────────────────────┤
│  COMMON SUBSTITUTIONS                                        │
│  Bench → Floor Press, DB Floor Press, Push-up                │
│  OHP → Landmine Press, DB Z-Press, Incline DB Press          │
│  Squat → Box Squat, Goblet Squat, Split Squat                │
│  Deadlift → RDL, Trap Bar, KB Deadlift                       │
│  Row → Chest-Supported Row, Seated Cable, Band Pull-apart    │
├─────────────────────────────────────────────────────────────┤
│  CLIENT CODES:                                               │
│  ______ = ____________________  ______ = __________________  │
│  ______ = ____________________  ______ = __________________  │
└─────────────────────────────────────────────────────────────┘
````

## AI Prompt: Generate Full Template Pack

````
**Prompt:** Generate a complete template pack for a personal trainer starting a new 12-week client block. Include:
1. Client intake form (privacy-aware, plain English)
2. 12 printable program cards (one per week, Mon/Wed/Fri upper-body)
3. Progress tracker (key lifts, body measures, consistency)
4. Privacy notice (client-facing)
5. Data deletion confirmation form
6. Emergency quick-reference card (RPE, volume rules, pain rule, substitutions)

Output each as a separate Markdown code block I can save locally. No placeholders — use realistic examples for a 32F intermediate client.
````

Run this once, save the output to `/Templates/StarterPack/`, and you have a reusable foundation for every new client.

---

*Copyright (c) 2026 Asdale Dynamics, LLC. This guide is free to read and share non-commercially. Commercial redistribution requires permission.*