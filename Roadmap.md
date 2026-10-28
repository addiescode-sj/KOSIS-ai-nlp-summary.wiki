# Roadmap and limitations

**English** · [한국어](Roadmap-KO) · [Home](Home)

Status as of **2026-10-28**, grounded in the [task roadmap](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/TASK.md) and [Phase 1 limits](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/docs/phase1_limits.md). Delivered tooling does not imply that its evaluation campaign is finished.

## Delivered and in progress

**Delivered:** the supplied-table pipeline, source-backed fact contract, automatic grading, complex-case benchmark, regression-gate code, slot metrics, quality-judge tooling, blind-review tooling, stage spans, and selected formatting/decision fixes. See the [changelog](Changelog).

**In progress:** T1-21 has review and agreement tools, but the required fixed-set human adjudication is not done. T1-15 has the limitations document, but its final result slots depend on unfinished evaluation work.

## Next work, in priority order

| Priority | Status | Work and acceptance target |
| --- | --- | --- |
| 1 | Open: T1-20 | Freeze B0 versus C on the same 62 cases, HCX-DASH-002 and scope; preserve run manifests, then accept the regression baseline |
| 2 | In progress: T1-21 | Complete blind human verdicts and 0–2 quality scores; report coverage, disagreements and human–judge agreement |
| 3 | Open: T1-13 | Fix false unsupported-number alarms from classification labels while preserving detection of real injected numerical errors; rerun under fixed conditions |
| 4 | Proposed follow-up | Improve private-set quality through independent source/derivation review and reviewer agreement; keep questions and keys private |
| 5 | Proposed follow-up | Expand period parsing and complex operations: multi-period averages, totals, period comparison and monthly aggregation; report the complex subset separately |
| 6 | Proposed follow-up | Improve templates and answer completeness, including intermediate trend points and extrema; rerun HCX quality checks after the formatting fixes |
| 7 | Open measurement | Run HCX stage-level latency, token and verification-failure measurements; confirm quality after T1-14 and compare only matched conditions |
| 8 | Later phase | RAG table retrieval and metadata filters; integrate table selection, summary and chart tools with dialogue state |

These are priorities, not newly committed delivery dates. [Evaluation task status](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/TASK.md) · [Improvement and Phase 2 handoff](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/docs/phase1_limits.md)

## Current limitations

- **Question interpretation:** difficult period expressions and compound operations remain weak. A mock fallback failure is not an HCX model measurement.
- **Table semantics:** reused region names, table-specific total rows and classification changes require richer metadata and disambiguation.
- **Answer completeness:** trend summaries can omit intermediate points or extrema even when endpoints are correct.
- **Grading and quality:** label digits can trigger numeric false positives; an LLM judge can miss subtle expression problems and has not replaced human review.
- **Scope:** oracle-scope evaluation supplies the table. It does not establish end-to-end retrieval or integrated multi-turn service performance.

No fixed B0-versus-C superiority claim is final until T1-20 and T1-21 are complete. The [evaluation page](Evaluation) distinguishes mock runs, oracle self-checks, historical provisional readings and live-model evidence.
