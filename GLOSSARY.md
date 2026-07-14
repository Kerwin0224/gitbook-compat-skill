# Glossary — gitbook-compat

The three **leading words** that carry the skill. Each is a pretrained concept the agent thinks with, not a sentence to restate. Repeated throughout `SKILL.md` and `RULES.md`, each accumulates a distributed definition and anchors a region of behaviour.

## 指针 (pointer)

`master` is a _pointer_, not a version. The version branches (`v1`, `v2`, `v3`…) hold the content; `master` only points at whichever one ships now. Switching the live site moves the _pointer_ — it never touches the branches. A version branch is never destroyed, never force-pushed, only ever added to.

Anchors _execution_ in the body (the agent moves `master` by `reset`, never commits content to it) and _invocation_ in the description (a prompt that says "切版本/上线/回滚" fires the `version` / `publish` branches).

## 门面 (facade)

A repo serves two audiences. GitHub visitors see the _facade_ (LICENSE, repo README, `.github/`); GitBook readers see only the synced _content_ under `root`. The _facade_ is repo-level: it lives across every version branch, never inside `root`, never listed in SUMMARY.md. Keep _facade_ and content apart — a file is one or the other, never both.

Anchors the `facade` branch: the audit never flags a facade file's absence from SUMMARY.md, and a facade file that drifts under `root` has been misclassified — move it out.

## 静默 (silent)

GitBook's signature failure is _silent_: a broken config, an unlisted file, a bad link, and the content simply vanishes from the published site — no error, no warning. The audit's only job is to turn every _silent_ failure into a loud, fixable signal before publish.

Anchors the `audit` branch: every step prints its count (scanned N files, found M issues), and a half-audit breeds false confidence — the failures you skipped are the ones that ship.
