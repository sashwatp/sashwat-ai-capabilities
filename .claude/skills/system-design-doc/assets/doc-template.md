# Design {System}

> {2-4 sentence problem framing.}

*Written from the perspective of a Distinguished Engineer · {date}*

> [!NOTE]
> **Assumptions**
> - {assumption}
> - {assumption}

**Contents:** [1. Understanding the Problem](#1-understanding-the-problem) · [2. The Set Up](#2-the-set-up) · [3. High-Level Design](#3-high-level-design) · [4. Potential Deep Dives](#4-potential-deep-dives) · [5. Final Design](#5-final-design) · [6. What is Expected at Each Level?](#6-what-is-expected-at-each-level) · [7. Interview Cheat Sheet](#7-interview-cheat-sheet)

## 1. Understanding the Problem

### Functional Requirements

**Core Requirements**

1. Users should be able to …

**Below the line (out of scope)**

1. …

### Non-Functional Requirements

**Core Requirements**

1. The system should … (p99 under 200 ms)

**Below the line (out of scope)**

1. …

### Capacity Estimation

| Quantity | Math | Result |
|----------|------|--------|
| … | … | … |

> [!TIP]
> **Decision:** {The design choice this number forces.}

<!-- OR, when no number changes the design: -->
*We skip detailed estimation. The numbers do not change the design at this stage; we will compute them in the deep dives where they matter.*

## 2. The Set Up

### Core Entities

1. **{Entity}**: {one sentence}

### API or System Interface

```
POST /rides -> Ride
Body: { fareId }
```

*The server takes the user identity from the JWT in the request header. The body never carries `userId`.*

## 3. High-Level Design

### 1) Users should be able to …

{What this step adds.}

```mermaid
flowchart LR
  client(("Client")) -->|"1. request"| api["API Gateway"]
  api --> svc["Service"]
  svc --> db[("Database")]
```

*Figure: {Caption}*

1. {Numbered flow step}

**Relevant data model**

| Store | Key / columns | Why this store |
|-------|---------------|----------------|
| {Messages - Cassandra} | {chatId (partition), messageId (clustering), body} | {one sentence} |

{Optional: "This breaks at … We fix it in Deep Dive n." / how this step meets an NFR that has no deep dive.}

## 4. Potential Deep Dives

### 1) {Question}?

`Serves NFR {n} — {name}` · `Pattern: {name}`

**The problem.** {Why the current design fails, with a number.}

#### ❌ Bad Solution: {name}

**Approach**

{2-3 sentences.}

**Challenges**

- …

#### ⚠️ Good Solution: {name}

**Approach**

…

**Challenges**

- …

#### ✅ Great Solution: {name}

**Approach**

1. …

```mermaid
flowchart LR
  a["…"] --> b["…"]
```

*Figure: {Caption}*

**Challenges**

- …

> [!IMPORTANT]
> **Field note:** {Production advice, 1-2 sentences. Not a first-person story.}

*Other topics to mention if time allows: {comma list}.*

## 5. Final Design

```mermaid
flowchart LR
  subgraph Clients
    client(("Client"))
  end
```

*Figure: Final Design*

- **Deep Dive 1** → {component it added or changed}

## 6. What is Expected at Each Level?

### Mid-level (80% breadth / 20% depth)

- …

### Senior (60% breadth / 40% depth)

- …

### Staff+ (40% breadth / 60% depth)

- …

> [!NOTE]
> **For engineering managers:** {What a manager candidate should emphasize for this system.}

## 7. Interview Cheat Sheet

**Talking points, in order**

1. …

**Three trade-offs to say out loud**

- {Choice A} vs {Choice B} — pick {X} because {reason}.

**Likely interviewer follow-ups**

- …
