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

````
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
````

## Important

**The original article body is NOT included.** Only metadata + your reactions.

If you want to keep the original, put it under `archive-local/<id>.html` and set the `local_archive` field; this is gitignored.
