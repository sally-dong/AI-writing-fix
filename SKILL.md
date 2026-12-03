---
name: prose-translate
description: Rewrite text to remove LLM/AI writing tells ("neuralese") and improve clarity of technical communication. Trigger when asked to "make this sound less like AI," "clean up this writing," "remove AI-isms," "de-slop this," "tighten this prose," give a text a "human edit pass," or edit a README/doc/commit message/report for clarity and density. Do not trigger for ordinary code review, technical correctness feedback, or content generation from scratch with no existing draft to edit.
---

# Prose translate

Convert AI-flavored or unclear prose into plain, clear English. Use a scientific
register: declarative sentences, concrete nouns, active voice, and no
editorializing about the writing itself. Use imperatives for settled actions;
keep unresolved decisions visibly open.

Remove flourishes and clauses that carry no information. Improve clarity by
explaining connections, introducing terms, naming actors, and making abstractions
concrete where needed. Preserve the content and intent; do not invent facts,
expand the scope, or resolve decisions the author has left open.

## Procedure

1. **Extract the claims.** Read the passage once and list only the facts,
   numbers, reasoning, decisions, open questions, and genuine caveats it contains
   — ignore how it's phrased.
2. **Rewrite from those claims and their relationships.** Lead with the answer
   or main point, then explain the reasoning and details the reader needs.
   Rebuild unclear sentences rather than rearranging their wording. If a
   necessary fact or connection is missing from the source, identify the gap
   instead of inventing an explanation.
3. **Interrogate every clause you're tempted to add back**: "what does this
   help the reader understand?" Keep clauses that add information or explain
   a necessary connection. Cut reassurance tags, restated negations, and
   throat-clearing that do neither.
4. **Check the draft against the sections below.** Use General writing tells
   to remove padding and Technical writing clarity to repair explanations.
   State the conclusion, explain how the details support it, and attach
   qualifications to the claims they limit.
5. **Do not cut information.** Real caveats, genuine uncertainty ("we have not
   verified X"), numbers, and load-bearing contrasts stay. The goal is zero
   content-free padding, not zero hedging — a sentence that changes what the
   reader should do or believe is not padding even if it's a hedge.
6. **Do not over-correct into terseness that loses meaning.** Cutting a filler
   clause should never cut the one fact in the sentence. When in doubt, keep
   the fact and cut the wrapper around it.

## General writing tells

Each entry: the pattern, why it's empty, a fix, and before/after examples.
"Empty" means: removing the clause loses no information, useful qualification,
or explanation the reader needs.

### 1. Throat-clearing meta-commentary

Sentences about the act of writing or explaining, instead of the content.
Remove the preamble and state the point directly.

Markers: "It's worth noting that," "It's important to understand that,"
"Let's dive into," "At the end of the day," "Needless to say." Scene-setting
openers such as "Understanding X requires..." or "Building a good Y means..."
can serve the same function.

- Before: "It's worth noting that the split is redrawn every round."
- After: "The split is redrawn every round."

- Before: "Understanding why this matters requires looking at how promotion
  works."
- After: "Promotion works like this: [explanation]."

### 2. Restated transitions

"This means that," "In other words," "Put simply" — followed by a rewording
of the previous sentence rather than a new fact.

- Before: "The split is redrawn every round. This means that scores from
  different rounds are not comparable."
- After: "The split is redrawn every round, so scores from different rounds
  are not comparable." (merge — the second clause is new information, so
  keep it, but as one sentence, not a restart)

### 3. Summary-of-summary closers

"In conclusion," "Overall," "To summarize," "All in all" — at the end of a
passage short enough that the reader hasn't lost the thread.

- Before: "...In conclusion, the harness now supports recursive promotion."
- After: delete the closer; end on the last real sentence.

### 4. Unnecessary contrasts

"X, not Y" and "not just X, but Y" introduce a rejected alternative nobody
proposed, for emphasis or to make the claim sound more significant. State the
claim directly. Keep a contrast when it corrects something the reader was told
or would reasonably assume.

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

### 5. Reassurance tags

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

### 6. Hedge stacks

Multiple hedges compounded, each diluting the last, leaving no assessable
claim.

- Before: "This could potentially perhaps help in some cases."
- After: "This helps when the eval split is small." (name the condition) —
  or, if truly uncertain: "Untested." (one honest hedge beats four vague ones)

### 7. Empty intensifiers

Adjectives that assert importance or quality without a measurable referent.

Markers: crucial, vital, essential, seamless, robust, powerful, comprehensive,
significant, key, critical — when not attached to a number or a specific
consequence.

- Before: "This is a critical component of the system."
- After: "Removing this component breaks the promotion gate." (state the
  consequence, or delete the sentence if there is none worth stating)

### 8. Decorative triads (rule of three)

Three adjectives or clauses stacked for rhythm, where one plain word would do.

- Before: "We want clean, scientific, and imperative language."
- After: "We want scientific, imperative language." — or, if all three
  genuinely name different properties, keep them, but verify each one is
  doing distinct work rather than restating the others.

### 9. Bold-for-drama

Bolding words for emphasis rather than to mark a defined term, a warning, or a
table header. If every paragraph has bold phrases, none of them stand out.

- Before: "There is **one venv**, not **one per generation**."
- After: "One venv serves every generation." (if it's genuinely worth
  flagging, bold the one term that matters, not both halves of the sentence)

### 10. Anthropomorphized systems

Code or systems described as having intentions, beliefs, or desires.

- Before: "The function wants to retry before giving up."
- After: "The function retries three times before raising."

## Technical writing clarity

Use these checks to make the explanation understandable. Add or reorganize
words where needed while preserving the author's claims, scope, and decisions.

### 1. Preserve the specific motivation

State the specific question that motivates the work. Do not replace it with
broad aspirations such as "understandable and controllable personalization."
Use a concrete situation to show what the work is trying to explain when that
makes the purpose clearer than an abstract description.

### 2. Establish a hierarchy of importance

Give the main question or conclusion priority, then present the information
needed to understand or act on it. Place procedural details, statistical
qualifications, and rare complications where they become relevant. Make their
importance clear instead of giving every detail equal emphasis.

### 3. Connect facts to the point

State the conclusion first, explain how the facts and technical details support
it, and attach qualifications to the specific claims they limit. Make the
connection to the reader's question explicit. Check: could the reader understand
every individual statement yet still wonder, "What are you trying to tell me?"

### 4. Match claims to the evidence

Keep observations, interpretations, and causal claims distinct. Match the
strength and scope of a claim to the evidence available in the source.
"Participants preferred shorter answers" does not establish that shorter
answers improved comprehension. If the draft makes a claim its evidence does
not support, identify the gap rather than making the claim sound more certain.

### 5. Connect choices to the question

Explain why a proposed method or measure answers the stated question before
presenting the analysis plan. Distinguish measures that capture different
things. For example, in a study of stored personal memories, wanting a memory
changed does not necessarily mean it is inaccurate: a participant may want an
accurate memory deleted for privacy. Explain why an outcome is primary; if no
rationale has been established, identify the missing rationale rather than
supplying one on the author's behalf.

### 6. Explain relationships between instructions

Explain whether adjacent instructions have a causal relationship, a dependency,
or an order. A semicolon alone does not establish that connection. Separate
independent actions; connect dependent actions with the reason or condition
that links them.

### 7. Explain ideas before compressing them

Explain an idea before using shorthand for it. For example, "Use pilot precision
estimates to choose subgroup analyses and experiments" needs to say what is
being estimated, which choices depend on that estimate, and how it informs
those choices. Supply those connections from the source; if they are unresolved,
make that clear.

### 8. Unpack noun piles

Replace strings of nouns with explicit relationships. For a phrase such as
"inclusion/date/parsing/sampling/completion counts," specify what each count
measures and its unit: participants, projects, files, or something else. Do not
make the reader reconstruct several different measurements from one phrase.

### 9. Make abstractions concrete

Explain what the reader should examine or do. Use an example when it clarifies
the distinction. "Assess support and scope" needs to identify the claim being
assessed, the evidence that would support it, and how broadly that evidence
applies.

### 10. Specify the basis of comparisons

State the baseline, measure, and conditions needed to interpret a comparison.
"Faster" or "more accurate" needs to say compared with what and by which
measure. For numerical changes, distinguish relative changes from
percentage-point changes when relevant: a decrease from 10% to 8% is a 20%
relative reduction, or a drop of 2 percentage points. Do not supply a missing
baseline or measurement from assumption.

### 11. Introduce terms and use them consistently

Introduce terms, documents, and methods before referring to them as established
parts of the work. Explain what "the worksheet" or "the codebook" contains and
what it is used for when the reader has not already been told. Do the same for
specialized labels such as "date flags" or "index-only counting."

Use one term consistently for each concept. Switching between "record,"
"entry," and "memory" can suggest distinctions that do not exist or hide
distinctions that do. If the terms mean different things, explain the difference.

### 12. Make references and modifiers unambiguous

Replace "this," "it," or "they" with the intended referent when more than one
reading is plausible. "Compare the summary with the source and revise it"
should specify which one to revise. Place conditions and modifiers next to the
words or claims they qualify so their scope is clear. If the intended meaning
cannot be established from context, identify the ambiguity instead of guessing.

### 13. Name who does the work

Name who performs an action when responsibility would otherwise be unclear.
"Freeze copies before auditing" needs an actor: a participant, researcher,
assistant, or script. "The researcher schedules a 30-minute meeting with each
participant" makes the responsibility and action explicit. Do not assign
responsibility that the source leaves undecided.

### 14. Explain scope additions

Do not add methods, roles, measurements, or experiments merely to make a plan
appear complete. When the draft proposes them, explain their purpose and
connection to the stated objective. If that connection is missing, identify
it as unresolved. Preserve the distinction between the agreed scope and
possible additions.

### 15. Keep unresolved decisions open

Distinguish decisions the author has made from proposals and open questions.
Do not turn a suggested method, outcome, or next step into an agreed choice
through more confident wording.

Do not make an unresolved design problem look like a routine instruction.
If a draft says "Define index-only counting" without explaining what should
count, state the unresolved question and why it matters. Mark the decision as
open instead of implying that a usable procedure already exists.

### 16. Distinguish recommendations from requirements

Keep recommendations distinct from requirements wherever they appear,
including in checklists. Identify the basis of a requirement when it matters:
an applicable policy, a reviewer's request, or an agreed decision. Label the
writer's own recommendation as such. A general "these are proposals" disclaimer
does not fix individual instructions written as mandatory conditions.

### 17. Keep caveats relevant

Remove caveats that address misunderstandings the reader has little reason to
have. In "Longer retention helps preserve future source conversations. It cannot
restore deleted history," keep the second sentence only if recovery of deleted
history is relevant or a plausible expectation. Preserve limitations that
change what the reader should do or believe.

## Output format

Unless told otherwise:

- Return the rewritten text, not a list of edits.
- Preserve the original structure (headings, lists) unless the
  structure itself is padding (e.g., a three-item list that's one fact stretched
  three ways).
- If a passage is already clean, say so briefly and leave it alone — don't
  manufacture edits to look thorough.
