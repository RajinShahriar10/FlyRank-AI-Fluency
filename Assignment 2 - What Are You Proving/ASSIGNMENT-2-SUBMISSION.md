# Assignment 2 — What Are You Proving?

**Track:** General AI Fluency (Week 1, Setup)  
**Student:** Rajin Shahriar  
**GitHub:** https://github.com/RajinShahriar10  
**Tool used:** OpenCode (AI as a thinking partner, not an author)

---

## How I used AI (thinking partner, not author)

I did not ask the AI to "write my proof statement." I used it to interview me and pressure-test my answers until the claim was narrow and true. Below is the interview trail (the pushback that mattered).

### Interview (AI asked → I decided)

**AI:** "List 3 things you can do. Which one do you have the strongest *shipped* proof for — not what you studied, but what you built and deployed?"
- **My answer (grounded in my repos):** I built (1) a full Next.js AI product (CraftUI: streaming Gemini chat, tool-calling rendered as components, 3D/shaders, tests, deployed on Vercel), (2) FastAPI backends (auth, DB, Docker, scrapers), (3) LLM/backend workflows (Ollama behind an API, Inngest background jobs, PDF reports, AI decision flow).
- **Decision:** The strongest *single* proof is #1 + the LLM-integration part of #3 — I can take an LLM and turn it into a real, working feature inside a web app. That's one skill. I dropped "backends in general" and "3D/shaders" as the primary claim because they dilute it.

**AI:** "Your Assignment 1 claim said 'end-to-end... interfaces to FastAPI backends to LLM workflows' — that's three skills hiding behind one sentence. Which ONE is the primary claim?"
- **Pushback accepted:** "End-to-end" is how I work, but the *claim* must name one skill. The one I can prove best is: turning an LLM into a usable, shipped web-app feature (the integration + product side). I narrowed to that.

**AI:** "Who is the specific person who could hire you? Not 'companies' or 'people'."
- **My answer:** A hiring manager / tech lead at an early-stage product startup (small team, shipping fast) who needs a junior engineer to add real AI features to their web product.
- **Pushback:** "Startup" is still a bit broad — what kind? 
- **Narrowed:** An early-stage B2B SaaS startup (small product team) — the kind of team that has a web app and wants to ship an LLM-powered feature without hiring a big AI team.

**AI:** "What's the ONE action? Pick one."
- **My answer:** I was torn between "email me" and "book a call" and "view my GitHub".
- **Decision:** **Email me** (send me a message) about a junior engineer role. One action. Viewing GitHub is supporting proof, not the action; a call is a second step after the message.

**AI:** "Could this statement describe any other junior dev's portfolio?"
- **Test:** If I remove "LLM into a working web-app feature" and the specific proof (CraftUI streaming chat with tool calls, deployed; LLM-behind-API workflows), it becomes generic. Keeping those details makes it mine.

---

## Deliverable

### The one-paragraph proof statement (claim + person + action)

> I can turn an LLM into a working, shipped feature inside a real web app — not a demo, but something a user can actually use (like a streaming AI chat with tool-calling, backed by a real API, tested and deployed). I’m proving this for a hiring manager at an early-stage B2B SaaS startup who needs a junior engineer that can add an AI-powered feature to their product without hand-holding. If that’s you, email me to talk about a junior engineering role on your team.

**Claim (one primary skill, named):** I can turn an LLM into a working, shipped feature inside a real web app.  
**Person (specific, could hire me):** A hiring manager at an early-stage B2B SaaS startup who needs a junior engineer to add an AI-powered feature to their product without hand-holding.  
**Action (one):** Email me to talk about a junior engineering role on your team.

### The one-line "why this needs to exist"

> A CV can list React, FastAPI, and “AI” as skills, but it can’t prove I can take an LLM from a prompt to a deployed, working feature that real users can actually use — this portfolio proves that.

---

## Pass / revise self-check

- [x] **One primary claim is named, not three skills hiding behind “and.”** — The claim is one skill: “turn an LLM into a working, shipped feature inside a real web app.” (Integration/feature-shipping is the single claim; “streaming/tool-calling/API/tested/deployed” are proof of that same claim, not extra claims.)
- [x] **The audience is a specific person who could hire you, not “everyone.”** — “A hiring manager at an early-stage B2B SaaS startup who needs a junior engineer to add an AI-powered feature to their product without hand-holding.”
- [x] **A single most-important action is chosen.** — “Email me…” (one action).
- [x] **The statement could only describe your proof, not any portfolio.** — Tied to my actual proof (streaming AI chat with tool-calling, real API, tested, deployed; LLM-behind-API workflows) and to a specific hiring context; a generic portfolio couldn’t honestly claim this.

## Evidence / grounding (why this is true for me)

- **CraftUI (frontend capstone, deployed):** Next.js AI chat with Gemini streaming, two real tools rendered as components (Zod-validated), 3D/shader work, Playwright + Vitest tests, deployed on Vercel. https://craftui-capstone.vercel.app
- **Backend AI systems:** FastAPI services putting an LLM behind an API (Ollama, structured/validated output), Inngest background jobs, PDF report generator, auth (Supabase), scraper — real working systems, not demos.
- **Repos:** https://github.com/RajinShahriar10 (FlyRank internship frontend + backend work)
