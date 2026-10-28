# KOSIS AI Statistics Summary

**English** · [한국어](Home-KO)

Ask a question about a statistical table and receive a summary grounded in its cells, with sources and a suitable chart. This project develops a KOSIS statistics assistant in three stages: numerical summaries, table retrieval, then an integrated conversational service.

The current focus is **Phase 1: answering questions about a supplied table**. Code computes the figures; a language model writes from those facts; verification checks the answer before rendering. RAG table selection and integrated dialogue remain later-phase work.

## Explore the project

| Page | What you will find |
| --- | --- |
| [Project overview](Overview) | Scope, seven-stage pipeline, contracts, and safeguards |
| [Evaluation and golden set](Evaluation) | Dataset evolution, automatic grading, measured results, and caveats |
| [Changelog](Changelog) | Dated changes linked to repository evidence |
| [Roadmap and limitations](Roadmap) | Open evaluation work and prioritized improvements |

## Read the evidence carefully

The golden set contains **90 cases: 40 base + 22 edge + 28 complex**. A deterministic mock run on 2026-10-27 achieved numerical accuracy **32/67**, correct refusals **20/20**, and clarification PASS **3/3** in supplied-table/oracle scope. These are automatic checks of a mock pipeline, not confirmed live-model performance. [Conditions and sources](Evaluation#measured-results)

![Redacted overview of the historical HCX raw-versus-pipeline comparison report](images/compare-overview.png)

*Historical HCX comparison artifact: raw HCX-007/raw-v2 versus pipeline HCX-DASH-002/compose-v1, 90 cases, oracle scope. Models and prompts differ. The redacted screenshot demonstrates report navigation; it is not a new evaluation or a confirmed same-condition improvement.*

![Redacted expanded stage timeline from a separate mock pipeline report](images/span-waterfall.png)

*Separate mock waterfall artifact: stage spans help locate parsing and fallback failures. Its timings and token fields do not measure production HCX behavior.*

This Wiki publishes aggregate results and schema-level explanations. Private questions, answer keys, source cells, and item-level report content are excluded.

Documentation snapshot: **2026-10-28**. See the [repository research plan](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/README.md) and [Phase 1 limitations](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/docs/phase1_limits.md).
