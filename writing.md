
**Missing explanatory links:** Presenting facts, conditions, or technical details without explicitly connecting them to one another and to the question being answered. The reader must supply the reasoning that makes the passage useful.
A useful diagnostic is: **Can the reader understand every individual statement yet still wonder, “What are you trying to tell me?”**
The repair is to state the conclusion first, explain the connection, and attach qualifications to the specific claims they limit.

Example:

> User: back to plato's key. they are searching for rotations + scaling, and don't allow reflections, right?
> Assistant:
	They **do allow reflections**. The blog explicitly says:
	“Here, ‘rotation’ includes reflections and semi-orthogonal maps between different hidden dimensions.”
	For equal hidden dimensions, they fit an **orthogonal matrix** RR, satisfying R⊤R=I. That permits both
		- det⁡R=+1: a proper rotation
		- det⁡R=−1: a transformation that includes a reflection.
	Their Procrustes solution R=UV⊤R=UV⊤ doesn’t enforce a positive determinant. So “rotation” is shorthand here; the full map allows **rotation/reflection, global scaling, and translation**.

---

- **It compresses ideas before explaining them.** “Use pilot precision estimates to choose subgroup analyses and experiments” sounds authoritative, but precision of what? Which experiments? How would that decision work? Those connections are missing.

"Use pilot precision estimates to choose subgroup analyses and experiments. Freeze the protocol; flag returning participants and previously examined material." -- what does this even say????

	Relatedly:
	- **Noun piles hide the relationships between things.**  
		“Inclusion/date/parsing/sampling/completion counts” compresses five potentially different measurements into one phrase. Counts of participants, projects, files, or memories? The reader has to supply the missing structure.

- **It rarely makes abstractions concrete.**  
    “Assess support and scope” could become understandable through one example: Claude remembers that someone always wants short explanations, but the source interaction only asked for a short answer once. Without examples like that, the reader must continually translate abstract terms back into actual situations.

- **It refers to things it hasn’t introduced.**  
	“The worksheet,” “date flags,” “the codebook,” and “index-only counting” sound like established parts of the project. They haven’t been explained. That can make you feel you’ve missed something when the document simply hasn’t told you.

	Relatedly:
	- **It keeps expanding the study.** Two coders, a classifier, personality measures, recognition tests, fictional-memory experiments, inventories of every storage location. Each could have a purpose, but the text doesn’t explain why your study needs it.

--- 
- **It leaves out who does the work.**  
    “Freeze copies before auditing” and “deduplicate synchronized copies” omit the actor. Does Sally do this? Claude? A script? The participant? 
    Human written - “Sally schedules 30 min 1-1 with each participant” is much easier to understand because it names a person and an action.

- **Semicolons substitute for explaining connections.**  
    “Supported descriptions with local sources; count participants with enough material. Label generated summaries.” These are three instructions placed next to each other. Their relationship never becomes clear. Proximity is doing the work that explanation should do.

--- 
- **Every sentence has roughly the same emphasis.**  
    The central research question, a participant instruction, a statistical detail, and a rare storage complication all receive similar treatment. There’s little guidance about what you need to understand first. Even useful details become obstacles when their importance is unclear.

---

- **It introduces research decisions as though you’ve already made them.**

- **It uses commands where the thinking is still unfinished.**  
    “Define index-only counting” sounds like a procedural step, but it’s really an unresolved design problem. An honest working outline would explain the problem and mark the decision as open. The imperative gives an appearance of completeness without providing an answer.

---

**redundant caveating**: following a useful statement with a negative clarification that adds no practical value.
	E.g. "Longer retention helps preserve future source conversations. It cannot restore deleted history."
	It reads as though the writer is defending against every possible misunderstanding, including ones the reader has little reason to have. The prose becomes padded and slightly patronizing.

---

- **The central research motivation gets lost.** Your outline asks an interesting question: when does something said once become a lasting characterization of a person? The drafts replace that with generic language about “understandable and controllable personalization.” A concrete example—Claude remembering “always wants brief explanations” after one request for brevity—would explain the study’s purpose better than several abstract paragraphs.
    
- **The documents don’t explain why particular choices answer the research question.** I selected the proportion of memories people want changed as the primary outcome without explaining why it should take precedence over accuracy, usefulness, or recognition. Those measure different things. A participant might want an accurate memory deleted because it is private. The writing needs to explain those distinctions before presenting an analysis plan.
    
- **Recommendations acquire the appearance of requirements.** The readiness checklist makes preregistration a condition of proceeding, although the earlier assessment described it as a recommendation. Likewise, some operational safeguards are presented as mandatory without saying whether they come from conference policy, an actual reviewer, or my judgment. A general “these are proposals” disclaimer doesn’t make each instruction’s status clear.