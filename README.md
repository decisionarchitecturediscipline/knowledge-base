# Decision Architecture Knowledge Base

**State: in development.** It does not yet answer questions in public.

The Decision Architecture Knowledge Base is a retrieval system that answers questions from the papers of the Decision Architecture Discipline series and cites them. It explains decision architecture as the papers set it out, in English and Spanish. It does not decide for anyone.

## What it answers from

The six papers of the series in English and in Spanish, the English and Spanish glossary of the series, and the Decision Architecture Reference Model:

- Decision Architecture: Designing How Consequential Decisions Are Made, Held and Revised (the Introduction)
- The Decision Architecture Discipline: A Proposal and Reference Model for the Age of AI
- Decision Distortion in the Age of AI (the Diagnostic Layer)
- The Dual Lens Principle: Backcasting and the Macro, Micro, Macro Technique (the Methodological Layer)
- Solo Decision Architecture (SDA) Framework
- Business Decision Architecture (BDA) Framework
- Decision Architecture Reference Model: Conceptual Metamodel and Specification, version 1.0 (https://decisionarchitecturediscipline.org/reference-model/1.0/)

Each source is listed with its version and checksum in `sources.md`. The papers are the versions published on Zenodo on 9 December 2026, and the knowledge base names the version behind every answer. The glossary, which is not published on Zenodo, is in this repository as `english-spanish-glossary.md`. The Reference Model, published on the discipline's site on 12 December 2026, quotes the papers' definitions and sets the requirements for conformance; the knowledge base answers questions on conformance from it.

## How it answers

- Only from its sources. When they do not cover a question, it says so and does not guess.
- With a citation for every claim: paper, section and version.
- With the Proposal's definition of each term, and the glossary as the guide to its terms. Where two papers word one thing differently, it gives both, each with its source, and never merges them.
- In the language of the question.
- Saying so when a term is still open in the series.
- Without deciding for anyone. If a person asks about a decision of their own, it explains what the discipline asks and leaves the frame of the decision, what the person wants and the commitment to them.
- Without recommending any product or service.

The full rules are in `rules.md`, and the questions it is tested on, with their expected answers and sources, are in `test-questions.md`.

## Use it in your own assistant

Until it answers in public, you can set it up in any AI assistant that takes files and instructions: `setup.md` gives the fourteen files with their download addresses and checksums, and `assistant-instructions.md` the instructions to paste.

## Who holds it

Monica M. Hernandez and Daniel A. Montero, the authors of the series. No independent body yet oversees the discipline. Until one does, the authors change its texts only through new, identified and dated versions.

## Contact

Feedback, results and questions: <comments@decisionarchitecturediscipline.org>.

Page: <https://decisionarchitecturediscipline.org/en/knowledge-base/>

## Licence

The text in this repository is licensed under the Creative Commons Attribution 4.0 International licence (CC BY 4.0), <https://creativecommons.org/licenses/by/4.0/>. Credit: Monica M. Hernandez and Daniel A. Montero.
