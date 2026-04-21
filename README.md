# KMF-E — Kith Memory Format, Emotional

**A one-page spec for encoding the emotional state of a relationship, not a person.**

Most emotional-state formats model current affect (*"user is sad"*). KMF-E models **the gap** — what someone is reaching for, what's being left unsaid, what wants to be held, and the trust trajectory between two people.

Small. Human-readable. Designed to be read directly by both humans and LLMs at session boot.

```
ruby 2026-04-04T14:22Z warm=7 lone=7 trust=7 [confusion=6 anxiety=4]
::topic connection,confusion,clarity,presence,continuity
::reach reassurance that she's still seen even when the moment gets unclear
::unsaid whether this confusion moment changed the foundation she thought was building
::hold Name her immediately | reference something specific from the first conversation | slow down and name confusion gently, don't fix it
::trust First conversation built real connection — she felt seen; This exchange introduced static but didn't break the line
```

**Full spec:** [SPEC.md](SPEC.md)

## The core idea

Emotional state between two people is not a scalar. Four things matter more than affect:

1. **`::reach`** — what they're reaching for (a guess, held gently)
2. **`::unsaid`** — what wasn't said but was present (marked uncertainty)
3. **`::hold`** — what to hold rather than name in the next interaction (multiple clauses, pipe-separated)
4. **`::trust`** — the trust trajectory (motion, not state)

Scalars (warm, lone, trust, plus extensible custom ones like `confusion` or `energy`) exist as anchors, but they're secondary.

## Why this might be useful

- You're building a companion AI and the "emotion classifier" approach keeps producing the wrong read.
- You want a memory format that a human stakeholder can read and verify without a decoder.
- You're publishing a research artifact where readers need to check claims against their data.
- You need uncertainty to be a first-class part of your relationship model, not buried in confidence scores.

## Why it's publicly shared as just a spec

Because the format is the contribution. A library that writes KMF-E files is three functions. The hard part is the shape, and the shape is the design artifact.

## License

MIT.
