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
KB="${KB:-/Users/seonghyun/personal-agent/knowledge-base}"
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
- **URL**: Try fetching strategies in order, falling back if the previous returns empty body or is blocked:
  1. **WebFetch**: with prompt "Extract the page's main article text, title, author, and published date. Return as JSON with keys: title, body_text, author, published. If a field is unknown, set it to null. Strip nav/footer/comments."
  2. **curl fallback** (if WebFetch body is empty, "blocked", or under ~200 chars): run
     `curl -sL --max-time 20 -A 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120 Safari/537.36' "<url>"`
     to get raw HTML, then strip tags (use any reasonable tool — Bash with `sed`/`grep`, or have Claude parse the HTML directly) and extract title + main content. Common Korean blog hosts (blog.naver.com, *.tistory.com) block WebFetch's UA but allow a standard browser UA.
  3. **Ask the user to paste body**: if both above fail, abort the fetch attempt and ask the user to paste the article body inline. Then re-run from Phase 2 with the pasted body.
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
- candidate_concepts: 필요한 것만. 독립적으로 한 문장 정의가 되고, 출처와 무관하게 다시 찾아볼 가치가 있는 용어만 standalone 후보로. 한 소스당 보통 소수(수 개). 한 줄로 끝나는 사소한 항목·비교 포인트·상태/실패모드는 standalone 이 아니라 kind="aspect" 로(부모 또는 해당 세부영역 overview 에 흡수). 기본 편향은 "더 적은 개념". 각 후보를 kind 로 분류 — see "kind" below.
- For each candidate include:
  - name: canonical-looking name (the most formal form)
  - aliases: list of variants seen in the body or commonly used
  - blurb: a one-sentence definition (your best attempt)
  - kind: "standalone" or "aspect" — see classification rules below
  - aspect_of: if kind=="aspect", which parent concept it belongs under (e.g., "container", "service"). Empty if standalone.
  - parents_guess: list of likely parent concept paths under a category like aws/sqs
  - category_path: "<주제>/<세부>" 형태의 배치 경로. 주제=넓은 도메인(language, ai, aws, k8s, networking, security ...), 세부=구체 영역(go, python, cloudfront ...).
    같은 주제·같은 대상(언어/서비스 등)에 속하는 후보들은 이름 접두가 안 겹쳐도 같은 <세부> 로 묶어라(예: "고루틴", "채널" → category_path: "language/go").
    한 세부영역에 2개 이상 standalone 이 모이면, 그 영역 개요를 위한 overview 후보(name 예: "Go 언어 개요", category_path 동일)도 함께 제시하라.

CLASSIFICATION — standalone vs aspect

A **standalone concept**:
- is a noun with its own identity (can be defined in one sentence independent of any specific parent)
- can be cited from other contexts ("see Liveness Probe")
- examples: "Liveness Probe", "CloudFront", "OOM Killer", "nvidia-smi", "Pod", "TCP connection"

An **aspect** is an attribute/behavior/state/comparison/failure-mode/pattern OF some other concept.
- does NOT get its own concept file
- becomes a body section on the parent concept
- examples:
  - "zombie container" — a STATE of container → aspect_of: "container"
  - "connection refused vs timeout" — a COMPARISON of TCP errors → aspect_of: "tcp-connection-errors"
  - "pod restart count" — a METRIC of Pod → aspect_of: "pod"
  - "endpoint exclusion" — a BEHAVIOR of Service → aspect_of: "service"
  - "Referer-based access control" — a PATTERN using Referer header → aspect_of: "referer-header"

HEURISTICS — if ANY of these signals fires, it's likely an aspect:
1. name contains "vs", "between", "comparison", "diff"
2. name pattern <noun>'s <behavior> / <noun> <state> / <noun> failure / <noun> mode
3. name = adjective + noun where the noun alone is a more general standalone
   (e.g., "zombie container" ⊂ "container", "blocked event loop" ⊂ "event loop")
4. name describes a pattern/practice/strategy, not a thing
   (e.g., "pod-level monitoring", "Referer-based access control", "silent log pattern")
5. definition naturally starts with "When X happens..." / "The case where..." / "The behavior of X when..."
6. specific failure mode of a general subsystem
   (e.g., "PCIe link loss" — link loss is a failure mode of PCIe → aspect_of: "pcie")

When in doubt, prefer FEWER concepts: lean aspect (fold into parent/overview), not standalone. Humans will promote in review if they want more. Apply the heuristics first.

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
      "kind": "standalone" | "aspect",
      "aspect_of": string,
      "parents_guess": [string],
      "category_path": string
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

ASPECT handling (candidates with kind=="aspect")
- Do NOT create a separate concept file for aspects.
- The aspect's content (blurb + any source-derived detail) becomes a body section
  on the parent concept (identified by `aspect_of`).
- Resolving the parent:
  - If parent is in the current batch as a standalone candidate, merge into that file's body.
  - Else if parent exists in `concepts/` already (per Phase 4 search), produce an
    "update" action that adds the aspect section to the existing file.
  - Else (parent does not exist anywhere), create the parent as a new standalone
    concept inferred from `aspect_of`, then add the aspect as one of its sections.
- The parent concept's body should accumulate aspects under appropriate subsections
  (e.g., "## States", "## Failure modes", "## Comparison with X").
- In draft.md §2, list aspect handling explicitly:
    "Aspects (merged into parent, not separate file):
      - 'zombie container' → merged into k8s/container.md (States section)
      - 'connection refused vs timeout' → merged into networking/tcp-connection-errors.md (Comparison)"

FOLDER HIERARCHY (for standalone candidates)
- Detect families: 2+ standalone candidates share the same prefix or explicit parent.
  Examples of family detection:
  - Common name prefix: "cloudfront", "cloudfront-behavior", "cloudfront-cache-key"
    → family root = "cloudfront", children = "behavior", "cache-key"
  - Explicit parent in parents_guess: all candidates list "aws/sqs/sqs" as parent
    → family root = "sqs"
- When a family of size >= 2 is detected:
  - Create a folder named after the family root under the category.
  - Place the family root's own file at `<parent>/<parent>.md`.
    (Strip the family prefix from child names when placing.)
  - Place all children at `<parent>/<child-name>.md` (without the prefix).
  - Example: cloudfront family produces:
    `concepts/aws/cloudfront/cloudfront.md`
    `concepts/aws/cloudfront/behavior.md`        (not cloudfront-behavior.md)
    `concepts/aws/cloudfront/cache-key.md`       (not cloudfront-cache-key.md)
    `concepts/aws/cloudfront/cache-policy.md`
    `concepts/aws/cloudfront/function.md`
- A solo standalone (no siblings, no family) stays flat at `concepts/<category>/<name>.md`.
- Max nesting depth: 2 (category/family/concept). Do not create sub-families.
  If a deeper grouping seems needed, surface it as a note in draft.md §2 — user
  decides later via /kb-promote.

CATEGORIES
- The seed categories (`aws`, `distributed-systems`, `database`, `infra`, `k8s`,
  `networking`, `language`) are STARTING SUGGESTIONS, not exhaustive.
- If a concept doesn't fit any seed category, CREATE a new one. Examples that
  commonly emerge:
  - `security` (auth, encryption, vulnerability patterns)
  - `observability` (metrics, tracing, logging tooling)
  - `frontend` (browser, CSS, framework concepts)
  - `ml` / `gpu` (model serving, inference infrastructure)
  - `build` (bundlers, package managers)
  - `testing` (test patterns, frameworks)
- New category names: lowercase kebab-case.
- Don't force-fit. A clearly-Prometheus concept belongs in `observability/` even
  though it's not in the seed list — create the new folder.
- For new categories, also create `concepts/<new-cat>/_index.md` with a one-line
  placeholder description as part of this draft.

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

If all three fetch strategies (WebFetch → curl → user paste) fail or are declined, abort: `❌ Could not obtain article body via any strategy.`
