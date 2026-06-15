# Knowledge Base MVP 1차 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Bootstrap a Claude Code-driven personal knowledge base repository (`knowledge-repo`) where a single `/kb-ingest <url>` → review → `/kb-approve` cycle produces a versioned, alias-aware concept graph in markdown.

**Architecture:** Plain markdown + YAML frontmatter under a fixed folder convention. All automation is implemented as Claude Code skills under `.claude/skills/`. There is no external service, no database, no test framework beyond shell verification. Schemas live as human-readable docs under `_schemas/`. The user reviews drafts in the `drafts/pending/` directory and approves them with a single command that copies files into `concepts/`, finalizes the source note, regenerates maps, and commits.

**Tech Stack:**
- Markdown + YAML frontmatter
- Claude Code skills (`.claude/skills/<name>/SKILL.md`)
- `yq` (YAML CLI, https://github.com/mikefarah/yq) — required for frontmatter validation
- `ripgrep` (`rg`) — used by skills and verification
- `git`
- No language runtime required

**Implementation root:** `/Users/seonghyun/acloset-agent/base/knowledge-base` (sibling of this plan's `docs/` directory, NOT a separate repo location). The user created this directory in place.

**Design spec:** `docs/superpowers/specs/2026-05-14-knowledge-base-design.md` (this base directory). Open it side-by-side while implementing.

---

## File Structure (created across all tasks)

```
/Users/seonghyun/acloset-agent/base/knowledge-base/
├── README.md                              (Task 1)
├── .gitignore                             (Task 1)
├── .claude/
│   ├── settings.local.json                (Task 1)
│   └── skills/
│       ├── kb-search/SKILL.md             (Task 4)
│       ├── kb-ingest/SKILL.md             (Task 5)
│       ├── kb-approve/SKILL.md            (Task 6)
│       └── kb-reject/SKILL.md             (Task 7)
├── _schemas/
│   ├── concept.md                         (Task 2)
│   ├── source.md                          (Task 2)
│   └── draft.md                           (Task 2)
├── concepts/                              (Task 3)
│   ├── _index.md
│   ├── aws/_index.md
│   ├── distributed-systems/_index.md
│   ├── database/_index.md
│   ├── infra/_index.md
│   ├── k8s/_index.md
│   ├── networking/_index.md
│   └── language/_index.md
├── sources/                               (Task 1)
│   ├── blog/.gitkeep
│   ├── docs/.gitkeep
│   ├── conversation/.gitkeep
│   ├── incident/.gitkeep
│   ├── question/.gitkeep
│   └── note/.gitkeep
├── drafts/                                (Task 1)
│   ├── pending/.gitkeep
│   ├── approved/.gitkeep
│   └── rejected/.gitkeep
├── maps/                                  (Task 1)
│   └── .gitkeep
├── archive-local/                         (Task 1)
│   └── .gitkeep
└── (validated by Task 8, committed in Task 9)
```

Convention: every empty directory contains `.gitkeep` so the tree is preserved through `git add`.

---

## Pre-flight: Prerequisites

- [ ] **Verify required tools**

```bash
which git yq rg
yq --version
```
Expected: three absolute paths printed and `yq` version ≥ `v4.40.0` (older versions lack `--front-matter`). If any missing or too old:
- `git`: install via Xcode CLT or homebrew
- `yq`: `brew install yq` (or `brew upgrade yq`) — mikefarah/yq, NOT kislyuk/yq
- `rg`: `brew install ripgrep`

Do not proceed without all three.

**yq sanity check** — confirm frontmatter parsing works:
```bash
printf -- '---\ntitle: hello\n---\n# body\n' | yq --front-matter=extract '.title' -
```
Expected output: `hello`. If you get an error about `--front-matter`, your yq is too old.

- [ ] **Set shell variable for implementation root**

```bash
export KB="/Users/seonghyun/acloset-agent/base/knowledge-base"
mkdir -p "$(dirname "$KB")"
```
Keep this shell open throughout. Every subsequent command assumes `$KB` is set.

---

## Task 1: Repo skeleton

**Files:**
- Create: `$KB/` (directory)
- Create: `$KB/README.md`
- Create: `$KB/.gitignore`
- Create: `$KB/.claude/settings.local.json`
- Create: `$KB/sources/{blog,docs,conversation,incident,question,note}/.gitkeep`
- Create: `$KB/drafts/{pending,approved,rejected}/.gitkeep`
- Create: `$KB/maps/.gitkeep`
- Create: `$KB/archive-local/.gitkeep`

- [ ] **Step 1: Define the acceptance check**

```bash
cat > /tmp/kb-task1-check.sh <<'EOF'
#!/usr/bin/env bash
set -e
test -d "$KB"
test -f "$KB/README.md"
test -f "$KB/.gitignore"
test -f "$KB/.claude/settings.local.json"
for d in blog docs conversation incident question note; do
  test -f "$KB/sources/$d/.gitkeep"
done
for d in pending approved rejected; do
  test -f "$KB/drafts/$d/.gitkeep"
done
test -f "$KB/maps/.gitkeep"
test -f "$KB/archive-local/.gitkeep"
echo "OK: Task 1 skeleton present"
EOF
chmod +x /tmp/kb-task1-check.sh
```

- [ ] **Step 2: Run check to verify it fails**

```bash
/tmp/kb-task1-check.sh
```
Expected: fails on `test -d "$KB"` because `$KB` does not exist yet.

- [ ] **Step 3: Create the directory tree**

```bash
mkdir -p "$KB"/{.claude,_schemas,concepts,maps,archive-local}
mkdir -p "$KB"/sources/{blog,docs,conversation,incident,question,note}
mkdir -p "$KB"/drafts/{pending,approved,rejected}
for d in "$KB"/sources/*/ "$KB"/drafts/*/ "$KB/maps" "$KB/archive-local"; do
  touch "$d/.gitkeep"
done
```

- [ ] **Step 4: Write `README.md`**

Create `$KB/README.md` with this exact content:

```markdown
# knowledge-repo

A personal knowledge base built on Claude Code skills + markdown.

## Layout

- `concepts/` — canonical, alias-aware concept documents (the knowledge graph)
- `sources/` — metadata-only notes for ingested inputs (no original body)
- `drafts/pending/` — review queue produced by `/kb-ingest`
- `drafts/approved/` — archived review packages (kept indefinitely)
- `drafts/rejected/` — rejected drafts with reasons
- `maps/` — auto-generated indexes (regenerable)
- `archive-local/` — gitignored, optional raw archives
- `_schemas/` — human-readable frontmatter specs

## Commands

Run inside a Claude Code session in this repo:

- `/kb-ingest <url|text>` — produce a draft from a new source
- `/kb-approve drafts/pending/<slug>` — apply draft, commit
- `/kb-reject drafts/pending/<slug> "reason"` — reject draft
- `/kb-search <query>` — search concepts by title/alias

See `docs/specs/` (separate design doc) for the full design.
```

- [ ] **Step 5: Write `.gitignore`**

Create `$KB/.gitignore` with this exact content:

```
archive-local/
*.DS_Store
.idea/
.vscode/
*.swp
```

- [ ] **Step 6: Write `.claude/settings.local.json`**

This preauthorizes the file/shell operations the skills will run so the user is not prompted repeatedly. Create `$KB/.claude/settings.local.json` with this exact content:

```json
{
  "permissions": {
    "allow": [
      "Bash(ls:*)",
      "Bash(cat:*)",
      "Bash(mkdir:*)",
      "Bash(mv:*)",
      "Bash(cp:*)",
      "Bash(rm:*)",
      "Bash(rg:*)",
      "Bash(yq:*)",
      "Bash(git add:*)",
      "Bash(git status:*)",
      "Bash(git diff:*)",
      "Bash(git commit:*)",
      "Bash(git log:*)",
      "WebFetch"
    ]
  }
}
```

- [ ] **Step 7: Run check to verify it passes**

```bash
/tmp/kb-task1-check.sh
```
Expected: prints `OK: Task 1 skeleton present`.

- [ ] **Step 8: Commit (after Task 9 sets up git; for now stage mentally)**

Git is initialized in Task 9. Do not run `git init` yet — we want a single first commit that contains the full bootstrap. Move on to Task 2.

---

## Task 2: Frontmatter schemas

**Files:**
- Create: `$KB/_schemas/concept.md`
- Create: `$KB/_schemas/source.md`
- Create: `$KB/_schemas/draft.md`

These are human-readable references. Skills will read them when generating drafts to remind themselves of required fields.

- [ ] **Step 1: Define acceptance check**

```bash
cat > /tmp/kb-task2-check.sh <<'EOF'
#!/usr/bin/env bash
set -e
for f in concept source draft; do
  test -s "$KB/_schemas/$f.md"
  # Each schema must contain a yaml fence
  grep -q '^```yaml' "$KB/_schemas/$f.md"
done
echo "OK: Task 2 schemas present"
EOF
chmod +x /tmp/kb-task2-check.sh
```

- [ ] **Step 2: Run check to verify it fails**

```bash
/tmp/kb-task2-check.sh
```
Expected: fails on `test -s "$KB/_schemas/concept.md"`.

- [ ] **Step 3: Write `_schemas/concept.md`**

Create `$KB/_schemas/concept.md` with this exact content:

````markdown
# Concept frontmatter schema

Every file under `concepts/**/*.md` (except `_index.md`) MUST have this frontmatter.

```yaml
id: <kebab-case-string>          # required. Unique within its folder.
title: <human-readable-string>   # required. The canonical name.
aliases:                          # required (may be empty list).
  - <variant 1>
  - <variant 2>
category: <folder/path>           # required. Mirrors the parent folder path under concepts/.
type: concept                     # required. Always literal "concept".
parents:                          # required (may be empty list). Semantic upstream concepts.
  - <category/path/id>
children:                         # required (may be empty list). Semantic downstream concepts.
  - <category/path/id>
related:                          # required (may be empty list). Sibling/related concepts.
  - <category/path/id>
sources:                          # required (may be empty list). Source IDs that built this concept.
  - <source_type>/<source-id>
created: YYYY-MM-DD               # required.
updated: YYYY-MM-DD               # required.
```

## Body sections (template)

```
# <title>

## 정의
> One-sentence definition.

## 왜 존재하는가

## 어떤 문제를 해결하는가

## 핵심 특징

## 장점

## 단점 / 트레이드오프

## 실무 사용 사례

## 주의할 점

## 관련 개념
- [[<category/path/id>|<display name>]]

## 관련 Source
- [[sources/<source_type>/<source-id>]]
```

## Wikilink format

Body links use wikilinks: `[[category/path/id|display]]` or just `[[category/path/id]]`.

## Validation

A concept file passes validation if:
- All required frontmatter fields are present and non-empty (where applicable; list fields may be `[]`).
- `id` matches the filename without `.md`.
- `category` matches the parent folder path under `concepts/`.
- `created` and `updated` parse as ISO dates.
- All referenced paths in `parents`, `children`, `related`, `sources` exist OR are explicitly marked TBD.
````

- [ ] **Step 4: Write `_schemas/source.md`**

Create `$KB/_schemas/source.md` with this exact content:

````markdown
# Source frontmatter schema

Every file under `sources/**/*.md` (except `.gitkeep`) MUST have this frontmatter.

```yaml
id: <YYYY-MM-DD-slug>             # required. Matches filename without .md.
title: <string>                   # required.
source_type: <blog|docs|conversation|incident|question|note>   # required.
url: <https url or empty>          # required field (may be empty string for offline notes).
author: <string or empty>          # required field.
published: <YYYY-MM-DD or empty>   # required field. Date the original was published, if known.
captured: <YYYY-MM-DD>             # required. Date you ingested it.
language: <ko|en|...>              # required.
type: source                       # required. Always literal "source".
extracted_concepts:                # required (may be empty). Concept IDs this source created or updated.
  - <category/path/id>
related_concepts:                  # required (may be empty). Existing concepts referenced.
  - <category/path/id>
status: <captured|drafted|archived>  # required. Lifecycle state.
local_archive: <path or empty>     # required field. Optional path under archive-local/.
```

## Body sections (template)

```
## 요약
(2-3 sentences)

## 핵심 주장
- claim 1
- claim 2

## 내가 가진 질문
- Q1
- Q2

## 추출된 개념
- ✅ <category/path/id> (new)
- ✏️ <category/path/id> (updated: <what changed>)

## 메모
(free-form)
```

## Important

**The original article body is NOT included.** Only metadata + your reactions.

If you want to keep the original, put it under `archive-local/<id>.html` and set the `local_archive` field; this is gitignored.
````

- [ ] **Step 5: Write `_schemas/draft.md`**

Create `$KB/_schemas/draft.md` with this exact content:

````markdown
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

```
# Draft: <title>

## 1. Source 정보
- title, url, source_type, captured date, author, language

## 2. 변경 사항 요약
- New concepts: <list>
- Updated concepts: <list>
- Proposed tree (depth ≤ 3, ASCII)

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
- [ ] 개념 분해 입자도 적절한가
- [ ] 중복/alias 누락 없나
- [ ] parents/children 정확한가
- [ ] 정의 1줄로 명확한가
- [ ] 누락된 trade-off 없나

## 8. Approve 시 적용될 변경
(human-readable mirror of changes.json)
```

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
````

- [ ] **Step 6: Run check to verify it passes**

```bash
/tmp/kb-task2-check.sh
```
Expected: prints `OK: Task 2 schemas present`.

---

## Task 3: Category skeleton

**Files:**
- Create: `$KB/concepts/_index.md`
- Create: `$KB/concepts/{aws,distributed-systems,database,infra,k8s,networking,language}/_index.md`

`_index.md` files are placeholder category descriptions; over time they become category overviews.

- [ ] **Step 1: Define acceptance check**

```bash
cat > /tmp/kb-task3-check.sh <<'EOF'
#!/usr/bin/env bash
set -e
test -f "$KB/concepts/_index.md"
for c in aws distributed-systems database infra k8s networking language; do
  test -f "$KB/concepts/$c/_index.md"
done
echo "OK: Task 3 category skeleton present"
EOF
chmod +x /tmp/kb-task3-check.sh
```

- [ ] **Step 2: Run check to verify it fails**

```bash
/tmp/kb-task3-check.sh
```
Expected: fails on `test -f "$KB/concepts/_index.md"`.

- [ ] **Step 3: Create top-level `concepts/_index.md`**

```bash
cat > "$KB/concepts/_index.md" <<'EOF'
# Concepts

Top-level categories:

- [aws](aws/_index.md) — AWS services and patterns
- [distributed-systems](distributed-systems/_index.md) — Generic distributed-systems concepts
- [database](database/_index.md) — Relational and non-relational DB concepts
- [infra](infra/_index.md) — Infrastructure, Linux, networking-adjacent
- [k8s](k8s/_index.md) — Kubernetes concepts
- [networking](networking/_index.md) — TCP, HTTP, DNS, TLS, etc.
- [language](language/_index.md) — Programming language concepts

Categories are mutable — add, rename, or split as your knowledge grows.
EOF
```

- [ ] **Step 4: Create per-category `_index.md` files**

```bash
for c in aws distributed-systems database infra k8s networking language; do
  mkdir -p "$KB/concepts/$c"
  cat > "$KB/concepts/$c/_index.md" <<EOF
# ${c}

(Concepts in this category will appear here.)
EOF
done
```

- [ ] **Step 5: Run check to verify it passes**

```bash
/tmp/kb-task3-check.sh
```
Expected: prints `OK: Task 3 category skeleton present`.

---

## Task 4: `/kb-search` skill (simplest; foundation for others)

**Files:**
- Create: `$KB/.claude/skills/kb-search/SKILL.md`

- [ ] **Step 1: Define acceptance check**

```bash
cat > /tmp/kb-task4-check.sh <<'EOF'
#!/usr/bin/env bash
set -e
F="$KB/.claude/skills/kb-search/SKILL.md"
test -f "$F"
# Must have YAML frontmatter with name: kb-search
yq --front-matter=extract '.name' "$F" | grep -q '^kb-search$'
yq --front-matter=extract '.description' "$F" | grep -q .
# Must reference the search algorithm
grep -q 'priority order' "$F"
echo "OK: Task 4 kb-search skill present"
EOF
chmod +x /tmp/kb-task4-check.sh
```

Note: `yq --front-matter=extract '.name' file.md` extracts the frontmatter field; see https://mikefarah.gitbook.io/yq/.

- [ ] **Step 2: Run check to verify it fails**

```bash
/tmp/kb-task4-check.sh
```
Expected: fails on `test -f`.

- [ ] **Step 3: Write the skill**

```bash
mkdir -p "$KB/.claude/skills/kb-search"
```

Create `$KB/.claude/skills/kb-search/SKILL.md` with this exact content:

````markdown
---
name: kb-search
description: Use to search existing concepts in the knowledge base by title, alias, or category. Returns matching concept paths and metadata. Invoked as `/kb-search <query>`.
---

# kb-search

Search `concepts/**/*.md` for documents matching a query. Use this:
- before ingesting, to spot duplicates
- to find concept paths for linking
- to explore what's already in the graph

## Input

The user provides a query string: `/kb-search <query>`.

Query may be a phrase ("Message Group ID"), a single word ("SQS"), or a slug-like form ("sqs-fifo-queue").

## Algorithm

1. **Normalize**:
   - `q_lower` = lowercase, trimmed
   - `q_slug` = `q_lower` with spaces and underscores replaced by hyphens
2. **Search in priority order** (stop after first non-empty priority level, OR collect all and rank — see Output):

   a. **Filename match**: any `concepts/**/<q_slug>.md`
   b. **Frontmatter `title` exact (case-insensitive)**: `yq --front-matter=extract '.title' concepts/**/*.md` then match against `q_lower`
   c. **Frontmatter `aliases` exact (case-insensitive)**: same, but iterate `.aliases[]`
   d. **Frontmatter `title` substring**
   e. **Frontmatter `aliases` substring**
   f. **Body grep** (fallback): `rg -l -i "<q_lower>" $KB/concepts`

3. For each match, collect: path, title, aliases, category, body first non-empty line after the frontmatter.

## Implementation

Run, in this order, using shell:

```bash
KB="${KB:-/Users/seonghyun/acloset-agent/base/knowledge-base}"
q="$1"
q_lower=$(echo "$q" | tr '[:upper:]' '[:lower:]' | sed 's/^ *//; s/ *$//')
q_slug=$(echo "$q_lower" | tr ' _' '-')

# Priority a: filename
rg --files "$KB/concepts" -g '*.md' | rg -i "/${q_slug}\.md$" || true

# Priority b/c/d/e: frontmatter via yq across all concept files
# (Excluded: _index.md, since they have no frontmatter.)
for f in $(rg --files "$KB/concepts" -g '*.md' | rg -v '_index.md$'); do
  title=$(yq --front-matter=extract '.title // ""' "$f" 2>/dev/null | tr '[:upper:]' '[:lower:]')
  aliases=$(yq --front-matter=extract '.aliases[] // ""' "$f" 2>/dev/null | tr '[:upper:]' '[:lower:]')
  # exact title
  if [ "$title" = "$q_lower" ]; then echo "TITLE_EXACT $f"; continue; fi
  # exact alias
  if echo "$aliases" | grep -Fxq "$q_lower"; then echo "ALIAS_EXACT $f"; continue; fi
  # substring title
  if echo "$title" | grep -Fq "$q_lower"; then echo "TITLE_SUB $f"; continue; fi
  # substring alias
  if echo "$aliases" | grep -Fq "$q_lower"; then echo "ALIAS_SUB $f"; continue; fi
done

# Priority f: body grep, only if everything above was empty
# (Decide based on accumulated results.)
```

## Output format

Print one match per line:

```
<priority>: <path-relative-to-KB> | <title> | aliases: <comma-separated> | category: <cat>
  > <body first line>
```

If zero matches: `(no matches for "<query>")`.

If more than 10 matches: show top 10 by priority and append `... and <N> more`.

## Notes

- Always use `KB="${KB:-/Users/seonghyun/acloset-agent/base/knowledge-base}"` at the top.
- Tolerate missing frontmatter (e.g., `_index.md` files): swallow `yq` errors and skip.
- This is the primary "duplicate detection" for `/kb-ingest`. Be consistent and predictable.
````

- [ ] **Step 4: Run check to verify it passes**

```bash
/tmp/kb-task4-check.sh
```
Expected: prints `OK: Task 4 kb-search skill present`.

---

## Task 5: `/kb-ingest` skill

**Files:**
- Create: `$KB/.claude/skills/kb-ingest/SKILL.md`

This is the largest skill. It orchestrates: input normalization → LLM source-analysis → existing concept search (delegates to `/kb-search`) → LLM dedup-judgment → LLM draft-generation → file writes.

- [ ] **Step 1: Define acceptance check**

```bash
cat > /tmp/kb-task5-check.sh <<'EOF'
#!/usr/bin/env bash
set -e
F="$KB/.claude/skills/kb-ingest/SKILL.md"
test -f "$F"
yq --front-matter=extract '.name' "$F" | grep -q '^kb-ingest$'
yq --front-matter=extract '.description' "$F" | grep -q .
# Must reference the three phases / prompts
grep -q 'source-analysis' "$F"
grep -q 'dedup-judgment' "$F"
grep -q 'draft-generation' "$F"
echo "OK: Task 5 kb-ingest skill present"
EOF
chmod +x /tmp/kb-task5-check.sh
```

- [ ] **Step 2: Run check to verify it fails**

```bash
/tmp/kb-task5-check.sh
```
Expected: fails on `test -f`.

- [ ] **Step 3: Write the skill**

```bash
mkdir -p "$KB/.claude/skills/kb-ingest"
```

Create `$KB/.claude/skills/kb-ingest/SKILL.md` with this exact content:

````markdown
---
name: kb-ingest
description: Use to ingest a URL, text file, or pasted text into the knowledge base. Produces a source note + draft package for review. Invoked as `/kb-ingest <url|filepath|text>` with optional `--type=<type>` and `--lang=<lang>` flags.
---

# kb-ingest

Ingest a new source into the knowledge base. Produces:
1. A source note at `sources/<type>/<YYYY-MM-DD>-<slug>.md` (with `status: drafted`).
2. A draft package at `drafts/pending/<YYYY-MM-DD>-<slug>/` containing:
   - `draft.md` (review cover)
   - `changes.json` (approve actions)
   - `files/concepts/.../*.md` (concept files ready to move)

The user then reviews and runs `/kb-approve <draft-dir>` or `/kb-reject <draft-dir> "reason"`.

## Setup

```bash
KB="${KB:-/Users/seonghyun/acloset-agent/base/knowledge-base}"
cd "$KB"
```

## Input

- `/kb-ingest <url>` — URL: fetch and parse with WebFetch.
- `/kb-ingest <filepath>` — local text/markdown file: read directly.
- `/kb-ingest <text...>` — inline text: use as body.

Optional flags:
- `--type=blog|docs|conversation|incident|question|note` (default: `blog` if URL, `note` otherwise)
- `--lang=ko|en` (default: detect from content; fall back to `ko`)

## Phase 1: Normalize input

Build a struct:
```
input = {
  title:     string,
  url:       string | null,
  author:    string | null,
  published: YYYY-MM-DD | null,
  captured:  YYYY-MM-DD (today),
  body_text: string,
  language:  "ko" | "en" | ...,
  source_type: as flagged or defaulted
}
```

How:
- **URL**: Use `WebFetch` with prompt: "Extract the page's main article text, title, author, and published date. Return as JSON with keys: title, body_text, author, published. If a field is unknown, set it to null. Strip nav/footer/comments."
- **Filepath**: Read the file. Title = first `# ` heading or filename without extension. body_text = file contents.
- **Inline text**: Ask the user "What's the title for this note?" if not obvious; body_text = the pasted text.

Detect language: if any Korean characters → `ko`, else `en`.

## Phase 2: Compute slug + duplicate check

```bash
slug=$(echo "$title" | tr '[:upper:]' '[:lower:]' | sed -E 's/[^a-z0-9가-힣]+/-/g; s/^-//; s/-$//' | cut -c1-60)
today=$(date +%Y-%m-%d)
source_path="sources/$source_type/$today-$slug.md"
```

Duplicate check:
- If `source_path` already exists → abort with: `❌ Already ingested: $source_path`
- If URL is non-null, run `rg -l "^url: $url$" sources/` → if any hit, abort with: `❌ URL already ingested: <hit>`

## Phase 3: LLM call — `source-analysis`

Run this prompt as a Claude task (you, the current Claude, run this inline; do not call any external API):

```
ROLE
You are an analyst building a senior developer's personal knowledge base.

INPUTS
- title: <title>
- url: <url or empty>
- author: <author or empty>
- published: <date or empty>
- language: <ko|en>
- body_text: <body_text>

RULES
- DO NOT include the original body in your output (copyright + redundancy).
- key_claims: only what the article explicitly asserts. Inferences go in open_questions if relevant.
- open_questions: deeper questions a senior developer would ask after reading.
  Use concrete technical terms, not vague phrasing.
- candidate_concepts: AGGRESSIVELY DECOMPOSE.
  Every named technical term is a candidate. Granularity is a human decision later.
- For each candidate include:
  - name: canonical-looking name (the most formal form)
  - aliases: list of variants seen in the body or commonly used
  - blurb: a one-sentence definition (your best attempt)
  - parents_guess: list of likely parent concept paths under a category like aws/sqs

OUTPUT
Valid JSON only. Schema:
{
  "summary": string (2-3 sentences),
  "key_claims": [string],
  "open_questions": [string],
  "candidate_concepts": [
    {
      "name": string,
      "aliases": [string],
      "blurb": string,
      "parents_guess": [string]
    }
  ]
}
```

Parse the response as JSON. If parsing fails, retry once with the message "Return strict JSON only. Previous response was unparseable." If still failing, abort and report the error.

## Phase 4: Existing concept search (deterministic)

For each `candidate.name` and each `candidate.aliases[i]`:
- Invoke `/kb-search` logic (read `$KB/.claude/skills/kb-search/SKILL.md` and run the same algorithm) with the term as query.
- Collect `hits = unique list of paths returned`.

Augment each candidate:
```
candidate.hits = [<path>, ...]
```

## Phase 5: LLM call — `dedup-judgment` (only for candidates with hits)

For each candidate where `len(hits) > 0`, run one LLM call:

```
ROLE
Decide whether a new candidate concept is the same as one of several existing concepts.

CANDIDATE
- name: <candidate.name>
- aliases: <candidate.aliases>
- blurb: <candidate.blurb>
- parents_guess: <candidate.parents_guess>

EXISTING HITS (one or more — return one decision per hit)
For each hit:
- path: <hit path relative to concepts/>
- frontmatter: <YAML of the hit's frontmatter>
- body_excerpt: <first 300 chars of the hit's body>

RULES
- "same": same concept. Update the existing file, don't make a new one.
- "merge-as-alias": same essence; candidate's name is a more canonical/formal form.
  Add candidate's name as an alias on the existing file.
- "different": semantically different concept. Create a new file.
- "ambiguous": the spec is unclear. DO NOT auto-decide. Surface to the user.
  Use this WHENEVER you would otherwise be guessing.

OUTPUT
Valid JSON. Schema:
{
  "judgments": [
    {
      "hit_path": string,
      "decision": "same" | "different" | "merge-as-alias" | "ambiguous",
      "reason": string,
      "target_path": string  // for same/merge-as-alias: the hit_path; for different: a new path; for ambiguous: a suggested new path
    }
  ]
}
```

Aggregate per-candidate outcome:
- If any judgment is `same` → candidate resolves to `update target_path`
- Else if any judgment is `merge-as-alias` → candidate resolves to `update target_path with alias added`
- Else if any judgment is `ambiguous` → candidate is ambiguous; record both options for draft.md §5
- Else (`all different`) → candidate is new at the best-guess path

For candidates with `len(hits) == 0`, they are new by default.

## Phase 6: LLM call — `draft-generation`

Run this prompt with the full accumulated context:

```
ROLE
Generate a review-ready draft package for the user.

CONTEXT
- summary, key_claims, open_questions, candidate_concepts (with hits and per-candidate outcomes)
- For "update" candidates: include the current body of the target concept file so you can produce the merged final body.

PRODUCE the following files (return as a JSON dict of relative-path → file content):

1. sources/<source_type>/<source-id>.md
   - Frontmatter per _schemas/source.md (status: drafted).
   - Body: 요약, 핵심 주장, 내가 가진 질문, 추출된 개념 (✅ new vs ✏️ updated), 메모 (empty).

2. drafts/pending/<source-id>/draft.md
   - Frontmatter per _schemas/draft.md.
   - Body: 8 sections per the schema.
   - Section 5 only present if there are ambiguous candidates.
   - Section 8 mirrors changes.json in human-readable form.

3. drafts/pending/<source-id>/files/concepts/<category>/<id>.md (one per affected concept)
   - For new candidates: frontmatter per _schemas/concept.md + body template, partially filled where confident.
     Use "TBD: 사람 확인" markers in body sections you cannot fill confidently.
   - For update candidates: merge the existing body with new content for the relevant sections; result is the FINAL body (not a diff).

4. drafts/pending/<source-id>/changes.json
   - Actions list per _schemas/draft.md.
   - For each new concept: { type: "create", from, to }.
   - For each update: { type: "update", from, to }.
   - One source-finalize action: { type: "source-finalize", path: source_path }.
   - For each ambiguous candidate:
     { type: "ambiguous-resolution", candidate, options: ["same:<existing path>", "different:<new path>"], default: "different" }
   - commit_message: "kb: ingest <title> (<N> concepts)" where N is total create + update.

RULES
- Use wikilinks `[[category/path/id]]` in concept bodies.
- aliases in concept frontmatter: include ALL aliases from candidate.aliases, plus the original `name` if `title` differs.
- parents/children/related: fill from candidate.parents_guess and any related candidates in this batch; leave [] if none.
- created and updated: today (YYYY-MM-DD).

OUTPUT
JSON dict:
{
  "<relative-path-1>": "<file content as string>",
  "<relative-path-2>": "<file content as string>",
  ...
}
```

Parse JSON. For each key (path) and value (content), write the file. Create parent directories as needed.

## Phase 7: Report

Print to the conversation:

```
✅ Ingest complete.

Source:  sources/<type>/<id>.md
Draft:   drafts/pending/<id>/draft.md

<N_create> new concept(s), <N_update> updated, <N_ambig> ambiguous.

Next:
1. Open drafts/pending/<id>/draft.md
2. Edit files in drafts/pending/<id>/files/ as needed
3. Resolve any ambiguous candidates (§5 of draft.md)
4. /kb-approve drafts/pending/<id>
   or
   /kb-reject drafts/pending/<id> "reason"
```

## Error handling

If any LLM JSON parse fails on retry, abort. Do not write partial files. Print:
`❌ LLM output unparseable at phase <N>. No files written. Try again.`

If `WebFetch` fails or returns empty body, abort: `❌ Could not fetch URL.`
````

- [ ] **Step 4: Run check to verify it passes**

```bash
/tmp/kb-task5-check.sh
```
Expected: prints `OK: Task 5 kb-ingest skill present`.

---

## Task 6: `/kb-approve` skill

**Files:**
- Create: `$KB/.claude/skills/kb-approve/SKILL.md`

- [ ] **Step 1: Define acceptance check**

```bash
cat > /tmp/kb-task6-check.sh <<'EOF'
#!/usr/bin/env bash
set -e
F="$KB/.claude/skills/kb-approve/SKILL.md"
test -f "$F"
yq --front-matter=extract '.name' "$F" | grep -q '^kb-approve$'
grep -q 'changes.json' "$F"
grep -q 'source-finalize' "$F"
grep -q 'atomic' "$F"
echo "OK: Task 6 kb-approve skill present"
EOF
chmod +x /tmp/kb-task6-check.sh
```

- [ ] **Step 2: Run check to verify it fails**

```bash
/tmp/kb-task6-check.sh
```
Expected: fails on `test -f`.

- [ ] **Step 3: Write the skill**

```bash
mkdir -p "$KB/.claude/skills/kb-approve"
```

Create `$KB/.claude/skills/kb-approve/SKILL.md` with this exact content:

````markdown
---
name: kb-approve
description: Use to approve a draft package and apply its changes to the knowledge base. Invoked as `/kb-approve <path-to-drafts/pending/...>`. Atomic — all actions succeed or none do. Commits to git on success.
---

# kb-approve

Apply a draft package to `concepts/`, finalize the source note, regenerate inline maps, archive the draft directory, and create a single git commit.

## Setup

```bash
KB="${KB:-/Users/seonghyun/acloset-agent/base/knowledge-base}"
cd "$KB"
DRAFT_DIR="$1"   # e.g., drafts/pending/2026-05-14-sqs-message-group
```

## Phase 1: Preflight

1. Verify `$DRAFT_DIR` exists and contains `draft.md` and `changes.json`. If not, abort with a clear error.
2. Verify `draft.md` frontmatter has `status: pending`. If not, abort: `❌ Not pending.`
3. Parse `changes.json` with `yq` or `jq`. Validate top-level keys: `actions`, `commit_message`.

## Phase 2: Resolve ambiguous candidates

For each action with `type: "ambiguous-resolution"`:

1. Read `draft.md` and find the matching candidate's checkbox lines (§5).
2. Exactly one of `같은 거` / `다른 거` should be checked (`- [x]`).
3. If neither or both are checked, abort: `❌ Ambiguous candidate "<name>" has no resolution checked in draft.md §5. Resolve and retry.`
4. Based on the chosen option, **rewrite this action in memory** to a concrete `update` or `create` action targeting the chosen path. If the resolution chose an existing path (`same:...`), the `from` field should point to the file under `<draft-dir>/files/concepts/...` that represents that concept's merged final body. If no such file exists (because the draft generator didn't produce one), abort: `❌ No merged file for "<name>" under <draft-dir>/files/. Edit the draft and retry.`

## Phase 3: Atomicity guard

Stage all writes first, commit to disk only after all checks pass.

1. Build a list of (src, dst) tuples for every `create` / `update` action.
2. For `create` actions: verify `dst` does NOT exist. If it does, abort: `❌ create conflict: <dst> already exists. Did you mean update?`
3. For `update` actions: verify `dst` exists. If not, abort: `❌ update target missing: <dst>.`
4. Validate every `from` file under `<draft-dir>/files/` exists and has parseable frontmatter (`yq --front-matter=extract '.title' <from>` succeeds).
5. Validate source-finalize: verify the source file exists and currently has `status: drafted`.

If any check fails, abort with the error. No filesystem changes have been made yet.

## Phase 4: Apply

In order:

1. For each `create` / `update` action:
   - Ensure `dst` parent dir exists: `mkdir -p $(dirname dst)`.
   - Copy `<draft-dir>/<from>` to `dst`.
   - Update the destination's frontmatter `updated:` to today: `TODAY=$(date +%Y-%m-%d) yq -i --front-matter=process '.updated = strenv(TODAY)' "$dst"`.

2. For the source-finalize action:
   - In the source file, change `status: drafted` to `status: archived`: `yq -i --front-matter=process '.status = "archived"' "$source"`.

3. Regenerate inline maps (1차 minimal version):
   - `maps/aliases.md`: scan all `concepts/**/*.md` (excluding `_index.md`), produce a sorted table of `<alias> → <concept path>` from every alias in every concept's `aliases` field.
   - `maps/source-concept.md`: scan all `sources/**/*.md`, produce a list of `<source id> → [<extracted_concepts>]`.
   - `maps/concept-source.md`: invert the above.
   - `maps/orphans.md`: list concepts with empty `sources:` field; list sources whose `extracted_concepts:` field is empty.
   - See "Map generation details" below for exact shell.

4. Move the draft directory:
   - `mv "$DRAFT_DIR" "$KB/drafts/approved/$(basename "$DRAFT_DIR")"`.

## Phase 5: Commit

```bash
cd "$KB"
git add -A
git commit -m "$COMMIT_MESSAGE"
```

Where `$COMMIT_MESSAGE` is `changes.json.commit_message`.

If `git commit` fails (e.g., nothing staged), abort with the git error.

## Phase 6: Report

```
✅ Approved: <draft-dir basename>
  Created:  <N>
  Updated:  <N>
  Source finalized: <source-id>
  Maps regenerated.
  Commit: <short SHA> "<commit message>"

Archived: drafts/approved/<basename>
```

## Map generation details

### `maps/aliases.md`

```bash
# For each concept file, emit one row per alias.
{
  echo "# Aliases"
  echo
  echo "| Alias | Canonical |"
  echo "|---|---|"
  for f in $(rg --files "$KB/concepts" -g '*.md' | rg -v '_index.md$'); do
    rel="${f#$KB/}"
    yq --front-matter=extract '.aliases[]? // ""' "$f" 2>/dev/null | while read -r alias; do
      [ -z "$alias" ] && continue
      echo "| $alias | $rel |"
    done
    # Also include title itself
    title=$(yq --front-matter=extract '.title // ""' "$f" 2>/dev/null)
    [ -n "$title" ] && echo "| $title | $rel |"
  done | sort -u
} > "$KB/maps/aliases.md"
```

### `maps/source-concept.md`

```bash
{
  echo "# Source → Concepts"
  echo
  for f in $(rg --files "$KB/sources" -g '*.md'); do
    rel="${f#$KB/}"
    title=$(yq --front-matter=extract '.title // ""' "$f" 2>/dev/null)
    echo "## $rel — $title"
    yq --front-matter=extract '.extracted_concepts[]? // ""' "$f" 2>/dev/null | while read -r c; do
      [ -n "$c" ] && echo "- [[$c]]"
    done
    echo
  done
} > "$KB/maps/source-concept.md"
```

### `maps/concept-source.md`

```bash
{
  echo "# Concept → Sources"
  echo
  for f in $(rg --files "$KB/concepts" -g '*.md' | rg -v '_index.md$'); do
    rel="${f#$KB/}"
    title=$(yq --front-matter=extract '.title // ""' "$f" 2>/dev/null)
    echo "## $rel — $title"
    yq --front-matter=extract '.sources[]? // ""' "$f" 2>/dev/null | while read -r s; do
      [ -n "$s" ] && echo "- [[sources/$s]]"
    done
    echo
  done
} > "$KB/maps/concept-source.md"
```

### `maps/orphans.md`

```bash
{
  echo "# Orphans"
  echo
  echo "## Concepts with no source"
  for f in $(rg --files "$KB/concepts" -g '*.md' | rg -v '_index.md$'); do
    n=$(yq --front-matter=extract '.sources | length' "$f" 2>/dev/null)
    [ "$n" = "0" ] && echo "- ${f#$KB/}"
  done
  echo
  echo "## Sources with no extracted_concepts"
  for f in $(rg --files "$KB/sources" -g '*.md'); do
    n=$(yq --front-matter=extract '.extracted_concepts | length' "$f" 2>/dev/null)
    [ "$n" = "0" ] && echo "- ${f#$KB/}"
  done
} > "$KB/maps/orphans.md"
```

## Atomic guarantee

If any step in Phase 4 fails, do NOT auto-roll-back. Instead:
1. Abort with: `❌ Apply failed at step <N>. Partial state may exist.`
2. Print a recovery command: `git checkout -- . && git clean -fd` to restore.
3. The user can then re-run `/kb-approve` after fixing the issue.

This is acceptable for 1차 because the apply phase only runs after a thorough preflight; failures here are rare and the user can recover from git's working tree.
````

- [ ] **Step 4: Run check to verify it passes**

```bash
/tmp/kb-task6-check.sh
```
Expected: prints `OK: Task 6 kb-approve skill present`.

---

## Task 7: `/kb-reject` skill

**Files:**
- Create: `$KB/.claude/skills/kb-reject/SKILL.md`

- [ ] **Step 1: Define acceptance check**

```bash
cat > /tmp/kb-task7-check.sh <<'EOF'
#!/usr/bin/env bash
set -e
F="$KB/.claude/skills/kb-reject/SKILL.md"
test -f "$F"
yq --front-matter=extract '.name' "$F" | grep -q '^kb-reject$'
grep -q 'REASON.md' "$F"
echo "OK: Task 7 kb-reject skill present"
EOF
chmod +x /tmp/kb-task7-check.sh
```

- [ ] **Step 2: Run check to verify it fails**

```bash
/tmp/kb-task7-check.sh
```
Expected: fails on `test -f`.

- [ ] **Step 3: Write the skill**

```bash
mkdir -p "$KB/.claude/skills/kb-reject"
```

Create `$KB/.claude/skills/kb-reject/SKILL.md` with this exact content:

````markdown
---
name: kb-reject
description: Use to reject a draft package and move it to drafts/rejected with a recorded reason. Invoked as `/kb-reject <draft-dir> "reason"`. Also unwinds the source note (deletes it, since it was never approved).
---

# kb-reject

Mark a draft as rejected. The draft directory moves to `drafts/rejected/`, with a `REASON.md` file recording why. The associated source note is deleted, because its status was `drafted` and the work was never accepted.

## Setup

```bash
KB="${KB:-/Users/seonghyun/acloset-agent/base/knowledge-base}"
cd "$KB"
DRAFT_DIR="$1"
REASON="$2"
```

## Phase 1: Preflight

1. Verify `$DRAFT_DIR` exists and contains `draft.md`. If not, abort.
2. Verify `$REASON` is non-empty. If empty, abort: `❌ Reason required. Usage: /kb-reject <draft-dir> "reason"`.
3. Read `draft.md` frontmatter; extract `draft_for` (the source ID).

## Phase 2: Move + record

```bash
target="$KB/drafts/rejected/$(basename "$DRAFT_DIR")"
mv "$DRAFT_DIR" "$target"
cat > "$target/REASON.md" <<EOF
# Rejection reason

Date: $(date +%Y-%m-%d)
Reason: $REASON
EOF
```

## Phase 3: Unwind source note

Locate the source note via `draft_for` frontmatter:
```bash
source_path="sources/${DRAFT_FOR}.md"
```

If the source file exists AND its `status` is `drafted`, delete it:
```bash
status=$(yq --front-matter=extract '.status // ""' "$KB/$source_path" 2>/dev/null)
if [ "$status" = "drafted" ]; then
  rm "$KB/$source_path"
fi
```

If status is anything else (e.g., `archived` — which shouldn't happen for a pending draft), leave it alone and warn.

## Phase 4: Commit

```bash
git add -A
git commit -m "kb: reject draft $(basename "$DRAFT_DIR") — $REASON"
```

## Phase 5: Report

```
🗑  Rejected: <draft-dir basename>
  Reason: <reason>
  Source note removed: <source-path or "(none)">
  Moved to: drafts/rejected/<basename>
```
````

- [ ] **Step 4: Run check to verify it passes**

```bash
/tmp/kb-task7-check.sh
```
Expected: prints `OK: Task 7 kb-reject skill present`.

---

## Task 8: End-to-end validation

**Files:**
- None new. Exercises the skills against a real input.

This task validates the whole pipeline before the final commit. Use a publicly available, simple article so the result is reproducible.

- [ ] **Step 1: Initialize git so commits can happen during validation**

(We initialize git here, before Task 9's "first push", because `/kb-approve` does a commit and we need a repo to commit into. Task 9 covers the remote push.)

```bash
cd "$KB"
git init -b main
git add -A
git commit -m "chore: bootstrap knowledge-repo skeleton"
```

- [ ] **Step 2: Run `/kb-ingest` on a sample source**

Open a Claude Code session in `$KB`. In the session, run:

```
/kb-ingest https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-message-groups.html
```

(Or substitute any other concrete URL of interest. The point is to exercise the pipeline once.)

Expected after the skill finishes:
- A new file at `sources/blog/<today>-<slug>.md` with `status: drafted`.
- A new directory at `drafts/pending/<today>-<slug>/` containing `draft.md`, `changes.json`, and one or more files under `files/concepts/`.

Verify with:
```bash
ls "$KB/sources/blog/"
ls "$KB/drafts/pending/"
```

- [ ] **Step 3: Inspect the draft**

```bash
DRAFT=$(ls -t "$KB/drafts/pending/" | head -1)
cat "$KB/drafts/pending/$DRAFT/draft.md"
cat "$KB/drafts/pending/$DRAFT/changes.json"
ls "$KB/drafts/pending/$DRAFT/files/concepts/"
```

Manually verify:
- [ ] §1 has accurate source info
- [ ] §2 lists new/updated concepts plausibly
- [ ] §3 lists the files under `files/`
- [ ] §4 has dedup decisions (empty hits is fine since this is the first ingest)
- [ ] §5 exists ONLY if there are ambiguous candidates
- [ ] §7 checklist is present
- [ ] `changes.json` is valid JSON: `cat "$KB/drafts/pending/$DRAFT/changes.json" | yq -p json -o yaml`

If any field is wrong, edit the draft files directly. (This is the intended workflow.)

- [ ] **Step 4: Optionally resolve any ambiguous candidates**

If §5 of `draft.md` lists ambiguous candidates, check exactly one box per candidate:
```
- [x] 같은 거 → 기존 파일 업데이트로 처리
- [ ] 다른 거 → 새 파일로 처리
```

- [ ] **Step 5: Run `/kb-approve`**

In the Claude Code session:

```
/kb-approve drafts/pending/<the-slug>
```

Expected:
- Files from `files/concepts/` appear under `concepts/`.
- `sources/blog/<slug>.md` frontmatter changes `status: drafted` → `status: archived`.
- `maps/aliases.md`, `maps/source-concept.md`, `maps/concept-source.md`, `maps/orphans.md` are written/updated.
- `drafts/pending/<slug>/` no longer exists.
- `drafts/approved/<slug>/` exists.
- A new git commit is present.

Verify:
```bash
git log --oneline -5
yq --front-matter=extract '.status' "$KB/sources/blog/<the-slug>.md"   # should print "archived"
ls "$KB/concepts/"
ls "$KB/maps/"
```

- [ ] **Step 6: Run `/kb-search` to confirm round-trip**

```
/kb-search SQS
```

Expected: prints at least one match, with a path under `concepts/aws/sqs/` (or wherever the ingest placed it). If 0 matches, debug `/kb-search` against the actual frontmatter.

- [ ] **Step 7: Repeat with a second source**

Ingest another URL (any). Verify:
- The new ingest does NOT clash with the first.
- Dedup detects shared concepts (e.g., if both mention SQS, the second draft should see the first ingest's concept as a hit).
- §4 of the second draft.md shows hit results.

If dedup doesn't work, debug `/kb-search` first, then `/kb-ingest` Phase 4.

- [ ] **Step 8: Repeat with a third source of a different type**

Use `--type=question`:
```
/kb-ingest "왜 Standard Queue에서 ordering이 어려운가" --type=question
```

This exercises the question source-type and inline-text input.

Verify: file appears at `sources/question/<today>-<slug>.md`.

- [ ] **Step 9: Test reject flow**

Pick one of the approved/pending drafts and reject it (use a fresh ingest if all are approved):
```
/kb-ingest <some throwaway URL>
/kb-reject drafts/pending/<slug> "테스트 reject"
```

Verify:
```bash
ls "$KB/drafts/rejected/"
cat "$KB/drafts/rejected/<slug>/REASON.md"
test ! -f "$KB/sources/blog/<slug>.md"   # source note removed
git log --oneline -3
```

- [ ] **Step 10: Sanity-check the validation commit**

```bash
git log --oneline
```

Expected: at least 4 commits — bootstrap, 2-3 ingest approvals, 1 reject. Optionally amend nothing; this is just record.

---

## Task 9: Remote push

**Files:**
- None new.

- [ ] **Step 1: Create the remote repository**

On GitHub (or your forge of choice), create an empty repo named `knowledge-repo`. Do NOT initialize it with a README.

- [ ] **Step 2: Add remote and push**

```bash
cd "$KB"
git remote add origin git@github.com:<your-username>/knowledge-repo.git
git push -u origin main
```

- [ ] **Step 3: Verify**

Open the repo on GitHub. Confirm the top-level layout matches the file structure section of this plan.

---

## Acceptance criteria (MVP 1차 complete)

- [ ] Repo bootstrapped with the expected directory tree.
- [ ] All four skills (`kb-search`, `kb-ingest`, `kb-approve`, `kb-reject`) installed under `.claude/skills/`.
- [ ] All three schema docs present under `_schemas/`.
- [ ] End-to-end run on at least three sources: each produced source notes, draft packages, then concept files after approval.
- [ ] Dedup detection works: the second ingest of an overlapping topic detects the first run's concepts as hits.
- [ ] Reject flow works: rejected drafts go to `drafts/rejected/` with reasons; their source notes are removed.
- [ ] All maps (`aliases.md`, `source-concept.md`, `concept-source.md`, `orphans.md`) regenerate correctly after approve.
- [ ] Remote push successful.

---

## Notes for the implementing engineer

1. **You are not writing Python or Go.** Every skill is a markdown file under `.claude/skills/`. Claude (running in the user's interactive session) reads the SKILL.md and executes its instructions. There is no compilation, no test runner.

2. **Verification is by hand.** The `/tmp/kb-task<N>-check.sh` scripts above check that the FILES exist with the right SHAPE. They do NOT verify behavior. Behavior is verified by running the skills against real sources in Task 8.

3. **Frontmatter is parsed by `yq`.** Be strict about YAML syntax. Use single-quoted strings for any value containing colons.

4. **Wikilinks are not parsed by anything in 1차.** They are textual conventions for forward compatibility with Obsidian/Quartz. Bad wikilinks won't break anything yet but will need cleanup in 3차.

5. **If a skill needs more permissions than `settings.local.json` grants**, Claude will prompt for them. That's expected.

6. **The 1차 maps are append-style regenerated from scratch every approve.** They are not incrementally updated. This is intentional — keeps approval atomic and avoids drift. Once concept count > ~500, this will become slow; that's a 3차 problem.

7. **Do not skip the duplicate detection in `kb-ingest` Phase 2.** Re-ingesting the same URL is a common mistake.

8. **`/kb-search` is the foundation. Get it solid first.** `/kb-ingest` Phase 4 depends on it.
