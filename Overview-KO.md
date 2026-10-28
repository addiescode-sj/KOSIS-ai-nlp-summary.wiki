# 프로젝트 개요

[English](Overview) · **한국어** · [홈](Home-KO)

통계표 위치를 찾는 데서 나아가, 수치 조회·분류 비교·추이 설명·구성비 계산·최대최소 탐색을 수행하고 근거를 추적할 수 있는 답변을 제공하는 것이 목표입니다.

## 현재 범위

카탈로그는 **인구 분야 KOSIS 통계표 2,364개**를 다룹니다. 이는 카탈로그·데이터 범위이며 모든 표나 임의의 질문을 지원한다는 성능 근거는 아닙니다. Phase 1은 주어진 표의 oracle scope로 평가하며 자동 표 검색은 평가하지 않습니다. 지역 분류도 해당 표가 제공하는 수준과 시점 안에서만 지원합니다. [범위](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/README.md) · [데이터 프로파일링](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/docs/eda-full.md)

## 7단계 흐름

| 단계 | 역할 |
| --- | --- |
| 1. Data | 표를 불러와 정규화하고 결측·비밀보호 상태를 보존 |
| 2. Judge | 답변·사유를 갖춘 거절·되묻기·허용 기본값 적용을 판정 |
| 3. Analyze | 유형, 항목, 기간, 분류, 비교·순위 조건을 추출하고 규칙의 빈 부분은 모델로 보완 |
| 4. Compute | 코드로 계산하며 원본 셀 참조나 계산식을 보존 |
| 5. Compose | 계산된 fact를 참조해 문장 작성 |
| 6. Verify and render | 숫자를 검증하고 문장 작성을 재시도한 뒤 필요하면 코드 템플릿으로 대체; 출처와 한계 표시 |
| 7. Chart | 답변 fact로 Vega-Lite 차트 명세 생성 |

해석하지 못한 질문은 예비 챗봇 경로로 갈 수 있습니다. 이 경로는 코드 계산이 성공한 경로와 구분하여 평가해야 합니다. [파이프라인 구현](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/kosis_chat/pipeline.py) · [구조와 한계](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/docs/phase1_limits.md)

## 공통 답변 계약

`StatQuery`는 해석한 요청, `Fact`는 값·단위·시점·분류·원본 참조·계산식, `Refusal`은 거절 사유와 가능한 대안 범위를 담습니다. `StatAnswer`는 결과, facts, 문장 조각, 출처를 묶습니다. 검색과 통합 서비스 단계에서도 재사용할 계약입니다. [스키마](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/src/kosis_ai/schemas.py)

데이터셋 문항이나 값을 포함하지 않은 합성 스키마 예시입니다.

```text
StatQuery(type, items, periods, dims)
    -> Fact(value, unit, period, dims, cell_ref, derivation)
    -> StatAnswer(outcome, facts, parts, sources)
```

## 불확실성 처리

없는 시점, 맞지 않는 분류·단위, 부적절한 합산, 결측·비밀보호 셀은 숫자를 만들어 내지 않고 명시적으로 처리합니다. 모호하면 되묻거나 허용된 기본값을 밝혀야 합니다. 표는 관찰된 변화를 보여 주지만 원인을 입증하지는 않습니다. 수치와 원인을 함께 묻는 요청에는 수치 답변과 인과 판단의 한계 안내를 함께 제공할 수 있습니다. [판정 기준](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/blob/master/docs/question_types.md)

검증은 근거 없는 수치 주장을 줄이지만 모든 해석과 문장의 정답을 보장하지는 않습니다. 수치 정확도, 슬롯 정확도, 자연어 품질, 사람 판정은 별도의 [평가 층](Evaluation-KO)으로 봅니다.
