# gitbook-compat

> A [Claude Code](https://claude.com/claude-code) skill for managing a **free-plan GitBook** site — version switching by moving the `master` pointer, and a pre-publish audit that turns GitBook's silent failures into loud, fixable signals.

Free-plan GitBook syncs exactly **one branch**: `master`. That constraint is the whole design. This skill wrangles two problems it creates:

1. **Version management without paid "Versions."** The free plan has no version-switcher UI. This skill manages versions with three git objects — version branches (`v1`, `v2`, `v3`…), the `master` pointer, and publish tags (`v2.0`) — so you can switch the live site in one command, keep optimizing any version on its own branch, and ship a new version in minutes.
2. **Silent failures.** GitBook's signature failure is silence: a broken `.gitbook.yaml`, an unlisted file, a bad link, a case mismatch — and the content simply vanishes from the published site, no error. The audit runs before every publish and reports every issue with severity and fix.

## Install

Copy `SKILL.md` and `RULES.md` into your Claude Code skills directory:

```bash
# Project-local (shared with your team via the repo)
mkdir -p .claude/skills/gitbook-compat
curl -fsSL -o .claude/skills/gitbook-compat/SKILL.md \
  https://raw.githubusercontent.com/Kerwin0224/gitbook-compat-skill/main/SKILL.md
curl -fsSL -o .claude/skills/gitbook-compat/RULES.md \
  https://raw.githubusercontent.com/Kerwin0224/gitbook-compat-skill/main/RULES.md

# Or personal (available across all your projects)
mkdir -p ~/.claude/skills/gitbook-compat
# …same curls into ~/.claude/skills/gitbook-compat/
```

Or clone the whole repo and symlink:

```bash
git clone https://github.com/Kerwin0224/gitbook-compat-skill.git
ln -s "$(pwd)/gitbook-compat-skill" ~/.claude/skills/gitbook-compat
```

No dependencies. Pure markdown skill — Claude Code reads `SKILL.md` and fires it when you mention GitBook version switching, publishing, or link/config audits.

## What it does

The skill has three branches, each self-contained:

### `audit` — make silent failures loud

Run before every publish or version switch. Four steps, each prints a count (scanned N files, found M issues):

1. **Validate `.gitbook.yaml`** — every defined field resolves, or each failure carries a fix note.
2. **Audit `SUMMARY.md`** — every link resolves, format valid, no file listed twice.
3. **Resolve cross-references** — every internal link in every `.md` resolves, or each break reported with file + line + bad URL.
4. **Flag silent-failure traps** — case mismatch (High), file not in SUMMARY (High), GitBook-UI README (Medium), unbalanced `{% raw %}` (Low), nested `.gitbook.yaml` (Low).

### `version` — switch which version is live

```bash
git checkout master
git reset --hard <version-branch>   # v1, v2, v3 — the branch you want live
git push -f origin master
```

Force-pushing `master` is safe by design: the content lives on the version branches, so the pointer's history is expendable — a botched switch is one `reset` from undone.

### `publish` — ship a new version

Build on a version branch → audit → tag the publish point → move the pointer. Never skip audit to rush publish.

## The model in one paragraph

`master` is a **pointer**, not a version — it only points at whichever version branch ships right now, and switching the live site moves the pointer, never the branches. Version branches are append-only (commit freely to keep optimizing; never force-push or delete). Publish tags are immutable snapshots. GitBook's failures are **silent**; the audit's only job is to make them loud before they ship.

## Requirements

- A free-plan GitBook space synced to a GitHub repo via Git Sync.
- Git CLI. Single-author repo (the force-push model assumes no collaboration collisions).
- macOS users: keep `core.ignorecase` at its default `true` — see the Pitfalls section in `SKILL.md` for the verified rationale.

## Files

- [`SKILL.md`](SKILL.md) — the skill body: triggers, the three branches, pitfalls.
- [`GLOSSARY.md`](GLOSSARY.md) — disclosed reference: the full definitions of the three leading words (指针 / 门面 / 静默).
- [`RULES.md`](RULES.md) — disclosed reference: the canonical GitBook spec the audit enforces, plus the version-management model.

## License

[MIT](LICENSE) © 2026 Kerwin
