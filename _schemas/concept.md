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

````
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
````

## Wikilink format

Body links use wikilinks: `[[category/path/id|display]]` or just `[[category/path/id]]`.

## Validation

A concept file passes validation if:
- All required frontmatter fields are present and non-empty (where applicable; list fields may be `[]`).
- `id` matches the filename without `.md`.
- `category` matches the parent folder path under `concepts/`.
- `created` and `updated` parse as ISO dates.
- All referenced paths in `parents`, `children`, `related`, `sources` exist OR are explicitly marked TBD.
