# eevi — Google for Startups AI Agents Challenge

**Voice-first AI language tutor that gets you speaking from day one.** Real spoken conversations on Gemini Live native audio, adapted to your level, interests, and challenges, grounded in a curriculum mapped to 15+ academic frameworks.

Live product: https://eevi.ai

---

## The problem

Over a billion people are learning a new language right now. Most will never learn to speak it. The $60B language-learning market is dominated by gamified apps, yet fewer than 10% of learners reach fluency, because these tools reward recognition-based tasks (tapping, matching) over actually speaking.

## The agent: a director / interactor split

A native-audio model's in-the-moment reasoning degrades as its prompt grows: the more lesson structure you inject, the less fluent and adaptive the speech. So we separate control from conversation.

- **Interactor** — Google Gemini Live (native audio) on Vertex AI. Handles only the live spoken exchange (speaking, feedback, correction) on deliberately light context (the current lesson beat plus a short lookahead), which keeps it natural and responsive.
- **Director** — FastAPI on Cloud Run. Owns the curriculum, lesson state, and per-learner journey, and drives lesson progression and on-screen surfaces (images, audio, whiteboard, step advancement) through a constrained, enum-validated function-call schema, so the model can advance the lesson but never invent or drift off the planned content.

![Architecture](architecture.png)

## Context-aware transcription

Raw speech-to-text fails on second-language pronunciation: a beginner's "Hola, me llamo Juan" can transcribe as garbage or be misdetected as another language. So the audio model instead emits an interpreted-speech marker that reads the utterance with lesson context (the target language and the words in play), which materially improves correction and assessment at low proficiency.

## Engineering for production

We treat prompt and system-instruction quality as an engineering discipline. An in-house optimization harness (OPRO-style analysis, Constitutional-AI-style critique, and prompt ablation) gated by a tiered evaluator (rule-based checks plus an LLM-as-judge) lets us version, test, and prune lesson prompts systematically while catching regressions before they ship.

## Tech stack

**Google Cloud / Google AI (the core)**
- Gemini Live (native audio) — real-time spoken tutoring
- Gemini Flash — lesson orchestration, grammar analysis, native TTS
- Vertex AI — serves all Gemini calls (ADC auth), pinned to europe-west4 for EU data residency
- Cloud Run — serverless FastAPI backend
- Cloud Storage — curriculum, compiled lesson prompts, vocabulary

**Application layer**
- Supabase (PostgreSQL + auth + edge functions) — learner data and progress
- React + TypeScript (web), Capacitor (iOS and Android)
- Stripe (billing), Sentry (monitoring)

## Try it

Live web app: https://eevi.ai

## Selected components

We have kept the full application source private (see the note to judges below), but these are the engineering pieces behind the agent. We are glad to share sanitized snippets of any of them with judges on request:

- **Director tool interface** — the enum-validated function-call schema the director uses to drive the on-screen surfaces (lesson overview, images, audio, whiteboard, step advancement). It lets the live model advance the lesson but never invent or drift off the planned content.
- **Stage-based spaced-repetition ladder** — a 9-stage, fixed-interval review scheduler (Anki-style) that decides which words resurface for each learner, and when.
- **Voice-session orchestration** — the real-time loop that connects to Gemini Live, manages turn-taking and session state to avoid stalls, and dispatches the director's function calls.

## A note for judges

eevi is a live product with real users, so we have chosen not to open-source the full codebase in public, and this repository is private. The live app is available to test at https://eevi.ai. We are very happy to grant judges access to this repository, share sanitized code excerpts, or walk through the implementation directly — just reach out via our Devpost submission.
