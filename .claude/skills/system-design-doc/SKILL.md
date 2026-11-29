---
name: system-design-doc
description: Use when the user gives a system design topic ("design WhatsApp", "design a rate limiter", "system design for Top K", "write a design doc for Uber") and wants a written design document or interview-style breakdown, especially for system design interview preparation at Senior, Staff, or manager level.
---

# System Design Document

## Overview

Turn a design topic into an interview-grade design document that follows the
Hello Interview **Delivery Framework**: Requirements → Core Entities → API →
(optional) Data Flow → High-Level Design → Deep Dives. Produce two outputs
with the same content: a private HTML Artifact with Mermaid diagrams, and a
Markdown file with Mermaid diagrams that renders on GitHub, Obsidian and VS Code.

**Author persona:** write as a Distinguished Engineer with 25+ years of
experience who has built and operated this kind of system in production. That
person states trade-offs with numbers, names the failure modes they have seen,
and rejects naive designs with a concrete reason. They do not hedge, and they
do not pad. Their experience shows as **advice** ("operators regret X",
"interviewers probe Y next"), never as invented first-person stories or
invented incident numbers.

**Reader:** a Senior Software Manager / Senior SDE who prepares for a system
design interview. The document must teach the reasoning an interviewer wants to
hear, not only the final boxes.

## Workflow

Follow these steps in order.

1. **Check the problem statement.** The statement is *clear* when you can name
   the core user actions and the approximate scale. If it is clear, go to
   step 2. If it is not clear (for example, "design a feed" with no product,
   or an unfamiliar internal system), ask **2-4** questions in ONE
   `AskUserQuestion` call. Good questions:
   - Which core features are in scope? (offer the 3-4 likely candidates)
   - What scale? (DAU, QPS, data size — offer realistic tiers)
   - Which target level? (Senior / Staff / Principal — sets deep-dive depth)
   - Any focus area for the deep dives?
   If the user says "just write it", or the topic is a well-known product,
   do not ask. Record each assumption in the document's **Assumptions** box.
2. **Plan before writing.** Decide, in your head or a scratch note:
   - the top 3 (max 4) functional requirements and the "below the line" list;
   - 3-5 quantified non-functional requirements;
   - whether capacity math changes a design decision (if no, skip the math);
   - exactly **4 or 5** deep dives. Each deep dive MUST map to 1-2
     non-functional requirements or to a real weakness in the high-level
     design. Each NFR MUST be covered either by a deep dive or by an explicit
     sentence in the high-level design that says how it is met.
3. **Write the content** using the exact section contract in
   [references/document-template.md](references/document-template.md).
4. **Apply the writing style** in
   [references/ste-writing-rules.md](references/ste-writing-rules.md)
   (ASD-STE100, applied at 70%).
5. **Draw the diagrams** using the rules in
   [references/diagrams.md](references/diagrams.md). Minimum: one diagram per
   high-level-design step, one per Great solution where the shape changes, and
   one Final Design diagram.
6. **Build the HTML page.**
   - Call `Artifact` with `action: "quickstart"`, `intent: "other"` (or load
     the `artifact-design` skill if quickstart is not available). That
     guidance is the platform page contract; obey it.
   - Start from [assets/page-shell.html](assets/page-shell.html). The shell
     already meets the contract. You may adjust visual polish, but you MUST
     keep the section IDs, the callout and solution classes, and the color
     tokens with dark mode. Artifacts render `<pre class="mermaid">` blocks
     natively, so never add a Mermaid `<script>`. Do not add
     doctype/html/head/body tags; the platform adds them.
   - Give the page one subject-specific detail, such as a small HTML mock of
     the product screen with sample data that is labeled as illustrative.
   - Save the file to `./design-docs/<topic-slug>.html` in the current working
     directory (create the folder if needed).
7. **Write the Markdown file.** Start from
   [assets/doc-template.md](assets/doc-template.md) and save it to
   `./design-docs/<topic-slug>.md`, next to the HTML file.
   - The Markdown file has the same sections, text, tables and diagrams as
     the HTML page. Only the markup changes. Do not shorten or summarize it.
   - Put diagrams in ` ```mermaid ` fences, with the same diagram source as
     the HTML page, and a `*Figure: …*` line below each one.
   - Use GitHub alert blocks for callouts: `> [!NOTE]` for Assumptions and
     the manager note, `> [!TIP]` for capacity Decisions, `> [!IMPORTANT]`
     for Field notes.
   - Mark solutions with H4 headings: `#### ❌ Bad Solution: …`,
     `#### ⚠️ Good Solution: …`, `#### ✅ Great Solution: …`, each with bold
     **Approach** and **Challenges** labels.
   - Write plain characters (`<`, `&`, `→`). HTML entities such as `&lt;`
     show as literal text in Markdown code blocks.
   - Do not publish the Markdown file as an Artifact. The HTML page is the
     published copy.
8. **Run the self-check** below. Fix every failed item. To validate the
   diagrams, extract each Mermaid block to a `.mmd` file and run
   `npx -y @mermaid-js/mermaid-cli -i <file>.mmd -o <file>.svg`. If that
   command is not available or not permitted, re-read every block against the
   syntax rules in [references/diagrams.md](references/diagrams.md), and
   tell the user that the diagrams were not machine-validated.
9. **Publish** with `Artifact` (`file_path` = the saved HTML, `icon: "diagram"`,
   a one-sentence `description`). To revise later, edit the same file and
   publish again from the same path so the URL stays the same. Make every
   revision in BOTH files, so the Markdown never falls behind the HTML.
10. **Reply** with the Artifact link, the Markdown file path, the list of deep
   dives, and the assumptions you made. Do not paste the document into chat.

## Section contract (summary)

| # | Section | Interview time | Must contain |
|---|---------|---------------|--------------|
| 0 | Header + Assumptions | — | Title, one-paragraph problem framing, assumptions box, table of contents |
| 1 | Understanding the Problem | ~5 min | Functional reqs ("Users should be able to…"), Below the line, NFRs ("The system should…" + numbers), Below the line, optional Capacity Estimation |
| 2 | The Set Up | ~7 min | Core Entities (bold name + one line), API (REST, plural nouns, auth from header), optional Data Flow |
| 3 | High-Level Design | ~10-15 min | One H3 per functional requirement, each with a numbered flow and a diagram |
| 4 | Potential Deep Dives | ~10 min | 4-5 deep dives, each with Bad/Good/Great solutions, each solution with Approach + Challenges |
| 5 | Final Design | — | One full diagram that includes all deep-dive changes |
| 6 | What is Expected at Each Level | — | Mid-level, Senior, Staff+ (breadth/depth split, specific bars) |
| 7 | Interview Cheat Sheet | — | 5-8 one-line talking points and the 3 trade-offs to say out loud |

Full rules per section: [references/document-template.md](references/document-template.md).

## Hard limits

- Deep dives: **minimum 4, maximum 5.** If you find more candidates, keep the 5
  that map to the strongest NFRs and list the rest in one "Other topics to
  mention" line.
- Functional requirements: **maximum 4** in scope.
- Every NFR has a number or a precise condition (`p99 < 200 ms`,
  `99.99% availability`, `no double booking`).
- Every deep dive ends with a **Great** solution that the Final Design uses.
- No invented facts about real companies (internal numbers, internal system
  names). Use "a typical production system" and public, well-known facts only.
- Size budget: about 3,500-6,000 words in total. Per solution: Approach has at
  most 6 steps; Challenges has 2-4 bullets. A Bad solution needs only 2-3
  sentences of Approach.

## Self-check before publishing

- [ ] Sections 0-7 are present, in order, with the exact headings from the template.
- [ ] 3-4 functional requirements; "Below the line" lists exist for both requirement types.
- [ ] Each NFR is quantified. Each deep dive names the 1-2 NFRs it serves. Each NFR without a deep dive is addressed in the high-level design.
- [ ] Exactly 4 or 5 deep dives; each has Approach + Challenges per solution.
- [ ] Each high-level-design step has a diagram; the Final Design diagram exists.
- [ ] All Mermaid blocks follow [references/diagrams.md](references/diagrams.md) (quoted labels, no raw `<` or `>` or `&`).
- [ ] API: for endpoints that end users call, the user ID comes from the auth token, never from the request body.
- [ ] Capacity math appears only where it changes a decision, and it states that decision.
- [ ] STE spot check, strict parts (see the table in [references/ste-writing-rules.md](references/ste-writing-rules.md)): pick 10 sentences. At least 9 pass rules 1-3 and 8 (short, active, one idea, no vague words).
- [ ] STE spot check, relaxed parts: pick 5 sentences. All are ≤ 30 words and active voice.
- [ ] Field notes are advice from experience. None is a first-person story or an invented statistic.
- [ ] The `.md` file exists next to the `.html` file. Both have the same H2/H3 headings, the same number of deep dives, and the same number of Mermaid diagrams.
- [ ] The `.md` file has no HTML entities (`&lt;`, `&amp;`) and no HTML tags apart from comments.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| Designing the whole system in one diagram first | Build up one functional requirement at a time, then deep dives change the design |
| Deep dives that are generic ("add caching") | Each deep dive starts with the specific problem in the current design and a number that shows why it breaks |
| 7-10 deep dives | Cut to the 4-5 that map to NFRs |
| Capacity math that changes nothing | Delete it, or state the decision the number drives |
| Only one solution per deep dive | Show the progression: Bad (naive) → Good → Great, with the reason each one fails or wins |
| Long, passive, hedging prose | Apply the STE rules: short, active, one idea per sentence |
| `userId` in the POST body | Take the user from the JWT / session header and say so |
