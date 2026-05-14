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
