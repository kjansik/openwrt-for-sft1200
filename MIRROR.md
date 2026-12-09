# How this mirror works

- Canonical: <https://codeberg.org/kjansik/openwrt-for-sft1200> (Forgejo on Codeberg)
- This repository: read-only mirror on GitHub

## What is here, what is not

| | Codeberg (canonical) | GitHub (this mirror) |
|---|---|---|
| branches | `main` (upstream snapshot), `sync` (build) | `github-mirror` only |
| tags | `v1`-`v6` | `v1`-`v4` at different (older) commits, `v5` absent, `v6` = Codeberg v6 minus `.github/workflows/` |
| CI | `.forgejo/workflows/*` | none — this mirror runs no GitHub Actions |
| issues, pull requests | yes | no — report on Codeberg |
| releases | canonical, with the image assets | no release pages; `images/` is committed at the tag and `README.md` links the raw files |

`main` and `sync` are deliberately not mirrored as branches:

- `main` is an upstream snapshot, not the tree the images are built from. As a
  mirrored default branch it would put stale code on the front page.
- pushing `sync` verbatim would also push the upstream OpenWrt workflows in
  `.github/workflows/` (11 of them, targeting upstream's buildbot, coverity,
  container publishing and an LLM review that needs an API key). Forgejo never
  runs them because `.forgejo/workflows/` takes precedence; GitHub would run
  every one of them on push.

So the mirror branch carries the port's content with `.github/workflows/` removed.

## Default branch and Actions

`github-mirror` must be the repository's **default branch** (Settings →
General → Default branch), so the front page shows this port rather than an
empty `main`.

This mirror deliberately runs **no GitHub Actions**. Every workflow under
`.github/workflows/` was dropped for that reason, so a push here starts no job.
If the consistency gate is ever wanted on GitHub, its ported version is in
history (`git show 9399f58:.github/workflows/sft1200-consistency.yml`); putting
it back means Actions starts running on every push again.

## Refreshing the mirror

    git switch github-mirror
    git merge --no-edit sync      # brings new build commits
    git push github github-mirror
    git push github --tags        # only when a release tag was added

`git merge sync` is expected to stay conflict-free: the branch edits only
`README.md` and `MIRROR.md`, and drops `.github/workflows/`. If `sync` changes `README.md` (it is the
upstream OpenWrt readme there, with a port banner on top), the conflict is on
this file pair only — keep the mirror version.

## What differs from the Codeberg tree

- `.github/` is removed: upstream workflows, the ported consistency job, issue
  templates for bugs.openwrt.org, the labeler, `formalities.json`,
  `llm-review-rules.md`, the pull request template and the funding file. They
  describe upstream OpenWrt's process, not this port — and the workflows would
  fire on every push here, which this mirror does not want.
- `.forgejo/workflows/` is kept for reference. GitHub ignores it; it is what
  runs on Codeberg, including the consistency job whose GitHub port was dropped.
- `README.md` is rewritten for GitHub. The Codeberg front page keeps the
  upstream OpenWrt README under a port banner.
- `README.sft1200.md` is shared verbatim with Codeberg. Its release links and
  its note on Forgejo URL shapes (`raw/tag/...`) describe the Codeberg host;
  on GitHub the download links in `README.md` are the ones that work.

Nothing else is edited on this branch.
