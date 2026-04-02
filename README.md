# CS 지식 베이스 RAG 에이전트

사내 CS 매뉴얼을 지식 베이스로 구축하고, 고객 문의에 자동으로 답변하는 Claude Code 에이전트입니다.

> 수동 응대 10~15분/건 → AI 자동 응대 1~2분/건

## 아키텍처

```
고객 질문
   ↓
/ask 스킬
   ↓
┌──────────────────────────────────────┐
│  _index.md (키워드 라우팅 테이블)      │
│    ↓ 키워드 매칭                      │
│  knowledge_base/{카테고리}/{파일}.md   │
│    ↓ 컨텍스트 추출                    │
│  rules/ (응답 형식 + 에스컬레이션)     │
│    ↓                                 │
│  답변 생성 (인사→핵심→절차→출처)       │
└──────────────────────────────────────┘
   ↓
확신도 평가 (HIGH / MEDIUM / LOW)
   ↓
HIGH → 자동 응답  |  MEDIUM → 응답 + 상담원 권유  |  LOW → 에스컬레이션
```

### Notion 연동 (선택)

```
[Notion] CS 지식 베이스 DB  ←→  [로컬] knowledge_base/*.md
         ↑ 편집                        ↑ /ask 참조
    (CS팀 직접)                   (에이전트 RAG)
```

- Notion = Source of Truth (비개발자도 브라우저에서 편집)
- 로컬 = 동기화 캐시 (/ask가 빠르게 참조)
- Notion 없이 로컬만으로도 100% 동작

## 프로젝트 구조

```
.
├── CLAUDE.md                    # 에이전트 설정 (프로젝트 지침)
├── .claude/
│   ├── skills/
│   │   ├── start/SKILL.md       # /start — 7단계 초기 설정 워크플로우
│   │   └── ask/SKILL.md         # /ask   — 고객 문의 응대 (RAG)
│   ├── commands/
│   │   ├── update-kb.md         # /update-kb   — KB 추가/수정
│   │   ├── validate-kb.md       # /validate-kb — KB 품질 검증
│   │   └── sync-notion.md       # /sync-notion — Notion 양방향 동기화
│   └── rules/
│       ├── cs-response-format.md  # 응답 형식 규칙 (톤, 구조, 확신도)
│       ├── escalation-policy.md   # 에스컬레이션 정책 (3단계)
│       └── kb-structure.md        # KB 파일/폴더 구조 규칙
├── knowledge_base/              # 지식 베이스 (마크다운 매뉴얼)
│   ├── _index.md                # 마스터 인덱스 + 키워드 라우팅 테이블
│   ├── 배송/                     # 배송 관련 (일반, 지연, 해외)
│   ├── 반품_교환/                # 반품/교환/환불 정책
│   ├── 결제/                     # 결제 방법, 오류, 할인/쿠폰
│   ├── 회원/                     # 회원가입/탈퇴, 등급/혜택
│   └── 상품/                     # 상품 문의, 재입고 알림
├── templates/                   # 템플릿
│   ├── manual_template.md       # KB 매뉴얼 작성 템플릿
│   └── response_template.md     # CS 응답 출력 템플릿
└── sample_data/
    └── sample_queries.md        # 테스트용 샘플 질문 12개
```

## 명령어

| 명령 | 설명 |
|------|------|
| `/start` | 7단계 초기 설정 (Notion DB 생성 → KB 작성 → 검증까지) |
| `/ask {질문}` | 고객 문의 자동 응대 (KB 참조 답변 생성) |
| `/update-kb` | KB 추가/수정/정책 일괄 변경 (로컬+Notion 동시 반영) |
| `/validate-kb` | KB 품질 검증 6항목 (구조, 인덱스, 키워드, 최신성, 품질, Notion) |
| `/sync-notion` | Notion ↔ 로컬 양방향 수동 동기화 |

## RAG 작동 원리

외부 벡터 DB 없이 **Claude Code 네이티브 파일 읽기**로 구현합니다.

1. `_index.md`의 키워드 매핑 테이블로 질문을 분류
2. 해당 마크다운 파일을 직접 읽어 컨텍스트로 활용
3. `rules/`에 따라 응답 형식 + 에스컬레이션 판단

### 키워드 라우팅 예시

```
고객: "환불 언제 돼요?"
  ↓
키워드 추출: "환불"
  ↓
_index.md 매칭: 환불 → 반품_교환/환불_정책.md
  ↓
파일 로드 → FAQ/처리절차/정책기준 참조
  ↓
답변: "카드 결제는 3~5영업일 이내 처리됩니다" [환불_정책.md > FAQ]
```

## /start 워크플로우

```
Step 1. 환경 확인 + Notion 연결 테스트
Step 2. 회사 정보 입력 (업종별 TOP 5 자동 제안)
Step 3. Notion DB 자동 생성
Step 4. KB 내용 채우기 (같이 만들기 or 자동 생성)
Step 5. 인덱스 생성 + 검증 테스트
Step 6. 샘플 CS 응대 시연
Step 7. 완료 + 사용법 안내
```

## 에스컬레이션 정책

| Level | 조건 | 행동 |
|-------|------|------|
| Level 1 (즉시 연결) | KB에 없음, 법적 분쟁, 보상 요구, 감정 격앙 | 답변 생성 안 함 → 상담원 연결 |
| Level 2 (부분 응대) | 부분 정보, 복합 문의, 오래된 정책 | 답변 + 상담원 확인 권유 |
| Level 3 (정상 응대) | KB에 정확한 답변 존재 | 자동 응답 |

## 시작하기

### 사전 요구사항

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI 설치
- (선택) Notion MCP 연결 설정

### 실행

```bash
# 프로젝트 폴더에서 Claude Code 실행
claude

# 초기 설정 시작
/start

# 고객 문의 응대
/ask 배송이 안 와요
```

## 핵심 원칙

- **KB 품질 = CS 품질** — 매뉴얼이 정확하면 AI 답변도 정확합니다
- 응답 시 반드시 출처 표기 `[파일명 > 섹션명]`
- 확신도 낮으면 에스컬레이션 (추측성 답변 금지)
- 정책 변경 시 `/update-kb`로 즉시 반영
