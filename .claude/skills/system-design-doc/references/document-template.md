# Document Template — Section Contract

Use these headings exactly. `{…}` marks content you fill in; replace the
placeholder and keep the fixed words. The header (section 0) has no H2; it is
the H1 block at the top of the page. Sections 1-7 are H2s with the numbers
shown. The HTML page renders each section as shown in `assets/page-shell.html`.

**Infrastructure systems** (rate limiter, key-value store, ID generator,
distributed cache, job scheduler, message queue): the actor is the calling
service, not an end user. Write functional requirements as
`Clients (calling services) should be able to …`, and use the interface the
system really exposes (see the API section).

---

## 0. Header

- **H1:** `Design {System Name}` (for example, `Design a Messaging App Like WhatsApp`).
- **Problem framing:** 2-4 sentences. Say what the product does, who uses it,
  and the one property that makes it hard (fan-out, contention, real-time
  location, hot keys, …).
- **Assumptions box** (`<aside class="callout assumptions">`): every
  assumption you made instead of asking, and every answer the user gave.
- **Table of contents** with links to sections 1-7.

---

## 1. Understanding the Problem

### Functional Requirements

Bold label **Core Requirements**, then a numbered list. 3 items is ideal,
4 is the maximum. Phrase: `Users should be able to …` (use the real actor:
Riders, Drivers, Clients, Admins).

> 1. Users should be able to start group chats with multiple participants (limit 100).
> 2. Users should be able to send and receive messages.

Bold label **Below the line (out of scope)**, then a numbered list of 3-5
features you deliberately exclude.

### Non-Functional Requirements

Bold label **Core Requirements**, then 3-5 numbered items. Phrase:
`The system should …` with a number or a precise condition. Pick from:
CAP choice (state which side and why), latency, scale/throughput,
availability, durability, consistency/correctness, fault tolerance, security,
compliance.

> 1. The system should deliver messages to online users with low latency (p99 < 500 ms).
> 2. The system should guarantee message delivery, including to users who are offline.
> 3. The system should handle 1B registered users and 100K messages/s at peak.

Bold label **Below the line (out of scope)** with 2-4 items.

### Capacity Estimation (optional)

Include ONLY if a number drives a design decision. Use round numbers
(1 day ≈ 100K s). Show the math in a small table, then one sentence:
**"Decision: …"** — the design choice this number forces. If no number
changes the design, keep the H3 and write one line in a
`<p class="skip-note">`: *"We skip detailed estimation. The
numbers do not change the design at this stage; we will compute them in the
deep dives where they matter."*

---

## 2. The Set Up

### Core Entities

Numbered list: **bold name** + one sentence. Ask: who are the actors, what
are the nouns? This is a first draft; the high-level design adds the
relevant columns later.

> 1. **Ride**: One trip from pickup to destination. It links a rider, a driver, a fare, and a status.

### API or System Interface

- Default to REST. Use plural nouns. Use WebSocket / gRPC / events only when
  the requirement needs them, and say why in one sentence.
- One endpoint per functional requirement, in requirement order.
- Code block format:

```
POST /rides -> Ride
Body: { fareId }
```

- For persistent connections, show both directions:

```
// -> sendMessage  (client to server)
{ chatId, message, attachments[] } -> { status, messageId }

// <- newMessage   (server to client)
{ chatId, userId, message, attachments[] } -> "RECEIVED"
```

- Below the block, add a note: *"The server takes the user identity from the
  JWT / session token in the request header. The body never carries
  `userId`."*
- This auth rule applies to endpoints that **end users** call. An internal
  service-to-service call MAY pass an identity (for example, a gateway passes
  `clientKey` to a limiter service). Say which component derived it and how.
- If the system is a library or middleware, show the function signature
  instead of REST, and show the HTTP behaviour it produces:

```
allow(clientKey: string, ruleId: string, cost = 1) -> { allowed, remaining, retryAfterMs }
// On deny, the gateway returns HTTP 429 with Retry-After.
```

### Data Flow (optional)

Include only for pipeline systems (crawler, ETL, ad-click aggregation,
video processing). Write a numbered list of 4-8 steps.

---

## 3. High-Level Design

One H3 per functional requirement. Use the full requirement text from
section 1, without the numbers in parentheses:
`### 1) Users should be able to start group chats with multiple participants`.

Each H3 contains, in this order:

1. One or two sentences: what this step adds to the design.
2. A Mermaid diagram (`flowchart LR` for components, `sequenceDiagram` for
   multi-hop request flows). Caption it with `<figcaption>`.
3. A numbered flow: what happens on a request, step by step.
4. **Relevant data model**: only the columns this step needs (small table or
   bullet list), and the store choice with one-sentence reasoning.
5. Optional: if a simple version is wrong at scale, say so in one line and
   point forward: *"This breaks at 100K writes/s. We fix it in Deep Dive 2."*
   Do NOT fix scale, hot-key, failure, or multi-region problems here.
   Exception: when an algorithm or correctness choice IS the core of a
   functional requirement (the rate-limit algorithm, the ID format, the
   matching rule), make a reasonable choice here and say why. A deep dive
   may then refine it at scale.
6. NFRs with no deep dive: state here, in one sentence, how this step meets
   them (for example, *"Rules propagate in ≤ 30 s because each gateway polls
   the Rules Service every 10 s."*).

Each step's diagram builds on the previous step: the same components keep the
same names and node IDs.

---

## 4. Potential Deep Dives

**4 or 5 deep dives. Never more.** Each one:

- H3: `### {n}) {A question}` — for example,
  `### 2) How do we prevent two riders from booking the same driver?`
- **Serves:** the 1-2 NFR numbers and names it addresses (`NFR 3 — strong consistency in matching`). Use one `.serves` chip per NFR.
- **The problem:** 2-4 sentences on why the current design fails, with one
  number (`10M drivers × 1 update / 5 s = 2M writes/s; one Postgres primary handles ~10K`).
- Then 2-3 solutions, in this order (Bad is optional when no naive option
  is worth showing):

```html
<div class="solution bad">   <h4>Bad Solution: {name}</h4>   <h5>Approach</h5> … <h5>Challenges</h5> … </div>
<div class="solution good">  <h4>Good Solution: {name}</h4>  <h5>Approach</h5> … <h5>Challenges</h5> … </div>
<div class="solution great"> <h4>Great Solution: {name}</h4> <h5>Approach</h5> … <h5>Challenges</h5> … </div>
```

- **Approach:** how it works, in steps. Name real technologies with the
  specific feature used (`Redis GEOSEARCH`, `Kafka partition by chatId`,
  `DynamoDB conditional write`), not "a cache".
- **Challenges:** the honest remaining costs and failure modes, even for
  Great. A Great solution that has no challenges is not credible.
- A diagram in the Great solution when it changes the component shape.
- Optional **Field note** callout (`<aside class="callout field-note">`): one
  or two sentences of production advice — what breaks at 3 a.m., what
  operators regret, what the interviewer probes next. Write it as advice
  ("Teams that skip X usually …"), never as a first-person story
  ("The worst incident I saw …") and never with invented numbers.
- Optional **Pattern** chip, one per deep dive. Prefer these names: Scaling
  Reads, Scaling Writes, Real-time Updates, Dealing with Contention,
  Multi-step Processes, Handling Large Blobs, Managing Long-Running Tasks,
  Hot Keys, Fault Tolerance, Multi-region. If none fits, omit the chip; do
  not stretch a name to fit.

Pick deep dives in this priority:
1. The hardest NFR (usually the one that makes the problem famous).
2. Scale of the dominant read or write path.
3. Correctness under concurrency or failure (double booking, duplicates,
   lost messages, ordering).
4. Fault tolerance / recovery of the stateful component.
5. One latency or cost optimization, if room remains.

If more candidates exist, add one line after the last deep dive, in a
`<p class="other-topics">`:
**Other topics to mention if time allows:** {comma list}.

---

## 5. Final Design

One Mermaid `flowchart` that shows every component after all Great
solutions. Group components with `subgraph` (Clients, Edge, Services, Data,
Async). Below it: a 3-6 item bullet list that maps each deep dive to the
component it added or changed.

---

## 6. What is Expected at Each Level?

Three H3 sections. Make the bars specific to THIS system, not generic.

- **Mid-level** (≈ 80% breadth / 20% depth): a working high-level design for
  all functional requirements; reasonable store choices; can reach a Good
  solution in one deep dive with hints.
- **Senior** (≈ 60% breadth / 40% depth): moves fast through the high-level
  design; drives 2-3 deep dives to Great without hints; articulates
  trade-offs with numbers.
- **Staff+** (≈ 40% breadth / 60% depth): goes deep in 3+ areas; raises
  failure modes, operational cost, multi-region, migration, and
  organizational concerns before the interviewer asks; knows where NOT to
  over-engineer.

Always add one `<aside class="callout manager-note">` for **Engineering
managers**, below the three columns: what a manager candidate should
emphasize for THIS system (scope trade-offs, team boundaries, rollout and
on-call cost).

---

## 7. Interview Cheat Sheet

- 5-8 one-line talking points, in the order you would say them in a 45-minute
  interview.
- **Three trade-offs to say out loud:** `{choice A} vs {choice B} — pick {X} because {reason}.`
- **Likely interviewer follow-ups:** 3-5 questions, one line each.
