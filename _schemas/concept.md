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

## Body sections (template) — 경량·유연

필수 섹션 2개만 강제한다. 나머지는 **내용이 있을 때만** 넣는다.
빈 섹션이나 "TBD" 자리표시자를 만들지 않는다(채울 내용 없으면 섹션 자체를 뺀다).

필수:
````
# <title>

## 정의
> 한 문장 정의.

## 핵심
- 핵심 포인트 bullet (2~6개 권장)
````

선택(내용 있을 때만, 순서 자유):
````
## 비교            # 다른 개념/언어/도구와의 차이
## 트레이드오프
## 주의할 점
## 실무 사용 사례
## 관련 개념        # [[category/path/id|display]]
## 관련 Source      # [[sources/<source_type>/<source-id>]]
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
