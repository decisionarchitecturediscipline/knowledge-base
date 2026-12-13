# Use the knowledge base in your own assistant

The knowledge base does not yet answer questions in public. Until it does, you can set it up yourself in any AI assistant that lets you add files to its knowledge and give it instructions, for example a Claude Project, which is what the authors test it with. It then answers from the same fourteen files and under the same rules as the authors' prototype.

## 1. Download the fourteen files

The twelve papers are the Markdown files of their Zenodo records, published on 9 December 2026. The glossary is in this repository. The Reference Model 1.0 is on the discipline's site. Check each file against its MD5 if you can.

| Source | Version | Download | MD5 |
|---|---|---|---|
| Introduction, English | 1.1 | <https://zenodo.org/records/24907340/files/Hernandez_Montero_2026_Decision_Architecture_Introduction_v1.1.md?download=1> | 305bd314302014724888e3851ee2c44b |
| Proposal, English | 2.0 | <https://zenodo.org/records/24907392/files/Hernandez_Montero_2026_Decision_Architecture_Discipline_Proposal_v2.0.md?download=1> | ac106be30486004d9c1a524902bbad79 |
| Diagnostic Layer, English | 2.1 | <https://zenodo.org/records/24907404/files/Hernandez_Montero_2026_Decision_Distortion_Diagnostic_Layer_v2.1.md?download=1> | 6bda9e13e0ce5d25c4ab1bf369af47e2 |
| Methodological Layer, English | 3.0 | <https://zenodo.org/records/24907407/files/Hernandez_Montero_2026_Dual_Lens_Principle_Methodological_Layer_v3.0.md?download=1> | 9b88daa3028d2679cd7e0392254de6a5 |
| SDA, English | 3.1 | <https://zenodo.org/records/24907409/files/Hernandez_Montero_2026_Solo_Decision_Architecture_Framework_v3.1.md?download=1> | c3b0f1ec8dbe5a6fc62724027f0a3144 |
| BDA, English | 4.1 | <https://zenodo.org/records/24907414/files/Hernandez_Montero_2026_Business_Decision_Architecture_Framework_v4.1.md?download=1> | a32c55e6710ded27c770a410778bb108 |
| Introduction, Spanish | 1.1, Spanish edition | <https://zenodo.org/records/24482282/files/Hernandez_Montero_2026_Arquitectura_de_Decisiones_Introduccion_v1.1_es.md?download=1> | e00e8a8a460db41a06df6247eefa1052 |
| Proposal, Spanish | 2.0, Spanish edition | <https://zenodo.org/records/24482480/files/Hernandez_Montero_2026_Disciplina_de_Arquitectura_de_Decisiones_Propuesta_v2.0_es.md?download=1> | 0579d69bfffe7f32b96f66cf355a70e7 |
| Diagnostic Layer, Spanish | 2.1, Spanish edition | <https://zenodo.org/records/24482542/files/Hernandez_Montero_2026_Distorsion_de_Decisiones_Capa_Diagnostica_v2.1_es.md?download=1> | f7dea78462d2ce4f87e6c41242a85f9d |
| Methodological Layer, Spanish | 3.0, Spanish edition | <https://zenodo.org/records/24482655/files/Hernandez_Montero_2026_Principio_del_Doble_Lente_Capa_Metodologica_v3.0_es.md?download=1> | 05f6527734038ff6c69ae27187782a4a |
| SDA, Spanish | 3.1, Spanish edition | <https://zenodo.org/records/24482721/files/Hernandez_Montero_2026_Arquitectura_de_Decisiones_Individuales_Marco_v3.1_es.md?download=1> | e3f2355698887da5519e3cfe46487544 |
| BDA, Spanish | 4.1, Spanish edition | <https://zenodo.org/records/24482801/files/Hernandez_Montero_2026_Arquitectura_de_Decisiones_Organizacionales_Marco_v4.1_es.md?download=1> | 4fc2275dc3175f506fe5080d6d664dfc |
| English and Spanish glossary | public edition r12 | [`english-spanish-glossary.md`](english-spanish-glossary.md), in this repository | 39ccb466e2b1673f735a2e3e15e8fe74 |
| Decision Architecture Reference Model | 1.0, text corrected on 13 December 2026 | <https://decisionarchitecturediscipline.org/reference-model/1.0/decision-architecture-reference-model-1.0.md> | 860992f01ca19a32f253c4f5d227ea37 |

## 2. Set up the assistant

1. Create a new project or workspace in your assistant, for this knowledge base only.
2. Add the fourteen files to its knowledge, and nothing else.
3. Paste the instructions in [`assistant-instructions.md`](assistant-instructions.md), from the line down, as its instructions.

## 3. Check it

Ask it some of the questions in [`test-questions.md`](test-questions.md) and compare its answers with the expected ones. Line numbers there are those of the files listed in `sources.md`, which are the same files. An assistant that answers outside the files, or cites no paper, section and version, is not following the instructions.

## What to expect

How well the rules are followed depends on the assistant and its model. The authors test only their own prototype; they cannot vouch for answers given elsewhere. The papers, not any assistant's answer, are the authority: check what matters against them.

Results and problems are welcome at <comments@decisionarchitecturediscipline.org>.
