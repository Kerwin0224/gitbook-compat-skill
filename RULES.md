# GitBook Rules — canonical spec

The disclosed reference for [`gitbook-compat`](SKILL.md). These are the canonical rules the audit steps enforce, verified against the [official GitBook docs](https://gitbook.com/docs/getting-started/git-sync/content-configuration). Do not add rules beyond these without verification.

## SUMMARY.md

- **Optional** — GitBook auto-infers the TOC from the directory tree if absent, and auto-creates one on first sync.
- First line: `# Summary`.
- Section groups: `## Group Name` (renders as a labeled sidebar divider).
- Page entries: `* [Display Title](relative/path.md)` — 4 spaces per nesting level, not tabs.
- The `[Display Title]` is optional — omit it and GitBook uses the page's own heading.
- Paths are relative to the configured `root` in `.gitbook.yaml`.
- A single `.md` file cannot appear more than once — GitBook maps each file to exactly one URL.
- A file not listed in SUMMARY.md will not appear in navigation, even if it's in the repo.

## .gitbook.yaml

- Optional. All paths inside are relative to `root`.
- `root`: directory containing the docs (relative to the `.gitbook.yaml` location; defaults to `./`).
- `structure` accepts only `readme` and `summary`.
- `structure.readme`: homepage file (defaults to `README.md`). Required — the landing page.
- `structure.summary`: TOC file (defaults to `SUMMARY.md`). Optional in the config, and the file itself is optional.
- `redirects`: `source: target` map — source is a URL segment (no leading `/`), target is a file path. A redirect won't apply if a page already exists at the source path.
- In monorepos, `.gitbook.yaml` lives in the space's configured Project directory, not the repo root; `root` resolves relative to that directory.

## File names and paths

- UTF-8 filenames are supported at the filesystem level.
- In SUMMARY.md links, non-ASCII characters MUST be percent-encoded.
- Spaces in filenames: filesystem supports them; links must use `%20`.
- **Case-sensitive**: `Page.md` ≠ `page.md` in Git Sync. macOS/Windows are case-insensitive locally, so a case mismatch passes the local audit and breaks on publish — verify with `git ls-files`.

## Content linking

- Standard markdown: `[text](relative/path.md)` — GitBook resolves these exactly as the filesystem does. No special syntax.
- GitBook-specific: `{% content-ref url="./" %} text {% endcontent-ref %}` for rich page-link blocks (optional).
- Broken links in content pages are flagged by GitBook's change-request UI (a broken-link icon in the space header).

### Slug — heading anchor vs reader

GitBook/honkit generate heading `id` with `github-slugger`: lowercase, strip non-`[\w一-鿿\- ]`, spaces→`-`, no `--` merge. Pure-Chinese `## 准备工作` → `id="准备工作"`. A source link `[..](file.md#准备工作)` is **source-correct** and jumps in GitBook.com / honkit (verified: rendered `<a href="file.html#准备工作">` matches `id="准备工作"`).

**Reader-side divergence (not a publish failure)**: VS Code's markdown preview uses `markdown-it`, which percent-encodes the href fragment (`href="file.md#%E5%87%86..."`) while leaving the heading `id` in raw Chinese (`准备工作`). VS Code's preview webview fails to match the encoded fragment against the raw-Chinese id for **cross-file** links — a known bug (vscode #79453, #98825). Same-file Chinese anchors (`#准备工作`) are unaffected; only `[..](other.md#中文)` breaks. Workarounds: view in GitBook.com/honkit; add an HTML `<h2 id="ascii-anchor">` and link that; or install Markdown Preview Enhanced. Do not "fix" the source link — it is correct.

## Version management (free-plan Git Sync)

The free plan syncs exactly one branch — `master`. Versions are managed with three git objects, each with a fixed role:

- **Version branch** (`v1`, `v2`, `v3`…): the version's content, the source of truth. Append-only — commit to keep optimizing a version; never force-push or delete one. A version can be offline (exists as a branch, not pointed at by `master`) and still be edited, audited, and switched to later.
- **`master`**: the live pointer — the branch GitBook syncs. Moves by `git reset --hard <version-branch>` + `git push -f origin master`. Never receives a direct content commit; its history is expendable because every commit it points at lives on some version branch. `master` and a version branch commonly point at the same commit — that is the normal steady state, not a conflict.
- **Publish tag** (`v2.0`): an immutable snapshot of a published state, created at publish time (`git tag -a v2.0 <version-branch>`). An audit trail for rollback reference, not a working line — unlike a branch, a tag cannot be edited, so it can't "keep optimizing a version" (that's what the branch is for).

### Naming paradigm

The two granularities are not a mismatch — they are a division of labor: a branch marks a version _line_ (coarse), a tag marks a _publish point on that line_ (fine).

- **Version branch**: `vN` — `v1`, `v2`, `v3`. Coarse: the version line, continuously optimized.
- **Publish tag**: `vN.M` — `v1.0`, `v2.0`, `v2.1`. Fine: a specific publish snapshot. `N` aligns with the version branch (`v2` → `v2.0`, `v2.1`…); `M` starts at 0 and increments per re-publish on the same branch.
- **`master`**: not numbered. The free plan forces this name; it is the pointer, not a version.

Never suffix a tag with `-final`, `-last`, or similar — a tag is a publish snapshot, not a termination, and `-final` falsely implies the version line is dead (it isn't; the branch lives on). `v1.0`, not `v1-final`.

## Facade vs content

A GitBook-synced repo serves two audiences, and every file belongs to exactly one of two classes — never both:

- **Content** — files under `.gitbook.yaml`'s `root` that GitBook publishes. Governed by `structure.readme` (the landing page) and `structure.summary`, enumerated by SUMMARY.md. This is what GitBook readers see; this is what the `audit` branch inspects.
- **Facade** — everything else: LICENSE, `.github/` (repo-level README, issue/PR templates, workflows), CI configs, repo-level docs that are NOT the GitBook landing page. This is what GitHub visitors see; GitBook does not publish it.

Rules:

- A file is facade or content, never both. The repo-level dressing (LICENSE, repo description) is facade; the GitBook landing page is content.
- Facade sits outside `root`. When `root: ./` (repo root IS root — the common case), put the repo-level README at `.github/README.md`: GitHub renders it as the repo front page, GitBook ignores `.github/`. LICENSE goes at repo root (also outside `root`'s published tree in practice — GitBook does not list it in nav).
- The one `README.md` at/under `root` is the GitBook landing page (`structure.readme`). Do not add a second `README.md` at `root` to "describe the repo" — GitBook resolves `structure.readme` to it and it overwrites the live homepage.
- Facade is repo-level: mirror it across every version branch (`v1`, `v2`, `v3`), else switching the live version drops it from GitHub. Commit facade changes to a version branch and cherry-pick to the others.
- The `audit` branch inspects content only. A facade file absent from SUMMARY.md is correct, not a trap. A facade file that appears as an "unlisted content" trap has drifted under `root` — move it out.

Switching the live version is a pointer move, not a content edit:

```bash
git checkout master
git reset --hard <version-branch>
git push -f origin master
```

Force-pushing `master` is safe because the version branches are the source of truth — a botched switch loses only pointer history, never version content, and is one `reset` from undone. Single-author repos have no collaboration to collide with. Cost: GitBook re-syncs (~1 min) per switch.

Case-insensitivity is a version-management trap too: renaming `TKE/` → `tke/` on macOS passes locally (the filesystem treats them as one directory) but ships two paths or a 404 on GitBook's case-sensitive servers. **Keep `core.ignorecase` at its default `true`.** Setting it `false` on a case-insensitive filesystem (macOS APFS, Windows NTFS) makes git report phantom untracked entries — e.g. `?? tke/` when the tracked path is `TKE/` — and causes checkout friction when switching between version branches whose paths differ only by case. Verified by experiment: a v1 branch (uppercase `TKE/`) and v2 branch (lowercase `tke/`) switched cleanly with `core.ignorecase true` and zero phantom entries; with `false`, every checkout to the uppercase branch surfaced false `?? tke/` noise. The fix for a case-mismatched repo is not the flag — it is renaming the files (via a case-sensitive view such as `git ls-files` or a two-step `git mv` through a temp name) so the tracked case matches what you want. Verify the result with `git ls-files` (case-sensitive regardless of the flag).

## Content features in raw markdown

- Standard markdown: headings (all six levels), lists, tables, code fences, images, links — all work.
- Hints: `{% hint style="info|success|warning|danger" %}...{% endhint %}`
- Tabs: `{% tabs %} {% tab title="Name" %}...{% endtab %} {% endtabs %}`
- Annotated code blocks: `{% code title="file.js" overflow="wrap" lineNumbers="true" %} ...{% endcode %}`
