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

## Automation

KB main 브랜치에 푸시되면 [knowledge-base-site](https://github.com/Jongseong0111/knowledge-base-site) 빌드가 자동 트리거된다.
