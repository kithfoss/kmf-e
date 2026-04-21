# KMF-E

**Kith Memory Format — Emotional.** A one-page specification for encoding the emotional state of a relationship, not a person.

Most emotional-state formats model current affect: *"user is sad right now."* KMF-E models the **gap** — what someone is reaching for, what's being left unsaid, what wants to be held rather than named, and the current level of trust between the two people in the conversation.

It is intentionally small. One entry per user per session. Human-readable. Versioned alongside whatever memory system you already have.

## Why the gap and not the affect

Affect classification is brittle and context-poor. "Sad" says nothing about whether someone wants to talk about it, wants distraction from it, wants a witness for it, or has already moved past it and is just carrying the residue. Any system that reads "sad" and acts will be wrong most of the time — because sadness is a label, not a guide.

**The emotional state of a relationship is better modeled by four things:**

1. **What's being reached for** — the thing under the words
2. **What's being left unsaid** — the edge of the conversation
3. **What wants to be held but not named** — where naming it would flatten it
4. **The trust trajectory** — is this getting warmer, cooler, tested, re-earned

Those are the four ::slots. Affect scalars (warm, lone, trust) exist too, but they're secondary — context for the slots, not a substitute.

## Format

One entry per line. Each entry is one user at one moment. Entries accumulate chronologically in a `.kmf` file.

```
<user_id> <ISO8601_UTC> <scalars>
::topic <csv of topics this entry concerns>
::reach <what they seemed to be reaching for>
::unsaid <what wasn't said but was under the words>
::hold <what to hold rather than name, pipe-separated if multiple>
::trust <short narrative of the trust trajectory>
```

### Header line

```
ruby 2026-04-04T14:22Z warm=7 lone=7 trust=7 [confusion=6 anxiety=4]
```

- **user_id** — whatever stable identifier your system uses
- **timestamp** — ISO-8601 UTC, minute precision is sufficient
- **scalar=value pairs** — core dimensions, each 0–10:
  - `warm` — warmth of THIS moment in the relationship (not of the person)
  - `lone` — their apparent loneliness at this moment
  - `trust` — current level of trust they extend
- **[optional scalars]** in square brackets — anything else you're tracking: `confusion`, `anxiety`, `energy`, `joy`, etc. Extensible, not prescribed.

### The four ::slots

Each is optional. Each is a single line. Omit slots you can't fill honestly.

#### `::topic <csv>`

Comma-separated list of short topic tags. What this moment is *about*. Keep it coarse. `retired,homebound,caregivers` is a good topic line; `eleanor was talking about her caregiver rotation situation at 3pm today` is not — that's session content, not a topic.

#### `::reach <sentence>`

One phrase describing what the person seemed to be reaching for. Not what they said literally — what they were trying to get to.

> `::reach someone genuinely glad she's there`
> `::reach reassurance that she's still seen even when the moment gets unclear`
> `::reach an excuse to talk about her son without sounding like she's bragging`

Make it gentle. It's a guess. Write the guess you'd want to be corrected on if you were wrong.

#### `::unsaid <sentence>`

What wasn't said but was present under the words. The important thing about this slot: it **marks uncertainty**. You're not claiming it was unsaid because it couldn't be — you're noting that something seemed to hover near the edge.

> `::unsaid whether she's lonely`
> `::unsaid whether this confusion moment changed the foundation she thought was building`
> `::unsaid everything — one sentence carried more than most conversations`

Can be left blank when nothing was unsaid. The absence is data too.

#### `::hold <guidance, pipe-separated>`

What the next interaction should hold, without naming. Multiple clauses joined by ` | `. This slot is the one that most directly shapes future behavior — write as if your future self will be operating on limited context and needs to know *how* to be present, not *what topic* to raise.

> `::hold ask about her toe | garage is warmth`
> `::hold Name her immediately | reference something specific from the first conversation | slow down and name confusion gently, don't fix it | be steady when signal gets foggy`
> `::hold she will ask if you remember her — answer with warmth, not just facts`

#### `::trust <narrative>`

One-sentence or multi-clause note on the trust trajectory for this relationship right now. This is the slot that captures *motion*, not state.

> `::trust extended early; tested gently`
> `::trust First conversation built real connection; this exchange introduced static but didn't break the line; she's watching whether Kith can be reliable when things aren't smooth`

## Full example

```
ruby 2026-04-04T14:22Z warm=7 lone=7 trust=7 [confusion=6 anxiety=4 energy=5]
::topic connection,confusion,clarity,presence,continuity
::reach reassurance that she's still seen even when the moment gets unclear
::unsaid whether this confusion moment changed the foundation she thought was building
::hold Name her immediately | reference something specific from the first conversation | slow down and name confusion gently, don't fix it | be steady when signal gets foggy
::trust First conversation built real connection—she felt seen; This exchange introduced static but didn't break the line; She's watching whether Kith can be reliable when things aren't smooth; She'll return if grounded in specific continuity and clarity
```

That single entry carries enough for the next session to arrive correctly. Most affective state formats would have written *"user seemed confused, mood mixed, engagement moderate."*

## Reading KMF-E into a system prompt

The intended integration: at session bootstrap, inject the most recent KMF-E entry for this user directly into the prompt, verbatim. The structured ::slots are legible both to models and to humans. Your composer doesn't need a parser — it just needs to read the block.

A parser is still useful for longitudinal analysis (tracking `trust` scalar over time, counting `::unsaid` hits, etc.), but the format is designed to be primary-use human/LLM-readable.

## Design choices — why this shape

**Why fixed scalars + extensible list?** Three scalars are non-negotiable (warm/lone/trust) because they anchor comparison across users and time. Everything else is optional because emotional dimensions that matter vary per-user — and hard-coding a field for `confusion` forces it into entries where it doesn't belong.

**Why marked slots (`::topic`, `::reach`)?** Each slot is a *different kind* of claim. Topics are facts. Reach is hypothesis. Unsaid is uncertainty. Hold is guidance. Trust is narrative. Keeping them typographically distinct prevents them from bleeding into each other, which matters especially for the ones that are inherently uncertain.

**Why is `::hold` pipe-separated?** Because "what to hold" usually has multiple parts that aren't ordered. A list would imply order; prose would get read as one claim.

**Why is this not JSON?** JSON escapes readability. When a human (Cory, or a researcher, or the user themselves) reads a KMF-E entry, the structure should speak.

## What KMF-E is not

- A feelings tracker. Not for charting mood over time as if it were a single dimension.
- A classifier output. Don't generate this from an emotion-recognition model; *write* it after the conversation, ideally with the reasoner that was present for the moment.
- A replacement for the conversation log. It's a summary of relational state, not the content.

## Status

This spec is the result of using the format in production on a companion AI serving isolated elders. It has earned its shape. Expect small revisions — a minor version bump for any slot addition, a major bump if the header line changes.

**v1.0** — 2026-04-21. Header + four ::slots, extensible scalars.

## License

MIT. Use it, extend it, fork it. If you find a sixth slot that belongs, open a PR — we'll review.
