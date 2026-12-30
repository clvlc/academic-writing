---
name: yolov10-academic-style
description: Revise or draft computer-vision and deep-learning paper prose in the language style of the YOLOv10 NeurIPS paper. Provides section-level templates for the abstract, introduction, related work, method, experiments and conclusion, connective and contribution phrasing, result-sentence patterns, concrete before/after rewrites, and a run-preserving docx editing workflow that keeps equations, tables, figures, citations, numbers and sub/superscript formatting intact. Load when asked to polish, rewrite, or align a manuscript with YOLOv10's academic writing style.
---

# YOLOv10-style academic writing

Distilled from *YOLOv10: Real-Time End-to-End Object Detection* (arXiv:2405.14458, NeurIPS 2024) and applied to a complete manuscript revision. Suited to CV/ML systems papers: detectors, quantizers, accelerators, and other experimental deep-learning papers.

## When to use

Load when the user asks to revise, polish, or draft a paper/manuscript "in YOLOv10 style" or "参考 YOLOv10 的语言风格", or asks for academic language polishing of a CV/ML paper.

## The fingerprint: voice and vocabulary

The style reads as confident, tightly scaffolded systems prose. Every paragraph announces its role and every section ends on a strong result statement.

**Connectives and their roles**

| Device | Role | YOLOv10 example |
|---|---|---|
| `Specifically,` | zoom into a mechanism or setup | "Specifically, we first leverage the pointwise convolution…" |
| `Notably,` / `Importantly,` | highlight a surprising or key fact | "Notably, YOLOv10-S / X achieves 1.8× and 1.3× faster…" |
| `Besides,` / `Moreover,` / `Furthermore,` | add a second problem or contribution | "Besides, the design of various components… lacks inspection…" |
| `However,` / `Nevertheless,` | state the gap or limitation | "However, the reliance on NMS… hampers the end-to-end deployment…" |
| `By contrast,` / `In contrast,` / `Differently,` / `Different from these methods, we` | position against prior work | "Different from these methods, we consider an existing mapping…" |
| `To this end,` | bridge problem → solution | "To this end, we first present the consistent dual assignments…" |
| `As a result,` / `Consequently,` / `Therefore,` | state the consequence | "Consequently, the error is invisible to a comparison of integer codes." |
| `It can be observed that` | objective evidence claim | "It can be observed that deep stages… exhibit lower intrinsic rank." |
| `As shown in Fig./Tab. X,` | anchor a sentence to evidence | "As shown in Tab. 1, our YOLOv10 achieves…" |

**Contribution verbs:** present, propose, introduce, explore, advocate, present a novel / an effective / a holistic X.

**Result verbs:** achieves, brings, leads to, yields, well demonstrates / well showing / well demonstrating its effectiveness / superiority.

**Fixed idioms:** `dubbed X` (naming); `the state-of-the-art performance and efficiency`; `compared with other advanced detectors`; `we note that / we observe that`; `We hope that our work can inspire further studies and advancements in the field.`

**Citations:** dense inline brackets, e.g. `[3]`, `[19, 23, 48]`, `[2–4]`, placed at clause ends.

## Section templates

### Abstract (six moves)
1. Context: field/technology + what it does. ("…have emerged as… owing to their effective balance between A and B.")
2. Gap: `However, …` then `Besides, …` (two deficiencies if available).
3. Goal: `In this work, we aim to …`
4. Contributions: `To this end, we first present … Moreover, we introduce …`
5. Results: `Extensive experiments on X show that …` with concrete numbers.
6. Example: `For example, …` with one quantified comparison.

### Introduction (five-paragraph arc)
1. Field importance + practical applications ("has become a focal point of research, which aims to…; it is widely adopted in…").
2. Platform/progress context + its remaining deficiency ("However, … still has deficiencies, resulting in…").
3. Each prior approach line with its limitation ("One line to tackle this… Nevertheless, … Another line is… However, …").
4. Contributions ("In this work, we aim to address these issues… To this end, we first… Secondly, we propose…").
5. Results + outlook ("Extensive experiments demonstrate that… As shown in Fig. 1, … We hope that our work can inspire…").

### Related work (one paragraph per topic)
`Substantial efforts have been directed towards <topic> [refs]. Specifically, X does … [a], and Y does … [b]. Moreover, Z does … [c]. Different from these methods, we …` — end each paragraph with the gap your method fills.

### Method
Open subsections with `Specifically, …`, define notation with `Consider … / Let …`, mark insights with `Notably, …` / `It can be observed that …`, and close derivations with the result they justify.

### Experiments
- Setup: `We evaluate X, Y and Z on … All settings use …`
- Results: `As shown in Tab. 1, … Notably, … By contrast, … well demonstrating its effectiveness.`
- Analyses: bullet paragraphs with a bold run-in label, e.g. `• Lightweight classification head. We analyze … As shown in Tab. 6, …`

### Conclusion (mirror of the abstract)
`In this paper, we target both <A> and <B>. For <A>, we present … For <B>, we introduce … These bring our <name>, a new … Extensive experiments show that … well demonstrating its superiority.`

## Example rewrites (from a completed revision)

**Contributions paragraph**
- Before: "We introduce a method that allocates precision and corrects scales under a common error budget…"
- After: "In this work, we aim to address these issues by allocating precision and correcting scales under a common error budget in input pixels. To this end, we first recover the geometric relationships… Moreover, we use the remaining budget to evaluate scale conversions…"

**Method paragraph**
- Before: "The coordinate decoder is a natural candidate. At each location on a feature map, the detector predicts…"
- After: "To this end, the coordinate decoder is a natural candidate. Specifically, at each location on a feature map, the detector predicts… Notably, an error of half a grid cell shifts…"

**Conclusion**
- Before: "The precision needed to localize an object can be inferred from how a decoder transforms its coordinates…"
- After: "In this paper, we show that the precision needed to localize an object can be inferred from how a decoder transforms its coordinates. For precision allocation, we present … For the calibrated graph, we introduce … These bring an approach that recovers 16.06 AP points for YOLO26s… Extensive experiments show that …, well demonstrating the effectiveness of our method."

## Editing constraints (do not violate)

- Preserve every technical fact: numbers, metrics, confidence intervals, citation tags, equation/figure/table references, model and method names.
- Do not invent new claims, citations, or results — style only. Rhetorical scaffolding ("Specifically", "Notably") is safe; new factual assertions are not.
- Keep the document structure (headings, equations, figures, tables, algorithms, captions, references) unless the user asks otherwise.
- Keep the original file; save the revision as a new file.

## docx workflow (when the manuscript is a Word file)

1. Extract text: dump paragraphs with python-docx, marking which contain OMML math (`m:oMath`) and images (`pic:pic`); those are display equations/figures and stay untouched.
2. Check the style-reference PDF's text (pypdf) before writing, and rewrite prose paragraph by paragraph against the templates above.
3. Apply edits run-by-run, never by assigning `paragraph.text` (that drops run formatting). Rebuild each paragraph's runs from (text, vertAlign) segments and copy `rPr` from representative original runs so subscripts/superscripts (e.g. d_l, 2^k, A_i) keep their `w:vertAlign`.
4. Verify: table count, math-paragraph count, image count unchanged; re-dump the text and diff-read; confirm every number survived.
5. Deliver the revised file and summarize the style changes (what was rewritten, what was preserved).

## Checklist before delivering

- Abstract follows the six moves and ends with a "For example" comparison.
- Intro has the five-paragraph arc and a "We hope that our work can inspire…" close.
- Related-work paragraphs end with "Different from these methods, we…".
- Results paragraphs open with "As shown in Tab./Fig. X" and contain "well demonstrating…".
- Conclusion mirrors the abstract with "In this paper, we target… For…, we present/propose/introduce… These bring… Extensive experiments show…".
- All numbers, citations, equations, tables and figures are byte-for-byte preserved.
