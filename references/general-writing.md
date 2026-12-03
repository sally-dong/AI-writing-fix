# General writing examples

Examples for the matching items in [SKILL.md](../SKILL.md).

## Contents

- [1. Throat-clearing meta-commentary](#1-throat-clearing-meta-commentary)
- [2. Announcing obvious compliance](#2-announcing-obvious-compliance)
- [3. Restated transitions](#3-restated-transitions)
- [4. Redundant summaries and caveats](#4-redundant-summaries-and-caveats)
- [5. Unnecessary contrasts](#5-unnecessary-contrasts)
- [6. Reassurance tags](#6-reassurance-tags)
- [7. Unnecessary hedging and hedge stacks](#7-unnecessary-hedging-and-hedge-stacks)
- [8. Empty intensifiers](#8-empty-intensifiers)
- [9. Decorative lists and symmetry](#9-decorative-lists-and-symmetry)
- [10. Slogan headings and unnecessary branding](#10-slogan-headings-and-unnecessary-branding)
- [11. Formatting for drama rather than clarity](#11-formatting-for-drama-rather-than-clarity)
- [12. Em dashes as rhetorical punctuation](#12-em-dashes-as-rhetorical-punctuation)
- [13. Corporate verbs and nominalizations](#13-corporate-verbs-and-nominalizations)
- [14. Decorative metaphors](#14-decorative-metaphors)
- [15. Anthropomorphism](#15-anthropomorphism)

## 1. Throat-clearing meta-commentary

Markers: "It's worth noting that," "It's important to understand that,"
"Let's dive into," "At the end of the day," "Needless to say." Scene-setting
openers such as "Understanding X requires..." or "Building a good Y means..."
can serve the same function.

Commands directing the reader's reaction: "Let that sink in," "Full stop,"
and "Think about it." Remove them when they add emphasis without information.

- Before: "It's worth noting that the split is redrawn every round."
- After: "The split is redrawn every round."

- Before: "Understanding why this matters requires looking at how promotion
  works."
- After: "Promotion works like this: [explanation]."

- Before: "What the bound says" followed by a paragraph explaining the bound.
- After: use a heading naming the quantity bounded or the result established.

- Before: an opening roadmap, a closing recap, and a preview all announce the
  next chapter's analysis of forecast error.
- After: keep the navigation needed at that point; remove duplicate previews.

## 2. Announcing obvious compliance

- Before: "[source attribution]. Keep source attribution in this commit message." written in a commit message.
- After: delete the sentence; keep the actual source credit and link.

- Before: "This explanation uses clear language and avoids unnecessary jargon."
- After: give the explanation in clear language.

## 3. Restated transitions

- Before: "The split is redrawn every round. In other words, each round uses
  a newly drawn split."
- After: "The split is redrawn every round."

"This means that scores from different rounds are not comparable" adds a
claim; it is not a redundant restatement.

- Before: "The error decreases, underscoring the method's promise."
- After: state the decrease and its conditions. Explain a practical consequence
  if the source establishes one; otherwise remove the evaluative ending.

## 4. Redundant summaries and caveats

- Before: "...In conclusion, the harness now supports recursive promotion."
- After: delete the closer; end on the last real sentence.

- Before: a paragraph recommends two baseline methods and reporting their
  tuning settings; a box immediately repeats the same advice.
- After: keep the advice once, in the form that makes it easiest to use.

- Before: a result is qualified as applying only to prediction error, followed
  shortly by another warning that it does not establish coefficient accuracy.
- After: state the limitation once alongside the result, unless the second
  mention qualifies a different claim.

- Before: "The cache expires after ten minutes. Later requests fetch fresh
  data. That's the power of freshness."
- After: "The cache expires after ten minutes. Later requests fetch fresh data."

## 5. Unnecessary contrasts

- Before: "Not a patch. Not a workaround. A new architecture."
- After: "This changes the architecture: [specifics]."

- Before: "There is one venv, not one per generation."
- After: "One venv serves every generation."

- Before: "This is a subtraction task, not a rewording task."
- After: keep this contrast only if the task really is limited to subtraction
  and the reader would otherwise assume rewording. Test: would a reader
  plausibly have assumed Y? If yes, the negation is load-bearing.

- Before: "This isn't just a bug fix — it's a fundamental rethink of the
  architecture."
- After: "This changes the architecture: [specifics]." Keep the contrast only
  if the reader was told or would reasonably assume this was just a bug fix.

- Before: "Ridge is usually presented as a fix for collinearity. That account
  misses the real story."
- After: explain the relevant property of ridge directly. Keep the correction
  only when that prior account matters to the reader's question.

## 6. Reassurance tags

Markers: "which is the honest outcome, not a bug," "and that's expected,"
"which is perfectly normal," "though this is by design," "which is totally
fine," "as intended."

- Before: "The gate rejects every round for now, which is the honest outcome
  rather than a bug."
- After: "The gate rejects every round for now."

## 7. Unnecessary hedging and hedge stacks

- Before: "This could potentially perhaps help in some cases."
- After: "This may help in some cases." Name specific conditions when the
  source establishes them; preserve uncertainty when it does not.

## 8. Empty intensifiers

Markers: crucial, vital, essential, seamless, robust, powerful, comprehensive,
significant, key, critical — when not attached to a number or a specific
consequence.

- Before: "This genuinely makes the results really useful."
- After: state what the results can be used for, if established.

- Before: "This is a critical component of the system."
- After: "Removing this component breaks the promotion gate." (state the
  consequence, or delete the sentence if there is none worth stating)

- Before: "These are honest constants."
- After: specify the mathematical property intended, if established; remove
  the approving label if it adds no defined meaning.

- Before: "This finding is a breakthrough."
- After: state the contribution and the evidence for it.

- Before: "Great question! I'm genuinely excited to unpack this powerful idea."
- After: answer the question directly.

## 9. Decorative lists and symmetry

- Before: "The sample is small. The estimate is noisy. The ranking is unstable."
- After: "The small sample makes the estimate noisy, so the ranking is
  unstable." Use this connection only if the source establishes it.

- Before: "We want clean, scientific, and imperative language."
- After: "We want scientific, imperative language." — or, if all three
  genuinely name different properties, keep them, but verify each one is
  doing distinct work rather than restating the others.

- Before: "Four facts stand out," when one finding has been split into four
  overlapping statements.
- After: state the finding once. Keep a numbered list when its items are
  distinct and the numbering helps the reader.

- Before: "Attention recalls the context; the MLP recalls its training."
- After: describe each mechanism with its qualifications. Keep the parallel
  phrasing only if it accurately represents both mechanisms.

## 10. Slogan headings and unnecessary branding

- Before: "Structure beats tuning."
- After: name the structural choice, tuning method, and comparison established
  in the section, without broadening the finding.

- Before: "The Spectrum-First Performance Playbook."
- After: "Assessing performance using the spectrum," if that describes the
  procedure.

## 11. Formatting for drama rather than clarity

- Before: "There is **one venv**, not **one per generation**."
- After: "One venv serves every generation." (if it's genuinely worth
  flagging, bold the one term that matters, not both halves of the sentence)

## 12. Em dashes as rhetorical punctuation

- Before: "The run stopped—the disk was full."
- After: "The run stopped because the disk was full."

## 13. Corporate verbs and nominalizations

- Before: "We leverage the cache to facilitate the acceleration of lookups."
- After: "We use the cache to speed up lookups."

- Before: "The team performed an evaluation of the model."
- After: "The team evaluated the model."

## 14. Decorative metaphors

- Before: "A dial worth turning."
- After: "A parameter worth varying."

- Before: "This point earns its keep."
- After: "This point still matters."

## 15. Anthropomorphism

- Before: "The door doesn't want to close."
- After: "The door does not close."

- Before: "The function wants to retry before giving up."
- After: "The function retries before stopping."

- Before: "This direction wants unlimited shrinkage."
- After: state the condition under which the optimum occurs at infinite
  shrinkage, if that is what the calculation establishes.
