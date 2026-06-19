# Draft package schema

A draft is a directory under `drafts/pending/`, not a single file.

## Directory shape

```
drafts/pending/<YYYY-MM-DD-slug>/
├── draft.md          # human-readable review cover
├── changes.json      # action list executed by /kb-approve
└── files/
    └── concepts/<category>/<id>.md   # ready-to-move concept files
```

## `draft.md` frontmatter

```yaml
id: draft-<YYYY-MM-DD-slug>      # required.
draft_for: <source_type>/<source-id>   # required. The source this draft is based on.
created: <ISO 8601 datetime>      # required.
type: draft                       # required. Always literal "draft".
status: pending                   # required. Always "pending" while in drafts/pending/.
```

## `draft.md` body sections

A draft cover MUST contain these sections in this order:

````
# Draft: <title>

## 1. Source 정보
- title, url, source_type, captured date, author, language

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

## 3. 파일별 미리보기 (위치)
- `files/concepts/<category>/<id>.md` — short note on what's in it

## 4. 중복/alias 자동 체크 결과
- For each candidate: hit list and dedup decision

## 5. 모호 케이스 — 결정 필요
- For each "ambiguous" candidate: checkbox pair
  - [ ] 같은 거 → 기존 파일 업데이트로 처리
  - [ ] 다른 거 → 새 파일로 처리
  결정: ___________

(Omit this section entirely if there are no ambiguous candidates.)

## 6. 내가 가진 질문
(carried over from source note)

## 7. Review checklist
- [ ] 트리의 개념/언급 구분이 맞나 (병합/제외/추가/이동할 것 표시)
- [ ] <주제>/<세부> 배치가 맞나
- [ ] 정의 1줄이 명확한가
- [ ] 중복/alias 누락 없나
- [ ] 빠뜨린 핵심 개념 없나

## 8. Approve 시 적용될 변경
(human-readable mirror of changes.json)
````

## `changes.json` shape

```json
{
  "actions": [
    {
      "type": "create",
      "from": "files/concepts/<category>/<id>.md",
      "to": "concepts/<category>/<id>.md"
    },
    {
      "type": "update",
      "from": "files/concepts/<category>/<id>.md",
      "to": "concepts/<category>/<id>.md"
    },
    {
      "type": "source-finalize",
      "path": "sources/<source_type>/<source-id>.md"
    },
    {
      "type": "ambiguous-resolution",
      "candidate": "<candidate name>",
      "options": ["same:concepts/<path>.md", "different:concepts/<category>/<id>.md"],
      "default": "different"
    }
  ],
  "commit_message": "kb: ingest <title> (<N> concepts)"
}
```

## Action types

- `create`: copy `from` → `to`. Fails if `to` already exists.
- `update`: copy `from` → `to`, overwriting. Updates frontmatter `updated:` to today.
- `source-finalize`: change source's `status: drafted` to `status: archived`.
- `ambiguous-resolution`: requires user to have checked a box in draft.md §5. `/kb-approve` reads the checked option and converts this action to a real `create` or `update` at apply time.
