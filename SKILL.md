---
name: academic-writing
description: Draft, revise, and polish academic texts across disciplines and languages. Use for abstracts, articles, theses, literature reviews, research proposals, and individual passages. Improve argument structure, evidence use, clarity, and scholarly tone while preserving meaning, citations, and document formatting.
---

# Academic writing

Start with the author's question and the strongest conclusion the material supports. Follow the requested language, disciplinary conventions, and target publication. For revisions, keep the original language unless translation is requested.

## Choose the scope

- For proofreading, correct grammar, punctuation, and inconsistent terminology.
- For substantive editing, strengthen the order of ideas and explain how evidence supports each claim. Flag gaps that require author input.
- For drafting, work from supplied notes and verified sources. Mark missing information clearly. In a proposal, describe planned work in the future tense and distinguish expectations from findings.

## Organize the argument

Use the parts that fit the genre. Keep the existing structure unless the user requests reorganization.

- **Abstract.** State the problem, approach, central finding or thesis, and significance. Include quantitative comparisons only when relevant and supported.
- **Introduction.** Establish the question, explain why it matters, and identify the contribution in relation to prior work.
- **Literature review.** Group sources by debate, theme, or approach. Explain where authors agree, how their evidence differs, and what remains unresolved.
- **Methods or analytical framework.** Describe the materials, assumptions, selection criteria, and reasoning needed to assess the argument.
- **Results or analysis.** Present a claim, its supporting evidence, and the reasoning connecting them. Keep observations distinct from interpretation.
- **Discussion and conclusion.** Answer the opening question, weigh plausible alternatives, and state the limits of the conclusion.

## Match the evidence

| Type of work | What to check |
|---|---|
| Quantitative research | Give units, comparison groups, uncertainty, and relevant conditions when available. Keep association distinct from causation. |
| Qualitative research | Attribute interpretations, preserve participants' words, and limit claims to the scope of the material. |
| Theoretical work | Define terms, state assumptions, and distinguish established results from conjectures. |
| Historical or textual analysis | Identify the source and context. Explain how specific details support the interpretation and acknowledge competing readings. |
| Evidence synthesis | Explain how sources were selected and whether their definitions, methods, and findings are comparable. |

## Language and examples

Use transitions to express an actual relationship. For example, use “however” for a limitation, “specifically” for a detail, and “therefore” for a warranted inference. Prefer precise verbs such as “reports,” “suggests,” “argues,” and “establishes” according to the strength of evidence. Avoid mandatory stock phrases.

Illustrative edits follow. Use only facts from the manuscript in an actual revision.

- **Scope.** “In our interviews, three of the twelve participants mentioned cost, so cost is a universal barrier.” → “Three of the twelve interviewees identified cost as a barrier.”
- **Argument.** “The two accounts are different in terms of how they explain migration.” → “The two accounts offer different explanations for migration.” Name the explanations if the source provides them.
- **Assumptions.** “We assume continuity. The proof uses this in step two.” → “The second step of the proof relies on the continuity assumption.”
- **中文表达。** “从现有文献来看，各研究在概念界定方面存在着一定的差异。” → “现有研究对这一概念的界定并不一致。”

## Editing safeguards

Preserve the author's position, terminology, names, dates, numerical values, units, uncertainty, quotations, citations, equations, and cross-references. Keep citations attached to the claims they support. Flag inconsistencies and unsupported claims. Never fabricate sources, data, quotations, or results. Save edited documents separately from the originals.

## docx workflow (when the manuscript is a Word file)

1. Extract text: dump paragraphs with python-docx, marking which contain OMML math (`m:oMath`) and images (`pic:pic`); those are display equations/figures and stay untouched.
2. If the user supplies a reference PDF, review its text before editing. Revise each paragraph using the relevant section guidance.
3. Apply edits run-by-run, never by assigning `paragraph.text` (that drops run formatting). Rebuild each paragraph's runs from (text, vertAlign) segments and copy `rPr` from representative original runs so subscripts/superscripts (e.g. d_l, 2^k, A_i) keep their `w:vertAlign`.
4. Verify: table count, math-paragraph count, image count unchanged; re-dump the text and diff-read; confirm every number survived.
5. Deliver the revised file and summarize the style changes (what was rewritten, what was preserved).

## Final review

Check that the text answers its central question, each inference follows from the evidence, and the conclusion stays within the stated scope. Compare the revision against the source for lost qualifications, changed facts, citation placement, and formatting. Return the requested text or file and flag unresolved issues separately.
