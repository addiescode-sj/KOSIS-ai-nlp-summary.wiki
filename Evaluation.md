# Evaluation and golden set

**English** · [한국어](Evaluation-KO) · [Home](Home)

The golden set is an **evaluation contract**: what a question requires, which facts support the answer, which defaults are permitted, and when refusal or clarification is correct. It is not a public question bank.

## From base cases to failure coverage

| Set | Cases | Purpose |
| --- | --- | --- |
| Base | 40 | Fundamental analysis types and answerability rules |
| Edge | +22 → 62 | Data traps such as reused labels, missing symbols, units, and aggregation constraints |
| Complex | +28 → 90 | Multiple periods, difficult period expressions, and compound operations |

The base/edge expansion is documented in [T1-19](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-19.md); complex cases in [T1-25](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-25.md). The 62-case base-plus-edge set remains the intended fixed comparison baseline; the 28 complex cases also serve as a separate improvement benchmark.

Keep two axes distinct:

- **Response kind:** `answerable`, `not_answerable`, `clarify`, `default_allowed`.
- **Analysis type:** `value`, `trend`, `compare`, `share`, `extreme` (or no applicable type).

A refusal can still have an analysis type. Do not add these two breakdowns together. The 90-case contract contains 62 answerable, 20 refusal, 3 clarification, and 5 permitted-default cases; the numerical-accuracy population is therefore 67. [Aggregate oracle report](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/eval/reports/20261026-115038-T1-25-oracle-all/report.md)

## What automatic grading checks

The validator checks schema constraints and reconciles expected facts with source cells or derivations. The rule grader compares required values, units, periods, dimensions and provenance, allowed refusal reasons, and unsupported numeric claims. `PASS`, `PARTIAL`, and `FAIL` are rule-based verdicts: critical errors force FAIL; missing auxiliary details or sources can produce PARTIAL; no detected errors produces PASS. [Golden schema](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/eval/golden.py) · [Grader](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/eval/grade.py) · [Verdict rules](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/eval/scorer.py)

Slot accuracy measures interpretation fields separately from final numerical accuracy. The optional LLM judge scores natural-language quality on a 0–2 rubric; it does not replace the numerical grader. Blind human review can confirm verdicts and assess quality, then measure agreement with the judge. Review tooling is implemented; the fixed 62-case human review is still pending. [Slot evaluation](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-23.md) · [Quality judge](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-26.md) · [Human review](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-21.md)

The evaluation flow is `run_eval → grade_run → view_run → regress`. The regression gate rejects mismatched evaluation conditions and detects correct-to-incorrect transitions. Its code is delivered; accepting the fixed baseline still depends on T1-20. [Regression plan and results](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-24.md)

## Measured results

**2026-10-27, C pipeline, deterministic mock backend, 90 cases, supplied-table/oracle scope, automatic rule grading, before/after T1-14.** The mock uses template text; these results do not measure live HCX quality, latency, or token use. Automatic outcomes are not a completed blind human review.

| Metric | Before | After | Population |
| --- | --- | --- | --- |
| Numerical accuracy | 32/67 | 32/67 | Answerable + permitted-default cases |
| Correct refusal with allowed reason | 18/20 | 20/20 | Refusal cases |
| Clarification PASS | 2/3 | 3/3 | Clarification cases |
| Formatting-error cases | 17/90 | 0/90 | Code-based format check across all cases |

Source: [T1-14 result and run identifiers](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-14.md) and [Phase 1 metric conditions](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/docs/phase1_limits.md). The after-run report also records **17/90 run failures**, associated with the mock fallback path. This is a distinct error category, not 17 additional cases to add to other errors. The item-level report is withheld; the source audit retains its provenance.

**2026-10-26, oracle answers, 90 cases, automatic grader self-check:** **90/90 PASS**. Expected answers are supplied directly to test the data/grader contract. This does **not** mean a model answered all questions correctly. The report also flags cases requiring human confirmation. [Public oracle report](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/eval/reports/20261026-115038-T1-25-oracle-all/report.md)

## Historical observations and unresolved comparisons

The supplied historical presentation reported base-set **18/40 → 36/40** as provisional human readings; matching run/review conditions have not been established, so these figures are retained only as unverified historical context. Separately, HCX-DASH-002, oracle scope, 62-case extension on 2026-10-23 yielded an author-only provisional reading of **7/22** for the new edge subset, before confirmed human adjudication. They are not a verified same-condition causal improvement or a finalized raw-versus-pipeline score. [Historical handoff caveat](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/docs/current-state.md) · [Edge-run conditions](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-19.md) · [Open comparison](Roadmap)

The comparison screenshot on [Home](Home) shows historical raw HCX-007/raw-v2 versus pipeline HCX-DASH-002/compose-v1 runs over 90 cases in oracle scope. The models and prompts differ. The waterfall screenshot comes from a different mock report. Neither interaction reruns the model. No confirmed fixed 62-case B0-versus-C conclusion is published here; T1-20 and T1-21 remain open.

## Privacy and interpretation

Golden questions, answer keys and cell values remain private. Only aggregate counts, schema names and redacted interface views appear here. An oracle self-check tests evaluation machinery; a mock run tests deterministic paths; a live-model run tests model behavior under its recorded conditions. Compare results only when dataset, backend/model, scope, prompt/pipeline version, and grading/review conditions match.
