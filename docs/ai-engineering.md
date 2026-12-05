# AI engineering in Nodrion

AI shows up in three places: inside the product (the tutor), in the content pipeline (the factory), and in how the product is built (coding agents). This page describes each one and the general skills behind it.

---

## 1. The AI tutor: model orchestration in production

```mermaid
flowchart LR
  Q["User message"] --> Gate{"Kill switch on?<br/>Daily cap left?"}
  Gate -- no --> Stop["Friendly refusal<br/>no model call"]
  Gate -- yes --> T1["Tier 1<br/>fast, cheap model"]
  T1 -- "error or timeout" --> T2["Tier 2<br/>stronger model, same vendor"]
  T2 -- "still failing" --> T3["Tier 3<br/>other vendor"]
  T1 & T2 & T3 --> Fix["Parse + repair JSON<br/>normalise text"]
  Fix --> Log["Log tokens + cost per call"]
  Log --> R["Answer to the app"]
```

- **Model routing by measurement, not by brand.** I compared models side by side on real cards (same prompts, many turns) and made the cheaper model primary once it produced equally clean output at about a third of the cost.
- **Cross-provider fallback.** If one vendor has an outage, the third tier uses another vendor, so the feature survives a provider incident.
- **Structured output.** The tutor answers in JSON (text plus suggested follow-ups). Answers are parsed, repaired when a model breaks the format, and checked for mixed languages.
- **Cost observability.** Every call records provider, model, input, output and reasoning tokens, so cost per user and per model is visible. Telemetry is anonymised when an account is deleted.
- **Limits in the database, not the client.** Free and Pro caps are enforced by a database function with a row lock, so they hold even against a modified app.
- **Kill switch.** A server flag turns AI off instantly, without an app release.
- **Prompt safety.** User input and source text are delimited and treated as data, never as instructions.

## 2. The content factory: an LLM pipeline with quality gates

```mermaid
flowchart LR
  S["Source material"] --> G["Generate card<br/>PL + EN, quiz"]
  G --> V["Fact check<br/>against external sources"]
  V --> Q["Quality rules<br/>automated checks"]
  Q --> D["Near-duplicate check<br/>embeddings + cosine"]
  D --> H["Human approval<br/>admin panel"]
  H --> P["Published"]
```

- **Automated gates first, a human last.** Each stage can reject a draft, so the reviewer only sees cards that already passed every check.
- **Human in the loop.** Nothing reaches users without approval in the admin panel.

## 3. Embeddings and vector search

- Card embeddings are stored in Postgres with **pgvector**, next to the content, instead of in a cache file on one laptop.
- **Cosine similarity** finds near-duplicate concepts before a new card is approved.
- **Measured, not assumed.** I found that the embedding model returns slightly different vectors for identical text depending on the batch, so a "0.9999 = identical" threshold gave false results. The check now compares exact text first and uses similarity only for near-duplicates.
- **No index until it pays off.** With hundreds of rows a plain scan takes milliseconds. An approximate index (HNSW / IVFFlat) is planned for when the corpus reaches thousands of rows.
- The vector column is hidden from app users with column-level grants.

## 4. Building with AI agents

```mermaid
flowchart LR
  Me["Me<br/>product + approval"] --> Cap["Coordinator agent<br/>plans, routes, reports"]
  Cap --> Pl["Planner<br/>read-only, big model"]
  Cap --> W1["Worker A<br/>own git worktree"]
  Cap --> W2["Worker B<br/>own git worktree"]
  W1 & W2 --> Rev["Reviewer<br/>other vendor, read-only"]
  Rev --> PR["Pull request<br/>CI + risk class"]
  PR --> Me
```

- **One coordinator, several workers.** A coordinator agent turns my request into tasks, picks the model for each (a large model for risky or visual work, a smaller one for copy and cleanups) and runs workers in parallel, each in an isolated git worktree so they never edit the same files.
- **Guardrails as code.** Hooks block access to production unless it is named explicitly, CI computes the minimum risk class of each change, and irreversible changes need a review by a model from another vendor plus my click on Merge.
- **MCP (Model Context Protocol).** Agents read real signals through MCP servers instead of guessing: error tracking, hosting logs and deployments, product analytics and mobile build services. That makes bug reports reproducible and keeps answers grounded in production data.
- **Skills and written rules.** Repeatable procedures (database changes, releases, bug reproduction) are written once as agent skills and project rules, so every agent follows the same process.

## General skills

- Choosing and combining LLMs by quality, cost and latency, with fallbacks and measurement
- Prompt design for structured output, plus validation and repair
- LLM cost and usage telemetry
- Embeddings, vector databases (pgvector) and similarity search
- Retrieval with web grounding for fact checking
- Agent orchestration: planner, workers, reviewer, parallel isolation
- MCP integrations and tool use
- Safety: kill switches, server-side limits, prompt-injection hygiene, human approval
