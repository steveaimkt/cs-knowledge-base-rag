지식 베이스 업데이트를 시작합니다. (로컬 + Notion 동시 반영)

사용자에게 업데이트 모드를 선택하게 합니다:

```
📝 지식 베이스 업데이트

어떤 작업을 할까요?
A. 새 항목 추가 — 새로운 매뉴얼/FAQ 등록
B. 기존 항목 수정 — 이미 등록된 매뉴얼 내용 변경
C. 정책 일괄 변경 — 여러 문서에 걸친 정책 업데이트
```

## Mode A: 새 항목 추가

1. 카테고리 선택 (기존 카테고리 목록 보여줌 + 새 카테고리 생성 옵션)
2. 주제명 입력
3. `templates/manual_template.md` 구조로 파일 생성
4. 사용자가 내용 제공 (직접 입력, 파일 제공, 또는 구두 설명)
5. 마크다운 파일로 변환하여 `knowledge_base/{카테고리}/{카테고리}_{주제}.md`에 저장
6. YAML frontmatter 자동 생성 (keywords, last_updated)
7. `knowledge_base/_index.md` 업데이트 (새 파일 + 키워드 추가)
8. **Notion 동기화**: `mcp__claude_ai_Notion__notion-create-pages`로 DB에 새 항목 생성
   - YAML 속성 → Notion DB 속성 매핑 (카테고리 SELECT, 키워드, 최종수정일, 버전)
   - 본문 → Notion 페이지 콘텐츠

## Mode B: 기존 항목 수정

1. `knowledge_base/` 내 파일 목록을 카테고리별로 보여줌
2. 수정할 파일 선택
3. 현재 내용을 보여주고 수정 지시 대기
4. 수정 적용
5. `last_updated` 날짜 업데이트, `version` +1
6. 키워드가 변경된 경우 `_index.md` 동시 업데이트
7. **Notion 동기화**: `mcp__claude_ai_Notion__notion-search`로 해당 항목 찾기 → `mcp__claude_ai_Notion__notion-update-page`로 내용 업데이트

## Mode C: 정책 일괄 변경

1. 변경할 정책 내용 설명 받기 (예: "환불 기간 7일 → 14일로 변경")
2. knowledge_base/ 내 모든 파일에서 관련 내용 검색
3. 영향 받는 파일 목록 + 해당 섹션 보여줌
4. 파일별 변경 사항 미리보기
5. 사용자 확인 후 일괄 적용
6. 모든 영향 받는 파일의 `last_updated` + `version` 업데이트
7. `_index.md` 키워드 업데이트 (필요 시)
8. **Notion 일괄 동기화**: 영향 받는 모든 항목을 `mcp__claude_ai_Notion__notion-update-page`로 업데이트
9. 자동으로 `/validate-kb` 실행

## 완료 리포트

```
✅ 지식 베이스 업데이트 완료!
   📋 모드: {A/B/C}
   📁 변경 파일: {파일 목록}
   📋 _index.md: {업데이트됨/변경없음}
   📊 Notion 동기화: {n}개 항목 반영 완료
```
