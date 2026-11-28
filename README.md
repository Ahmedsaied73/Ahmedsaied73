# Hi, I'm Ahmed

I'm a first-year engineering student at Beni Suef University. I build software for Egyptian teachers: a white-label e-learning platform in Arabic, with AI-assisted grading, a student AI assistant and an admin copilot.

## What I'm building

**E-learning platform for teachers** ([backend](https://github.com/Ahmedsaied73/e-lrn-backend) · [frontend](https://github.com/Ahmedsaied73/a-e-lrn-frontend))
Arabic-first (RTL, with English LTR), built for secondary-school teachers in Egypt.
- Video courses on Bunny Stream with signed playback and sequential unlocking
- Quizzes with a rich essay editor for math and chemistry, plus a symbol keyboard
- Photo-to-answer: the student photographs their handwritten solution and AI extracts it into the editor, so they don't have to type everything. It works together with the keyboard, so they can correct any symbol
- AI essay grading (Gemini) with a confidence threshold and a teacher inbox fallback
- An AI study assistant that answers students' questions in their subject and sends them reports on their performance, their mistakes and how to fix them
- An admin AI agent that runs platform actions through guarded tools: read-only by default, with preview-and-confirm for destructive actions
- Payments through Paymob, a CI pipeline, and per-teacher VPS deployment

**Multi-agent system** (EazifyAi)
An internal "virtual team" built with LangGraph and Gemini: an orchestrator that routes work to marketing and sales agents, with more agents planned. Prototype stage.
<!-- TODO: add the repo link once the repo name is confirmed -->

<!-- VERIFY before publishing: I could not find the photo-to-answer feature or the student performance reports in the public Dev branches. I found only the AI study chat (src/services/aiStudent) and stroke-based handwriting recognition whose default provider is a mock. Push that code or delete those two bullets. -->


## Stack
TypeScript, JavaScript, Python, Go, Rust · Node.js, Express, Prisma, PostgreSQL, vector databases · Next.js, React, Redux Toolkit, Tailwind · Redis, BullMQ · LangGraph, Gemini · Docker, GitHub Actions
<!-- VERIFY before publishing: Go, Rust and vector databases do not appear in e-lrn-backend or a-e-lrn-frontend, and I have not seen the multi-agent repo. Keep each one only if a public repo uses it, or if you can show a small project and talk about it in an interview. -->


## Interested in
EdTech, AI feedback for learners, and B2B sales for education products in Egypt and the MENA region.

<!-- TODO: add contact line: LinkedIn and email -->
