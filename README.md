# Nodrion

**A bilingual (PL/EN) learning app: short knowledge cards, an AI tutor, quizzes and a personal knowledge map, live on the App Store and Google Play.**

[App Store](https://apps.apple.com/pl/app/nodrion/id6764873069) · [Google Play](https://play.google.com/store/apps/details?id=com.nodrionapp.nodrion) · [Website](https://www.nodrionapp.com)

<p align="center">
  <img src="media/demo.gif" width="270" alt="Nodrion: card feed, knowledge map and a mini-game">
</p>

<p align="center"><b><a href="media/demo.mp4">Watch the full walkthrough (1:42)</a></b></p>

<p align="center">
  <img src="media/01-feed.png" width="150" alt="Card feed">
  <img src="media/02-ai-tutor.png" width="150" alt="AI tutor (Deep Dive)">
  <img src="media/03-quiz.png" width="150" alt="Quiz">
  <img src="media/04-knowledge-map.png" width="150" alt="Knowledge map">
  <img src="media/05-games.png" width="150" alt="Mini-game">
</p>

> The recording shows the **next version of the app (React Native)**, currently in testing on a test account. The version in the stores today is the previous one, built as a web app in a native shell. The interface language in the recording is Polish; the app also runs in English.

> This is a public case study. The product code is private; this repository describes what I built, how it works and why I made the decisions I did.

---

## What I did

I am the founder and the only person on the project. I own product, architecture, data model, security model and release process. Most of the code is written by AI coding agents (Claude Code, Codex) working from my specifications, inside a delivery pipeline I designed: written plans, risk classes for every change, automated checks, an independent AI review for risky changes, and my own testing on real phones before anything reaches users.

Skills this project demonstrates:

| Area | In practice |
|---|---|
| **AI product engineering** | Multi-model tutor with cross-provider fallback, cost tracking per call, kill switch, structured JSON output with repair |
| **LLM pipelines** | Content factory: generation, grounded fact-checking, quality gates, semantic deduplication with embeddings |
| **Vector search** | Embeddings in Postgres (pgvector), cosine similarity for near-duplicate detection, measured noise floor |
| **Agentic development** | Orchestrating several coding agents in parallel (planner, workers, reviewer), each in its own git worktree |
| **MCP (Model Context Protocol)** | Agents read production signals through MCP servers: error tracking, hosting, analytics, mobile builds |
| **System design** | Server-authoritative in-app economy, row-level security, backward compatibility for old app versions |
| **Mobile delivery** | iOS + Android releases, in-app subscriptions, a live migration from a WebView app to React Native |
| **Data protection** | Secrets only on the server, rate limiting, consent-based analytics, data export and account deletion |
| **Internal tools** | Admin panel to review, edit and approve AI-generated content and spot duplicates |

Details: [AI engineering](docs/ai-engineering.md) · [Architecture decisions](docs/decisions.md)

---

## The product in one minute

- **Feed of knowledge cards.** One concept per card, front and back, in Polish and English. A card counts as learned after the user has actually read the back.
- **Quiz and Deep Dive.** Every card has a quiz. Deep Dive opens a short guided conversation with an AI tutor about that concept.
- **Knowledge map.** Everything the user has learned becomes a graph of connected concepts that grows over time.
- **Progression.** Tokens, XP, ranks, streaks, daily tasks, a wheel of fortune and a monthly leaderboard reward learning, with cosmetic items (map themes, frames, avatars) to unlock.
- **Mini-games.** Short puzzle games with levels, stars and a daily challenge.
- **Pro subscription.** More AI conversations per day, sold through the App Store and Google Play.

---

## Architecture

```mermaid
flowchart TB
  subgraph Phone["On the user's phone"]
    Legacy["Current app<br/>Next.js in a native WebView shell"]
    RN["Next app<br/>React Native + Expo<br/>native 3D map"]
    Core["Shared TypeScript core<br/>rules, catalogue, i18n, offline queue"]
    Legacy --- Core
    RN --- Core
  end

  subgraph Backend["Backend (EU region)"]
    API["Serverless API<br/>auth check, rate limit, secrets"]
    subgraph DB["Postgres platform"]
      Auth["Auth<br/>email, Apple, Google"]
      RLS["Row-level security<br/>on every table"]
      Fn["Database functions<br/>economy, purchases, limits"]
      Cron["Scheduled jobs"]
    end
  end

  subgraph External["External services"]
    LLM["LLM providers<br/>Anthropic, Google"]
    Pay["Subscriptions<br/>App Store, Google Play"]
    Obs["Error tracking + analytics"]
  end

  Factory["Content factory<br/>LLM pipeline + human review"]

  Core -- "A: sign-in, reads, own data" --> RLS
  Core -- "B: rewards, purchases, AI" --> API
  API -- "calls with service key" --> Fn
  API -- "tutor conversation" --> LLM
  Pay -- "webhook: who paid" --> Fn
  Factory -- "draft cards" --> DB
```

**Two roads to the data.** Simple, personal data (profile, saved cards, ratings) goes straight to the database, where row-level security checks every row. Anything with value (tokens, XP, purchases, Pro, AI) goes through the API, which verifies the session and rate limit and then calls a database function. The phone never decides how much it earns.

### How a reward is granted

```mermaid
sequenceDiagram
  participant P as Phone
  participant A as API
  participant F as DB function
  P->>A: "I learned card X" (no amount sent)
  A->>A: verify session, check rate limit
  A->>F: grant reward for X
  F->>F: lock balance, check "already rewarded?", read amount from config
  F-->>A: new balance
  A-->>P: result, UI shows the server's numbers
```

Two fast taps cannot double the reward, a modified client cannot choose the amount, and the same rule works offline: the phone queues the event and the server decides when it arrives.

---

## Hard problems I solved

**1. An economy that cannot be cheated from the phone.**
Every balance change runs inside one database transaction with a row lock, an "award once per concept" ledger and server-side prices. Clients only send intents. Security is enforced in layers: row-level security on every table, column-level grants, and functions that only the server can execute. I audit the live database catalogue, not only the migration files.

**2. Old app versions keep working for months.**
Store releases stay on phones long after a new version ships. Every API and database change is additive first and removed only later (expand / contract). A server-controlled minimum-version flag can ask outdated apps to update. The API contract is written down before the frontend is rewritten.

**3. Migrating a live app from WebView to React Native without losing user data.**
Business rules were moved, not copied, into a shared TypeScript package with parity tests, so both apps run the same code. On first launch the new app takes over the old app's session and local data. Build variants are guarded so a development build can never talk to production.

**4. A multi-model AI tutor that stays up and stays affordable.**
Three tiers across two providers with fallback, structured JSON output with automatic repair, per-call token and cost logging, daily caps enforced in the database, and a kill switch that turns AI off without a release. See [AI engineering](docs/ai-engineering.md).

**5. AI-generated content that is accurate and not repetitive.**
An LLM pipeline drafts cards, an automated fact check verifies them against external sources, quality rules reject weak drafts, and embeddings catch near-duplicates before a human approves anything.

---

## How I work

- **Plan first.** Risky changes get a written plan before any code.
- **Risk classes.** Every change is labelled by "what happens if this is wrong": reversible and invisible, reversible and visible, or irreversible (money, data, login). The class decides who reviews and who merges; CI enforces the minimum class.
- **Automated gates.** Lint, type checks, unit tests and builds for web and mobile on every pull request, plus guards that block secrets and unsafe migrations.
- **Independent review.** Irreversible changes get a second AI reviewer from a different vendor before they are pushed.
- **Dev before prod.** Database changes run on a development project first, with dry runs, and production changes need my explicit approval.
- **Real-device testing.** I test every user-visible change on an iPhone and an Android phone before release.

---

## Stack

TypeScript · React · Next.js · React Native · Expo · PostgreSQL · pgvector · Supabase (Auth, RLS, Edge Functions, cron) · Vercel · RevenueCat · Anthropic API · Google Gemini API · OpenAI embeddings · Upstash · Sentry · PostHog · GitHub Actions · EAS · Claude Code · Codex · MCP

---

## Contact

Patryk Wilk · [LinkedIn](https://www.linkedin.com/in/patrykwillk) · patrykwilk13579@gmail.com

Open to conversations about AI product engineering roles.
