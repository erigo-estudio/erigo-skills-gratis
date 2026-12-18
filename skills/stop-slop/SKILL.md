---
name: stop-slop
description: Strip AI writing patterns out of any prose a human will read, such as commit messages, PR descriptions, docs, READMEs, emails, landing copy, reports, release notes and blog posts. Make sure to use this skill whenever you are about to write or edit prose for a human audience, even when the user did not ask for an editing pass, and whenever they say "make this sound human", "remove the AI voice", "tighten this up", "edit this copy", or flag text as generic, padded or hedged; in Spanish, also «quita el relleno», «sobra paja», «ve al grano», «hazlo más directo», «recorta este texto», «déjalo más corto sin perder nada». Not for code, config or logs.
---

# stop-slop

Prose that a human will read gets one editing pass before it ships. The pass has a fixed target: writing that a competent human would have produced, not writing that signals a model produced it.

## When this runs

Any prose destined for a human reader. Commit bodies, PR descriptions, README sections, docs pages, customer emails, landing copy, changelogs, reports.

Skip it for code comments that state a mechanism, log lines, structured data, and text the user pasted in and asked you not to touch.

## The six rules

**Active voice with a human subject.** Name who acts. "The team ships Friday" beats "It is anticipated that shipment will occur Friday." When no human is available, name the concrete actor: the parser, the migration, the request.

**Complete sentences.** Fragments used for rhythm are a tic. "Fast. Reliable. Yours." is three fragments pretending to be emphasis. Write the sentence.

**No filler adverbs.** Cut *very, really, quite, extremely, incredibly, truly, simply, just, actually, basically, essentially, fundamentally, seamlessly, effortlessly, robustly*. If the adverb is carrying the claim, the verb was wrong.

**No em dashes.** Use a period, a comma, a colon, or parentheses. The em dash is the single loudest tell.

**Specificity with concrete data.** Replace "significantly faster" with "3.1s → 0.4s". Replace "many users" with "the 12 accounts on the legacy plan". If no number exists, name the specific case instead of the vague quantity.

**Varied sentence length.** Uniform 18-word sentences read like a machine. Put a four-word sentence next to a thirty-word one. Read it aloud in your head and listen for the flatline.

## Banned constructions

These earn an automatic rewrite, no scoring needed:

- "It's not just X, it's Y" and every variant of the not-just-but construction
- "In today's fast-paced world", "In the ever-evolving landscape of"
- "Let's dive in", "Let's explore", "Buckle up"
- "delve", "leverage" as a verb, "utilize" where "use" works
- "I hope this helps", "Feel free to", "Don't hesitate to"
- Opening a reply by restating the question
- Closing with a summary of what was just said
- Tricolons everywhere: "clear, concise, and compelling"
- "This is more than X. It's Y."
- Rhetorical questions used as section openers

## Scoring

Score the draft 1-10 on five dimensions:

| Dimension | 10 looks like | 1 looks like |
|---|---|---|
| **Directness** | The first sentence carries the point | Three sentences of throat-clearing |
| **Rhythm** | Sentence lengths vary audibly | Every sentence the same shape |
| **Trust in the reader** | States it once, moves on | Explains, then re-explains, then summarizes |
| **Authenticity** | Sounds like a person with a view | Sounds like consensus with no author |
| **Density** | Every sentence adds information | Paragraphs that could be one line |

Sum them. **Below 35/50, revise.** At or above 35, ship it.

## Iteration limit

**Maximum 2 revision passes.** After the second pass, ship the best version and state the remaining weakness in one line. Endless polishing produces its own kind of slop: text sanded so smooth it says nothing.

## Procedure

1. Write or read the draft.
2. Run the six rules as a search-and-destroy pass. Fix what they catch.
3. Scan for banned constructions. Rewrite any that survived.
4. Score the five dimensions. Show the scores when the user asked for an edit; keep them silent when you are just writing.
5. Below 35, revise once. Re-score. Below 35 again, revise once more, then stop.
6. Ship.

## What this is not

This is not a mandate for terse or cold writing. Warmth, humor, and a distinct voice all pass every rule here. The target is prose with a person behind it. A stripped-down monotone fails "authenticity" as badly as corporate padding fails "density".


<!-- Origen: https://github.com/hardikpandya/stop-slop (MIT, Copyright (c) 2025 Hardik Pandya). Seleccionada, revisada y modificada por Erigo Estudio (2026-12-17). Licencia completa en THIRD_PARTY_NOTICES.md del pack. -->
