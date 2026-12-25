# Assignment 3 — Frame It as Cases: Work That Speaks for Itself

**Track:** General AI Fluency (Week 2, Foundations)  
**Student:** Rajin Shahriar  
**GitHub:** https://github.com/RajinShahriar10  
**Tool used:** OpenCode (thinking partner / interviewer, not an author) — same "tutor" setup as before

---

## Voice card (standing instruction for my project)

> **Voice:** Direct, warm, plain, specific. No buzzwords.

**How to use it (standing instruction):** "Write like Rajin: direct, warm, plain, specific. No buzzwords, no filler ('results-driven', 'passionate', 'leverage', 'cutting-edge'). Use my own words. Keep sentences short. Say what happened, what I decided, and what came out of it. If a claim can't be backed by the work, cut it."

*(Added to my OpenCode Portfolio Build project instructions as a standing rule, same as the Claude Project voice-card step in the brief.)*

---

## How I made this (interview, not ghostwriting)

I picked the real pieces from this internship (the ones my sitemap calls for) and had the AI interview me one question at a time. I answered messily, then drafted from my answers and edited hard. I cut anything I wouldn't say or couldn't stand behind.

### Interview notes (excerpt — CraftUI)

**AI:** What's the real problem this project solved — for you, not "the market"?
> Me: I kept saying I can build AI web apps, but I didn't have one solid thing that showed the whole thing working. Most demos are a chat box that breaks. I needed one real project I could point to.

**AI:** What was the hardest decision you made, and what did you trade off?
> Me: How to show tool results. The easy way is to dump JSON on the screen. I decided to make each tool render as a real component (a score card, a confirm/cancel card) and to share the same Zod schema between server and client so the UI can't go out of sync with the API. It took longer, but it proves I can build the feature, not just call an API.

**AI:** What actually came of it? Give me something concrete.
> Me: It's deployed at craftui-capstone.vercel.app. The chat streams tokens, the two tools render as cards, bad input gets blocked/rate-limited, and I have Vitest + Playwright tests (including keyboard-only checks). It's not a mockup — it's live.

**AI:** What would you cut if you were being honest?
> Me: I shouldn't brag about the 3D/shader stuff as the main point. It's there, but the proof for my claim is the AI chat that actually works.

### Interview notes (excerpt — BE-07 "Put an LLM behind your API")

**AI:** What was the problem?
> Me: I had messy book records (from a scraper) and I wanted an API to classify them and write a one-line summary. The problem is LLMs return messy stuff too — wrong categories, missing fields, extra text.

**AI:** What did you decide?
> Me: I locked the output to a fixed JSON shape with Pydantic (only 6 categories allowed). I added a timeout, bounded retries, and one "repair" retry where the code asks the model to fix its own bad JSON. I also logged cost per call and added a kill switch. I didn't trust the first good-looking result.

**AI:** How did you know it worked?
> Me: I wrote 8 hand-labelled eval cases (including a prompt-injection case). First model (gemma3:1b) scored 5/8 on my v2 prompt. I swapped to qwen2.5:3b (one env var) and it scored 8/8. The retry even saved a cold-start timeout on the first run. It's a small eval, so 8/8 doesn't mean "perfect" — it means it passed this set.

---

## The sitemap pieces (framed)

My sitemap (from Assignment 1): **Home → Work/Projects → About → Contact** (one action: send me a message).

Below are the framed pieces for each part the sitemap calls for: 2 case studies (Work), plus the About bio and Contact/CTA copy. The Home hero uses the same claim and points to the one action.

---

## HOME (Landing) — hero copy

**Eyebrow:** Rajin Shahriar — junior engineer who builds AI-powered web products

**Headline:** I turn LLMs into features people can actually use.

**Subtext:** From a Next.js interface to a tested FastAPI backend to a deployed LLM workflow — I build the whole thing and ship it. Here are two projects that prove it.

**Primary CTA (one action):** Send me a message  
**Secondary (supporting, not the action):** See the work

---

## WORK / PROJECTS — Case Study 1

### CraftUI — a real AI chat app, built and deployed

**The problem**  
I could talk about building AI web apps, but I didn't have one solid project that proved it. Most AI demos are a chat box with a hard-coded reply. I wanted something real: a working app that talks to an LLM, handles the messy parts, and is actually live on the web.

**What I did (and what I decided)**  
I built CraftUI, a Next.js app with a streaming AI chat powered by Gemini. The main decision was how to handle tool calls. The easy way was to print the model's JSON on the screen. Instead, I made each tool return a real UI component — a score card and a confirm/cancel card — and I shared the same Zod schema between the server and the client so the UI and the API always agree on the shape of the data.

I also treated it like a real product, not a demo: the chat route has rate limiting and input caps, the API key stays on the server, and I wrote Vitest unit tests and Playwright end-to-end tests (including keyboard-only checks). I deployed the whole thing on Vercel as one project.

**What came of it**  
CraftUI is live at [craftui-capstone.vercel.app](https://craftui-capstone.vercel.app). The chat streams replies token by token, the two tools render as real cards (not raw JSON), and bad requests get blocked before they hit the model. It’s the project I point to when I need to show, not just say, that I can ship an AI feature inside a web app.

*Proof: live demo + GitHub repo + tests (Vitest/Playwright) + deployed on Vercel.*

---

## WORK / PROJECTS — Case Study 2

### Putting an LLM behind an API (without trusting it blindly)

**The problem**  
I had messy book records from a scraper and needed an API that could sort each book into a category and write a one-line summary. The hard part wasn't calling an LLM — it was trusting the answer. LLMs happily return the wrong category, missing fields, or extra text.

**What I did (and what I decided)**  
I built a small FastAPI endpoint (`POST /enrich`) that sends one book record to a local LLM (Ollama, `qwen2.5:3b`) and returns a fixed JSON answer. I locked the output with Pydantic: only six categories are allowed, the summary has a length limit, and the response must match the schema.

I didn't trust "it worked once." I added a timeout, bounded retries, and one repair retry that asks the model to fix its own bad JSON. I logged the cost of every call and added a kill switch. Then I wrote 8 hand-labelled eval cases (including a missing-description case and a prompt-injection case) and measured the result. The first model I tried (`gemma3:1b`) scored 5/8 on my prompt; switching to `qwen2.5:3b` (one environment variable) brought it to 8/8 on the same set.

**What came of it**  
The endpoint returns clean, validated JSON or a clear error — never raw model text. Bad input gets rejected before any model call. The eval caught real failures (and even a cold-start timeout that the retry recovered from). It's a small eval (8 cases), so I treat 8/8 as "passes this set," not "perfect." But it shows how I build LLM features: fixed output, measured, and safe to fail.

*Proof: FastAPI endpoint + Pydantic schema + 8-case eval + cost/latency logs + retry/repair logic (runs locally, no paid key).*

---

## ABOUT — bio (short, speaks to the one audience)

I’m Rajin Shahriar, a junior engineer who likes building web products that actually work. Through my FlyRank internship I’ve shipped a Next.js AI chat app (streaming, tool-calling, tested, deployed on Vercel) and a set of FastAPI backends that put LLMs behind real APIs — with validation, retries, and evals instead of blind trust.

I’m most interested in early-stage product teams where I can help ship AI-powered features end to end. I care about clear code, honest trade-offs, and getting something real in front of users.

**What I work with:** Next.js, React, TypeScript, FastAPI, Python, LLM APIs (Gemini/Ollama), testing, Docker, Git.

---

## CONTACT — CTA copy (one action)

**Heading:** Want to add an AI feature to your product?

**Body:** If you’re hiring a junior engineer who can take an LLM feature from idea to something shipped and working, I’d like to hear from you.

**Primary CTA (the one action):** Send me a message  
**Direct email:** rajinshahriar10@gmail.com *(replace with your real email before publishing)*  
**Also find me here:** [GitHub](https://github.com/RajinShahriar10) · [LinkedIn](add-your-link)

*Note to self: keep one action. GitHub/LinkedIn are supporting links, not the CTA.*

---

## Before / After (generic AI line → my edited version)

This shows the difference between generic AI copy and my voice.

**Before (generic AI, the kind of line a model gives you by default):**
> "I am a passionate, results-driven full-stack developer who leverages cutting-edge AI technologies to deliver innovative, scalable solutions and drive impactful digital experiences."

**What’s wrong with it:** It could describe anyone. "Passionate, results-driven, leverages, cutting-edge, innovative, scalable, impactful" — all filler, zero proof. No specific skill, no real project, no person, no action. I would never say this out loud.

**After (my edited version, in my voice):**
> "I turn LLMs into features people can actually use. I built a streaming AI chat app that’s live on Vercel, and a FastAPI endpoint that returns validated LLM answers instead of raw model text."

**Why this is mine:** It names one skill, points to two real things I built, and says what they do in plain words. I can stand behind every part of it.

---

## Pass / revise self-check

- [x] **A framed case exists for each piece the sitemap calls for, not a bare screenshot or a title.** — Work has 2 framed case studies (CraftUI, BE-07 LLM API). Home, About, and Contact copy are also included for the sitemap.
- [x] **Each case has the three beats and could only describe their project.** — Problem / What I did (and what I decided) / What came of it. Specific details (Gemini streaming, Zod-shared schemas, Vercel URL, Pydantic 6 categories, 8-case eval, gemma 5/8 → qwen 8/8, repair retry) make them non-generic.
- [x] **It sounds like a specific person, the before/after shows the difference from generic AI copy.** — Voice card applied; before/after included.
- [x] **It speaks to the one audience and points at the one action; it's tight, no "results-driven" filler.** — Audience: hiring manager at an early-stage product/B2B SaaS team. Action: “Send me a message”. Filler cut.