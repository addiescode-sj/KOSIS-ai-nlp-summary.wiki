# 변경 이력

[English](Changelog) · **한국어** · [홈](Home-KO)

날짜는 기록된 구현·평가 작업 기준이며 Phase 1 전체 완료를 뜻하지 않습니다. 미완료 후속 작업은 [로드맵](Roadmap-KO)에 정리했습니다.

| 날짜 | 반영한 변경 | 근거 |
| --- | --- | --- |
| 2026-10-23 | 기본 골든셋에 엣지 문항을 추가하여 40 → 62로 확장; 원본 근거와 평가 자체 점검 추가 | [T1-19 결과](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-19.md) |
| 2026-10-26 | 복합 28문항을 추가하여 62 → 90으로 확장; 복합 연산을 별도 고도화 기준선으로 유지 | [T1-25](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-25.md) |
| 2026-10-26 | 회귀 게이트와 슬롯 필드 정확도 집계 추가 | [T1-24](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-24.md), [T1-23](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-23.md) |
| 2026-10-26 | 모델 동작과 구조화된 파이프라인을 비교하기 위한 평가 전용 raw 모드 추가 | [Raw 모드 구현](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/eval/run_eval.py) |
| 2026-10-27 | 자연어 품질 검사와 선택적 LLM judge 추가 | [T1-26](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-26.md) |
| 2026-10-27 | 블라인드 품질 판정 필드와 사람–judge 일치도 도구 추가; 고정셋의 실제 사람 판정은 대기 | [T1-21 결과](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-21.md) |
| 2026-10-27 | 표기와 일부 거절·되묻기 규칙 수정; 표 구조·복합 연산의 잔여 한계 기록 | [T1-14 결과](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-14.md), [측정 조건](Evaluation-KO#측정-결과) |
| 2026-10-27 | 해석·계산·문장 작성·검증·fallback 진단용 단계별 span 추가 | [T1-22](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-22.md) |
| 2026-10-27 | 근거 기반 Phase 1 한계와 후속 작업 문서화 | [T1-15](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-15.md), [한계](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/docs/phase1_limits.md) |

2026-10-27 작업은 병합된 변경 [#12](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/pull/12), [#13](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/pull/13), [#14](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/pull/14), [#15](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/pull/15), [#16](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/pull/16)에 기록되어 있습니다. 문서 기준일은 2026-10-28입니다.
