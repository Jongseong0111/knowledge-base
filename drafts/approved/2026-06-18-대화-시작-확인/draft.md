---
id: draft-2026-06-18-대화-시작-확인
draft_for: conversation/2026-06-18-대화-시작-확인
created: 2026-06-19T00:00:00+09:00
type: draft
status: pending
---

# Draft: 대화 시작 확인 (Go 언어 + AI 트렌드)

## 1. Source 정보
- title: 대화 시작 확인
- source_type: conversation
- captured: 2026-06-18
- language: ko
- (출처: ChatGPT 공유 대화 요약 — sources/conversation/2026-06-18-대화-시작-확인.md)
- 개념 본문은 소스 요약이 아니라 **모델 지식 + 웹 검색으로 연구·정리**한 것.

## 2. 제안 — 개념 트리 (사람이 고르는 곳)

```
language/go/
  overview.md       [개념] Go 언어 개요 (강점 + Python/Java 비교 흡수)
  goroutine.md      [개념] 고루틴 (GMP·스택·누수 주의 등 연구 보강)
  channel.md        [개념] 채널 (buffered/select/deadlock 등 보강)
language/python/
  concurrency.md    [개념] Python 동시성 (GIL/asyncio/thread/process)  ← solo, flat
ai/
  harness-engineering.md       [개념] 하네스 엔지니어링 (웹 보강: Agent=Model+Harness)
  multiagent-orchestration.md  [개념] 멀티에이전트 오케스트레이션 (웹 보강: 2026 토폴로지)
```

**개념화 안 함 (드롭/흡수)**:
- Java 비교(이식성/생태계/복잡성), 정적타입/단독바이너리/빠른컴파일 → `language/go/overview.md` 에 흡수.
- 다이브 코딩 / 코드 자동완성 / 테스트 자동생성 / 데이터 파이프라인 / 멀티모달 / 생성형 강화학습 / 자기반영 → 한 줄짜리 나열이고 `ai/` 에 개요 콘텐츠가 없어 **이번엔 드롭**(필요하면 나중에 별도 ingest).

New concepts (6): language/go/{overview, goroutine, channel}, language/python/concurrency, ai/{harness-engineering, multiagent-orchestration}
Updated concepts: 없음
New category: `ai/` (+ `ai/_index.md`)
> ai 는 나열뿐이라 overview 를 만들지 않음(규칙: 개요 콘텐츠 있을 때만).

## 3. 파일별 미리보기 (위치)
- `files/concepts/language/go/overview.md` — Go 정의·강점·비교
- `files/concepts/language/go/goroutine.md` — 경량 스레드, GMP, 자동 양보, 누수 주의
- `files/concepts/language/go/channel.md` — 통로, buffered/unbuffered, select, deadlock
- `files/concepts/language/python/concurrency.md` — GIL, asyncio/thread/process 선택
- `files/concepts/ai/harness-engineering.md` — Agent=Model+Harness, 구성요소, 왜 중요
- `files/concepts/ai/multiagent-orchestration.md` — 토폴로지, 토큰비용 트레이드오프

## 4. 중복/alias 자동 체크 결과
- 모든 후보: 기존 개념과 hit 없음(go/python/ai 폴더 신규). → 전부 new.

## 6. 내가 가진 질문
- (없음 — 학습 대화 요약)

## 7. Review checklist
- [ ] 트리의 개념/언급 구분이 맞나 (병합/제외/추가/이동할 것 표시)
- [ ] <주제>/<세부> 배치가 맞나
- [ ] 정의 1줄이 명확한가
- [ ] 연구 보강 내용이 정확한가 (모델지식/웹 — 환각 점검)
- [ ] 빠뜨린 핵심 개념 없나

## 8. Approve 시 적용될 변경
- create ×7: ai/_index.md + 6개 개념 파일 → concepts/ 아래로
- source-finalize: sources/conversation/2026-06-18-대화-시작-확인.md (status → archived)
