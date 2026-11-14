# nodrion
Solo-built bilingual iOS/Android learning app: AI content pipeline, admin tooling, CI/CD (documentation only)
# Nodrion

A bilingual (PL/EN) iOS and Android app that replaces doomscrolling with short knowledge cards, quizzes and guided AI conversations. Built solo, end to end: product, backend, mobile, AI pipelines, admin tooling and release.

[App Store]([LINK_DO_APP_STORE](https://apps.apple.com/pl/app/nodrion/id6764873069?l=pl)) · [Google Play](LINK_DO_GOOGLE_PLAY)

> This repository is documentation only. The source code is private, and nothing here contains credentials, internal URLs or user data.

## What this project shows

| Area | What I built | Why it matters at work |
| --- | --- | --- |
| Full-stack delivery | A bilingual mobile app on Next.js, Capacitor, Supabase and Vercel, with in-app payments and store releases handled end to end | One person owning product, backend, mobile and release |
| Automation | A content pipeline that turns sources into reviewed bilingual cards: extract, verify, write, translate, deduplicate by embeddings, moderate, then human approval | Replaces repetitive manual work and keeps a person in control of quality |
| AI cost and reliability | A different model for each role (fast and cheap for extraction, stronger for writing), vendor fallback in live chat, usage limits, a kill switch, per-run limits and automatic abort on repeated failures, and a break-even cost analysis | Predictable AI spend and a service that degrades gracefully |
| Security and data protection | Row-level security on user data, business logic decided on the server, secrets kept server-side, rate limiting, idempotent payments, consent, data export and deletion, telemetry matched to the privacy policy | Data protection treated as design, not as an afterthought |
| CI/CD and process | Protected main branch, required CI (lint, types, automated tests, build), preview deployments, auto-merge only for low-risk changes, staged database migrations with rollback rehearsal, a smoke test after release | Fast shipping with controlled risk; the same discipline scales to a team |
| Admin tooling | A custom admin panel to review, edit and approve content, detect duplicates, scout topics and manage premium content | Internal tools that make operations self-serve |
| Observability | Error monitoring, uptime checks and consent-based product analytics | Problems found before users report them |

## Stack

Next.js · React · Capacitor · Supabase (PostgreSQL) · Vercel · RevenueCat · Sentry · PostHog · GitHub Actions · Anthropic Claude · Google Gemini · OpenAI (embeddings, moderation)

## How I work with AI agents

- I set the architecture, scope and acceptance criteria; AI coding agents implement under my supervision.
- Written working rules for the agents: read-only audit before changes, explicit out-of-scope list, evidence (tests, type checks, query results) before merge, nothing touches production without my approval.
- Models are matched to the task: a stronger model for audits and cross-file reasoning, a faster one for small, surgical edits.

## Not in this repository

Source code, database schema and migrations, prompts, content, keys, infrastructure identifiers, analytics data and anything about users.

## Contact

Patryk Wilk · [www.linkedin.com/in/patrykwillk ](url)· EMAIL: patrykwilk13579@gmail.com
