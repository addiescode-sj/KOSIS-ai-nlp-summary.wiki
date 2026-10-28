# 평가와 골든셋

[English](Evaluation) · **한국어** · [홈](Home-KO)

골든셋은 질문의 요구 사항, 답변 근거, 허용 기본값, 올바른 거절·되묻기 조건을 정하는 **평가 계약**입니다. 공개 문제 은행이 아닙니다.

## 기본 문항에서 실패 범위 확장으로

| 구성 | 문항 수 | 목적 |
| --- | --- | --- |
| 기본 | 40 | 기본 분석 유형과 답변 가능성 규칙 |
| 엣지 | +22 → 62 | 라벨 재사용, 결측 기호, 단위, 합산 제약 등 데이터 함정 |
| 복합 | +28 → 90 | 여러 시점, 어려운 기간 표현, 복합 연산 |

기본·엣지 확장은 [T1-19](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-19.md), 복합 문항은 [T1-25](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-25.md)에 기록되어 있습니다. 기본+엣지 62문항은 고정 비교 기준선으로 사용할 예정이며, 복합 28문항은 별도 고도화 기준선으로도 사용합니다.

두 축을 구분합니다.

- **응답 종류:** `answerable`, `not_answerable`, `clarify`, `default_allowed`.
- **분석 유형:** `value`, `trend`, `compare`, `share`, `extreme` 또는 해당 유형 없음.

거절 문항에도 분석 유형이 있을 수 있습니다. 두 축의 집계를 합산하면 안 됩니다. 90문항은 답변 가능 62, 거절 20, 되묻기 3, 허용 기본값 5로 구성하므로 수치 정확도의 대상은 67문항입니다. [집계 oracle 리포트](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/eval/reports/20261026-115038-T1-25-oracle-all/report.md)

## 자동 채점의 검사 범위

검증기는 스키마 제약을 확인하고 기대 fact를 원본 셀·계산식과 대조합니다. 규칙 채점기는 필수 값, 단위, 시점, 분류, 근거 참조, 허용 거절 사유, 근거 없는 숫자 주장을 검사합니다. `PASS`, `PARTIAL`, `FAIL`은 규칙 판정입니다. 치명적 오류는 FAIL, 보조 설명·출처 누락은 PARTIAL이 될 수 있으며, 검출된 오류가 없으면 PASS입니다. [골든 스키마](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/eval/golden.py) · [채점기](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/eval/grade.py) · [판정 규칙](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/eval/scorer.py)

슬롯 정확도는 최종 수치 정확도와 별도로 해석 필드를 측정합니다. 선택적 LLM judge는 자연어 품질을 0–2점으로 평가하며 수치 채점기를 대체하지 않습니다. 블라인드 사람 판정으로 정오와 품질을 확인한 뒤 judge와의 일치도를 측정할 수 있습니다. 판정 도구는 구현했지만 고정 62문항의 사람 판정은 대기 중입니다. [슬롯 평가](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-23.md) · [품질 judge](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-26.md) · [사람 판정](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-21.md)

평가 흐름은 `run_eval → grade_run → view_run → regress`입니다. 회귀 게이트는 평가 조건이 다르면 비교를 거부하고 정답→오답 전환을 검출합니다. 코드는 완료되었으나 고정 기준선 승인은 T1-20에 의존합니다. [회귀 계획과 결과](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-24.md)

## 측정 결과

**2026-10-27, C 파이프라인, 결정적 mock 백엔드, 90문항, 주어진 표/oracle scope, 규칙 자동 채점, T1-14 수정 전·후**입니다. mock은 템플릿 문장을 사용하므로 실제 HCX의 문장 품질·지연·토큰 사용량을 측정하지 않습니다. 자동 결과는 완료된 블라인드 사람 판정과 다릅니다.

| 지표 | 수정 전 | 수정 후 | 대상 |
| --- | --- | --- | --- |
| 수치 정확도 | 32/67 | 32/67 | 답변 가능 + 허용 기본값 문항 |
| 허용 사유로 올바르게 거절 | 18/20 | 20/20 | 거절 문항 |
| 되묻기 PASS | 2/3 | 3/3 | 되묻기 문항 |
| 표기 오류 문항 | 17/90 | 0/90 | 전체 문항의 코드 표기 검사 |

출처는 [T1-14 결과와 실행 식별자](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-14.md), [Phase 1 지표 조건](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/docs/phase1_limits.md)입니다. 수정 후 실행 리포트에는 mock 예비 챗봇 경로와 관련된 **실행 실패 17/90**도 기록되어 있습니다. 다른 오류와 별개인 범주이며, 다른 오류 수에 17문항을 추가 합산하는 의미는 아닙니다. 문항별 리포트는 공개하지 않으며 출처 감사에 근거를 보존합니다.

**2026-10-26, oracle 답변, 90문항, 자동 채점기 자체 점검: 90/90 PASS**입니다. 기대 답변을 직접 넣어 데이터·채점 계약을 검증한 결과이며 모델이 모든 질문에 정답을 냈다는 뜻이 아닙니다. 리포트에는 사람 확인이 필요한 사례도 표시됩니다. [공개 oracle 리포트](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/eval/reports/20261026-115038-T1-25-oracle-all/report.md)

## 과거 관찰과 미확정 비교

제공된 과거 발표자료는 기본셋 **18/40 → 36/40**을 사람 잠정 판독으로 제시했습니다. 대응 실행·리뷰 조건이 확인되지 않아 미검증 과거 맥락으로만 보존합니다. 별도로 2026-10-23 HCX-DASH-002, oracle scope의 62문항 확장 실행에서 신규 엣지 부분집합 **7/22**는 사람 판정 확정 전 작성자 1인의 잠정 판독입니다. 동일 조건의 인과적 개선이나 확정된 raw 대 파이프라인 점수로 해석할 수 없습니다. [과거 인계의 주의점](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/docs/current-state.md) · [엣지 실행 조건](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/plans/T1-19.md) · [미완료 비교](Roadmap-KO)

[홈](Home-KO)의 비교 화면은 oracle scope의 90문항 raw HCX-007/raw-v2와 파이프라인 HCX-DASH-002/compose-v1 실행을 보여 줍니다. 모델과 프롬프트가 다릅니다. 워터폴은 다른 mock 리포트입니다. 화면 조작은 모델을 재실행하지 않습니다. 고정 62문항 B0 대 C의 확정 결론은 공개하지 않으며 T1-20·T1-21은 미완료입니다.

## 비공개 원칙과 해석

골든 질문, 정답 키, 셀 값은 비공개입니다. 집계 수치, 스키마 이름, 비공개 내용을 제거한 화면만 공개합니다. oracle 자체 점검은 평가 장치를, mock은 결정적 경로를, 실제 모델 실행은 기록된 조건에서의 모델 동작을 검사합니다. 데이터셋, 백엔드·모델, scope, 프롬프트·파이프라인 버전, 채점·사람 판정 조건이 같을 때만 결과를 비교해야 합니다.
