# 개인 개발 지식 베이스 시스템 — 설계 문서

- **날짜**: 2026-05-14
- **상태**: Draft (사용자 검토 대기)
- **저자**: seonghyun (with Claude Opus 4.7)

---

## 1. 목표

다양한 입력(블로그/문서/대화/메모/질문)을 **재사용 가능한 "개념(concept)" 단위**로 정규화해 모으는, **검토(approve) 기반의 개인 지식 그래프 시스템**.

- 결과물은 Git + Markdown 기반의 위키
- 너가 쓰는 블로그 글과는 양방향으로 연결
- MVP는 Claude Code skill로 구성 (별도 인프라 0)
- 자동화는 나중 단계에서 점진적으로 외피만 교체

### 1.1 본질적 의도

- **"요약 저장소"가 아니다.** 입력 글 자체는 부차적이고, 글에서 추출되는 **개념 단위의 영속적 지식**이 코어다. 입력 글은 그 개념을 만들어낸 "source/계기"일 뿐.
- **개념은 글이 아니라 노드다.** 한 개념은 여러 source에서 반복 등장하며 시간이 지나면서 보강된다.
- **사람-in-the-loop가 시스템의 일부.** LLM은 항상 draft까지만. 사람의 검토가 품질 게이트.
- **두 레포는 역할이 다르다.** blog-repo는 "퍼블리싱 표면", knowledge-repo는 "지식의 백본".
- **원문은 자산이 아니라 부채.** 원문 전체는 Git 밖.

### 1.2 비목표 (MVP에서 안 함)

- 웹 UI / 별도 서비스 / 데이터베이스
- 외부 트리거 자동화 (RSS, 메일봇, GitHub Actions 자동 PR 등) — 3차로 미룸
- 임베딩 기반 의미 검색 — concept 100+ 넘어가면 도입
- 다중 사용자 / 권한 / 협업

---

## 2. 확정된 의사결정

| 항목 | 결정 | 근거 |
|---|---|---|
| AI 호출 경로 | L1: Claude Code skill 중심으로 MVP | 추가 인프라 0. prompt와 스키마가 1차 작업의 본체. L2/L3 자동화는 같은 prompt를 외피만 바꿔 재사용 |
| 개념 입자도 | 적극 분해 + review에서 통합 | "잘게 잘렸음"은 review에서 머지 가능, "묶여서 묻혔음"은 발견 어려움 |
| 두 레포 관계 | 별개 GitHub 레포 + 로컬에서 sibling 폴더 | 단순. submodule/monorepo는 불필요 |
| `drafts/approved/` 보존 | 무제한 | 자동 정리 없음 |
| Frontmatter 필드셋 (1차) | id, title, aliases, category, type, sources, parents, children, related, created, updated | 추적성·중복방지의 핵심만 |
| draft 형태 | "PR 표지 + 실제 파일 그대로 미리 생성" (안 B) | 사용자가 본문을 직접 편집 가능, approve가 단순 mv |
| 폴더 vs 의미 그래프 | 이중 (`category` + `parents`) | 다중 상속 표현 필요 |
| 모호 케이스 처리 | draft.md에 ⚠ 마커, 사용자가 결정 | 자동 결정 대신 검토에서 처리 |
| `/kb-ask` 영속화 | 개념 후보 1개+ 추출 시에만 자동 저장 | 가치 있는 질문만 남김 |
| 내부 링크 형식 | wikilink `[[...]]` | Obsidian/Quartz 친화, 자동 백링크 |
| 사이트 도구 | 3차에서 결정 (Quartz 우선, MkDocs Material 차선) | 1차/2차는 markdown만으로 충분 |
| 카테고리 골격 | MVP 1차에 미리 생성 | 일관성 |

---

## 3. 시스템 아키텍처

```
┌──────────────── Claude Code (이 방) ────────────────┐
│  사용자 입력                                          │
│  (URL / 글본문 / 질문 / 장애메모 / 대화export)         │
│         │                                            │
│         ▼  /kb-ingest <input>                        │
│   ┌─────────────────────────────────┐                │
│   │ skill: kb-ingest                │                │
│   │  1) source note 작성             │                │
│   │  2) 개념 후보 추출 (적극분해)     │                │
│   │  3) 기존 concepts/ 검색          │                │
│   │  4) 중복/alias 후보 판단         │                │
│   │  5) draft 패키지 생성            │                │
│   └─────────────────────────────────┘                │
│         │                                            │
│         ▼                                            │
│  drafts/pending/<date>-<slug>/                       │
│         │                                            │
│         ▼ (너의 검토 / 직접 편집)                      │
│         ▼  /kb-approve <draft-dir>                   │
│   ┌─────────────────────────────────┐                │
│   │ skill: kb-approve               │                │
│   │  concepts/ 반영, maps 갱신,      │                │
│   │  draft archive, git commit       │                │
│   └─────────────────────────────────┘                │
└──────────────────────────────────────────────────────┘
              │
              ▼
   ┌──────────────────┐       ┌──────────────────┐
   │  knowledge-repo  │ ◄──── │     blog-repo    │
   │  (지식 백본)     │  관련  │  (퍼블리싱)       │
   │                  │  개념  │                  │
   └──────────────────┘  링크  └──────────────────┘
              │
              ▼ (3차)
       GitHub Pages
```

**로컬 폴더 배치 (예시)**:
```
~/projects/
├── knowledge-repo/   ← github.com/<you>/knowledge-repo
└── blog-repo/        ← github.com/<you>/blog-repo
```

---

## 4. knowledge-repo 디렉토리 구조

```
knowledge-repo/
├── README.md
├── .claude/
│   └── skills/
│       ├── kb-ingest/SKILL.md         (1차)
│       ├── kb-approve/SKILL.md        (1차)
│       ├── kb-reject/SKILL.md         (1차)
│       ├── kb-search/SKILL.md         (1차)
│       ├── kb-ask/SKILL.md            (2차)
│       ├── kb-link-blog/SKILL.md      (2차)
│       ├── kb-rebuild-maps/SKILL.md   (2차)
│       ├── kb-merge/SKILL.md          (2차)
│       ├── kb-promote/SKILL.md        (2차)
│       └── kb-demote/SKILL.md         (2차)
├── _schemas/                          # frontmatter 스키마 명세
│   ├── concept.md
│   ├── source.md
│   └── draft.md
├── concepts/                          # ✦ 영속 — 지식 그래프
│   ├── _index.md                       (자동 생성)
│   ├── aws/
│   │   ├── _index.md
│   │   ├── sqs/
│   │   │   ├── sqs.md
│   │   │   ├── standard-queue.md
│   │   │   ├── fifo-queue.md
│   │   │   └── message-group-id.md
│   │   └── (s3, lambda, ec2, ...)
│   ├── distributed-systems/
│   ├── database/
│   ├── infra/
│   ├── k8s/
│   ├── networking/
│   └── language/
├── sources/                           # ✦ 영속 메타 (원문 없음)
│   ├── blog/
│   ├── docs/
│   ├── conversation/
│   ├── incident/
│   ├── question/
│   └── note/
├── drafts/                            # ✦ 휘발성
│   ├── pending/
│   ├── approved/                       (무제한 보존)
│   └── rejected/                       (이유 기록)
├── maps/                              # ✦ 자동 재생성 가능
│   ├── source-concept.md
│   ├── concept-source.md
│   ├── orphans.md
│   └── aliases.md
├── archive-local/                     # ✦ .gitignore
│   └── .gitkeep
└── .gitignore
```

**5대 원칙**:
1. `concepts/`는 영속 — git history = 지식 성장 기록
2. `sources/`는 메타만 — 원문 없음, 추적성만
3. `drafts/`는 휘발 — pending에서만 활성
4. `maps/`는 재생성 가능 — `/kb-rebuild-maps`로 회복
5. `archive-local/`은 `.gitignore` — Git 비대화 방지

---

## 5. Frontmatter 스키마

### 5.1 concept (`concepts/aws/sqs/message-group-id.md`)

```yaml
---
id: message-group-id              # 폴더 안에서 unique (kebab-case)
title: MessageGroupId
aliases:                          # 중복 방지의 핵심
  - Message Group ID
  - SQS MessageGroupId
category: aws/sqs                 # 폴더 mirror
type: concept
parents:                          # 의미적 상위 (폴더와 별개)
  - aws/sqs/sqs
  - aws/sqs/fifo-queue
children:
  - aws/sqs/serial-processing-per-group
related:
  - aws/sqs/ordering
  - distributed-systems/noisy-neighbor
sources:                          # 이 concept을 만든/보강한 source
  - blog/2026-05-14-sqs-standard-message-group
created: 2026-05-14
updated: 2026-05-14
---
```

본문 섹션 (템플릿):
```markdown
# MessageGroupId

## 정의
> 한 문장 정의 (검색/요약용)

## 왜 존재하는가

## 어떤 문제를 해결하는가

## 핵심 특징

## 장점

## 단점 / 트레이드오프

## 실무 사용 사례

## 주의할 점

## 관련 개념
- [[aws/sqs/sqs|SQS]]
- [[aws/sqs/fifo-queue|FIFO Queue]]

## 관련 Source
- [[sources/blog/2026-05-14-sqs-standard-message-group]]
```

### 5.2 source (`sources/blog/<date>-<slug>.md`)

```yaml
---
id: 2026-05-14-sqs-standard-message-group
title: "SQS Standard Queue MessageGroupId 격리 기능 추가"
source_type: blog                 # blog | docs | conversation | incident | question | note
url: https://aws.amazon.com/...
author: Some Author
published: 2026-05-13
captured: 2026-05-14
language: en
type: source
extracted_concepts:
  - aws/sqs/message-group-id
  - aws/sqs/standard-queue
related_concepts:
  - distributed-systems/noisy-neighbor
status: archived                  # captured | drafted | archived
local_archive: archive-local/2026-05-14-....html   # optional
---
```

본문:
```markdown
## 요약
(2-3문장)

## 핵심 주장
- claim 1
- claim 2

## 내가 가진 질문
- Q1
- Q2

## 추출된 개념
- ✅ aws/sqs/message-group-id (new)
- ✏️ aws/sqs/standard-queue (updated: 테넌트 격리 기능 추가)

## 메모
(자유 메모)
```

**원문 본문은 source note에 포함하지 않는다.**

### 5.3 draft 패키지 (`drafts/pending/<date>-<slug>/`)

```
drafts/pending/2026-05-14-sqs-message-group/
├── draft.md           ← review 표지
├── changes.json       ← approve 액션 명세
└── files/
    └── concepts/aws/sqs/
        ├── message-group-id.md   (new — 진짜 모양 그대로)
        └── standard-queue.md     (update result — 새 본문 전체)
```

**`draft.md` 구조** (사람이 읽는 PR description):
```markdown
---
id: draft-2026-05-14-sqs-standard-message-group
draft_for: blog/2026-05-14-sqs-standard-message-group
created: 2026-05-14T10:30:00
type: draft
status: pending
---

# Draft: SQS Standard Queue MessageGroupId

## 1. Source 정보 (요약)

## 2. 변경 사항 요약
- 새 concept: ...
- 업데이트 concept: ...
- 후보 트리 (depth 3)

## 3. 파일별 미리보기 (위치)
- `files/concepts/aws/sqs/message-group-id.md` — 진짜 본문 보고 거기서 직접 편집
- `files/concepts/aws/sqs/standard-queue.md`

## 4. 중복/alias 자동 체크 결과

## 5. 모호 케이스 — 결정 필요 (있을 때만)
- 후보 "Message Ordering Guarantee"가 기존 `aws/sqs/ordering`과
  같은 개념일 수 있음 (확신도: 낮음)
  - [ ] 같은 거 → 기존 파일 업데이트로 처리
  - [ ] 다른 거 → 새 파일로 처리
  결정: ___________

## 6. 내가 가진 질문 (source note에서 carry over)

## 7. Review checklist
- [ ] 개념 분해 입자도 적절한가
- [ ] 중복/alias 누락 없나
- [ ] parents/children 정확한가
- [ ] 정의 1줄로 명확한가
- [ ] 누락된 trade-off 없나

## 8. Approve 시 적용될 변경
(changes.json의 사람 가독 버전)
```

**`changes.json`** (approve가 실행):
```json
{
  "actions": [
    { "type": "create", "from": "files/concepts/aws/sqs/message-group-id.md", "to": "concepts/aws/sqs/message-group-id.md" },
    { "type": "update", "from": "files/concepts/aws/sqs/standard-queue.md", "to": "concepts/aws/sqs/standard-queue.md" },
    { "type": "source-finalize", "path": "sources/blog/2026-05-14-sqs-standard-message-group.md" }
  ],
  "commit_message": "kb: ingest SQS Standard Queue MessageGroupId (2 concepts)"
}
```

액션 타입:
- `create`: 새 concept을 `concepts/`로 복사
- `update`: 기존 concept을 새 본문으로 덮어쓰기
- `source-finalize`: source note는 ingest 시 이미 생성됐고, approve 시점에 `status: drafted` → `archived`로 갱신만 함

---

## 6. 검토 워크플로우

```
1. /kb-ingest <url>
2. drafts/pending/<date>-<slug>/ 생성됨
3. 사용자가 draft.md 읽음
   - 모호 케이스가 있으면 체크박스로 결정
   - 본문 손볼 게 있으면 files/concepts/.../*.md 직접 편집
   - parents/aliases 등 frontmatter도 자유 수정
4. /kb-approve drafts/pending/<date>-<slug>
   - changes.json 따라 files/*를 concepts/로 이동·덮어쓰기
   - frontmatter updated=오늘 자동 갱신
   - maps 재생성
   - draft 디렉토리 → drafts/approved/
   - git commit
5. (거절 시) /kb-reject drafts/pending/<date>-<slug> "이유"
   - drafts/rejected/<date>-<slug>/REASON.md 에 이유 기록
```

---

## 7. Skill 명령어

### 7.1 1차

| 명령 | 동작 |
|---|---|
| `/kb-ingest <url\|text>` | source note + draft 패키지 생성 |
| `/kb-approve <draft-dir>` | draft 적용 + inline maps 갱신 + commit |
| `/kb-reject <draft-dir> "이유"` | draft 거절 |
| `/kb-search <query>` | grep 기반 concept 검색 (alias 포함) |

1차에서는 maps 갱신을 `/kb-approve` 안에서 inline으로 처리한다. 명시적 `/kb-rebuild-maps`는 2차.

### 7.2 2차 (Week 3-4)

| 명령 | 동작 |
|---|---|
| `/kb-rebuild-maps` | maps/* 전체 재생성 |
| `/kb-link-blog <blog-post-path>` | blog 글 하단에 "관련 개념" 섹션 inject |
| `/kb-ask <question>` | 자유 질문 → 답 + (개념 추출 시) source/question/ 저장 + draft |
| `/kb-merge <a> <b>` | concept B를 A에 흡수 |
| `/kb-promote <parent> <h2-title>` | 부모 안 섹션을 별도 concept으로 분리 |
| `/kb-demote <concept> <new-parent>` | concept을 부모 안 섹션으로 흡수 |

### 7.3 3차 (Week 5+)

- (선택) Claude Agent SDK 외피로 외부 트리거 → 자동 PR
- (선택) 임베딩 기반 의미 검색 추가

---

## 8. LLM Prompt 골격

### 8.1 source-analysis (kb-ingest 1차 호출)

```
역할: 시니어 개발자의 지식 베이스에 들어갈 source note를 만드는 분석가.

입력:
- 본문 (text)
- 메타: { title, url, author, published, lang }

규칙:
- 본문 자체는 출력에 포함하지 마라 (저작권 + 중복).
- key_claims는 글이 명시적으로 주장한 것만.
- open_questions는 시니어 개발자가 이 글을 보고 떠올릴 더 깊은 질문 —
  구체 기술 용어 사용.
- candidate_concepts는 적극적으로 분해. 명명 가능한 모든 기술 용어를 후보로.
  각 후보에 1줄 정의(blurb), 추측 alias, 추측 parents.

출력 (JSON):
{
  "summary": "...",
  "key_claims": [...],
  "open_questions": [...],
  "candidate_concepts": [
    {
      "name": "MessageGroupId",
      "aliases": ["Message Group ID", "SQS MessageGroupId"],
      "blurb": "...",
      "parents_guess": ["aws/sqs/sqs", "aws/sqs/fifo-queue"]
    }
  ]
}
```

### 8.2 dedup-judgment (kb-ingest 2차 호출, 후보별)

```
역할: 새 concept 후보가 기존 concept과 같은지 판단.

입력:
- 후보: { name, aliases, blurb, parents_guess }
- 기존: { path, frontmatter, body_first_300_chars }

규칙:
- "same" = 동일 개념, 기존 업데이트.
- "merge-as-alias" = 본질 같지만 후보 이름이 더 공식적. alias 추가.
- "different" = 의미 다름, 새 파일.
- 판단 어려우면 "ambiguous" + reason. draft.md의 "결정 필요" 섹션에 박힘.

출력 (JSON):
{ "decision": "same|different|merge-as-alias|ambiguous",
  "reason": "...",
  "target_path": "..." }
```

### 8.3 draft-generation (kb-ingest 3차 호출)

```
역할: 위 분석/매칭 결과를 받아 사람이 검토할 draft 패키지 생성.

입력:
- source-analysis 결과
- dedup-judgment 결과 (per candidate)
- 기존 매칭 concept들의 현재 본문 (업데이트 대상)

생성할 파일:
1. sources/<type>/<date>-<slug>.md (영속)
2. drafts/pending/<date>-<slug>/draft.md
3. drafts/pending/<date>-<slug>/files/concepts/...md (각 변경 파일별, 진짜 모양)
4. drafts/pending/<date>-<slug>/changes.json

규칙:
- 새 concept 본문에서 단언 어려운 부분은 "TBD: 사람 확인" 마커.
- aliases 후보는 frontmatter에 적극적으로 박아둠.
- ambiguous 케이스는 draft.md "5. 모호 케이스" 섹션에 체크박스로.
- parents/related 링크는 wikilink [[...]] 형식.
```

### 8.4 blog-concept-link (kb-link-blog용)

```
역할: 블로그 글 본문에 언급된 기존 concept을 골라낸다.

입력:
- 블로그 본문 (markdown)
- concept 인덱스 (JSON): [{ path, title, aliases }, ...]

규칙:
- 본문에 명시적으로 언급된 것만. 추론 제외.
- 너무 일반적인 단어는 매칭 제외.
- 같은 concept이 alias 여러 개로 나타나면 한 번만.

출력 (JSON):
{ "linked_concepts": ["aws/sqs/message-group-id", ...] }
```

### 8.5 kb-ask

```
역할: 시니어 개발자 질문에 답하면서, 답 자체를 source로 보존.

처리:
1. 답변 생성 (자연어, 대화창)
2. 답을 source-analysis 입력으로 재사용
3. candidate_concepts 1개 이상이면 sources/question/<date>-<slug>.md 저장
   + ingest [3]~[5] 단계 동일 파이프라인
4. candidate 0개면 휘발 (저장 안 함)
```

---

## 9. 중복 / 입자도 운용 룰

### 9.1 Canonical 이름 결정

- `title` = 가장 공식적·완전한 형태
- `aliases` = 모든 변형 (적극적으로 채움)
- 파일 `id` = title의 kebab-case

### 9.2 중복 해소

- `/kb-merge <a> <b>`: B를 A에 흡수. B의 title을 A의 alias로, 본문 머지, B 파일 삭제, 다른 모든 파일의 B 링크를 A로 교체.

### 9.3 입자도 조정 (수동 명령)

- **promote**: 부모 안 H2 섹션이 너무 커지거나 자주 외부 참조되면 → `/kb-promote <parent> <h2-title>`
- **demote**: 너무 작고 stand-alone 가치 없으면 → `/kb-demote <concept> <new-parent>`
- **자동 입자도 조정은 없음.**

### 9.4 내부 링크 형식

- frontmatter: 표준 경로 표기 (`parents: [aws/sqs/sqs]`)
- 본문: wikilink `[[aws/sqs/sqs|SQS]]`

---

## 10. 정적 사이트 도구 (3차)

| 도구 | 장점 | 단점 |
|---|---|---|
| **Quartz** (1순위) | Wikilink 네이티브, 그래프 시각화, Obsidian 100% 호환, 검색·백링크 builtin | 안정성 검증 덜됨 |
| MkDocs Material (2순위) | mature, 검색 강력, 폴더 자동 nav | wikilink는 plugin, 그래프 없음 |
| Docusaurus | React 커스터마이징 | 무거움 |
| VitePress | 빠름 | sidebar 수동, 백링크 약함 |

**1차/2차에서는 사이트 빌드 안 함.** GitHub의 markdown 뷰 + Obsidian으로 충분.

---

## 11. MVP 로드맵

> "1차/2차/3차"는 구현 단계 그룹핑이지 실제 일정이 아니다. 자기 페이스로 진행.

### 11.1 MVP 1차 — "한 사이클이 손에 익는다"

체크리스트:
- [ ] `knowledge-repo` 초기화 (디렉토리 트리, `.gitignore`, README)
- [ ] `.claude/skills/kb-ingest/SKILL.md`
- [ ] `.claude/skills/kb-approve/SKILL.md`
- [ ] `.claude/skills/kb-reject/SKILL.md`
- [ ] `.claude/skills/kb-search/SKILL.md`
- [ ] `_schemas/concept.md`, `_schemas/source.md`, `_schemas/draft.md` 명세
- [ ] 카테고리 초기 골격 (`concepts/aws/`, `concepts/distributed-systems/`, `concepts/database/`, `concepts/infra/`, `concepts/k8s/`, `concepts/networking/`, `concepts/language/` + 각 `_index.md`)
- [ ] 실제 source 3~5개 ingest해서 검증
- [ ] `git init` + 원격 푸시

**성공 기준**: URL 하나 → `/kb-ingest` → 검토 → `concepts/`에 1~3개 파일 깔끔히 생성 + commit.

### 11.2 MVP 2차 — "그래프가 그래프답게"



- [ ] `/kb-rebuild-maps` (approve마다 자동 호출)
- [ ] `/kb-link-blog` (blog-repo와 연결)
- [ ] `/kb-merge`, `/kb-promote`, `/kb-demote`
- [ ] `/kb-ask`
- [ ] `maps/aliases.md` 자동 갱신
- [ ] `maps/orphans.md` 자동 탐지
- [ ] idempotency (같은 URL 두 번 ingest 시 경고)

**성공 기준**: 블로그 글 → 한 명령으로 관련 concept 링크 박힌 commit. 중복 발견 시 한 명령으로 머지.

### 11.3 MVP 3차 — "사이트화 + 자동화 외피"

- [ ] Quartz (또는 MkDocs Material) 정적 사이트 빌드
- [ ] GitHub Pages 배포 Action
- [ ] (선택) Claude Agent SDK 외피 → 외부 트리거 자동 PR
- [ ] (선택) 임베딩 기반 의미 검색 (concept 100+ 시점)
- [ ] (선택) RSS 폴링 / 블로거 모니터링

**성공 기준**: 공개 URL로 지식 그래프 노출 + 블로그에서 거기로 링크.

---

## 12. 비-기능 요구사항

각 단계 공통:

- **Frontmatter 유효성 검증**: malformed YAML이면 skill이 거부
- **Idempotency**: 같은 입력 2회 ≠ 2번 변경 (같은 URL은 source ID로 중복 탐지)
- **Atomic commit**: approve는 all-or-nothing (부분 적용 X)
- **백업**: 1차에서는 git history에 의존 (별도 백업 없음)

---

## 13. 열려있는 문제

다음은 1차 시작 후 사용하면서 결정해도 되는 것들:

1. **카테고리 경계** — `aws/sqs`가 카테고리인가 `messaging/sqs`인가? 동일 concept이 두 카테고리에 걸치면? (1차 시작 후 자연 발생하는 분류로 결정)
2. **언어 정책** — concept 본문은 한국어인가 영어인가 혼용인가? (현재 가정: 한국어 본문 + 영어 기술 용어)
3. **`kb-search`의 본문 fallback 깊이** — 본문 grep까지 갈지, frontmatter title+alias만 볼지 (성능과 노이즈 trade-off)
4. **블로그 글 자체를 source로 흡수?** — 너가 쓴 글에서도 concept을 추출해 영속화할지 (역방향)
5. **diff 표현** — 현재 draft는 "최종 본문"으로 두지만, update 대상 concept에 대해 함께 diff 미리보기도 draft.md에 표시할지

---

## 14. 다음 단계

이 spec이 승인되면:

1. `writing-plans` skill로 전환해서 **MVP 1차의 구현 계획**을 단계별 task로 분해
2. 그 plan에 따라 실제 `knowledge-repo` 초기화 + skill 작성 시작

---

**END OF DESIGN**
