# Diagram Rules (Mermaid)

The Artifact viewer renders every `<pre class="mermaid">` block natively. Do not load a Mermaid library.
Mermaid syntax errors show as a red error box, so follow these rules exactly.

## Where diagrams go

| Location | Diagram type | Required |
|----------|--------------|----------|
| Each High-Level Design step | `flowchart LR` (components) or `sequenceDiagram` (multi-hop flow) | Yes |
| Great solution that changes component shape | `flowchart LR` | Yes |
| Deep dive about ordering, retries, or handshakes | `sequenceDiagram` | When it clarifies |
| Data Flow (pipelines) | `flowchart LR` | When section exists |
| Final Design | `flowchart LR` with `subgraph` groups | Yes |

## Syntax rules

1. Wrap each diagram in a figure:
   ```html
   <figure class="diagram">
     <pre class="mermaid">
   flowchart LR
     client["Client"] --> lb["Load Balancer"]
     </pre>
     <figcaption>Send a Message</figcaption>
   </figure>
   ```
2. **Quote every label:** `id["Label text"]`. Use stable lowercase IDs
   (`chatsvc`, `msgdb`) and reuse them across all diagrams. When a deep dive
   splits one component into several (for example, `redis` into
   `shard1`..`shard3`), new IDs are fine; keep the original label as a
   `subgraph` title so the reader sees the link.
3. **No `<` or `&` in diagram text.** Rephrase instead ("p99 under 500 ms",
   "A and B"). In the HTML `<pre>`, the browser parses them as HTML; in the
   Markdown fence, `&lt;` shows as literal text. Rephrasing keeps one diagram
   source that works in both files. `>` and arrows like `-->` are safe.
4. No double quotes inside a quoted label. Write `#quot;` if one is
   unavoidable. Keep labels to 1-5 words; put detail in the text.
5. Shapes: services `["…"]`, databases `[("…")]`, queues/streams `[["…"]]`,
   caches `(["…"])`, clients `(("…"))`.
6. Edge labels: `a -->|"1. send"| b`. Number edges to match the numbered
   flow in the text.
7. Keep a diagram to ≤ 12 nodes. Final Design may reach 20 with subgraphs.
8. Mark with `class nodeid new` (and `classDef new stroke-width:3px`) the
   components that are new compared with the previous diagram: the previous
   high-level step for a step diagram, or the high-level design for a deep
   dive diagram. Do not mark anything in the Final Design.
9. Do not set colors or themes in diagrams; the page shell themes Mermaid for
   light and dark mode.
10. Never use `end` as a node ID (it closes a `subgraph`). Use `endnode`.

## sequenceDiagram rules

- Declare participants with aliases: `participant gw as API Gateway`. Use
  short IDs in the messages.
- No `;` or `#` in message text (Mermaid treats them as syntax). Write
  "and" or "number".
- Message text is not quoted: `gw->>lim: allow clientKey`.
- Use `->>` for calls, `-->>` for replies, `Note over a,b: text` for
  remarks, and `alt` / `else` / `end` for branches.

```
sequenceDiagram
  participant c as Client
  participant gw as API Gateway
  participant lim as Limiter
  c->>gw: GET /orders
  gw->>lim: allow clientKey
  alt under limit
    lim-->>gw: allowed
    gw-->>c: 200 OK
  else over limit
    lim-->>gw: denied, retryAfter
    gw-->>c: 429 Too Many Requests
  end
```

## Example — Great solution diagram

```
flowchart LR
  rider(("Rider")) -->|"1. POST /rides"| api["API Gateway"]
  api --> ride["Ride Service"]
  ride -->|"2. enqueue"| q[["Match Queue - Kafka"]]
  q --> match["Matching Service"]
  match -->|"3. GEOSEARCH"| geo(["Location Index - Redis"])
  match -->|"4. SET lock NX PX 10000"| lock(["Driver Lock - Redis"])
  match -->|"5. push offer"| notif["Notification Service"]
  class q,lock new
  classDef new stroke-width:3px
```
