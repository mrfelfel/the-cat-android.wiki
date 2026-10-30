# Development

## Repository model

Since 2026-10-30 there is **one published repository**: [mrfelfel/the-cat-android](https://github.com/mrfelfel/the-cat-android), a genuine GitHub fork of [DrKLO/Telegram](https://github.com/DrKLO/Telegram). Its history is the official `12.10.1` commit plus The Cat's patch series — nothing else.

- Local checkouts publish through a remote named **`fork`** (there is no `origin`).
- Local branches that still carry pre-rebrand history must **never** be pushed to the fork — it would poison the clean series.
- The three old releases live on the renamed archive repository (`the-cat-android-archive`).
- Signing secrets exist only as Actions secrets; never echo them, never commit them.

## Publishing (summary)

1. Create a scratch worktree at the upstream base: `git worktree add --detach /tmp/thecat-series 62b56a07c`
2. `rsync` the working tree into it, excluding: `.git`, `.claude/`, `.gradle/`, `local.properties`, keystores, `network-base/`, `dist/`, `build/`, `.cxx/`, third-party submodule directories.
3. `git add -A`, split into the series' logical commits by area (build → fonts/Persian → rebrand → server/catnet → billing → docs → CI → catch-all).
4. `git fetch fork main`, commit on top of it, `git push fork HEAD:refs/heads/main`.

The full recipe lives in [`AGENTS.md`](https://github.com/mrfelfel/the-cat-android/blob/main/AGENTS.md) under **Publishing**.

## Conventions

- **Commits:** conventional prefixes — `feat:`, `fix:`, `docs:`, `build:`, `ci:`, `chore:`; keep changes split by concern instead of one giant commit.
- **Documentation:** all prose docs live in [`docs/`](https://github.com/mrfelfel/the-cat-android/tree/main/docs) and are written in English. `README.md`, `AGENTS.md` and `CLAUDE.md` stay at the repository root (the README is the project's face; the two agent files are auto-discovered by tooling at the root).
- **Build mechanics and R8 rules:** [`CLAUDE.md`](https://github.com/mrfelfel/the-cat-android/blob/main/CLAUDE.md).
- **Operational briefing (repo model, priorities, hard rules):** [`AGENTS.md`](https://github.com/mrfelfel/the-cat-android/blob/main/AGENTS.md).

## Hard rules

- The signing keystore and its passwords never enter a published repo.
- No traces of the pre-rebrand identity in anything published.
- The `~/.gradle` symlink (when present on a build machine) must not be recreated as a real directory.
- Do not re-add per-server scoped filenames or multi-server UI — that layer was reverted on purpose (single Cat server, stock loaders).
