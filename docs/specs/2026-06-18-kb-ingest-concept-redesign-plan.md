# kb-ingest 개념 분할 재설계 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans. Steps use checkbox (`- [ ]`) syntax. **NOTE:** 이 작업은 Go 코드가 아니라 Claude Code 스킬 마크다운(지시문) 편집이다. 자동 단위 테스트가 없다 — 각 태스크 검증은 grep/구조 점검이고, 최종 검증은 실소스로 `/kb-ingest` 라이브 실행이다(Task 6). 프롬프트 문구 튜닝이 핵심이라 **inline 실행(실소스로 같이 테스트하며 반복)** 을 권장.

**Goal:** `/kb-ingest`가 소스를 과분할하지 않고 `<주제>/<세부>/` 계층으로 필요한 개념만, 가벼운 양식으로, 제안→사람선택 흐름으로 만들게 한다.

**Architecture:** 기존 kb-ingest 스킬의 Phase 3(분석)·Phase 6(생성)·FOLDER HIERARCHY·ASPECT 섹션과 `_schemas/{concept,draft}.md`를 수정. 새 분류축은 추가하지 않고 기존 `kind: standalone|aspect`를 재사용한다(aspect = thin/언급 → subtopic overview에 흡수).

**Tech Stack:** Claude Code 스킬 마크다운(`.claude/skills/*/SKILL.md`), 스키마 마크다운(`_schemas/*.md`). 편집 도구 = Edit/Write. 검증 = grep + 라이브 `/kb-ingest`.

## Global Constraints

- 결정: **새 `weight` 필드 도입 안 함.** 기존 `kind: standalone|aspect` 재사용 — standalone=개념 파일, aspect=thin/언급(부모/overview에 흡수). (스펙 §4.1의 weight 제안을 이 방향으로 확정 — 사용자에게 사전 고지함.)
- 계층: 개념 경로 = `concepts/<주제>/<세부>/<id>.md`. 세부 영역 개요는 `<주제>/<세부>/overview.md`(기존 family-root `<parent>/<parent>.md` 명명을 `overview.md`로 교체).
- 분할 기본값: *적게·크게*. 독립 정의 가능하고 다시 찾아볼 가치 있는 것만 standalone. 애매하면 **개념 수를 줄이는 쪽**(thin→aspect로 흡수).
- 가벼운 양식: 개념 본문 필수 = `## 정의`(1줄) + `## 핵심`. 나머지 섹션은 **내용 있을 때만**. **빈 섹션·"TBD" 생성 금지**.
- 마이그레이션 안 함: 기존 35개 개념 문서는 손대지 않는다(새 ingest에만 새 규칙).
- 한국어 주석/커밋. kb 레포는 개인 git 계정(`Jongseong0111 <leon1111@naver.com>`).
- 검증 소스: `sources/conversation/2026-06-18-대화-시작-확인.md` → 기대 결과는 설계 문서 §3(6개 개념 + 언급).

---

### Task 1: 4개 스킬의 옛 KB 경로 수정

**Files:**
- Modify: `.claude/skills/kb-ingest/SKILL.md`
- Modify: `.claude/skills/kb-approve/SKILL.md`
- Modify: `.claude/skills/kb-search/SKILL.md`
- Modify: `.claude/skills/kb-reject/SKILL.md`

- [ ] **Step 1: 옛 경로 위치 확인**

Run: `cd ~/personal-agent/knowledge-base && grep -rn 'acloset-agent/base/knowledge-base' .claude/skills/`
Expected: 5개 매치(kb-search 2, kb-reject 1, kb-ingest 1, kb-approve 1).

- [ ] **Step 2: 전부 치환**

각 파일에서 `/Users/seonghyun/acloset-agent/base/knowledge-base` → `/Users/seonghyun/personal-agent/knowledge-base` 로 교체(Edit, replace_all). 4개 파일 각각.

- [ ] **Step 3: 흔적 0 확인**

Run: `cd ~/personal-agent/knowledge-base && grep -rn 'acloset-agent/base' .claude/skills/ ; echo "exit=$?"`
Expected: 빈 출력, `exit=1`(grep 매치 없음).

- [ ] **Step 4: 커밋**

```bash
cd ~/personal-agent/knowledge-base
git add .claude/skills/
git commit -m "fix(skills): KB 기본 경로를 personal-agent/knowledge-base 로 수정"
```

---

### Task 2: `_schemas/concept.md` 양식 경량화

**Files:**
- Modify: `_schemas/concept.md`

**Interfaces:**
- Produces: 가벼운 본문 템플릿(정의+핵심 필수, 나머지 선택). Task 5(Phase 6 생성)가 이 템플릿을 따른다.

- [ ] **Step 1: "Body sections (template)" 블록 교체**

`_schemas/concept.md`의 `## Body sections (template)` 섹션 전체(현재 9개 고정 섹션 fenced block)를 아래로 교체:

````markdown
## Body sections (template) — 경량·유연

필수 섹션 2개만 강제한다. 나머지는 **내용이 있을 때만** 넣는다.
빈 섹션이나 "TBD" 자리표시자를 만들지 않는다(채울 내용 없으면 섹션 자체를 뺀다).

필수:
```
# <title>

## 정의
> 한 문장 정의.

## 핵심
- 핵심 포인트 bullet (2~6개 권장)
```

선택(내용 있을 때만, 순서 자유):
```
## 비교            # 다른 개념/언어/도구와의 차이
## 트레이드오프
## 주의할 점
## 실무 사용 사례
## 관련 개념        # [[category/path/id|display]]
## 관련 Source      # [[sources/<type>/<id>]]
```
````

- [ ] **Step 2: 9섹션 강제 흔적 제거 확인**

Run: `cd ~/personal-agent/knowledge-base && grep -nE '## 왜 존재하는가|## 어떤 문제를 해결하는가|## 장점' _schemas/concept.md ; echo "exit=$?"`
Expected: 빈 출력, `exit=1`(옛 강제 섹션 사라짐).

- [ ] **Step 3: 커밋**

```bash
cd ~/personal-agent/knowledge-base
git add _schemas/concept.md
git commit -m "refactor(schema): 개념 본문을 정의+핵심 필수 + 선택 섹션으로 경량화"
```

---

### Task 3: kb-ingest Phase 3 — 분할 규칙 완화 + category_path

**Files:**
- Modify: `.claude/skills/kb-ingest/SKILL.md` (Phase 3 `source-analysis` 프롬프트)

**Interfaces:**
- Produces: candidate에 `category_path: <주제>/<세부>` 필드 + 완화된 분할 규칙. Task 4(폴더 배치)가 `category_path`를 사용.

- [ ] **Step 1: candidate_concepts 규칙 교체**

Phase 3 프롬프트의 `- candidate_concepts: AGGRESSIVELY DECOMPOSE.` 로 시작하는 bullet(다음 줄 `Every named technical term is a candidate...` 포함)을 아래로 교체:

```
- candidate_concepts: 필요한 것만. 독립적으로 한 문장 정의가 되고, 출처와 무관하게 다시 찾아볼 가치가 있는 용어만 standalone 후보로. 한 소스당 보통 소수(수 개). 한 줄로 끝나는 사소한 항목·비교 포인트·상태/실패모드는 standalone 이 아니라 kind="aspect" 로(부모 또는 해당 세부영역 overview 에 흡수). 기본 편향은 "더 적은 개념".
```

- [ ] **Step 2: "When in doubt" 줄 교체**

`When in doubt, prefer standalone (humans will demote in review if needed). But apply the heuristics first.` 를 아래로 교체:

```
When in doubt, prefer FEWER concepts: lean aspect (fold into parent/overview), not standalone. Humans will promote in review if they want more. Apply the heuristics first.
```

- [ ] **Step 3: category_path 지시 + per-candidate 필드 추가**

Phase 3 프롬프트의 `- For each candidate include:` 블록에서 `- parents_guess: ...` 줄 **아래에** 다음을 추가:

```
  - category_path: "<주제>/<세부>" 형태의 배치 경로. 주제=넓은 도메인(language, ai, aws, k8s, networking, security ...), 세부=구체 영역(go, python, cloudfront ...).
    같은 주제·같은 대상(언어/서비스 등)에 속하는 후보들은 이름 접두가 안 겹쳐도 같은 <세부> 로 묶어라(예: "고루틴", "채널" → category_path: "language/go").
    한 세부영역에 2개 이상 standalone 이 모이면, 그 영역 개요를 위한 overview 후보(name 예: "Go 언어 개요", category_path 동일)도 함께 제시하라.
```

- [ ] **Step 4: OUTPUT JSON 스키마에 category_path 추가**

Phase 3 프롬프트의 OUTPUT JSON `candidate_concepts` 객체 스키마에서 `"parents_guess": [string]` 줄 뒤에 `,` 붙이고 그 아래에 추가:

```
      "category_path": string
```

- [ ] **Step 5: 구조 점검**

Run: `cd ~/personal-agent/knowledge-base && grep -nE 'AGGRESSIVELY DECOMPOSE|prefer standalone' .claude/skills/kb-ingest/SKILL.md ; echo "exit=$?"`
Expected: 빈 출력, `exit=1`(옛 과분할 문구 제거됨).
Run: `grep -c 'category_path' .claude/skills/kb-ingest/SKILL.md`
Expected: 3 이상(지시 + 스키마 + 후속 사용).

- [ ] **Step 6: 커밋**

```bash
cd ~/personal-agent/knowledge-base
git add .claude/skills/kb-ingest/SKILL.md
git commit -m "refactor(kb-ingest): 과분할 완화 + category_path(<주제>/<세부>) 도입"
```

---

### Task 4: kb-ingest FOLDER HIERARCHY + ASPECT — overview 명명·subtopic 그룹·thin 흡수

**Files:**
- Modify: `.claude/skills/kb-ingest/SKILL.md` (FOLDER HIERARCHY, ASPECT handling 섹션)

**Interfaces:**
- Consumes: `category_path`(Task 3).
- Produces: 세부영역 폴더 + `overview.md` 배치 규칙. Task 5(생성)가 이 배치를 그대로 쓴다.

- [ ] **Step 1: FOLDER HIERARCHY 섹션 교체**

`FOLDER HIERARCHY (for standalone candidates)` 섹션 전체(다음 `CATEGORIES` 섹션 직전까지)를 아래로 교체:

```
FOLDER HIERARCHY (for standalone candidates)
- 배치는 candidate.category_path("<주제>/<세부>")를 따른다.
  파일 경로 = concepts/<category_path>/<id>.md  (예: concepts/language/go/goroutine.md)
- 같은 <세부> 에 standalone 이 2개 이상이면 그 영역의 overview 를 둔다:
    concepts/<주제>/<세부>/overview.md   (영역 개요 — 정의 + 강점/요지 + 다른 영역과의 비교 언급)
  overview 후보가 Phase 3 에서 제시됐으면 그것을 쓰고, 없으면 영역 요지로 생성한다.
- 같은 <세부> 의 개별 standalone 은 concepts/<주제>/<세부>/<id>.md 로 평평하게 둔다.
- <세부> 가 없는(주제 직속) solo standalone 은 concepts/<주제>/<id>.md.
- 최대 깊이 3(concepts/<주제>/<세부>/<id>). 더 깊은 그룹이 필요해 보이면 draft.md §2 에 노트로 남기고 사람이 결정.
```

- [ ] **Step 2: ASPECT handling — overview 흡수 추가**

`ASPECT handling (candidates with kind=="aspect")` 섹션의 "Resolving the parent:" 목록 **맨 앞**(첫 `- If parent is in the current batch...` 줄 위)에 다음을 추가:

```
  - If the aspect is a thin/one-liner or a cross-area comparison point and its <세부> has an overview,
    fold it into that overview as a bullet/section (e.g., "## 비교", "## 기타") instead of any standalone parent.
```

- [ ] **Step 3: 구조 점검**

Run: `cd ~/personal-agent/knowledge-base && grep -nE 'overview\.md|category_path' .claude/skills/kb-ingest/SKILL.md | head`
Expected: FOLDER HIERARCHY 에 overview.md + category_path 등장.
Run: `grep -n '<parent>/<parent>.md' .claude/skills/kb-ingest/SKILL.md ; echo "exit=$?"`
Expected: 빈 출력, `exit=1`(옛 family-root 명명 제거됨).

- [ ] **Step 4: 커밋**

```bash
cd ~/personal-agent/knowledge-base
git add .claude/skills/kb-ingest/SKILL.md
git commit -m "refactor(kb-ingest): 세부영역 overview.md 배치 + thin/비교는 overview 흡수"
```

---

### Task 5: Phase 6 가벼운 생성 + draft 제안트리/태그/큐레이션

**Files:**
- Modify: `.claude/skills/kb-ingest/SKILL.md` (Phase 6 draft-generation RULES)
- Modify: `_schemas/draft.md` (§2, §7)

**Interfaces:**
- Consumes: 가벼운 템플릿(Task 2), 배치 규칙(Task 4).

- [ ] **Step 1: Phase 6 — 가벼운 본문 + TBD 금지**

Phase 6 의 PRODUCE 항목 3(`drafts/pending/<source-id>/files/concepts/...`) 설명에서
`Use "TBD: 사람 확인" markers in body sections you cannot fill confidently.` 줄을 아래로 교체:

```
Follow the LIGHT template in _schemas/concept.md: 필수는 ## 정의 + ## 핵심 뿐. 선택 섹션은 내용이 있을 때만 넣는다. 빈 섹션이나 "TBD" 자리표시자를 만들지 말 것 — 채울 내용이 없으면 그 섹션을 생략한다.
```

- [ ] **Step 2: Phase 6 — overview/aspect 반영**

Phase 6 RULES 끝(마지막 `- created and updated: today...` 줄 아래)에 추가:

```
- 세부영역 overview 파일이 있으면 그 개념들을 wikilink 로 묶고, 흡수된 aspect/thin 항목은 overview 의 bullet/비교 절로 넣는다(별도 파일 만들지 않음).
- 개념 경로는 candidate.category_path 를 따른다(concepts/<주제>/<세부>/<id>.md).
```

- [ ] **Step 3: `_schemas/draft.md` §2 — 제안 트리 + 태그**

`_schemas/draft.md` 의 `## 2. 변경 사항 요약` 섹션을 아래로 교체:

```
## 2. 제안 — 개념 트리 (사람이 고르는 곳)
- `<주제>/<세부>/` 계층의 ASCII 트리(depth ≤ 3).
- 각 노드에 태그: `[개념]`(독립 파일) 또는 `[언급]`(thin/aspect → overview 흡수) + 한 줄 사유.
- New concepts / Updated concepts 목록.
- 예:
  ```
  language/go/
    overview.md   [개념] Go 개요
    goroutine.md  [개념] 고루틴
    channel.md    [개념] 채널
  ai/
    dive-coding   [언급] 한 줄 → ai/overview bullet
  ```
```

- [ ] **Step 4: `_schemas/draft.md` §7 — 큐레이션 체크리스트**

`## 7. Review checklist` 의 체크리스트 항목들을 아래로 교체:

```
- [ ] 트리의 개념/언급 구분이 맞나 (병합/제외/추가/이동할 것 표시)
- [ ] <주제>/<세부> 배치가 맞나
- [ ] 정의 1줄이 명확한가
- [ ] 중복/alias 누락 없나
- [ ] 빠뜨린 핵심 개념 없나
```

- [ ] **Step 5: 구조 점검**

Run: `cd ~/personal-agent/knowledge-base && grep -nE 'TBD: 사람 확인' .claude/skills/kb-ingest/SKILL.md ; echo "exit=$?"`
Expected: 빈 출력, `exit=1`.
Run: `grep -nE '\[개념\]|\[언급\]' _schemas/draft.md | head`
Expected: §2 에 태그 등장.

- [ ] **Step 6: 커밋**

```bash
cd ~/personal-agent/knowledge-base
git add .claude/skills/kb-ingest/SKILL.md _schemas/draft.md
git commit -m "refactor(kb-ingest): 가벼운 생성(TBD 금지) + draft 제안트리/태그/큐레이션"
```

---

### Task 6: 라이브 검증 (사람 + Claude, 반복)

**Files:** (없음 — 실행/검증)

- [ ] **Step 1: 검증 소스로 ingest 실행**

knowledge-base 레포의 Claude Code 세션에서:
`/kb-ingest sources/conversation/2026-06-18-대화-시작-확인.md --type=conversation`

- [ ] **Step 2: 제안 트리 확인**

`drafts/pending/<id>/draft.md` §2 가 설계 §3 과 일치하는지:
- `language/go/{overview, goroutine, channel}` `[개념]`, `language/python/concurrency` `[개념]`, `ai/{harness-engineering, multiagent-orchestration}` `[개념]`.
- java 비교 / dive-coding / 멀티모달·강화학습·자기반영 → `[언급]`.
- 대략 6개 개념 + 언급. (±사람 선택)

- [ ] **Step 3: 가벼운 양식 확인**

`drafts/pending/<id>/files/concepts/language/go/overview.md` 등에 **빈 TBD 섹션이 없고** 정의+핵심이 채워졌는지. 9섹션 강제 흔적 없는지.

- [ ] **Step 4: 어긋나면 프롬프트 튜닝**

트리가 과분할/오배치거나 양식이 무거우면 Task 3~5 의 해당 프롬프트 문구를 조정하고 Step 1 재실행(반복). 만족 시 다음.

- [ ] **Step 5: 2차 소스로 재현성 확인(선택)**

블로그 글 URL 하나로 `/kb-ingest <url>` → 입자/배치/양식이 일관되게 나오는지.

---

## 범위 밖 (이 계획 아님)

- 기존 35개 개념 문서 재구조화/마이그레이션.
- jarvis ↔ Claude Code headless 연동(지식 Phase B (b)).
- kb-search/approve 의 다단 경로 처리(경로 문자열 기반이라 그대로 동작; 깨지면 별도 대응).
