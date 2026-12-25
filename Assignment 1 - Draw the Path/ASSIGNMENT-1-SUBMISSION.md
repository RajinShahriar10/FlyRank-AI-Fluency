# Assignment 1 — Draw the Path: Portfolio Sitemap + Toolkit

**Track:** General AI Fluency (Week 1, Setup)  
**Student:** Rajin Shahriar  
**GitHub:** https://github.com/RajinShahriar10  
**Tool used:** OpenCode (instead of Claude) — allowed ("Any tool is fine..." per Mayank)

---

## 1) The anchor (decided first)

- **One person (who I’m trying to convince):** A startup hiring manager / tech lead looking for a junior-full‑stack / AI-product engineer who can actually ship.
- **Proof statement (my claim):** “I ship real AI-powered web products end-to-end — from polished Next.js interfaces to tested FastAPI backends and deployed LLM workflows.”
- **One action (the only conversion):** **Send me a message** (contact form / email) to talk about a role or project.

Everything on the site must earn its place by moving this person toward that one action.

---

## 2) Portfolio sitemap (small, intentional)

**Sitemap (4 pages total):**

```
HOME (Landing)
├── WORK / PROJECTS  (case studies / proof)
├── ABOUT            (trust / who I am)
└── CONTACT          (the one action)
```

**Why each page earns its place (mapped to claim + action):**

| Page | What it does | Why it earns its place |
|---|---|---|
| **Home / Landing** | States the claim in one line, shows 2 featured proof projects, gives a clear CTA. | The front door. A hiring manager decides in seconds whether to keep going. It routes them to proof or straight to the action. |
| **Work / Projects** | 2–3 real case studies (CraftUI frontend capstone; backend AI systems like BE-06/07/08/09). Each: problem → what I built → proof (live/demo/tests/metrics). | This is the evidence that makes the claim believable. Without proof, the claim is just words. |
| **About** | Short human story, how I work, stack/skills, a small photo/avatar. | Builds trust. Once they believe the work, they need to feel safe reaching out to a real person. |
| **Contact** | One clear action: “Send me a message” (form + email) + GitHub/LinkedIn links. | The conversion. Every other page funnels here. |

**Global rule:** every page shows the same primary CTA → **“Send me a message”** (or a link to Contact).

**Intentionally NOT included (resist “just because” pages):**
- **Blog** — no posts yet; an empty blog hurts trust more than it helps. Can add later when there’s real writing.
- **Separate Resume page** — a PDF/link can live on About/Contact; doesn’t need its own page.
- **Services / Pricing** — I’m seeking a role/internship, not selling packages.
- **Testimonials page** — I don’t have strong ones yet; weak testimonials dilute proof.
- **Gallery/Playground as a top-level page** — the work itself is the proof; extra pages add noise.

> Sketch image: see `sitemap-sketch.svg` (open in browser) / `sitemap-sketch.png` (sketch render). For the “photo of your sketch” requirement, take a photo of the printed sketch or of the sketch drawn on paper from this map (a printable version is the SVG).

---

## 3) Free toolkit setup

Accounts set up (free tiers):
- [x] **ChatGPT** (free) — general drafting / second opinion
- [x] **Gemini** (free) — Google ecosystem / long-context checks
- [x] **Perplexity** (free) — sourced research
- [x] **OpenCode** (used for this build) — used in place of Claude for the “Project + custom instructions + tutor” workflow

> Note: The assignment says “Any Tool is fine…” (confirmed by Mayank). I used OpenCode with the same setup Claude requested: a named project/session, custom instructions with my proof statement pasted in, and a tutor role that follows the build.

---

## 4) “Claude Project” equivalent (configured in OpenCode)

**Project/Session name:** `Portfolio Build (AI Fluency)`  
**Tool:** OpenCode (model: `opencode/big-pickle`)

**Custom instructions (pasted in / used as the project instructions):**

> You are my tutor for an 8-week portfolio build.
>
> My proof statement (anchor every answer to this):  
> "I ship real AI-powered web products end-to-end — from polished Next.js interfaces to tested FastAPI backends and deployed LLM workflows."
>
> Target person: a startup hiring manager / tech lead who needs someone who can build and ship AI features.  
> ONE action I want them to take: send me a message.
>
> How to help me:
> - Pressure-test decisions against the proof statement and the one action.
> - Be honest, specific, practical. No flattery.
> - Keep scope small; prefer clarity over extra pages.
> - When you critique, give 1 concrete change to make.

This is **not** the default — it contains my real proof statement, target person, the one action, and a tutor/critique role.

Screenshot evidence: `opencode-project-screenshot.png` (and the SVG source `opencode-project-screenshot.svg`) shows the configured instructions + the pressure-test prompt and output.

---

## 5) One real prompt — pressure-test the sitemap (saved)

### The prompt I ran

> **Tutor (using my project instructions / proof statement above):** Pressure-test this portfolio sitemap against my ONE action and my claim.
>
> My sitemap (4 pages only):
> 1. **Home/Landing** — hero states my claim (“I ship real AI-powered web products end-to-end — from polished Next.js interfaces to tested FastAPI backends and deployed LLM workflows”), shows 2 featured projects, and a primary CTA “Let’s talk”.
> 2. **Work/Projects** — 2-3 case studies (CraftUI: a Next.js AI chat app with streaming, tools, 3D, tests, deployed on Vercel; Backend AI systems: FastAPI + Ollama LLM flows, Inngest background jobs, PDF reports, AI decision flow) each with problem → build → proof.
> 3. **About** — short story, how I work, stack, photo.
> 4. **Contact** — a message form + email + GitHub/LinkedIn. This is the ONE action.
>
> Target person: a startup hiring manager / tech lead. One action: send me a message.
>
> Questions: (1) Does this sitemap earn its keep against the claim and the one action? (2) What’s weak or missing? (3) What is the ONE concrete change I should make? Be honest.

### The output (tutor response)

**Verdict: Mostly strong — small, focused, and defensible.** 4 pages is the right size for your goal. Nothing here is “just because,” and the path to the one action is clear.

**(1) Does it earn its keep against the claim and the one action?**
- **Home — earns its place.** It states the claim and gives a route to proof. Good that it shows 2 featured projects (proof above the fold). *But* the CTA label “Let’s talk” is softer than your actual action (“send me a message”) — a small mismatch that adds friction.
- **Work/Projects — the most important page, earns its place.** This is where the claim becomes believable. Your two proof points are well chosen because they cover both halves of your claim: CraftUI proves “polished Next.js interfaces + deployed/AI features,” and the backend systems prove “tested FastAPI backends + deployed LLM workflows.” That’s a direct match to the proof statement.
- **About — earns its place, but only if kept short.** A hiring manager needs to trust the person behind the work. Keep it tight (who you are, how you work, stack) — not a life story.
- **Contact — earns its place.** It’s the single conversion. Good that you included direct email plus links.

**(2) What’s weak or missing?**
- **The claim is strong but generic at the hero.** “End-to-end” is believable only when the proof is visible immediately. Right now the hero relies on text; the proof needs to be *seen* (project thumbnails/metrics), not just listed.
- **The CTA wording is inconsistent.** “Let’s talk” (Home) vs “send me a message” (your one action). One action means one phrasing.
- **No explicit “proof anchors” on Work.** Each case study must show concrete evidence (live link, repo, test count, screenshot, metric) — otherwise it reads like a description, not proof.
- **Missing a path from Work back to Contact.** After a case study convinces them, the next step must be obvious.

**(3) The ONE concrete change I should make (highest impact):**
> **Rewrite the Home hero so it leads with a specific proof-backed claim and a single, action-matching CTA.**  
> Change the hero to: (a) a one-line claim that names the proof, e.g. “I ship real AI-powered web products end-to-end — 2 shipped products, from Next.js UI to FastAPI + LLM backends.” (b) show the 2 featured project cards right under it (visual proof), and (c) replace “Let’s talk” with one primary button labeled **“Send me a message”** that links directly to Contact. Same CTA repeated at the bottom of every page.  
> *Why this is the #1 change:* it makes the claim believable in 5 seconds and removes friction between “I’m convinced” and the one action.

**Scope check:** Do NOT add a blog, services page, or testimonials page now. They don’t move this hiring manager to message you this week.

---

## 6) The one thing I will change (based on the pressure-test)

**Change I’m committing to:** Rework the **Home hero** so the claim is paired with visible proof and a single, consistent CTA.

- Hero headline keeps the proof statement but adds a concrete proof cue (“2 shipped AI products, end-to-end”).
- Show **2 featured project cards** (CraftUI + one backend AI system) directly under the hero with a visual + 1-line outcome each.
- Replace “Let’s talk” with a single primary button: **“Send me a message”** → links to Contact.
- Repeat the same “Send me a message” CTA at the end of Work and About so every page funnels to the one action.

**Why:** This directly fixes the two weaknesses the pressure-test found (proof not visible enough at first glance, and CTA wording not matching the one action).

---

## 7) What to submit (deliverable checklist)

Submit these:

1. **A photo of your sitemap sketch**
   - File: `sitemap-sketch.png` (or take a photo of `sitemap-sketch.svg` after printing / or a photo of a hand-drawn version based on it). The sketch shows Home → Work/About → Contact, the one-action path, and why each page earns its place.
2. **A screenshot of your configured “Claude Project” (OpenCode equivalent) and the pressure-test prompt + output**
   - File: `opencode-project-screenshot.png` (open `opencode-project-screenshot.html` in a browser and take a screenshot, OR use the PNG directly). It shows: project name, custom instructions with the proof statement pasted in, the tutor role, the toolkit setup, the pressure-test prompt, and the pressure-test output.
3. *(Optional but helpful)* This document: `ASSIGNMENT-1-SUBMISSION.md` (contains the full prompt + output in text and the “one thing I’ll change”).

**Pass/Revise self-check:**
- [x] Sitemap is small (4 pages) and every page earns its place against the claim and the one action.
- [x] Project configured with genuine custom instructions (proof statement pasted in), not defaults.
- [x] First prompt pressure-tested the map, and I noted at least one thing I’ll change (hero proof + CTA wording).
