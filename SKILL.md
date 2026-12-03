---
name: prose-translate
description: Rewrite text to remove LLM/AI writing tells ("neuralese") — vacuous reassurance clauses, padding negations, throat-clearing, empty intensifiers, decorative triads — and convert it to clean, scientific, imperative English. Trigger when asked to "make this sound less like AI," "clean up this writing," "remove AI-isms," "de-slop this," "tighten this prose," give a text a "human edit pass," or edit a README/doc/commit message/report for clarity and density. Do not trigger for ordinary code review, technical correctness feedback, or content generation from scratch with no existing draft to edit.
---

# Prose translate

Convert AI-flavored prose into plain, dense English. Register: scientific and
imperative — short declarative sentences, concrete nouns, active voice, no
editorializing about the writing itself.

This is a **subtraction** task, not a rewording task: most of the value comes
from deleting clauses that carry no information, not from finding better
synonyms for them.

## Procedure

1. **Extract the claims.** Read the passage once and list only the facts,
   numbers, decisions, and genuine caveats it contains — ignore how it's phrased.
2. **Rewrite from that list**, not from the original sentences. Writing fresh
   sentences from a bullet list of facts eliminates the tells; editing the
   original in place tends to just rearrange them.
3. **Interrogate every clause you're tempted to add back**: "what does this
   tell the reader that isn't already established?" If there's no answer, cut
   it. This kills reassurance tags, restated negations, and throat-clearing in
   one pass, because they all fail this test the same way.
4. **Read `references/tells.md`** for the catalog of specific patterns and
   their fixes, and check the draft against it.
5. **Do not cut information.** Real caveats, genuine uncertainty ("we have not
   verified X"), numbers, and load-bearing contrasts stay. The goal is zero
   content-free padding, not zero hedging — a sentence that changes what the
   reader should do or believe is not padding even if it's a hedge.
6. **Do not over-correct into terseness that loses meaning.** Cutting a filler
   clause should never cut the one fact in the sentence. When in doubt, keep
   the fact and cut the wrapper around it.

## Core test

Two failure modes cover most AI-flavored writing:

- **The reassurance tag**: a factual clause followed by a second clause whose
  only job is to tell the reader how to feel about the first ("...which is the
  honest outcome, not a bug" / "...and that's expected"). Delete the second
  clause. If the reader genuinely needs reassurance, earn it with a reason, not
  a mood word.
- **The padding negation**: "X, not Y," where Y is an assumption nobody made.
  ("There is one venv, not one per generation.") State X. Keep the "not Y" only
  when Y is something the reader was just told or would reasonably assume —
  i.e., the contrast is doing real work.

See `references/tells.md` for the full catalog — hedge stacks, decorative
triads, throat-clearing, empty intensifiers, anthropomorphized systems,
summary-of-summary closers — with before/after pairs for each.

## Output format

Unless told otherwise:
- Return the rewritten text, not a list of edits.
- Preserve the original structure (headings, code blocks, lists) unless the
  structure itself is padding (e.g., a three-item list that's one fact stretched
  three ways).
- If a passage is already clean, say so briefly and leave it alone — don't
  manufacture edits to look thorough.
