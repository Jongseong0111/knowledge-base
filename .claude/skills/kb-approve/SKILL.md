---
name: kb-approve
description: Use to approve a draft package and apply its changes to the knowledge base. Invoked as `/kb-approve <path-to-drafts/pending/...>`. Atomic — all actions succeed or none do. Commits to git on success.
---

# kb-approve

Apply a draft package to `concepts/`, finalize the source note, regenerate inline maps, archive the draft directory, and create a single git commit. The apply is atomic — all changes succeed or none do.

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
