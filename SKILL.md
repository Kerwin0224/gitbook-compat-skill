---
name: gitbook-compat
description: Use when the user mentions GitBook 版本切换/发布/回滚, 切到 v1/v2/v3 上线, 继续优化某个版本, GitBook 兼容/审计, 修复断链, SUMMARY 或 .gitbook.yaml 校验. Free-plan GitBook syncs one branch — master — so live-version switching is a pointer move, and publish ships loud not silent.
tags:
  - gitbook
  - documentation
  - versioning
---

# GitBook Document Management

A free-plan GitBook space syncs exactly one branch: **`master`**. That single constraint is the whole design.

Two **leading words** carry the skill — each is a pretrained concept the agent thinks with, not a sentence to restate:

- **指针 (pointer)** — `master` is a _pointer_, not a version. The version branches (`v1`, `v2`, `v3`…) hold the content; `master` only points at whichever one ships now. Switching the live site moves the _pointer_ — it never touches the branches. A version branch is never destroyed, never force-pushed, only ever added to.
- **静默 (silent)** — GitBook's signature failure is _silent_: a broken config, an unlisted file, a bad link, and the content simply vanishes from the published site — no error, no warning. The audit's only job is to turn every _silent_ failure into a loud, fixable signal before publish.

## Branches

Three distinct ways this skill fires. Each is self-contained — read only the one you're in.

### `audit` — make silent failures loud

Run before every publish or version switch. GitBook's failures are _silent_; a half-audit breeds false confidence — the failures you skipped are the ones that ship. Each step prints its count (scanned N files, found M issues).

1. **Validate `.gitbook.yaml`** — *completion: every defined field resolves, or each failure carries a fix note.* Optional (absent = defaults `root: ./`, `readme: README.md`, `summary: SUMMARY.md`). When present: `root` resolves to a dir; `structure` holds only `readme`/`summary`, both resolving to files from `root` (`readme` required, `summary` optional); every `redirects` source is a relative path (no leading `/`) with a resolving target. A broken config blocks all further checks — GitBook stops reading the repo. Fix it first.
2. **Audit SUMMARY.md** — *completion: every link resolves, format valid, no file listed twice.* Optional (absent = GitBook auto-infers TOC). When present: first line exactly `# Summary`; every entry `* [title](path)` with 4-space (not tab) nesting; each link resolves to a file under `root` (decode percent-encoding first); no literal non-ASCII or spaces in link URLs (`any(ord(c) > 127 for c in url)` false — `%20` fine, a literal space not); no `.md` listed twice. Once SUMMARY.md exists, any unlisted file won't appear in nav — the #1 cause of "my file isn't showing up."
3. **Resolve cross-references** — *completion: every internal link in every `.md` under `root` resolves, or each break reported with file, line, bad URL.* Skip external URLs, anchor-only fragments, `{% content-ref %}` blocks. Resolve from the source file's dir; unquote percent-encoding before the lookup.
4. **Flag silent-failure traps** — *completion: each trap checked, every hit reported with severity and fix.* Case mismatch (link case ≠ filesystem case — passes on macOS/Windows, 404s on publish; verify with `git ls-files` case-sensitively): **High**. File not listed in SUMMARY.md (only when SUMMARY.md exists): **High**. README created in GitBook UI (has GitBook frontmatter `description:`/`cover:` — Git Sync may overwrite): **Medium**. Unbalanced `{% raw %}`: **Low**. `.gitbook.yaml` in a subdirectory of `root`: **Low**.

**Audit done when**: all four steps ran and every issue — config, link, encoding, trap — is reported with severity and fix. Not after step 1, not after the first clean pass.

### `version` — switch which version is live

Switching the live site means moving the **指针**, not editing content. The version branches are never touched by a switch.

```bash
git checkout master
git reset --hard <version-branch>   # v1, v2, v3 — the branch you want live
git push -f origin master
```

Force-pushing `master` is safe by design: the content lives on the version branches, so the _pointer's_ history is expendable — a botched switch is one more `reset` from undone. Single-author repo, no collaboration to collide with. Cost: GitBook re-syncs (~1 min) per switch.

**Done when**: `master` and the target branch point at the same commit (`git rev-parse master <branch>` match) and `origin/master` is updated.

### `publish` — ship a new version

Two phases. Never skip `audit` to rush `publish` — the _silent_ failures you ship are the ones the audit exists to catch.

1. **Prepare the version branch** — create it if new, then build content on it:
   ```bash
   git checkout -b v3          # new version, or: git checkout v2 to keep optimizing
   # …edit files…
   git add -A && git commit -m "feat: v3 …"
   git push origin v3
   ```
2. **Audit, then move the pointer** — run the `audit` branch against the version branch first. Only on a clean (or acknowledged) audit:
   ```bash
   git tag -a v3.0 v3 -m "v3 publish snapshot"   # snapshot the publish point
   git push origin v3.0
   git checkout master && git reset --hard v3 && git push -f origin master
   ```

**Done when**: the version branch is pushed, the publish tag exists, the audit is clean, and `master` points at the version branch.

## Pitfalls

- `master` is a **指针** — never commit content directly to it. A change on `master` that isn't on a version branch is a change waiting to be lost on the next switch. Always work on a version branch; `master` only ever moves by `reset`.
- macOS/Windows are case-insensitive locally — a `TKE/` vs `tke/` case mismatch passes the audit and 404s on publish (GitBook's servers are case-sensitive). Verify paths with `git ls-files`. **Keep `core.ignorecase` at its default `true`.** Setting it `false` on a case-insensitive filesystem (macOS APFS, Windows) produces phantom untracked entries (`?? tke/` when the tracked path is `TKE/`) and checkout friction between case-differing version branches — verified by experiment. The fix for a case-mismatched repo is not to flip the flag, but to rename the files so the tracked case matches what you want, on a case-sensitive view (`git ls-files`).
- The "file not in SUMMARY.md" trap fires only when SUMMARY.md exists. Absent → GitBook auto-infers; skip that trap.
- A URL with `%20` passes; a literal space or raw non-ASCII char fails.

## Rules

The canonical GitBook spec the `audit` steps enforce, plus the version-management model (the three-layer branch/pointer/tag design and the `core.ignorecase` rationale), live in [`RULES.md`](RULES.md) — load it when a check fails, an edge case needs the full rule, or you're tempted to add a new one. Don't add rules beyond it without verifying against the [official GitBook docs](https://gitbook.com/docs/getting-started/git-sync/content-configuration).
