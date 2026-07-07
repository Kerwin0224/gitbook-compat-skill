---
name: gitbook-compat
description: Use when the user mentions GitBook 版本切换/发布/回滚, 切到 v1/v2/v3 上线, 继续优化某个版本, GitBook 兼容/审计, 修复断链, SUMMARY 或 .gitbook.yaml 校验, 开源/补 LICENSE/仓库门面 README. Free-plan GitBook syncs one branch — master — so live-version switching is a pointer move, repo facade stays apart from GitBook content, and publish ships loud not silent.
tags:
  - gitbook
  - documentation
  - versioning
---

# GitBook Document Management

A free-plan GitBook space syncs exactly one branch: **`master`**. That single constraint is the whole design.

Three **leading words** carry the skill — each is a pretrained concept the agent thinks with, not a sentence to restate:

- **指针 (pointer)** — `master` is a _pointer_, not a version. The version branches (`v1`, `v2`, `v3`…) hold the content; `master` only points at whichever one ships now. Switching the live site moves the _pointer_ — it never touches the branches. A version branch is never destroyed, never force-pushed, only ever added to.
- **门面 (facade)** — a repo serves two audiences. GitHub visitors see the _facade_ (LICENSE, repo README, `.github/`); GitBook readers see only the synced _content_ under `root`. The _facade_ is repo-level: it lives across every version branch, never inside `root`, never listed in SUMMARY.md. Keep _facade_ and content apart — a file is one or the other, never both.
- **静默 (silent)** — GitBook's signature failure is _silent_: a broken config, an unlisted file, a bad link, and the content simply vanishes from the published site — no error, no warning. The audit's only job is to turn every _silent_ failure into a loud, fixable signal before publish.

## Branches

Four distinct ways this skill fires. Each is self-contained — read only the one you're in.

### `audit` — make silent failures loud

Run before every publish or version switch. GitBook's failures are _silent_; a half-audit breeds false confidence — the failures you skipped are the ones that ship. Each step prints its count (scanned N files, found M issues).

Scope: the audit inspects only **content** — files under `root` that GitBook publishes. The **门面** (LICENSE, `.github/`, repo-level README outside `root`) is out of scope: it is not GitBook content, never listed in SUMMARY.md, and a facade file's absence from SUMMARY.md is correct, not a defect.

1. **Validate `.gitbook.yaml`** — *completion: every defined field resolves, or each failure carries a fix note.* Optional (absent = defaults `root: ./`, `readme: README.md`, `summary: SUMMARY.md`). When present: `root` resolves to a dir; `structure` holds only `readme`/`summary`, both resolving to files from `root` (`readme` required, `summary` optional); every `redirects` source is a relative path (no leading `/`) with a resolving target. A broken config blocks all further checks — GitBook stops reading the repo. Fix it first.
2. **Audit SUMMARY.md** — *completion: every link resolves, format valid, no file listed twice.* Optional (absent = GitBook auto-infers TOC). When present: first line exactly `# Summary`; every entry `* [title](path)` with 4-space (not tab) nesting; each link resolves to a file under `root` (decode percent-encoding first); no literal non-ASCII or spaces in link URLs (`any(ord(c) > 127 for c in url)` false — `%20` fine, a literal space not); no `.md` listed twice. Once SUMMARY.md exists, a content file won't appear in nav unless listed — the #1 cause of "my file isn't showing up."
3. **Resolve cross-references** — *completion: every internal link in every `.md` under `root` resolves, or each break reported with file, line, bad URL.* Skip external URLs, anchor-only fragments, `{% content-ref %}` blocks. Resolve from the source file's dir; unquote percent-encoding before the lookup.
4. **Flag silent-failure traps** — *completion: each trap checked, every hit reported with severity and fix.* Case mismatch (link case ≠ filesystem case — passes on macOS/Windows, 404s on publish; verify with `git ls-files` case-sensitively): **High**. Content file (under `root`) not listed in SUMMARY.md (only when SUMMARY.md exists): **High**. README created in GitBook UI (has GitBook frontmatter `description:`/`cover:` — Git Sync may overwrite): **Medium**. Unbalanced `{% raw %}`: **Low**. `.gitbook.yaml` in a subdirectory of `root`: **Low**. Never flag a **门面** file (LICENSE, `.github/`, repo-level docs) for being absent from SUMMARY.md — facade files are not content.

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
   # …edit content files…
   git add -A && git commit -m "feat: v3 …"
   git push origin v3
   ```
2. **Audit, tag, move the pointer** — run the `audit` branch against the version branch first. On a clean (or acknowledged) audit, snapshot the publish point and switch the pointer:
   ```bash
   git tag -a v3.0 v3 -m "v3 publish snapshot"   # vN.0 — see naming in RULES.md
   git push origin v3.0
   git checkout master && git reset --hard v3 && git push -f origin master
   ```

The publish tag is `vN.M` (semver): `N` aligns with the version branch (`v3` → `v3.0`, `v3.1`…), `M` from 0 and increments per re-publish on the same branch. Never suffix a tag with `-final` or the like — a tag is a snapshot, not a termination. The full naming paradigm is in [`RULES.md`](RULES.md).

**Done when**: the version branch is pushed, the publish tag exists and follows `vN.M`, the audit is clean, and `master` points at the version branch.

### `facade` — keep repo dressing apart from GitBook content

The **门面** is what GitHub shows that GitBook does not. Apply it when adding a LICENSE, an open-source README, or any repo-level dressing to a GitBook-synced repo. The hazard it prevents: a repo-level `README.md` clobbering the GitBook landing page, or facade files polluting the audit.

1. **Classify each file as facade or content** — *completion: every file in the repo assigned one of the two, none both.* Content = files under `.gitbook.yaml`'s `root` that GitBook publishes (governed by `structure.readme`/`summary` and SUMMARY.md). Facade = everything else: LICENSE, `.github/`, a repo-level README that is NOT the GitBook landing page, CI configs. The classification rules are in [`RULES.md`](RULES.md).
2. **Place the facade outside `root`** — *completion: no facade file sits under `root`; the GitBook landing page is the only `README.md` at/under `root`.* If the repo root IS `root` (the common `root: ./` case), put the repo-level README at `.github/README.md` — GitHub renders it as the repo front page, GitBook ignores `.github/`. LICENSE goes at repo root. Never put a second `README.md` at `root` to "describe the repo" — that replaces the GitBook landing page and breaks the live site.
3. **Mirror the facade across version branches** — *completion: every version branch carries the same facade set.* A facade file (LICENSE especially) is repo-level, so it must exist on `v1`, `v2`, `v3` alike — else switching the live version drops the license from GitHub. Commit facade changes to a version branch, then cherry-pick to the others; or commit to each. The pointer `master` inherits whatever the pointed-at branch carries.
4. **Re-audit content only** — *completion: `audit` runs clean on content; facade files are not flagged.* After facade changes, the `audit` branch must still pass — but its scope is content under `root`, so facade additions (LICENSE, `.github/`) won't appear as traps. If a facade file shows up as an unlisted-content trap, you misclassified it (it sat under `root`) — move it out.

**Done when**: every file is facade-or-content (none both), no facade sits under `root`, the facade is mirrored across all version branches, and `audit` passes without flagging facade files.

## Pitfalls

- `master` is a **指针** — never commit content directly to it. A change on `master` that isn't on a version branch is a change waiting to be lost on the next switch. Always work on a version branch; `master` only ever moves by `reset`.
- A repo-level `README.md` at `root` is the GitBook landing page, not a **门面** — repurposing it as "repo description" overwrites the live homepage. Put repo dressing at `.github/README.md`. A file is facade or content, never both.
- A facade file (LICENSE, `.github/`) that drifts under `root` becomes GitBook content and trips the audit's "unlisted file" trap. Keep the boundary clean: facade outside `root`.
- macOS/Windows are case-insensitive locally — a `TKE/` vs `tke/` case mismatch passes the audit and 404s on publish (GitBook's servers are case-sensitive). Verify paths with `git ls-files`. **Keep `core.ignorecase` at its default `true`.** Setting it `false` on a case-insensitive filesystem (macOS APFS, Windows) produces phantom untracked entries (`?? tke/` when the tracked path is `TKE/`) and checkout friction between case-differing version branches — verified by experiment. The fix for a case-mismatched repo is not to flip the flag, but to rename the files so the tracked case matches what you want, on a case-sensitive view (`git ls-files`).
- The "content file not in SUMMARY.md" trap fires only when SUMMARY.md exists. Absent → GitBook auto-infers; skip that trap. And it fires only for content under `root`, never for facade.
- A URL with `%20` passes; a literal space or raw non-ASCII char fails.
- A cross-file Chinese anchor (`[..](file.md#中文)`) that fails to jump in VS Code preview is **not** a broken link — the source is correct, GitBook/honkit render it fine. VS Code's `markdown-it` percent-encodes the fragment but leaves the heading id raw, a known VS Code bug (vscode #79453, #98825). See [`RULES.md` § Slug](RULES.md) before "fixing" it.

## Rules

The canonical GitBook spec the `audit` steps enforce, the version-management model (branch/pointer/tag, the `vN` / `vN.M` naming paradigm), and the facade-vs-content classification all live in [`RULES.md`](RULES.md) — load it when a check fails, an edge case needs the full rule, or you're tempted to add a new one. Don't add rules beyond it without verifying against the [official GitBook docs](https://gitbook.com/docs/getting-started/git-sync/content-configuration).
