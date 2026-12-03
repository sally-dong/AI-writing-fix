# Catalog of AI writing tells

Each entry: the pattern, why it's empty, a fix, and a before/after pair.
"Empty" means: remove the clause and the reader loses nothing they could not
already infer.

## 1. Reassurance tags

A factual clause gets a second clause whose only job is to manage the reader's
reaction to the first, rather than add information.

Markers: "which is the honest outcome, not a bug," "and that's expected,"
"which is perfectly normal," "though this is by design," "which is totally
fine," "as intended."

- Before: "The gate rejects every round for now, which is the honest outcome
  rather than a bug."
- After: "The gate rejects every round until real scoring is wired in."

The fix is almost never to delete the whole sentence — the *reason* usually
belongs in the sentence. Fold the reason in; drop the mood word.

## 2. Padding negation ("X, not Y")

States a fact, then adds a rejected alternative nobody proposed, for emphasis.

- Before: "There is one venv, not one per generation."
- After: "One venv serves every generation."
- Before: "This is a subtraction task, not a rewording task."
- After: keep this one — the reader's default assumption (editing = rewording)
  is real and wrong, so the contrast carries information. Test: would a
  reader plausibly have assumed Y? If yes, the negation is load-bearing.

## 3. Throat-clearing meta-commentary

Sentences about the act of writing or explaining, instead of the content.

Markers: "It's worth noting that," "It's important to understand that,"
"Let's dive into," "At the end of the day," "Needless to say."

- Before: "It's worth noting that the split is redrawn every round."
- After: "The split is redrawn every round."

## 4. Empty intensifiers

Adjectives that assert importance or quality without a measurable referent.

Markers: crucial, vital, essential, seamless, robust, powerful, comprehensive,
significant, key, critical — when not attached to a number or a specific
consequence.

- Before: "This is a critical component of the system."
- After: "Removing this component breaks the promotion gate." (state the
  consequence, or delete the sentence if there is none worth stating)

## 5. Decorative triads (rule of three)

Three adjectives or clauses stacked for rhythm, where one plain word would do.

- Before: "We want clean, scientific, and imperative language."
- After: "We want scientific, imperative language." — or, if all three
  genuinely name different properties, keep them, but verify each one is
  doing distinct work rather than restating the others.

## 6. Contrastive scaffolding ("not just X, but Y")

Sets up a strawman X (nobody claimed X) to make Y sound more significant.

- Before: "This isn't just a bug fix — it's a fundamental rethink of the
  architecture."
- After: "This changes the architecture: [specifics]." Drop the strawman
  entirely unless X was actually claimed earlier in the text.

## 7. Restated transitions

"This means that," "In other words," "Put simply" — followed by a rewording
of the previous sentence rather than a new fact.

- Before: "The split is redrawn every round. This means that scores from
  different rounds are not comparable."
- After: "The split is redrawn every round, so scores from different rounds
  are not comparable." (merge — the second clause is new information, so
  keep it, but as one sentence, not a restart)

## 8. Hedge stacks

Multiple hedges compounded, each diluting the last, leaving no assessable
claim.

- Before: "This could potentially perhaps help in some cases."
- After: "This helps when the eval split is small." (name the condition) —
  or, if truly uncertain: "Untested." (one honest hedge beats four vague ones)

## 9. Anthropomorphized systems

Code or systems described as having intentions, beliefs, or desires.

- Before: "The function wants to retry before giving up."
- After: "The function retries three times before raising."

## 10. Summary-of-summary closers

"In conclusion," "Overall," "To summarize," "All in all" — at the end of a
passage short enough that the reader hasn't lost the thread.

- Before: "...In conclusion, the harness now supports recursive promotion."
- After: delete the closer; end on the last real sentence.

## 11. Bold-for-drama

Bolding words for emphasis rather than to mark a defined term, a warning, or a
table header. If every paragraph has bold phrases, none of them stand out.

- Before: "There is **one venv**, not **one per generation**."
- After: "One venv serves every generation." (if it's genuinely worth
  flagging, bold the one term that matters, not both halves of the sentence)

## 12. Scene-setting gerund openers

"Understanding X requires..." / "Building a good Y means..." as a throat-clear
before the actual point.

- Before: "Understanding why this matters requires looking at how promotion
  works."
- After: "Promotion works like this: [explanation]."
