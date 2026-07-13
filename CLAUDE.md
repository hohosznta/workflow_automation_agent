# Workflow Automation Agent Kit

자동화 요구사항(txt/csv) → 검증된 자동화 워크플로우 설계서를 만드는 Claude Code 멀티에이전트 킷.

## 사용법
```
/automate <요구사항파일경로>
```

## 파이프라인
1. **requirement-analyzer** — 요구사항 파일을 구조화 분석 (`analysis.md`)
   - **case-finder** — 옵시디언 `case_study/`에서 전에 해결한 비슷한 케이스 조사 (`precedents.md`)
2. **workflow-builder** — 워크플로우 생성, 이후 라운드엔 조건 반영 수정 (`workflow.md`)
3. **edge-case-generator** — 실제 도메인 데이터의 변형·별종 입력 발굴, 가능하면 실물 조사 (`edge_cases.md`)
4. **condition-organizer** — 엣지 케이스를 판별 가능한 감지 조건 + 처리 규칙으로 정리 (`conditions.md`)
5. **workflow-validator** — 모든 엣지 케이스를 실행/추적으로 전수 검증, PASS/FAIL (`validation.md`)

2→3→4→2→5를 PASS까지 반복 (최대 3라운드). 산출물은 `runs/<이름>/`에 쌓이고 최종본은 `FINAL.md`.

## 원칙
- 에이전트 간 핸드오프는 전부 파일로 — 대화 컨텍스트에 의존하지 않는다.
- 엣지 케이스는 상상보다 실물(실제 URL/샘플 데이터) 조사가 우선.
- 검증은 전수: 케이스 하나라도 건너뛰면 무효. 애매하면 FAIL.
- 산출물 수정은 담당 에이전트를 통해서만.
