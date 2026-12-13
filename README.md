# Nodrion: AI engineering case study

**Solo-built bilingual (PL/EN) learning app with an AI tutor, an LLM content pipeline and a server-authoritative in-app economy. Approved by Apple and Google and live on both stores.**

[App Store](https://apps.apple.com/pl/app/nodrion/id6764873069) · [Google Play](https://play.google.com/store/apps/details?id=com.nodrionapp.nodrion) · [Website](https://www.nodrionapp.com)

> This is a public case study. The product code is private; this repository describes what I built, how it works and why I made the decisions I did.

---

## Start here

| Read | What you will find |
|---|---|
| **[AI engineering →](docs/ai-engineering.md)** | Multi-model LLM orchestration in production (fallback across vendors, structured JSON output, cost telemetry, kill switch), an LLM content pipeline with fact-checking and quality gates, embeddings and vector search (pgvector), and how I run several AI coding agents with MCP and guardrails |
| **[Architecture decisions →](docs/decisions.md)** | Six decision records with context, choice and cost: business rules in the database, row-level security, backward compatibility without API versioning, a WebView-to-React-Native migration and measured model routing |

---

## Problems I solved

| # | Problem | Solution | Tools |
|---|---|---|---|
| 1 | **A modified phone must not be able to award itself tokens, XP or Pro.** | Clients only send intents. Every balance change runs in one database transaction with a row lock, an "award once" ledger and server-side prices. Security in layers: row-level security on every table, column-level grants, server-only functions, audited against the live database. | PostgreSQL, Supabase RLS, serverless API, rate limiting |
| 2 | **An AI tutor that stays up during a provider outage and stays affordable.** | Three model tiers across two vendors with automatic fallback, JSON output with repair, per-call token and cost logging, daily caps enforced in the database and a kill switch that turns AI off without a release. | Anthropic API, Google Gemini API, Postgres functions |
| 3 | **AI-generated content that is accurate and not repetitive.** | An LLM pipeline drafts cards, an automated fact check verifies them against external sources, quality rules reject weak drafts, embeddings catch near-duplicates, and a human approves everything in an admin panel. | LLM pipeline, OpenAI embeddings, pgvector, admin tooling |
| 4 | **Old app versions stay on phones for months.** | Every API and database change is additive first and removed later (expand / contract). A server-side minimum-version flag can ask outdated apps to update. The API contract is written before the frontend changes. | API contract, feature flags |
| 5 | **Migrating a live app from WebView to React Native without losing user data.** | Business rules moved, not copied, into a shared TypeScript package with parity tests. The new app takes over the old session and local data on first launch. Build variants are guarded so a dev build cannot reach production. | TypeScript, React Native, Expo, EAS |
| 6 | **Shipping safely as one person with AI coding agents.** | Written plans, a risk class for every change, CI gates, an independent AI review from another vendor for irreversible changes, dev-before-prod database changes and testing on real phones. Agents read production signals through MCP. | Claude Code, Codex, MCP, GitHub Actions, git worktrees |
| 7 | **One paid subscription unlocking Pro on many accounts.** A store subscription belongs to the Apple/Google account on the phone, not to the in-app account, so "Restore purchases" on a second account moved Pro there while the first account kept it, and every new account also got the monthly bonus again. | Subscription transfers from the payment provider now trigger a server-side re-check of both accounts: only the account that currently holds the subscription keeps Pro. Monthly subscription bonuses are keyed to the store transaction, so one paid period pays out once no matter how many accounts touch it. Verified end to end on a dev database (A to B to C: only C keeps Pro, one payout). | RevenueCat webhooks, Supabase Edge Functions (Deno), PostgreSQL, idempotency keys |

---

## Skills this project demonstrates

| Area | In practice |
|---|---|
| **AI product engineering** | Multi-model tutor with cross-provider fallback, cost tracking per call, kill switch, structured JSON output with repair |
| **LLM pipelines** | Content factory: generation, grounded fact-checking, quality gates, semantic deduplication with embeddings |
| **Vector search** | Embeddings in Postgres (pgvector), cosine similarity for near-duplicate detection, measured noise floor |
| **Agentic development** | Orchestrating several coding agents in parallel (planner, workers, reviewer), each in its own git worktree |
| **MCP (Model Context Protocol)** | Agents read production signals through MCP servers: error tracking, hosting, analytics, mobile builds |
| **System design** | Server-authoritative in-app economy, row-level security, backward compatibility for old app versions |
| **Process and requirements** | Translating business and store/GDPR requirements into specifications, process and data-flow mapping, risk-based change control |
| **Mobile delivery** | iOS + Android releases, in-app subscriptions, a live migration from a WebView app to React Native |
| **Data protection** | Secrets only on the server, rate limiting, consent-based analytics, data export and account deletion |
| **Internal tools** | Admin panel to review, edit and approve AI-generated content and spot duplicates |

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

## How I work

I am the founder and the only person on the project. I own product, architecture, data model, security model and release process. Most of the code is written by AI coding agents (Claude Code, Codex) working from my specifications, inside a delivery pipeline I designed:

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

## The product

- **Feed of knowledge cards.** One concept per card, front and back, in Polish and English. A card counts as learned after the user has actually read the back.
- **Quiz and Deep Dive.** Every card has a quiz. Deep Dive opens a short guided conversation with an AI tutor about that concept.
- **Knowledge map.** Everything the user has learned becomes a graph of connected concepts that grows over time.
- **Progression.** Tokens, XP, ranks, streaks, daily tasks and a monthly leaderboard reward learning, with cosmetic items to unlock.
- **Pro subscription.** More AI conversations per day, sold through the App Store and Google Play.

<details>
<summary><b>Screenshots and walkthrough video</b></summary>

<p align="center">
  <img src="media/01-feed.png" width="150" alt="Card feed">
  <img src="media/02-ai-tutor.png" width="150" alt="AI tutor (Deep Dive)">
  <img src="media/03-quiz.png" width="150" alt="Quiz">
  <img src="media/04-knowledge-map.png" width="150" alt="Knowledge map">
  <img src="media/05-games.png" width="150" alt="Mini-game">
</p>

<p align="center"><a href="https://github.com/Patryk97531/nodrion/raw/main/media/demo.mp4">Download the full walkthrough video (1:42, MP4)</a></p>

The recording shows the next version of the app (React Native), currently in testing. The version in the stores today is the previous one, built as a web app in a native shell. The interface language in the recording is Polish; the app also runs in English.

</details>

---

## Contact

Patryk Wilk · [LinkedIn](https://www.linkedin.com/in/patrykwillk) · patrykwilk13579@gmail.com

Open to roles in AI product engineering, process automation and finance transformation.
