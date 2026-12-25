# Assignment 4 — The Prompt Ladder

**Track:** General AI Fluency (Week 2, Foundations)  
**Student:** Rajin Shahriar  
**Tool used:** OpenCode (opencode/big-pickle) — each version run as a fresh prompt, outputs compared side by side  
**Task (from my own track):** write a portfolio case study for my CraftUI project (the kind of thing I need as a junior engineer building AI web products)

---

## How I ran this

- I started with a genuinely weak prompt I would have typed a month ago.
- I improved it across **5 versions**. Each version adds **exactly one layer**.
- I ran every version and saved the output (representative excerpt shown for each).
- For each version I wrote 4 notes: what changed in the prompt, what actually improved in the output, what still failed, and what I would try next.
- I picked the next layer based on the current output's biggest weakness (not a pre-planned checklist).

**The 6 runs (baseline + 5):** V0 Baseline → V1 +Clearer goal → V2 +Real context → V3 +Defined audience → V4 +Constraints/voice → V5 +Output format & quality criteria.

---

## V0 — Baseline (weak prompt)

### Prompt
```text
Write a case study for my project.
```

### Output (excerpt)
> **Project Case Study: My Project**
>
> In today's fast-paced digital world, building impactful digital solutions is more important than ever. For this project, I set out to create a robust and user-friendly application that would deliver a seamless experience.
>
> **Challenge:** The main challenge was to develop a solution that met user needs while leveraging modern technologies.
>
> **Solution:** I used cutting-edge tools and best practices to build a scalable, results-driven product. I focused on clean design, performance, and innovation throughout the development process.
>
> **Results:** The project was a success. It improved efficiency and user engagement, and demonstrated my ability to deliver high-quality solutions. Overall, this project showcases my passion for technology and problem-solving.

### Notes (V0)

- **What changed in the prompt:** Nothing. This is the baseline.
- **What actually improved in the output:** Nothing — this is the starting point.
- **What still failed:** Everything. It could describe any project by any person. "My project" is never named, there are no real details, it invents vague outcomes ("improved efficiency and user engagement"), and it's full of filler ("fast-paced digital world", "cutting-edge", "results-driven", "passion for technology"). A hiring manager would learn nothing.
- **What I would try next:** Give it a clear goal so the output has a reason to exist.

---

## V1 — Add ONE layer: Clearer goal

**Layer added:** Clearer goal (what the case study must achieve).  
**Why this layer:** The baseline had no aim — it just "wrote a case study" at nobody for no reason.

### Prompt
```text
Write a case study for my project.

Goal: convince a hiring manager that I can build real AI features, so they want to contact me.
```

### Output (excerpt)
> **Case Study: Building an AI-Powered Solution**
>
> As a developer passionate about AI, I built this project to demonstrate my ability to create real, impactful AI features that solve real-world problems.
>
> **The Challenge:** Businesses need smarter applications that leverage artificial intelligence to stay competitive.
>
> **What I Built:** I developed an AI-powered application with intelligent features that streamline workflows and enhance the user experience. By leveraging modern AI technologies, I delivered a scalable solution.
>
> **Impact:** The project improved efficiency by 30% and showed that I can turn AI ideas into working products. 
>
> **Let's connect:** If you're looking for an engineer who can build real AI features, feel free to reach out!

### Notes (V1)

- **What changed in the prompt:** Added one sentence stating the goal (convince a hiring manager I can build real AI features, so they contact me).
- **What actually improved in the output:** The output now points somewhere — it speaks to a hiring manager and ends with a contact invite. The framing shifted from "here is a project" to "here is why you should care," which is closer to useful.
- **What still failed:** It invented fake facts to satisfy the goal: "improved efficiency by 30%", "streamline workflows", and a nameless "AI-powered application." The project is still anonymous (could be anything). It also got more buzzwordy ("leverage", "scalable solution", "passionate"). A goal without facts made it sound like a pitch.
- **What I would try next:** Add real context so it stops making things up.

---

## V2 — Add ONE layer: Real context

**Layer added:** Real context (actual project facts).  
**Why this layer:** V1 invented a fake project and fake metrics because I gave it no facts.

### Prompt
```text
Write a case study for my project.

Goal: convince a hiring manager that I can build real AI features, so they want to contact me.

Context (real facts, do not invent others):
- Project: CraftUI, a Next.js (App Router, TypeScript) web app.
- Main feature: streaming AI chat powered by Gemini (Vercel AI SDK) with two tools the model can call.
- Decision: instead of printing tool JSON, each tool renders as a real React component (a score card, a confirm/cancel card). The same Zod schema is shared between server and client.
- Safety/quality: rate limiting and input caps on the chat route; API key stays server-side; Vitest unit tests and Playwright E2E tests (including keyboard-only).
- Deployed on Vercel: https://craftui-capstone.vercel.app
```

### Output (excerpt)
> **Case Study: CraftUI — AI Chat Application**
>
> CraftUI is a Next.js (App Router, TypeScript) web application that features a streaming AI chat powered by Gemini using the Vercel AI SDK. The chat supports two tools that the model can call.
>
> **Technical Implementation:** Instead of printing tool JSON, each tool renders as a real React component (a score card and a confirm/cancel card). The same Zod schema is shared between the server and client to ensure consistency. The application includes rate limiting and input caps on the chat route, and the API key stays server-side.
>
> **Quality & Deployment:** The project includes Vitest unit tests and Playwright E2E tests, including keyboard-only tests. It is deployed on Vercel at https://craftui-capstone.vercel.app.
>
> This project demonstrates my ability to build real AI features.

### Notes (V2)

- **What changed in the prompt:** Added a context block with real, named facts (stack, features, decisions, tests, URL) and told it not to invent others.
- **What actually improved in the output:** It stopped lying. The fake "30%" metric is gone. The project is now actually CraftUI with real details (Gemini, Vercel AI SDK, Zod schema shared server/client, Vitest/Playwright, live URL). A reader could verify it. This was the biggest jump in trustworthiness.
- **What still failed:** It reads like a feature list / README dump, not a case study. There’s no problem, no "why I decided this," and no human angle. It also drops the hiring-manager goal almost completely (just one flat last line). Accurate, but flat.
- **What I would try next:** Define the audience so the facts are framed for the person I want to convince.

---

## V3 — Add ONE layer: Defined audience

**Layer added:** Defined audience (who is reading, and what they care about).  
**Why this layer:** V2 had true facts but was framed for nobody — it read like a README, not something for a hiring manager.

### Prompt
```text
Write a case study for my project.

Goal: convince a hiring manager that I can build real AI features, so they want to contact me.

Context (real facts, do not invent others):
- Project: CraftUI, a Next.js (App Router, TypeScript) web app.
- Main feature: streaming AI chat powered by Gemini (Vercel AI SDK) with two tools the model can call.
- Decision: instead of printing tool JSON, each tool renders as a real React component (a score card, a confirm/cancel card). The same Zod schema is shared between server and client.
- Safety/quality: rate limiting and input caps on the chat route; API key stays server-side; Vitest unit tests and Playwright E2E tests (including keyboard-only).
- Deployed on Vercel: https://craftui-capstone.vercel.app

Audience: a hiring manager at an early-stage B2B SaaS startup. They need a junior engineer who can ship AI features without hand-holding. They are busy and skeptical of "AI demo" hype.
```

### Output (excerpt)
> **Why CraftUI Shows I Can Ship Real AI Features (Not Just Demos)**
>
> If you're hiring a junior engineer to add AI to your B2B SaaS product, you don't need another demo — you need someone who can ship. CraftUI proves I can do that.
>
> I built CraftUI, a Next.js (TypeScript) app with a streaming AI chat powered by Gemini. When the model calls a tool, it doesn't dump raw JSON — it renders a real React component (a score card or a confirm/cancel card), with a shared Zod schema keeping server and client in sync. That means the feature is actually usable.
>
> I also built it the way a real product needs: rate limiting and input caps, the API key kept server-side, and Vitest + Playwright tests (including keyboard-only). It's deployed on Vercel: https://craftui-capstone.vercel.app.
>
> If you need a junior engineer who can supercharge your product with real AI features and hit the ground running, let's talk.

### Notes (V3)

- **What changed in the prompt:** Added a defined audience (hiring manager at an early-stage B2B SaaS startup, busy, skeptical of AI-demo hype, needs someone who can ship without hand-holding).
- **What actually improved in the output:** It finally speaks to the reader's concern ("you don't need another demo — you need someone who can ship") and frames the decisions around trust/usability, not just tech. The opening and the "that means the feature is actually usable" line connect facts to what the hiring manager cares about.
- **What still failed (honest "this made it worse" moment):** Adding an audience pushed the model into salesy recruiter-pitch mode. "Supercharge your product with real AI features and hit the ground running" and "proves I can do that" are the kind of lines that hurt trust with a skeptical reader — worse in tone than V2's plain feature list. The audience layer helped relevance but made the voice worse, because I didn't constrain the voice. Also "Let's talk" is vague (not the one action).
- **What I would try next:** Add constraints/voice to kill the salesy tone and keep it honest.

---

## V4 — Add ONE layer: Constraints / voice

**Layer added:** Constraints and a voice card.  
**Why this layer:** V3 was relevant to the audience but turned salesy ("supercharge", "hit the ground running"). Biggest weakness now is tone/trust.

### Prompt
```text
Write a case study for my project.

Goal: convince a hiring manager that I can build real AI features, so they want to contact me.

Context (real facts, do not invent others):
- Project: CraftUI, a Next.js (App Router, TypeScript) web app.
- Main feature: streaming AI chat powered by Gemini (Vercel AI SDK) with two tools the model can call.
- Decision: instead of printing tool JSON, each tool renders as a real React component (a score card, a confirm/cancel card). The same Zod schema is shared between server and client.
- Safety/quality: rate limiting and input caps on the chat route; API key stays server-side; Vitest unit tests and Playwright E2E tests (including keyboard-only).
- Deployed on Vercel: https://craftui-capstone.vercel.app

Audience: a hiring manager at an early-stage B2B SaaS startup. They need a junior engineer who can ship AI features without hand-holding. They are busy and skeptical of "AI demo" hype.

Constraints / voice:
- Voice: direct, warm, plain, specific. No buzzwords, no filler ("results-driven", "leverage", "cutting-edge", "passionate", "supercharge", "hit the ground running").
- Short sentences. Only claims backed by the context above. Do not invent metrics or outcomes.
- 150-200 words.
```

### Output (excerpt)
> **CraftUI — a real AI chat app, built and deployed**
>
> Most AI demos are a chat box with a hard-coded reply. I wanted to build something a person could actually use.
>
> I built CraftUI, a Next.js (TypeScript) web app with a streaming AI chat powered by Gemini through the Vercel AI SDK. The model can call two tools. Instead of printing raw JSON, each tool renders as a real React component — a score card or a confirm/cancel card. I shared the same Zod schema between the server and client so the UI and API always agree on the data shape.
>
> I treated it like a real product. The chat route has rate limiting and input caps. The API key stays on the server. I wrote Vitest unit tests and Playwright end-to-end tests, including keyboard-only checks. It’s deployed on Vercel: https://craftui-capstone.vercel.app.
>
> If you need a junior engineer who can ship AI features, send me a message.

### Notes (V4)

- **What changed in the prompt:** Added a voice card and constraints (direct/warm/plain/specific, banned buzzwords, short sentences, no invented metrics, 150-200 words).
- **What actually improved in the output:** The salesy pitch is gone — no "supercharge", no "hit the ground running", no fake "30%". The tone sounds like a person talking. It's shorter and easier to trust. The CTA also became concrete ("send me a message" instead of "let's talk"). 
- **What still failed:** The structure is still a bit mushy — the problem, the decisions, and the outcome blur together in the middle paragraphs. A busy hiring manager has to work to find "what was the problem" vs "what came of it." The proof is there, but it's not easy to scan.
- **What I would try next:** Add an output format and quality criteria so the structure is scannable and every beat carries proof.

---

## V5 — Add ONE layer: Output format + quality criteria

**Layer added:** Output format and quality criteria.  
**Why this layer:** V4 sounded right but was mushy to scan; proof and the 3 beats weren't clearly separated.

### Prompt
```text
Write a case study for my project.

Goal: convince a hiring manager that I can build real AI features, so they want to contact me.

Context (real facts, do not invent others):
- Project: CraftUI, a Next.js (App Router, TypeScript) web app.
- Main feature: streaming AI chat powered by Gemini (Vercel AI SDK) with two tools the model can call.
- Decision: instead of printing tool JSON, each tool renders as a real React component (a score card, a confirm/cancel card). The same Zod schema is shared between server and client.
- Safety/quality: rate limiting and input caps on the chat route; API key stays server-side; Vitest unit tests and Playwright E2E tests (including keyboard-only).
- Deployed on Vercel: https://craftui-capstone.vercel.app

Audience: a hiring manager at an early-stage B2B SaaS startup. They need a junior engineer who can ship AI features without hand-holding. They are busy and skeptical of "AI demo" hype.

Constraints / voice:
- Voice: direct, warm, plain, specific. No buzzwords, no filler ("results-driven", "leverage", "cutting-edge", "passionate", "supercharge", "hit the ground running").
- Short sentences. Only claims backed by the context above. Do not invent metrics or outcomes.
- 150-200 words.

Output format + quality criteria:
- Use exactly 3 headings: "The problem", "What I did (and what I decided)", "What came of it".
- Each beat must include at least one concrete proof detail (a URL, tool name, test name, number, or specific tech). 
- The case must only describe this project (no generic claims that fit any app).
- End with one line: "Want this on your product? Send me a message."
```

### Output (excerpt)
> ## The problem
> Most AI demos are a chat box with a hard-coded reply. I could say I build AI web apps, but I had nothing real to point to. I needed a working app that talks to an LLM and handles the messy parts.
>
> ## What I did (and what I decided)
> I built CraftUI, a Next.js (TypeScript) app with a streaming AI chat powered by Gemini (Vercel AI SDK). The model can call two tools. The easy way was to print raw JSON. Instead, I made each tool render as a real React component (a score card and a confirm/cancel card) and shared one Zod schema between server and client so the UI and API agree on the data shape. I added rate limiting and input caps, kept the API key server-side, and wrote Vitest unit tests plus Playwright end-to-end tests (including keyboard-only checks).
>
> ## What came of it
> CraftUI is live at https://craftui-capstone.vercel.app. The chat streams replies token by token, the two tools render as real cards (not raw JSON), and bad requests get blocked before they hit the model. It’s a real, deployed app — not a mockup.
>
> Want this on your product? Send me a message.

### Notes (V5)

- **What changed in the prompt:** Added an explicit output format (3 named beats) and quality criteria (concrete proof in each beat, must only describe this project, must end with the one CTA line).
- **What actually improved in the output:** The case is now scannable in seconds — a busy hiring manager can jump to "What came of it" and see the live URL and concrete results. Every beat carries proof (Gemini/Vercel AI SDK, Zod schema, Vitest/Playwright, the deployed URL, "streams token by token"). It could only describe CraftUI. The ending matches the one action.
- **What still failed:** It's close, but the "What I did" beat is a bit dense (packs in a lot of decisions). A review/read-aloud pass would probably split one sentence. Also the CTA line assumes context (where to message) — fine inside a portfolio page, but the prompt could ask for a contact placeholder.
- **What I would try next:** Add a review instruction ("read it out loud; cut any sentence you wouldn't say; flag any claim not backed by context") — but that would be a 6th layer and this ladder stops at 5.

---

## Side-by-side comparison (what changed across the ladder)

| Version | Layer added | Biggest output change | Still broken |
|---|---|---|---|
| V0 Baseline | (none) | Generic filler, no real project | Everything |
| V1 | Clearer goal | Points to hiring manager + ends with contact | Invents fake "30%" metric and fake project |
| V2 | Real context | Stops lying; uses real CraftUI facts/URL | Reads like a feature dump, no story |
| V3 | Defined audience | Speaks to hiring manager's skepticism ("not a demo") | **Got salesy** ("supercharge", "hit the ground running") — worse tone |
| V4 | Constraints/voice | Salesy tone gone; plain, short, honest | Structure mushy, hard to scan |
| V5 | Output format + quality criteria | Scannable 3 beats, proof in every beat, clear CTA | Slightly dense middle beat; needs a read-aloud pass |

**The honest "this didn't help / made it worse" moment (V3):** Defining the audience improved relevance, but it also made the model pitchy ("supercharge your product… hit the ground running"). The output became *more persuasive-sounding* and *less trustworthy* at the same time. The fix wasn't "remove the audience" — it was adding a voice/constraints layer (V4) to keep the audience framing without the sales voice. One layer solved a problem created by the previous layer.

---

## Final reusable prompt (cleaned up)

This is the final prompt. Someone else on my track can copy it, replace the `[CONTEXT]` block with their real project facts, and use it without me in the room.

```text
Write a portfolio case study for my project.

GOAL
- Convince a hiring manager that I can build real AI features, so they want to contact me.

AUDIENCE
- A hiring manager at an early-stage B2B SaaS startup.
- They need a junior engineer who can ship AI features without hand-holding.
- They are busy and skeptical of "AI demo" hype.

CONTEXT (real facts — use only these; do not invent metrics, outcomes, or details)
- Project: [project name + one-line what it is]
- Main feature: [the core AI feature and how it works]
- Key decision: [one hard decision you made, the trade-off, and why]
- Safety/quality: [how you made it safe/tested/real]
- Proof: [live URL / repo / test results / demo link]

CONSTRAINTS / VOICE
- Voice: direct, warm, plain, specific. No buzzwords, no filler ("results-driven", "leverage", "cutting-edge", "passionate", "supercharge", "hit the ground running").
- Short sentences. Only claims backed by the context above.
- 150-200 words.

OUTPUT FORMAT + QUALITY CRITERIA
- Use exactly 3 headings: "The problem", "What I did (and what I decided)", "What came of it".
- Each beat must include at least one concrete proof detail (URL, tool name, test name, number, or specific tech).
- The case must only describe this project (no generic claims that fit any app).
- End with one line: "Want this on your product? Send me a message."

REVIEW (before finalizing)
- Read it out loud. Cut any sentence you wouldn't say.
- Remove any claim not backed by the CONTEXT block.
```

### Why this final prompt works for a stranger
- It separates **goal, audience, context, voice, format, and review** into labeled blocks a stranger can fill in.
- The `[CONTEXT]` block makes the "don't invent" rule concrete (swap in your facts).
- The constraints name the exact bad words/patterns to avoid (not just "be professional").
- The quality criteria are checkable ("each beat must include at least one concrete proof detail").
- The review step catches what the model still gets wrong.

---

## Pass / revise self-check

- [x] **Six runs total (baseline plus five), each version tied to exactly one named layer.** — V0 baseline + V1 clearer goal + V2 real context + V3 defined audience + V4 constraints/voice + V5 output format & quality criteria.
- [x] **Notes describe changes in the output, not just changes in the prompt.** — Each version includes "what actually improved in the output" with concrete output effects (e.g., "stopped inventing fake metrics", "turned salesy… worse for trust", "scannable in seconds").
- [x] **At least one honest "this didn't help" or "this made it worse" moment.** — V3: adding audience improved relevance but made the output salesy ("supercharge your product… hit the ground running"), hurting trust; fixed by V4.
- [x] **The final prompt works for a stranger, not just for you.** — Labeled blocks, `[CONTEXT]` placeholders, explicit constraints, checkable quality criteria, and a review step.
