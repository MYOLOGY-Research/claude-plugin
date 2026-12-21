---
name: evidence-tiers
description: Use when the user asks how strong the evidence is for a drug, supplement or compound effect, asks whether a side effect is real or documented, or wants a study graded. Explains when to call Myology's grade_evidence, check_claim and find_compound tools and how to word what they return.
---

# Reading Myology's evidence tools

Myology's MCP server has five free tools.

- **grade_evidence**: give it how a study was built (design, species, sample size, replication, confidence in direction and size) and it returns a tier. Use it when the user describes a study or pastes an abstract and asks how much it counts.
- **check_claim**: give it a compound and a sentence, or a list of effect terms. For each effect it reports whether the effect is in the compound's FDA label, whether the pairing is studied in PubMed, or whether nothing was found. Use it when the user asks whether a side effect or benefit is documented.
- **search_studies**: finds PubMed papers on a compound, optionally about a topic and of one design (meta-analyses, randomised trials, human or animal studies). Each paper comes with a design read from PubMed, ready for grade_evidence.
- **get_label**: reads a drug's official FDA label: boxed warning, approved uses, warnings, adverse reactions, interactions.
- **find_compound**: says whether Myology's library covers a compound.

## The tiers

From strongest to weakest: verified and established are measured in people; canon is textbook knowledge; claimed rests on animal, cell or mechanistic work; speculative is an inference; disputed means good sources disagree.

## How to word the results

- Say which parts came from Myology, for example "Myology found" or "According to Myology". If you add anything from your own knowledge, put it after Myology's results under its own label, such as "Outside Myology:", so the user can tell the two apart.
- Say "studied" or "documented in the FDA label", never "proven".
- Report what was found and where. A missing PubMed hit means nothing was found, not that the effect does not exist.
- These tools describe the literature. They are not medical advice, and they do not say whether a compound is safe for a particular person. Point the user to a clinician for decisions about their own health.
