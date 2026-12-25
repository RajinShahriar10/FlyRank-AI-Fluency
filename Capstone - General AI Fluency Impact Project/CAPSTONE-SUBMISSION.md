# Capstone — General AI Fluency · Impact Project

**Track:** General AI Fluency (Week 6, Capstone)  
**Student:** Rajin Shahriar  
**GitHub:** https://github.com/RajinShahriar10  
**Portfolio repo:** https://github.com/RajinShahriar10/FlyRank-AI-Fluency  
**Tool:** OpenCode (used in place of Claude Project — assigned tool choice allows any tool)

---

## 1) Where the next case study goes + the steps to add one

**Exact destination:** my portfolio's **Work / Projects** section (the 2nd page in the 4-page sitemap from Assignment 1: Home → Work/Projects → About → Contact). Each case study lives as its own Markdown file in the portfolio repo under `Work/Cases/` and is linked from the Work index and the two featured cards on Home.

Today's Work section has 2 cases:
1. `CraftUI` (frontend AI capstone — Assignment 3, Case Study 1)
2. `BE-07 — Putting an LLM behind an API` (Assignment 3, Case Study 2)

The next case becomes **case #3** in that same folder and gets one featured link on Home (Home stays limited to 2–3 featured cards so it doesn't bloat).

### Steps to add a new case (copy this checklist)

1. **Open the preserved project context** (`PROJECT-CONTEXT.md` in this folder, plus the OpenCode "Portfolio Build (AI Fluency)" project). It already has the proof statement, voice card, one audience, one action, and the final reusable prompt — no rebuild.
2. **Gather real facts first** from the project's README / repo: what the problem was, the one hard decision and trade-off, and verifiable proof (URL, repo, tests, eval numbers, screenshots). No invented metrics.
3. **Run the final reusable prompt** from `Assignment 4 - The Prompt Ladder/ASSIGNMENT-4-SUBMISSION.md`, pasting those facts into the `[CONTEXT]` block. Use the Week 2 three-beat shape: **The problem / What I did (and what I decided) / What came of it**.
4. **Edit hard in my voice:** read every line out loud; cut anything I wouldn't say or can't stand behind; check each beat carries a concrete proof detail and there is no "results-driven" filler.
5. **Check fit against the anchor:** one claim (turn an LLM into a working, shipped feature inside a real web app), one audience (hiring manager at an early-stage B2B SaaS startup), one action ("Send me a message"). If the case doesn't move that person toward that action, cut it.
6. **Add the file** to `Work/Cases/<case-name>.md`, link it from the Work index, and optionally swap one featured card on Home.
7. **Commit + push** to `FlyRank-AI-Fluency` with `git add -A && git commit -m "Add case study: <name>" && git push`.
8. **Only then** mark the reminder done and set the next named piece.

*Reuse note:* this is a short conversation with the project, not a rewrite of the identity kit.

---

## 2) The named next real piece of work

**BE-09 — AI Decision Flow**  
Repo: `D:\WDD-2204\FlyRank Internship\FlyRank Internship Backend\FlyRank Internship Backend W6 BE-09\`

**Why this one, specifically:** it extends the proof without repeating the first two cases. CraftUI proves a shipped streaming AI chat in Next.js; BE-07 proves a validated LLM API. **BE-09 proves I can build a visual, multi-step LLM workflow with background jobs** — a React Flow canvas where each node asks a local Ollama model one YES/NO question, Inngest executes each node as its own `step.run()`, graph validation rejects bad flows (missing prompts, dangling edges, cycles), and a live trace/log/history shows every decision, model, and duration. It's a real piece I already built, so no new work is needed to write the case.

**The 3-beat skeleton I'll fill in when the reminder fires:**
- **The problem:** LLM calls are easy; getting a user to build and trust a multi-step decision flow with background execution and visible results is hard.
- **What I did (and what I decided):** React Flow canvas + graph validation before any run; Inngest step-per-node traversal; strict YES/NO output against local Ollama (`qwen2.5:3b`), no paid key; persisted run state for live trace and history.
- **What came of it:** a working editor with live canvas highlights, decision trace, execution logs, run history, JSON import/export, and a sample support-triage path (`Intent router → YES → Support urgency → YES → Escalation → YES → END`).

---

## 3) Evidence of the reminder set

Two real reminders, not a vague intention:

**A. Automated recurring nudge (active in OpenCode Automations)**
- **ID:** `aut_2ac2bca64001DGp9SbaskWA9h1`
- **Name:** `Add BE-09 AI Decision Flow case study to portfolio`
- **Trigger:** `cron 0 9 1 * *` (9:00 AM on the 1st of every month, `Asia/Dhaka`)
- **Status:** `active` · **Next due:** `2027-01-01T09:00:00+06:00`
- **What it does:** sends a prompt into my session that names BE-09, points to the 3-beat format, voice card, proof statement, final reusable prompt, and BE-09's README, then commits and pushes the new case.
- Screenshot/record: `reminder-evidence.txt` (raw `automation.list()` output pasted verbatim).

**B. Calendar nudge (importable .ics)**
- **File:** `reminder-calendar-nudge.ics`
- **Event:** "Add BE-09 AI Decision Flow case study to portfolio" on **2027-01-01, 09:00–09:30 (Asia/Dhaka)**, with an alarm 15 minutes before and the 3-beat checklist in the description.
- Import it into Google Calendar / Outlook by opening the `.ics` file.

---

## 4) Build context preserved (so future updates are cheap)

Kept intact — the project/session **"Portfolio Build (AI Fluency)"** in OpenCode (Claude-Project equivalent) still carries:
- **Custom instructions:** proof statement pasted in, target person, one action, tutor role.
- **Voice card (added in Assignment 3):** "Direct, warm, plain, specific. No buzzwords."
- **Identity kit:** `Assignment 1 - Draw the Path` (4-page sitemap + one-action map), `Assignment 2 - What Are You Proving` (claim/person/action + why), `Assignment 3 - Frame It as Cases` (3-beat cases, Home/About/Contact copy, before/after), `Assignment 4 - The Prompt Ladder` (final reusable prompt).

A condensed copy lives in `PROJECT-CONTEXT.md` in this folder so nothing is lost if the tool changes. All of it is versioned in https://github.com/RajinShahriar10/FlyRank-AI-Fluency.

---

## Pass / revise self-check

- [x] **Concrete "how to add the next case" note, not a vague intention.** — 8 numbered steps, exact destination (`Work/Cases/`), exact 3-beat shape, exact checks.
- [x] **A specific next piece of work is named with a real reminder set.** — BE-09 AI Decision Flow, backed by an active recurring automation (`aut_2ac2bca64001DGp9SbaskWA9h1`, next due 2027-01-01) AND an importable calendar `.ics` nudge.
- [x] **The build context is preserved so future updates are cheap.** — OpenCode project instructions untouched + `PROJECT-CONTEXT.md` + identity kit committed to GitHub.
