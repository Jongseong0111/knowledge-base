# kb-ingest 개념 분할 재설계 — 계층·제안후선택·가벼운 양식

작성일: 2026-06-18

## 1. 배경 / 문제

`/kb-ingest`는 소스(블로그·대화 등)를 개념 문서로 분해한다. 실사용 결과 불만 3가지:

1. **과분할** — 한 소스가 너무 많은 작은 개념 파일로 폭발. (Phase 3 프롬프트가 *"AGGRESSIVELY DECOMPOSE, 애매하면 standalone"*)
2. **경계 이상** — 쪼개진 단위가 "내가 생각하는 한 개념"과 안 맞고, 분류(폴더 배치)가 제멋대로. standalone/aspect 구분은 있으나 **`<주제>/<세부>` 계층을 강제하지 않음**.
3. **양식 무거움** — 개념마다 9개 고정 섹션(정의/왜존재/문제해결/핵심특징/장점/단점/실무/주의/관련)을 강제해 빈 칸을 "TBD"로 채움.

추가로 4개 스킬(kb-ingest/approve/search/reject)이 **옛 경로** `acloset-agent/base/knowledge-base`를 하드코딩.

## 2. 목표 원칙 (사용자 검증 완료)

1. **카테고리 → 서브카테고리 트리 먼저.** 개념은 `concepts/<주제>/<세부>/<id>.md`. 주제=넓은 도메인(language, ai, aws, k8s…), 세부=구체 영역(go, python, cloudfront…). 세부 영역에 개요가 필요하면 `<주제>/<세부>/overview.md`.
2. **필요한 것만, 제 집에.** 기본은 *적게·크게*. 독립적으로 정의되고 다시 찾아볼 가치가 있는 것만 개념 파일. 사소/한줄짜리는 **개념 파일이 아니라 해당 overview의 bullet로 언급**.
3. **제안 후 선택.** 스킬이 개념 트리를 **제안**(각 후보에 `개념` / `언급만(thin)` 태그 + 추천)하고, **사람이 확정/병합/제외/추가/이동**한 뒤 생성. 경계는 사람이 최종 결정.
4. **가벼운 양식.** 필수 = `정의`(1줄) + `핵심`. 나머지(장점/단점/주의/실무/비교)는 **있을 때만**. 빈 칸 강제·TBD 금지.
5. **크로스도메인/크로스참조.** 한 소스가 여러 주제에 걸치면 각 트리로 흩어 놓는다. 비교 항목(예: Go vs Python)은 본진(go/overview)에 **언급**하고, 충분히 substantial하면 상대 도메인에도 **자기 집 개념**을 만든다(예: `language/python/concurrency`).

## 3. 검증된 예시 (이 설계의 기준점)

소스: `sources/conversation/2026-06-18-대화-시작-확인.md` (Go 언어 + AI 트렌드 혼합).

**옛 방식**이면 10+ 작은 파일(고루틴/채널/정적타입/GIL/asyncio/스레드풀/JVM이식성/하네스/멀티에이전트/멀티모달…).

**새 방식 — 6개 개념 + 언급:**
```
language/go/
  overview.md              [개념] Go 개요 — 강점·동시성·Python/Java 비교
  goroutine.md             [개념] 고루틴 — 경량 스레드, I/O 시 자동 CPU 양보
  channel.md               [개념] 채널 — 락 없는 고루틴 통신
language/python/
  concurrency.md           [개념] Python 동시성 — GIL · asyncio · 스레드풀
language/java/             — (언급만: go/overview 비교 절)
ai/
  harness-engineering.md       [개념] 하네스 엔지니어링
  multiagent-orchestration.md  [개념] 멀티에이전트 오케스트레이션
  dive-coding.md               (언급만: thin)
  멀티모달/생성형 강화학습/자기반영  (언급만: ai/overview bullet)
```

가벼운 양식 예 (go/overview):
```markdown
---
id: overview
title: Go 언어 개요
category: language/go
type: concept
sources: [conversation/2026-06-18-대화-시작-확인]
created: 2026-06-18
updated: 2026-06-18
---

# Go 언어 개요

## 정의
> 단순한 문법·빠른 컴파일·단독 바이너리·경량 동시성(고루틴/채널)을 강점으로 하는 정적 타입 컴파일 언어.

## 강점
- **단순함** — 간결한 문법, 완만한 학습곡선
- **빠른 컴파일·실행** — 정적 타입이라 런타임 타입체크 없음
- **단독 바이너리** — 의존성 포함, 런타임 불필요
- **경량 동시성** — 고루틴([[language/go/goroutine]]) + 채널([[language/go/channel]])

## Python·Java와의 차이
- vs Python: 정적/동적 타입, 컴파일/인터프리터, 자동 CPU 양보 ↔ asyncio 명시적 await(GIL) — [[language/python/concurrency]]
- vs Java: 플랫폼별 기계어 바이너리 ↔ JVM 바이트코드 / 단순함 ↔ 생태계·OOP
```

## 4. 변경 사항

### 4.1 Phase 3 (source-analysis 프롬프트) — 분할 규칙 교체

- **"AGGRESSIVELY DECOMPOSE / 애매하면 standalone" 제거.** 대신:
  - "개념 후보는 *독립적으로 정의 가능하고 다시 찾아볼 가치가 있는 것*만. 한 소스당 보통 소수. 한 줄로 끝나는 사소한 것은 개념이 아니라 언급(mention) 대상."
  - 각 개념 후보에 **`category_path`**(= `<주제>/<세부>`)를 배정. 같은 세부 영역 항목이 여럿이면 그 영역 `overview` 후보도 제시.
  - 기존 `kind`(standalone/aspect)는 유지하되, **새 분류축 `weight`**: `concept`(독립 파일) | `mention`(overview bullet). aspect는 mention의 한 종류로 흡수.
- 출력 JSON에 `category_path`, `weight`, 그리고 영역별 `overview_needed` 추가.

### 4.2 Phase 6 (draft-generation) — 가벼운 양식 + 제안 우선

- 개념 본문은 **새 가벼운 템플릿**(§4.3): `정의` + `핵심` 필수, 그 외 섹션은 내용 있을 때만. **TBD 빈 칸 생성 금지** — 채울 내용 없으면 섹션 자체를 뺀다.
- `mention` 후보는 개념 파일을 만들지 않고 해당 `overview`의 bullet(+wikilink 없으면 그냥 텍스트)로 넣는다.
- `draft.md`의 **맨 앞에 "제안 트리"**를 둔다: 위 §3 같은 폴더 트리 + 각 항목 `[개념]`/`[언급]` 태그 + 한 줄 사유. 사람이 여기서 병합/제외/추가/이동을 표시(체크박스/메모)하고 `/kb-approve`가 그 결정을 반영.

### 4.3 `_schemas/concept.md` — 양식 경량화

- **필수 본문**: `# <title>`, `## 정의`(1줄 인용), `## 핵심`(bullet).
- **선택 본문**(내용 있을 때만, 순서 자유): `## 비교`, `## 주의할 점`, `## 실무`, `## 트레이드오프`, `## 관련 개념`, `## 관련 Source`.
- **frontmatter**: 기존 유지하되 빈 리스트 허용 그대로. `category`는 이제 `<주제>/<세부>` 다단 경로를 가질 수 있음(예: `language/go`).
- 9개 고정 섹션 강제 문구 삭제.

### 4.4 옛 경로 수정

- 4개 스킬의 `KB="${KB:-/Users/seonghyun/acloset-agent/base/knowledge-base}"` → `KB="${KB:-/Users/seonghyun/personal-agent/knowledge-base}"`.

## 5. 범위

**In:** kb-ingest Phase 3/6 규칙, `_schemas/concept.md` 경량화, draft.md "제안 트리" 우선화, 4개 스킬 경로 수정.

**Out (이번 아님):**
- 기존 35개 개념 문서의 일괄 재구조화/재배치 — **마이그레이션 안 함**. 새 규칙은 *앞으로의 ingest*에 적용, 기존 문서는 손댈 때 기회적으로 정리.
- jarvis ↔ Claude Code headless 연동(지식 Phase B (b)) — 별도 스펙. 이 재설계가 (a)로 선행.
- kb-search/approve의 다단 경로 처리는 경로 문자열 기반이라 그대로 동작(별도 변경 불필요). 깨지면 그때 대응.

## 6. 검증 방법

규칙은 Claude Code 스킬(마크다운 지시문)이라 단위 테스트가 아니라 **실소스 라이브 검증**:
- 검증 소스: `sources/conversation/2026-06-18-대화-시작-확인.md` → `/kb-ingest`가 §3의 6개 개념 + 언급 제안을 내는지. 트리/태그가 §3과 일치(±사람 선택).
- 가벼운 양식: 생성된 개념에 빈 TBD 섹션이 없는지, 정의+핵심이 채워졌는지.
- 블로그 글 1개로 2차 검증(경계 감각 재현성).

## 7. 완료 기준

- `/kb-ingest <검증 소스>` → draft.md 맨 앞에 폴더 트리 제안(개념/언급 태그) 표시.
- 사람이 트리에서 고른 대로 `/kb-approve` 시 `concepts/<주제>/<세부>/` 구조로 가벼운 개념 파일 생성.
- 옛 경로 흔적 0 (`grep -r acloset-agent/base .claude/skills` 빈 결과).
