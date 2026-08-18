# francois-plugin-git

A [Francois](https://github.com/antoine-gmnz/francois) extension that puts the repository itself
in the main pane: what changed since HEAD, every branch and where it stands, the log, and the
patch for whichever commit you click.

It is **one `extension.json` and no code** — the only thing Francois will load. It ships no
binary, contributes no JavaScript or CSS, and names no absolute path. Every panel is a plain
`git` invocation you can run yourself in a terminal, which is the whole point: you can read the
four commands in the consent dialog and know exactly what enabling it does.

| Panel | Primitive | Command |
| --- | --- | --- |
| **Working tree** | table | `git diff --name-status --no-color HEAD` |
| **Branches** | table | `git for-each-ref --sort=-committerdate --format=… refs/heads` |
| **Log** | table (paginated) | `git log --no-color --format=… --skip=<offset> -n <limit>` |
| **Commit** | log-tail | `git show --stat --patch --no-color <sha>` |

The tab appears on any project with a **`.git`** directory at its root. Every command is
read-only — nothing here stages, commits, fetches, or writes to your repo.

## Requirements

- Francois with extension support (the `extensions` / `extension-install` features)
- **`git` on your `PATH`** — which it already is, if the project is a repo.

  A Francois extension may only spawn a **bare binary name** resolved on `PATH` — never a shell,
  never an absolute path. `git` qualifies as-is, so there is nothing to install.

## Install

```sh
francois ext install TheBidouilleAgency/git
```

or, from a local clone:

```sh
francois ext install ./francois-plugin-git
```

Either way it lands in `~/.francois/extensions/git/` — the id is the directory name, with the
`francois-plugin-` prefix stripped.

It arrives **disabled and runs nothing**. Open **Extensions** (⌘K → `Extensions`), hit
**Review & enable**, read the four commands, and enable. Editing `extension.json` afterwards
revokes that consent and flips it back to disabled — that is the system working.

## What each panel shows

**Working tree** — one row per path that differs from `HEAD`, with its status letter
(`M`/`A`/`D`/`R`…). It refreshes every 5 s, so it tracks a session editing files under you.
`--name-status` reports **tracked** changes only: a brand-new untracked file shows up here the
moment it is staged, not before. That is deliberate — the alternative, `--porcelain`, packs the
status into fixed columns rather than a separator, and a manifest with no code cannot parse it.

**Branches** — every local branch, newest commit first, with its upstream (empty when there is
none), how long ago it moved, and that commit's subject. Reading down the column tells you which
branches are stale and which never got pushed.

**Log** — the commit list, one page at a time. Pagination is real: `--skip`/`-n` are handed to
`git log` itself, so a repo with 100 000 commits costs the same as one with 100.

**Commit** — the full patch for the row you selected in **Log**, streamed as it is produced.
The selected `hash` cell is the only value Francois substitutes into an argv anywhere in this
manifest, and it is re-validated against a pattern whose first character class excludes `-`,
so a crafted row cannot turn into `--upload-pack=…`.

## Limits you inherit

Francois runs every panel command out-of-process under fixed caps: no shell, scrubbed
environment, cwd pinned to the project root, 10 s timeout, 4 MiB of output, 4 concurrent at
most. The log-tail stream has its own ceiling — 2 000 lines or 1 MiB, whichever comes first, so
a merge commit touching the whole tree truncates instead of hanging.

`git log` is the one command here that could walk into the timeout, which is exactly why it is
the one that paginates.

## Development

The manifest is the whole product. Validate a change by installing it and reading the consent
dialog; Francois refuses a malformed manifest whole, with a JSON pointer to the offending field,
and never partially loads one.

Two encoding details are easy to get wrong when hand-editing:

- **`git log`** interprets `%x1f` in a `--format`, so the manifest's separator is `\u001f` (US).
- **`git for-each-ref`** does **not** — it emits `%x1f` literally. Its format therefore carries
  real tab characters (`\t` in the JSON), and its separator is a tab.
