# Project overview

**English** · [한국어](Overview-KO) · [Home](Home)

The service aims to make official statistics usable beyond locating a table: retrieve a figure, compare categories, describe a trend, calculate a share, or find an extreme, then explain the result with traceable evidence.

## Scope today

The catalog covers **2,364 population-related KOSIS tables**. This is catalog/data coverage, not evidence that every table or arbitrary question is supported. Phase 1 evaluates a supplied table in oracle scope; it does not test automatic table retrieval. Geographic categories are supported only at the levels and periods available in that table. [Scope](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/README.md) · [Data profiling](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/docs/eda-full.md)

## Seven-stage flow

| Stage | Responsibility |
| --- | --- |
| 1. Data | Load and normalize a table; retain missing/suppressed value states |
| 2. Judge | Decide whether to answer, refuse with a reason, clarify, or apply an allowed default |
| 3. Analyze | Extract type, item, period, dimensions, and comparison/ranking conditions; use model filling when rules leave gaps |
| 4. Compute | Calculate with code and retain source-cell references or derivations |
| 5. Compose | Write from computed facts through fact references |
| 6. Verify and render | Check numeric claims; retry composition, then use a code template when needed; attach sources and caveats |
| 7. Chart | Produce a Vega-Lite chart specification from answer facts |

Unresolved analysis can enter a fallback chatbot path. That path must be evaluated separately from successful code computation. See the [pipeline implementation](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/kosis_chat/pipeline.py) and [architecture/limits](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/docs/phase1_limits.md).

## Shared answer contract

`StatQuery` represents the interpreted request. `Fact` holds a value together with unit, period, dimensions, source reference, and any derivation. `Refusal` carries a reason and supported alternative scope. `StatAnswer` combines the outcome, facts, text parts, and sources. These contracts are intended for reuse by retrieval and integrated-service phases. [Schemas](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/src/kosis_ai/schemas.py)

A synthetic schema sketch, with no dataset item or value:

```text
StatQuery(type, items, periods, dims)
    -> Fact(value, unit, period, dims, cell_ref, derivation)
    -> StatAnswer(outcome, facts, parts, sources)
```

## Handling uncertainty

Unavailable periods, incompatible classifications or units, invalid aggregation, and missing/suppressed cells trigger explicit handling rather than invented figures. Ambiguity should produce a clarification or a stated permitted default. A table can show observed change without establishing its cause. Mixed numerical/causal requests can receive numerical results plus a causal limitation note. [Decision rules](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/docs/question_types.md)

Verification reduces unsupported numeric claims; it does not establish that every interpretation or sentence is correct. Numeric accuracy, slot accuracy, natural-language quality, and human review remain separate [evaluation layers](Evaluation).
