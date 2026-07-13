---
name: automate
description: 요구사항 파일(txt/csv)을 받아 5-에이전트 파이프라인(요구분석 → 워크플로우 생성 ⇄ 엣지케이스 발굴 ⇄ 조건정리 → 검증)을 검증 PASS까지 돌려 자동화 워크플로우 설계서를 만든다. 사용법 - /automate <요구사항파일경로>
---

# /automate — 자동화 워크플로우 설계 파이프라인

요구사항 파일을 받아 아래 5개 서브에이전트를 오케스트레이션한다. 각 에이전트는 Agent 툴로 호출하고, 산출물은 전부 작업 디렉토리의 md 파일로 주고받는다.

## 준비
1. 인자로 받은 요구사항 파일이 존재하는지 확인. 없으면 사용자에게 경로를 물어라.
2. 작업 디렉토리 생성: `runs/<요구사항파일명-날짜>/` (예: `runs/product-image-0710/`)
3. 요구사항 파일을 작업 디렉토리에 복사해라 (`requirements.txt` 또는 `.csv`).

## 파이프라인 (순서 엄수)

### 1단계: 요구 분석
- `requirement-analyzer` 호출 → `analysis.md` 생성.
- 이어서 `case-finder` 호출 (analysis.md 경로와 출력 경로 `precedents.md`를 넘겨라) → 옵시디언 case_study에서 비슷한 선례 조사. 발견된 선례는 이후 workflow-builder 호출 시 참고 파일로 언급.
- **모호성이 3개 이상이면 여기서 멈추고** AskUserQuestion으로 사용자에게 확인받은 뒤, 답을 analysis.md의 가정 섹션에 반영하고 진행.

### 2단계: 설계 루프 (최대 3라운드)
각 라운드마다 순서대로:
1. `workflow-builder` 호출 → `workflow.md` 생성/갱신 (conditions.md, validation.md 있으면 반영)
2. `edge-case-generator` 호출 → `edge_cases.md`에 신규 케이스 추가
3. `condition-organizer` 호출 → `conditions.md` 갱신 (전 케이스 커버 or 명시적 제외)
4. `workflow-builder` **재호출** → conditions.md 반영해 workflow.md 갱신
5. `workflow-validator` 호출 → `validation.md` 생성, PASS/FAIL 판정

- **PASS면 루프 종료.**
- FAIL이면 다음 라운드로 (validation.md의 지적이 다음 라운드 입력이 된다).
- 3라운드 후에도 FAIL이면 중단하고, 남은 실패 케이스와 사유를 사용자에게 보고 (무한 루프 금지).

### 3단계: 마무리
- `runs/<이름>/FINAL.md` 작성: 최종 워크플로우 전문 + 조건 요약표 + 검증 결과 요약 + (실패로 끝났으면) 미해결 항목.
- 사용자에게 결과 요약 보고: 라운드 수, 최종 판정, 엣지 케이스 수 / 규칙 수, FINAL.md 경로.

## 규칙
- 에이전트 호출 시 프롬프트에 반드시 **작업 디렉토리 절대경로**와 현재 라운드 번호를 넘겨라.
- 순차 의존이므로 병렬 호출 금지 (edge-case-generator와 validator처럼 서로 독립인 경우도 이 파이프라인에선 순서 유지).
- 각 에이전트의 산출물 파일이 실제로 생성됐는지 확인하고 다음 단계로. 없으면 해당 에이전트 재호출 1회, 그래도 없으면 중단 보고.
- 중간에 산출물을 직접 고치지 마라 — 수정도 담당 에이전트를 통해서.
