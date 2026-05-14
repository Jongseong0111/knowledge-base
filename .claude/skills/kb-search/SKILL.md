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
