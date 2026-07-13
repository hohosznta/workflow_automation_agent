# Workflow Automation Agent Kit

자동화 요구사항(txt/csv)을 받아 **검증된 자동화 워크플로우 설계서**를 만들어주는 Claude Code 멀티에이전트 킷.

"특정 사이트에서 상품 대표 이미지 가져오기" 같은 요구를 던지면, 요구 분석 → 워크플로우 설계 → 실제 데이터의 엣지 케이스 발굴 → 처리 조건 정리 → 전수 검증까지 에이전트들이 알아서 돌립니다. 검증을 통과할 때까지 설계를 스스로 고칩니다.

## 사용법

이 폴더에서 Claude Code 세션을 열고:

```
/automate <요구사항파일경로>
```

예시:

```
/automate sample_requirements.txt
```

요구사항 파일은 자유 형식 txt 또는 csv. 목표·입력·출력·제약을 적당히 적으면 됩니다 (`sample_requirements.txt` 참고).

## 파이프라인

```
요구사항 (txt/csv)
   │
   ▼
1. requirement-analyzer ──→ analysis.md      요구 구조화 (모호하면 사용자에게 질문)
   └ case-finder ─────────→ precedents.md    옵시디언 case_study에서 선례 조사
   │
   ▼
┌─ 설계 루프 (최대 3라운드) ─────────────────────────────┐
│ 2. workflow-builder ────→ workflow.md      워크플로우 생성/수정 │
│ 3. edge-case-generator ─→ edge_cases.md    입력 변형 발굴      │
│ 4. condition-organizer ─→ conditions.md    감지조건+처리규칙    │
│ 2. workflow-builder ────→ workflow.md      조건 반영 재수정    │
│ 5. workflow-validator ──→ validation.md    전수 검증 PASS/FAIL │
└─ FAIL이면 다음 라운드, PASS면 종료 ────────────────────┘
   │
   ▼
FINAL.md (최종 워크플로우 + 조건 요약 + 검증 결과)
```

산출물은 전부 `runs/<요구사항이름-날짜>/`에 md 파일로 쌓입니다. 에이전트 간 핸드오프도 이 파일들로만 — 대화 컨텍스트에 의존하지 않습니다.

## 에이전트

| 에이전트 | 역할 | 산출물 |
|---|---|---|
| `requirement-analyzer` | txt/csv 요구를 구조화 분석. 모호한 건 추측 대신 질문으로 남김 | `analysis.md` |
| `case-finder` | 옵시디언 볼트 `case_study/`에서 전에 해결한 비슷한 케이스 검색 | `precedents.md` |
| `workflow-builder` | 워크플로우 초안 작성, 이후 라운드엔 조건·검증 지적 반영해 수정 | `workflow.md` |
| `edge-case-generator` | 실제 도메인 데이터의 변형 발굴 (예: 상세컷이 세로로 합쳐진 콜라주, 배지 오버레이). 가능하면 실물 URL/데이터 조사 우선 | `edge_cases.md` |
| `condition-organizer` | 엣지 케이스를 판별 가능한 감지 조건 + 처리 규칙으로 변환. 전 케이스 커버 or 명시적 제외 | `conditions.md` |
| `workflow-validator` | 모든 엣지 케이스를 실행(가능하면) 또는 단계별 추적으로 전수 검증. 애매하면 FAIL | `validation.md` |

에이전트는 단독 호출도 됩니다: "이 문제 전에 해결한 적 있나 case-finder로 찾아봐".

## 폴더 구조

```
workflow_automation_agent/
├── CLAUDE.md                          # 세션 자동 로드 — 킷 개요·원칙
├── README.md
├── sample_requirements.txt            # 샘플 요구사항 (SSF 상품 이미지 자동화)
├── runs/                              # 실행 산출물 (실행 시 생성)
└── .claude/
    ├── agents/
    │   ├── requirement-analyzer.md
    │   ├── case-finder.md
    │   ├── workflow-builder.md
    │   ├── edge-case-generator.md
    │   ├── condition-organizer.md
    │   └── workflow-validator.md
    └── skills/
        └── automate/SKILL.md          # /automate 오케스트레이터
```

## 다른 프로젝트에 얹기

`.claude/` 폴더와 `CLAUDE.md`를 대상 프로젝트 루트에 복사하면 끝. 기존 CLAUDE.md가 있으면 내용을 병합하세요.

## 원칙

- **엣지 케이스는 실물 우선** — 상상한 장애 시나리오보다 실제 URL/샘플 데이터에서 확인한 입력 변형이 먼저.
- **검증은 전수** — 케이스 하나라도 건너뛰면 무효. 애매하면 FAIL.
- **핸드오프는 파일로** — 모든 에이전트 산출물은 md 파일. 수정도 담당 에이전트를 통해서만.
- **무한 루프 금지** — 3라운드 안에 PASS 못 하면 미해결 항목과 함께 중단 보고.

## 요구사항

- Claude Code
- (선택) 옵시디언 볼트 `~/Documents/Obsidian Vault/case_study/` — case-finder 선례 조사용. 없으면 해당 단계만 "선례 없음"으로 넘어감.
