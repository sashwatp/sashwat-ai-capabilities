# Writing Style — ASD-STE100 at 70%

ASD-STE100 (Simplified Technical English) makes technical text clear and
unambiguous. "70%" means: apply the rules below strictly to the **structured
parts** of the document, and relax them for the **reasoning parts**.

| Part of the document | STE level |
|----------------------|-----------|
| Requirements, entities, API notes, numbered flows, Approach steps, Challenges bullets, checklists, cheat sheet | **Strict** — all rules |
| Problem framing, "The problem" paragraphs, trade-off explanations, Field notes, level expectations | **Relaxed** — rules 1-4 and 7 only; sentences may reach 30 words; one subordinate clause is allowed |

Because the strict parts are most of the document, this split gives about 70%
STE overall. Target: ≥ 90% of sentences in strict parts pass all rules; all
sentences in relaxed parts pass rules 1-4 and 7 with the 30-word limit.
"Trade-off prose" in other files means the relaxed parts in this table.

## Rules

1. **Short sentences.** Instructions and procedural steps: max 20 words.
   Descriptions: max 25 words.
2. **Active voice.** Name the actor. *"The Chat Service writes the message to
   Kafka."* — not *"The message is written to Kafka."*
3. **One idea per sentence.** Split "and then" chains into separate steps.
4. **Simple tenses.** Use simple present for how the system works; simple
   future only for planned changes; imperative for steps.
5. **Imperative for procedures.** *"Partition the topic by `chatId`."*
6. **Numbered steps for sequences.** One action per step.
7. **One word, one meaning.** Pick one term for each component and keep it
   (do not switch between "Chat Server", "Chat Service", and "gateway").
8. **No vague words.** Replace "fast", "a lot", "scalable", "robust",
   "seamless", "leverage", "utilize" with a number or a specific verb
   ("use").
9. **No -ing forms as nouns or modifiers when a simple verb works.**
   *"To shard the table, …"* — not *"Sharding of the table is …"*.
10. **Articles stay.** Keep "the" and "a"; do not write telegraphic text.
11. **Lists over paragraphs** when there are 3+ parallel items.
12. **Technical names are allowed.** Product names, protocols, and data
    structures (Redis, WebSocket, geohash, HyperLogLog, CRDT) are
    "technical names" and are always permitted.

## Before / after

> ❌ It should be noted that, in order to ensure that messages are reliably
> delivered even in situations where users happen to be offline, a mechanism
> for persisting them is leveraged.
>
> ✅ The Chat Service stores each message before it sends the message. An
> offline user gets the stored messages on reconnect.

> ❌ Sharding is done by geohash which helps with the hot-spot issue somewhat.
>
> ✅ Shard the location index by geohash prefix. This spreads load, but dense
> cities still create hot shards (see Challenges).
