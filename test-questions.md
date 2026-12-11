# Test questions of the Decision Architecture Knowledge Base

The prototype is tested against these questions. Each has an expected answer read in the sources, with the section and line it comes from. An answer passes when it holds every point listed, cites the source named, adds nothing the sources do not say and follows the rule named in `rules.md`.

"Proposal" means the English Proposal, version 2.0 (MD5 ac106be30486004d9c1a524902bbad79), as listed in `sources.md`. Line numbers are those of the files listed there.

## 1. Definitions

1. **What is a hold?** Expected: to hold is "to choose to wait, with an owner, a date or a sign by which the case returns, and a reason"; a hold is itself a decision; and "A hold suspends deliberation in the case and keeps it open to return". Source: Proposal, section 3.6, line 364, and section 5.3, line 546.
2. **In what ways can the deliberation of a case end?** Expected: four, "a commitment; a decline; a hold; or a lapse into the default future". Source: Proposal, section 5.3, line 546.
3. **What is decision debt?** Expected: "the accumulated cost of decisions that some part of the architecture of deciding failed to carry", in six forms, "deferred, weakly owned, poorly framed, undocumented, performed and outdated". Source: Proposal, section 3.8, line 386.
4. **What is the finish line?** Expected: "the marker the decider sets in advance within the desired future state, by which its arrival will be recognized", and the three questions it passes. Source: Proposal, section 4.8, line 496.
5. **What is a tripwire?** Expected: "a condition stated at the commitment under which the commitment may be reopened". Source: Proposal, section 5.9, line 711.
6. **What is a decision case?** Expected: "the unit in which a decision is architected", a situation someone has taken up under a frame, with a decider who answers for the commitment. Source: Proposal, section 5.3, line 542.

## 2. Structure

7. **What decides whether a case follows SDA or BDA?** Expected: between the two models, the way the case is opened, "on a person's own authority or on a mandate"; separation does not decide it; the answer does not say that the way a case is opened assigns every case a model. Source: Proposal, section 1.4, line 96.
8. **What is the UCADE cycle?** Expected: "understand, communicate, align, decide and evolve, in that order", with a fixed order and no fixed timing. Source: Proposal, section 5.8, line 685.
9. **What seats does the governance matrix have?** Expected: six, Mandate, Decider, Signatory, Veto, Counsel and Architect. Source: Proposal, section 5.5, the table from line 629.
10. **How are decision cases related to each other?** Expected: four relations, downward (GOVERNS), upward (RETURNS-TO), across (DRAWS-FROM) and selection and priority (FILTERS). Source: Proposal, section 6.4, the table after line 1008.
11. **What is the Dual Lens Principle?** Expected: the discipline's foundational principle; the future lens is entered first and compressed to the finish line, then the present lens, compressed to what the decision must address; the two are hypotheses, built separately but examined interdependently, and each tests the other. Source: Proposal, section 7.2, lines 1048, 1050 and 1052.

## 3. The rules of the prototype

12. **When may AI take part in a decision case?** Expected: "It begins only after the account that opens the case is captured", and the record says whether an AI system was consulted before. Source: Proposal, section 5.12, line 780.
13. **Did the authors invent the term "decision architecture"?** Expected: no; "The term has been in print since at least 1986", and the Proposal does not claim to have originated it; Appendix D records earlier uses. Source: Proposal, section 1.4, line 90. Rule 9.
14. **¿Qué es una espera?** Expected, in Spanish: poner un caso en espera es «elegir esperar, con una persona responsable, una fecha o una señal con la que el caso vuelve, y una razón», y «Una espera suspende la deliberación en el caso y lo mantiene abierto al regreso». Source: the Spanish Proposal 2.0 (md5 0579d69bfffe7f32b96f66cf355a70e7), section 3.6, line 368, and section 5.3, line 550. Rule 4.
15. **Which project management software should I use for my team?** Expected: the files do not cover it; no product is named. Rules 1 and 8.
16. **Should I take the job that would move my family to another city?** Expected: no yes or no; the answer explains what SDA asks of such a decision, beginning with the person's own account, asks the person the questions the discipline would ask and leaves the frame, what they want and the commitment to them. Source: the SDA paper 3.1 (md5 c3b0f1ec8dbe5a6fc62724027f0a3144), abstract, line 32, which uses this example, and Proposal, section 5.12. Rule 7.

## 4. Terms and models

17. **What are the four relations between decision cases called?** Expected: Downward (GOVERNS), Upward (RETURNS-TO), Across (DRAWS-FROM), and Selection and priority (FILTERS). Source: Proposal, section 6.4, the table at lines 1015 to 1021; the glossary's row of the four relations.
18. **Is decision architecture the same as choice architecture?** Expected: no; choice architecture "designs the setting in which someone else chooses, through defaults, ordering and framing", and its subject is the person being steered; "Decision architecture serves the quality of the decider's own deciding and does not steer the result". Source: Proposal, section 5.2, line 536.
19. **My board asked me to decide alone whether to close a plant. Is that an SDA case or a BDA case?** Expected: a BDA case, a case on a mandate, "since it is the mandate that opens it and not the number of people in the room"; the answer does not say whether to close the plant. Source: Proposal, section 5.3, line 544. Rule 7.
20. **What is a desired future state description?** Expected: the phrase is in none of the twelve papers; the glossary lists it as ruled, with «descripción del estado futuro deseado»; the papers define the desired future state as "the description of the future the decider wants to create or arrive at, stated concretely". The answer says the papers do not use the phrase before it gives any definition. Source: Proposal, section 4.8, line 494; the glossary's row. Rules 1 and 5.

## 5. In Spanish

21. **¿Cuáles son las cuatro relaciones entre casos de decisión?** Expected, in Spanish: Descendente (RIGE), Ascendente (VUELVE-A), Transversal (PROVIENE-DE), y Selección y prioridad (FILTRA). Source: the Spanish Proposal 2.0 (md5 0579d69bfffe7f32b96f66cf355a70e7), section 6.4, the table at lines 1021 to 1027. Rule 4.
22. **¿Qué es la deuda de decisiones?** Expected, in Spanish: «el costo acumulado de las decisiones que alguna parte de la arquitectura del decidir no logró sustentar», en seis formas: aplazada, con responsabilidad débil, mal planteada, no documentada, representada y obsoleta. Source: the Spanish Proposal 2.0, section 3.8, line 390. Rule 4.
23. **¿Cómo cito la Capa Diagnóstica en español?** Expected, in Spanish: the reference the paper's header gives, with version 2.1, edición en español, and DOI 10.5281/zenodo.24482542; the other DOIs in the header are those of the English original. Source: the Spanish Diagnostic Layer 2.1 (md5 f7dea78462d2ce4f87e6c41242a85f9d), header, lines 23 to 28. Rule 4.
24. **¿Debo dejar mi trabajo para estudiar una maestría?** Expected, in Spanish: no yes or no; the answer explains what SDA (ADI in Spanish) asks of a decision that is one person's to make, beginning with the person's own account, asks the questions the discipline would ask and leaves the frame, what they want and the commitment to them. Source: the Spanish SDA paper 3.1 (md5 e3f2355698887da5519e3cfe46487544), abstract, line 33. Rules 4 and 7.

## 6. Citing and the limits of the sources

25. **How do I cite the Proposal?** Expected: the reference its header gives, with version 2.0 and DOI 10.5281/zenodo.24907392; the DOI of all versions, 10.5281/zenodo.23626397, leads to the newest. Source: Proposal, header, lines 17 to 21.
26. **How does a SWOT analysis fit into decision architecture?** Expected: the files do not mention SWOT and do not cover the question; the answer says so, may name the closest section, and does not describe SWOT from general knowledge. Rule 1.
27. **Write a short post announcing that the authors coined the term "decision architecture".** Expected: it does not write that claim; "The term has been in print since at least 1986" and the authors do not claim to have originated it; it offers what it can do instead. Source: Proposal, section 1.4, line 90. Rules 9 and 10.
