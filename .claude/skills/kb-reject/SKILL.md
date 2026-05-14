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
