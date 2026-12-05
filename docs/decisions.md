# Architecture decisions

Short records of the decisions that shaped Nodrion: the context, the choice and what it cost.

---

## 1. React Native instead of separate Swift and Kotlin apps

**Context.** The first app was a web app in a native WebView shell. Animations, haptics and the knowledge map hit its limits on mid-range phones.

**Decision.** Move to React Native + Expo. Only the 3D knowledge map is written natively (Swift and Kotlin).

**Why.** One codebase for both platforms means every feature and every bug fix is done once and tested once. Two native apps would double the slowest resource on a one-person team: testing on real devices. The backend is the same in both options, so this choice affects only the frontend.

**Cost.** One native module per platform for the map, and a migration period with two apps in the stores.

---

## 2. Business rules live in the database, behind a thin API

**Context.** The app has an economy (tokens, XP, purchases, subscriptions). A modified client must not be able to award itself anything.

**Decision.** Every rule that changes a balance runs as a Postgres function inside one transaction. The serverless API checks who is calling and how often, then calls the function with a key the phone never sees.

**Why.** Atomic writes with row locks, one place for each rule, and the same guarantees for every client: web, old app, new app.

**Cost.** SQL logic needs database tests and careful migrations, which are slower to change than application code.

---

## 3. Two roads to the data instead of "everything through the API"

**Decision.** Personal, low-value data (profile, saved cards, ratings) is read and written directly, protected by row-level security. Anything with value goes through the API.

**Why.** Less server code and lower latency for the common case, while value-bearing actions keep a trusted path.

**Cost.** Every table must have correct row-level security. I verify this against the live database, not only the migration files.

---

## 4. Backward compatibility instead of API versioning

**Context.** Store builds stay on phones for months.

**Decision.** No `/v1`, `/v2`. Every change is additive first; old fields and endpoints are removed only after no supported app uses them (expand / contract). A server-side minimum-version flag can ask outdated apps to update.

**Why.** Versioning duplicates code. For a small team, discipline plus a written API contract is cheaper and works.

**Cost.** The rule must be enforced on every change, so it is part of the review checklist.

---

## 5. Shared TypeScript core: "move, don't copy"

**Decision.** Rules used by more than one app move into a shared package without platform dependencies. Platform features (storage, purchases, analytics) are injected through small interfaces.

**Why.** A rule exists in exactly one place, so the old and new apps cannot drift apart during the migration. Parity tests prove that moved code behaves the same.

---

## 6. Multi-model AI with measured routing

**Decision.** The tutor uses a cheap model first, a stronger model as fallback, and a model from another vendor as a last resort.

**Why.** Measured side by side, the cheaper model gave equally clean output at about a third of the cost. The cross-vendor tier keeps the feature alive during a provider outage.

**Cost.** Prompts and output parsing must work for every model in the chain.
