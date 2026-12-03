---
name: prose-translate
description: Rewrite text to remove LLM/AI writing tells ("neuralese") and improve clarity of technical communication. Trigger when asked to "make this sound less like AI," "clean up this writing," "remove AI-isms," "de-slop this," "tighten this prose," give a text a "human edit pass," or edit a README/doc/commit message/report for clarity and density. Do not trigger for ordinary code review, technical correctness feedback, or content generation from scratch with no existing draft to edit.
---

# Prose translate

Edit the supplied text to remove AI writing tells and improve clarity. In the
edited text, use a scientific register. Write declarative sentences with
concrete nouns and active verbs. Avoid editorializing. Use imperatives for
settled actions and mark unresolved decisions as open.

Write sentences that sound natural when spoken to the intended reader. Use
ordinary words where they express the meaning precisely, without adding
conversational filler or forcing technical writing into a casual register.

Remove flourishes and clauses that carry no information. Improve clarity by
explaining connections, introducing terms, naming actors, and making abstractions
concrete where needed. Preserve the content and intent; do not invent facts,
expand the scope, or resolve decisions the author has left open.

## Procedure

1. **Read for meaning.** Identify the intended audience and extract the facts,
   numbers, reasoning, decisions, open questions, and genuine caveats from the
   source before deciding what to change.
2. **Identify issues before rewriting.** Review the original against every item
   in General writing tells and Technical writing clarity. Identify all
   applicable issues, noting the affected passage, the relevant item, and the
   correction needed. Check for missing explanations as well as removable
   padding. Use this diagnosis to guide the rewrite; keep it internal unless
   the user asks for an assessment or edit list. Before rewriting, consult the
   linked reference files for examples of the applicable items. Their numbers
   match the checklist. Use the examples to check the diagnosis and choose a
   correction.
3. **Rewrite to address the identified issues.** Lead with the answer or main
   point, then explain the reasoning and details the reader needs. Rebuild
   unclear sentences rather than rearranging their wording. Attach
   qualifications to the claims they limit. If a necessary fact or connection
   is missing from the source, identify the gap instead of inventing an
   explanation. For each added clause, ask what it helps the reader understand.
4. **Check the revision again.** Review it against the full list, confirm that
   the identified issues were addressed, and check for issues introduced by
   the rewrite. Compare it with the source to ensure facts, numbers, intent,
   uncertainty, and meaningful contrasts remain intact. For newly identified
   issues, read the matching reference examples before correcting them. Fix
   remaining issues and recheck the affected passages before returning the text.

Throughout the pass, preserve real caveats and genuine uncertainty ("we have
not verified X"). A sentence that changes what the reader should do or believe
is not padding even if it is a hedge. Do not over-correct into terseness that
loses meaning: keep the fact and cut the wrapper around it.

## General writing tells

Apply these patterns with editorial judgment. They are not blanket bans or
evidence of AI authorship. Preserve useful contrasts, parallelism, precise
technical language, and the author's voice.

Examples and marker phrases: [General writing](references/general-writing.md).

### 1. Throat-clearing meta-commentary

Sentences about the act of writing or explaining, instead of the content.
Remove the preamble and state the point directly.

Treat habitual signposts as rhetorical crutches when they substitute for an
explanation: "Here's why that matters" should give way to the actual consequence.

The same problem occurs in staged questions, headings that describe the
explanation, and repeated chapter previews. Keep navigation that helps the
reader; remove announcements that delay or repeat the content.

### 2. Announcing obvious compliance

Statements that announce following an instruction or describe a property
already evident in the output. Drafting instructions can also leak into the
finished text this way. Remove the announcement and fulfill the instruction
through the content itself. Keep process details when they supply information
the reader needs to evaluate or use the result.

### 3. Restated transitions

Remove transitions such as "This means that," "In other words," and "Put simply"
when they only reword the previous sentence.

Keep a transition that introduces a consequence or clarifies a real ambiguity.

Check trailing phrases that imply a connection without explaining it. State
the connection if the source supports it; otherwise remove the phrase.

### 4. Redundant summaries and caveats

Remove closing summaries such as "In conclusion," "Overall," "To summarize,"
and "All in all" when the passage is short enough that the reader hasn't lost
the thread.

Check nearby paragraphs, callout boxes, and takeaways for the same repetition.
Keep a repeated caveat when it is needed to interpret a separate claim.

Check paragraph endings for the same habit: a summary beat, landing sentence,
or "paragraph pinning" that restates the paragraph or announces its significance.
End when the point is complete; do not give every paragraph a slogan or moral.

### 5. Unnecessary contrasts

"X, not Y" and "not just X, but Y" introduce a rejected alternative nobody
proposed, for emphasis or to make the claim sound more significant. State the
claim directly. Keep a contrast when it corrects something the reader was told
or would reasonably assume.

This includes ornamental antithesis, corrective negation, and contrasting
pairs. Repeated negative openings (negative anaphora) and matching negative
clauses (negative parallelism) often stage the same unnecessary correction.

Avoid setup/payoff constructions that stage an ordinary explanation as a
misconception or suspenseful question followed by a reveal.

### 6. Reassurance tags

A factual clause gets a second clause whose only job is to manage the reader's
reaction to the first, rather than add information.

Keep the factual claim. If the source explains the reason, include it directly
instead of the reassurance; do not invent a reason.

### 7. Unnecessary hedging and hedge stacks

Multiple hedges compounded, each diluting the last, leaving no assessable
claim.

Remove qualifiers such as "perhaps," "arguably," and "to some extent" when
they add no real uncertainty or condition. Do not add hedges merely to soften
a supported claim. Preserve qualifications that affect its truth or scope.

### 8. Empty intensifiers

Adjectives and adverbs that assert importance, quality, or intensity without
adding information.

Also check "genuinely," "really," "truly," and "actually." Delete them when
they merely intensify; retain a word when it expresses a relevant distinction.

Approving labels and claims of importance need the same scrutiny.

Remove performed enthusiasm: canned praise, exaggerated excitement, and
celebratory reactions that add nothing to the explanation.

State a specific property, use, contribution, or consequence when the source
establishes one; otherwise remove the unsupported appraisal.

### 9. Decorative lists and symmetry

Adjectives, clauses, or lessons arranged for rhythm or a convenient count,
where the structure adds no meaning. Triads are one common form.

Do not force a rule of three or repeat the same sentence structure throughout
a paragraph. Check parataxis: a series of short clauses placed side by side
without explaining their relationship. Connect related claims; let sentence
length vary with the thought rather than following a repeated cadence or
alternating lengths mechanically.

Keep lists whose items convey distinct information and parallel phrasing that
accurately represents the relationships. Explain a causal connection only
when the source establishes it.

### 10. Slogan headings and unnecessary branding

Headings and procedure names that add punchiness or managerial branding without
identifying the actual result or action. Use a description that tells the
reader what the section covers. Preserve established technical names.

### 11. Formatting for drama rather than clarity

Flag bolding when it adds drama or distracts from what matters. Bold can help
readers notice important instructions, conclusions, warnings, or defined terms,
and scan labels or table headers. Preserve emphasis that serves this purpose;
an important sentence can reasonably be bold in full.

Use lists for distinct items or ordered steps, headings for topic changes, and
emphasis for information the reader needs to locate. Add structure when a dense
passage needs it. Respect requests for minimal formatting.

### 12. Em dashes as rhetorical punctuation

Avoid em dashes in rewritten prose. Use a comma, colon, parentheses, or a
separate sentence according to the relationship between the clauses. Do not
replace every dash with the same punctuation or turn each aside into a punchy
fragment. Preserve punctuation inside exact quotations.

### 13. Corporate verbs and nominalizations

Replace inflated corporate-register verbs with the specific action intended.
Check "leverage," "underscore," and "reflect": they often conceal a simpler
verb or an unexplained inference. Preserve established technical meanings.

Replace unnecessary nominalizations (actions turned into nouns) with verbs,
and name the actor when known. Keep nouns that name the actual concept under
discussion, such as regularization or a probability distribution.

### 14. Decorative metaphors

Replace metaphors that decorate a statement or introduce misleading
associations. State the literal meaning when it is equally clear. Keep an
analogy when it explains an unfamiliar idea and its limits are clear.

### 15. Anthropomorphism

Inanimate objects, processes, or abstract concepts described as having
intentions, beliefs, desires, or emotions. This includes code, systems,
estimators, and mathematical objects. Describe their actual behavior,
properties, or constraints instead.

## Technical writing clarity

Use these checks to make the explanation understandable. Add or reorganize
words where needed while preserving the author's claims, scope, and decisions.

Examples: [Technical clarity](references/technical-clarity.md).

### 1. Preserve the specific motivation

State the specific question that motivates the work. Do not replace it with
broad aspirations. Use a concrete situation to show what the work is trying to
explain when that makes the purpose clearer than an abstract description.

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

### 4. Manage sentence and paragraph density

Split sentences overloaded with claims, conditions, or asides. Keep each
qualification with its claim and preserve connections between sentences.
Start a new paragraph at a distinct step or topic. Removing stock phrases
alone does not ensure readability; avoid both dense blocks and disconnected
fragments.

### 5. Connect choices to the question

Explain why a proposed method or measure answers the stated question before
presenting the analysis plan. Distinguish measures that capture different
things. Explain why an outcome is primary; if no rationale has been established,
identify the missing rationale rather than supplying one on the author's behalf.

### 6. Explain relationships between instructions

Explain whether adjacent instructions have a causal relationship, a dependency,
or an order. A semicolon alone does not establish that connection. Separate
independent actions; connect dependent actions with the reason or condition
that links them.

### 7. Explain ideas before compressing them

Explain an idea before using shorthand for it. When choices depend on an
estimate, state what is being estimated and how it informs those choices.
Supply those connections from the source; if they are unresolved, make that clear.

### 8. Unpack noun piles

Replace strings of nouns with explicit relationships. For counts, specify what
each measures and its unit rather than making the reader reconstruct several
different measurements from one phrase.

Check stacked words that can function as nouns, verbs, or modifiers. Without
clear sentence structure, readers must decide which role each word plays
before they can understand the claim. Use an explicit subject and verb, and
add articles or prepositions where needed to show the intended relationships.
Keep technical terms when their meaning and grammatical role are clear.

### 9. Make abstractions concrete

Explain what the reader should examine or do. For an assessment, identify the
claim, the evidence that would support it, and how broadly that evidence
applies. Use an example when it clarifies the distinction.

### 10. Specify the basis of comparisons

State the baseline, measure, and conditions needed to interpret a comparison.
For numerical changes, distinguish relative changes from percentage-point
changes when relevant. Do not supply a missing baseline or measurement from
assumption.

### 11. Introduce terms and use them consistently

Introduce terms, documents, and methods before referring to them as established
parts of the work. Explain what referenced documents contain and what they are
used for when the reader has not already been told. Explain specialized labels.

Use one term consistently for each concept. Switching terms can suggest
distinctions that do not exist or hide distinctions that do. If the terms mean
different things, explain the difference.

### 12. Make references and modifiers unambiguous

Replace pronouns with the intended referent when more than one reading is
plausible. Place conditions and modifiers next to the words or claims they
qualify so their scope is clear. If the intended meaning cannot be established
from context, identify the ambiguity instead of guessing.

### 13. Name who does the work

Name who performs an action when responsibility would otherwise be unclear.
Do not assign responsibility that the source leaves undecided.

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
State the unresolved question and why it matters. Mark the decision as open
instead of implying that a usable procedure already exists.

### 16. Distinguish recommendations from requirements

Keep recommendations distinct from requirements wherever they appear,
including in checklists. Identify the basis of a requirement when it matters:
an applicable policy, a reviewer's request, or an agreed decision. Label the
writer's own recommendation as such. A general disclaimer does not fix
individual instructions written as mandatory conditions.

### 17. Keep caveats relevant

Remove caveats that address misunderstandings the reader has little reason to
have. Preserve limitations that change what the reader should do or believe.

## Output format

Unless told otherwise:

- Return the rewritten text, not a list of edits.
- Preserve the original structure (headings, lists) unless it obscures the
  meaning or is itself padding (e.g., a three-item list that's one fact
  stretched three ways). Add or change structure when it makes the content
  easier to follow.

**If a passage is already clean, say so briefly and leave it alone; don't manufacture edits to look thorough.**


