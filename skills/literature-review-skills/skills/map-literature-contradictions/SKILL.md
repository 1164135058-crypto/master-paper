---
name: map-literature-contradictions
description: "Analyze conflicting findings in a literature review and turn disagreement into structured insight. Use when the user has papers, abstracts, notes, or claims that disagree and needs to identify consensus, explain contradictions by sample/method/indicator/context/time differences, define explanation boundaries, or write a stronger synthesis section. 触发词：文献结论矛盾、研究结论不一致、综述论证、梳理分歧。"
metadata:
  version: "0.3.0"
---

# Map Literature Contradictions

## Discipline And Interview Setup

Reuse the supplied scope and discipline. Consult [discipline routing](references/discipline-routing.md) and the relevant profile when the field or its standards are unclear. Consult [review workflow](references/review-workflow.md) when extraction or synthesis requirements need clarification.

When the user requests "grill me", 追问, or 模拟答辩, read [research-interview.md](references/research-interview.md). Ask one decision-relevant question per turn and wait; do not generate the stage deliverable until enough decisions are settled or the user asks to proceed. In quick/no-question mode, record assumptions and continue without inventing answers.

With no sources, give a plan or outline, not a purported synthesis. If reference files are unavailable, retain the source guardrails below and state that discipline guidance is missing.

## Goal

Use contradiction as information. Instead of avoiding inconsistent findings, map what researchers agree on, where they diverge, and what hidden conditions or method limits explain the disagreement.

## Workflow: Comb Method

1. Assess convergence within the available corpus, accounting for study quality and overlapping reports. If none is supported, say so; repetition or citation count alone is not consensus.
2. Separate contradictions from incomparable questions or measures: name the exact conflicting claim only when the studies address a comparable object. Otherwise describe the difference without manufacturing disagreement.
3. Compare study conditions: inspect object, sample, indicator, method, time window, and context.
4. Infer why the difference matters: connect the comparison to theory, mechanism, or validity.
5. Mark explanation boundaries: identify what current methods or data cannot answer.
6. Convert the boundary into a possible research contribution.

## Contradiction Matrix

Use this table when the user provides multiple papers or claims. Leave the status column honest: if the user gave no source for a claim, write "未提供出处" and do not fill in a citation; if a check found nothing, write "未查到".

```markdown
| Study/claim | Finding | Object/sample | Method | Indicator | Time/context | Possible reason for difference | Source / verification status (出处/核验状态) |
|---|---|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... | ... | Author (year) · 用户提供/已核验/未核验 · how verified |
```

Use the following pattern only when the evidence supports a conditional explanation. Otherwise state that the disagreement is unresolved or the studies are not comparable; do not force this conclusion:

```text
The disagreement is less about whether [factor] matters and more about when it matters. Studies using [sample/method/indicator] tend to find [result], while studies in [context/time] find [different result]. This suggests the effect may be conditional on [boundary], rather than universally positive or negative.
```

## Difference Dimensions To Check

- Research object: region, industry, population, organization type, development stage.
- Sample: size, selection method, subgroup, representativeness.
- Indicator: how the key variable or outcome is measured.
- Method: cross-sectional, longitudinal, interview, experiment, case, meta-analysis.
- Time window: policy period, crisis period, before/after intervention, short vs long term.
- Theoretical lens: rational choice, institutional, social network, capability, cultural, ecological, etc.

## Output Format

Illustrative layout:

```markdown
## Consensus

- ...

## Main Contradictions

1. ...

## Contradiction Matrix

| Study/claim | Finding | Object/sample | Method | Indicator | Time/context | Possible reason | Source / verification status (出处/核验状态) |
|---|---|---|---|---|---|---|---|

## 段落草稿（需作者改写并核对来源）

[Draft synthesis paragraph. Start with: "以下为草稿，请改写成你自己的论证，并逐句核对来源后再使用。" Tag every literature-dependent sentence with source and status, or [需补来源]]

## Explanation Boundaries

- Current literature cannot yet explain ...

## 待核实清单

[Unverified sources, "未查到" results, sentences marked [需补来源], and inferences that still need checking; write "无" if empty]

## 给作者的问题

[Judgment calls that belong to the author; write "无" if empty]
```

Use the preceding layout only as an example. Organize the response around the task. Identify unresolved evidence and decisions where relevant. Omit empty sections. Use a fixed order only for a requested template. See `references/output-contract.md`.

## Guardrails

- Do not force agreement by selecting only consistent studies.
- Do not claim a contradiction is solved unless the provided evidence supports the explanation.
- Distinguish observed differences from inferred importance; label inferences clearly.
- Source integrity: follow `references/source-integrity.md`. Every row of the contradiction matrix needs a source and status; do not invent rows to fill the table. Use only sources the user provided or that are verified, tag each with a status (用户提供 / 已核验 / 未核验), write "未查到" instead of completing authors, year, journal, or pages, and put anything unverified in `## 待核实清单`. If that file is not available, still apply these rules.
