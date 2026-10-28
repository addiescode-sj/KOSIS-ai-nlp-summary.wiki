# Changelog

**English** · [한국어](Changelog-KO) · [Home](Home)

Dates below describe recorded implementation or evaluation work, not a claim of complete Phase 1 acceptance. Open follow-ups are listed in the [roadmap](Roadmap).

| Date | Delivered change | Evidence |
| --- | --- | --- |
| 2026-10-23 | Extended the base golden set with edge cases: 40 → 62; added source-backed expectations and evaluation self-checks | [T1-19 result](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-19.md) |
| 2026-10-26 | Added 28 complex cases: 62 → 90; retained complex operations as a separate improvement benchmark | [T1-25](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-25.md) |
| 2026-10-26 | Added a regression gate and slot-field accuracy breakdown | [T1-24](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-24.md), [T1-23](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-23.md) |
| 2026-10-26 | Added an evaluation-only raw pipeline mode for comparing model behavior with the structured pipeline | [Raw mode implementation](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/eval/run_eval.py) |
| 2026-10-27 | Added natural-language quality checks and an optional LLM judge | [T1-26](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-26.md) |
| 2026-10-27 | Added blind quality-review fields and human–judge agreement tooling; actual fixed-set human review remains pending | [T1-21 result](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-21.md) |
| 2026-10-27 | Corrected formatting and selected refusal/clarification rules; documented unresolved data-structure and complex-operation cases | [T1-14 result](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-14.md), [measured conditions](Evaluation#measured-results) |
| 2026-10-27 | Added per-stage spans for analysis, computation, composition, verification and fallback diagnosis | [T1-22](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-22.md) |
| 2026-10-27 | Documented Phase 1 limitations and evidence-backed follow-ups | [T1-15](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-15.md), [limitations](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/docs/phase1_limits.md) |

The 2026-10-27 work is recorded in merged changes [#12](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/pull/12), [#13](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/pull/13), [#14](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/pull/14), [#15](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/pull/15), and [#16](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/pull/16). Documentation snapshot: 2026-10-28.
