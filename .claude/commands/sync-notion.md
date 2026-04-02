Notion ↔ 로컬 지식 베이스 양방향 동기화를 시작합니다.

사용자에게 동기화 방향을 선택하게 합니다:

```
🔄 Notion 동기화

어떤 방향으로 동기화할까요?
A. Notion → 로컬 (Notion에서 수정한 내용을 로컬에 반영)
B. 로컬 → Notion (로컬에서 수정한 내용을 Notion에 반영)
C. 자동 판단 (최종수정일 기준으로 더 새로운 쪽 우선)
```

## Mode A: Notion → 로컬

1. `mcp__claude_ai_Notion__notion-search` — 쿼리: "CS 지식 베이스" 로 DB 탐색
2. `mcp__claude_ai_Notion__notion-query-database-view` — DB 전체 항목 조회
3. 각 항목에 대해:
   - `mcp__claude_ai_Notion__notion-fetch`로 페이지 전체 내용 가져오기
   - Notion 속성 → YAML frontmatter 변환 (카테고리, 키워드, 최종수정일)
   - Notion 본문 → 마크다운 섹션 변환
   - 로컬 `knowledge_base/{카테고리}/{파일명}.md`에 저장 (기존 파일 덮어쓰기)
4. `knowledge_base/_index.md` 재생성 (키워드 라우팅 테이블 업데이트)

## Mode B: 로컬 → Notion

1. `knowledge_base/` 내 모든 .md 파일 스캔 (_index.md 제외)
2. 각 파일에 대해:
   - YAML frontmatter에서 category, keywords, last_updated 추출
   - `mcp__claude_ai_Notion__notion-search`로 Notion에서 동일 제목 검색
   - **존재하면**: `mcp__claude_ai_Notion__notion-update-page`로 내용 업데이트
   - **없으면**: `mcp__claude_ai_Notion__notion-create-pages`로 새 항목 생성
3. Notion 마스터 인덱스 페이지도 `mcp__claude_ai_Notion__notion-update-page`로 업데이트

## Mode C: 자동 판단

1. 로컬 파일의 `last_updated`와 Notion 항목의 `최종수정일` 비교
2. 더 새로운 쪽의 내용을 반대쪽에 반영
3. 날짜가 동일하면 스킵 (변경 없음)
4. 충돌 시 사용자에게 선택 요청:
   ```
   ⚠️ 충돌 발견: {파일명}
      로컬: 2026-03-28 수정
      Notion: 2026-03-29 수정
      → Notion 버전을 사용할까요? (Y/N)
   ```

## 동기화 결과 리포트

```
🔄 Notion 동기화 완료!

| 파일 | 방향 | 결과 |
|------|------|------|
| 배송_일반.md | Notion → 로컬 | ✅ 업데이트 |
| 환불_정책.md | 로컬 → Notion | ✅ 업데이트 |
| 결제_방법.md | — | ⏭ 변경 없음 |

📋 동기화: {n}개 업데이트 / {n}개 변경없음 / {n}개 신규
📁 _index.md: {업데이트됨/변경없음}
```
