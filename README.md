# id_vvcs

`vvcs`: version control for many agents in one checkout. Git stays underneath
and stays the wire format; vvcs is a thin front end that keeps agents from
destroying each other's work.

The problem it solves: several sessions share one checkout, and a plain
`git commit` runs the repository's hooks. A hook like prek's pre-commit stashes
every unstaged change tree-wide and restores it afterwards. One session's
commit can then cost another session its staged-ness and sometimes its content.

## Use

```sh
vvcs status                          # branch, ahead/behind, staged/unstaged/untracked
vvcs commit -m "fix: x" src/a.rs     # exactly these paths, nothing else
vvcs log                             # this checkout's operations
vvcs undo 4                          # back to the state before operation 4
vvcs worktree new feat/x [BASE]      # .tmp/wt/feat-x, shared cargo target
vvcs worktree rm feat/x [--force]
vvcs -C DIR status                   # in another checkout
vvcs mcp                             # the same six tools as an MCP server on stdio
```

| Command | What it does |
|---|---|
| `status` | One line for the branch (`branch main at 1a2b3c4, origin/main ahead 1 behind 0`), then one line each for conflicted, staged, unstaged and untracked paths (at most 30 per line, the rest counted). |
| `commit -m MSG [--no-check] PATH...` | Snapshots first. Then runs the repo's `vvcs.format` and `vvcs.lint` commands on the paths (see below), adds untracked paths among them, and runs `git commit --only --no-verify -- PATH...` with `core.hooksPath=/dev/null`. The commit holds the work-tree content of those paths and nothing else. Other staged entries stay staged, unstaged changes stay unstaged, and no hook runs. |
| `log [N]` | This checkout's last N operations (default 20): number, time, what, and the branch and HEAD before it. Operations of other worktrees are counted, not listed. |
| `undo [OP]` | Snapshots the current state, then restores HEAD (and the branch it was on), the work tree and the index from the snapshot taken before OP (default: the newest). The work tree is restored byte for byte: tracked and untracked files, with modes. Files the snapshot lacks are removed. Ignored files are not touched. `undo` of an undo's own operation redoes. |
| `worktree new BRANCH [BASE]` | `git worktree add` under `<main checkout>/.tmp/wt/<branch, / as ->`. Creates a new branch from BASE (default HEAD), or uses the existing branch. Adds `/.tmp/` to `info/exclude` unless it is already ignored. Writes `.tmp/wt/.cargo/config.toml` once, pointing every worktree at `.tmp/cargo-target`. |
| `worktree rm BRANCH [--force]` | Snapshots the worktree, then removes it. The branch is kept. To get its last state back, run `worktree new BRANCH` and then `undo OP` in it. |

Exit codes: 0 done, 1 refused or git failed (the reason is on stderr), 2 bad
command line.

### The operation log

Before every mutating call (`commit`, `undo`, `worktree new`, `worktree rm`),
vvcs records a snapshot without touching the checkout:

- the index, as a tree (`git write-tree`)
- the work tree, as a tree: a copy of the index in a temporary file with
  `git add -A` applied to it, so untracked files are in and ignored files are out
- one commit whose tree is the work tree. Its parents are HEAD (if any) and a
  commit of the index tree. Its message records the checkout, the branch and HEAD.

The commit is kept as `refs/vvcs/ops/<n>`. The number is taken with
`update-ref` against an empty old value, so two vvcs processes never share a
number; a lost race is retried, up to eight times. The refs are shared by all
worktrees of a repository. Each operation belongs to the checkout it was taken
in, and `undo` refuses an operation from a different checkout.

### Formatters and linters

`commit` runs the commands under the git config keys `vvcs.format` and
`vvcs.lint`, with the paths appended. It reads them from the repository's
config, then from a committed `.vvcs.config` at the top of the repository (git
config syntax). Formatters run first and may change the files. Then the linters
run. If any command fails, nothing is committed, and the command's last lines
are reported. Each command is split on spaces and run without a shell. Deleted
paths are not passed to the commands. `--no-check` (MCP: `check: false`) skips
all of them.

```sh
git config --add vvcs.format "treefmt --no-cache"
git config --add vvcs.lint "taplo check"
```

A committed `.vvcs.config` runs whatever command the repository names. That is
the same trust a repository's git hooks get.

### MCP

`vvcs mcp` serves the tools `status`, `commit {paths, message, check?}`,
`log {limit?}`, `undo {op?}`, `worktree_new {branch, base?}` and
`worktree_rm {branch, force?}`. Every tool takes an optional `dir`. A tool's
answer is the CLI's text, and a refusal comes back as `isError: true`.

## Jujutsu: what it would add, and should vvcs be a front end over it?

[Jujutsu](https://github.com/jj-vcs/jj) (`jj`) can run colocated with git, in
the same directory as `.git`. It is packaged in nixpkgs as `jujutsu` (0.48.0 at this flake.lock).

What jj would give on top of vvcs 0.1:

- **Automatic snapshots.** jj records the working copy as a commit at the start
  of every command, and keeps an operation log (`jj op log`, `jj undo`,
  `jj op restore`). This is what `refs/vvcs/ops` does by hand, but it covers
  every command, not only vvcs's mutating ones.
- **Concurrent operations without locks.** Two jj processes that change the repo
  at once both succeed. Their operations become two heads of the operation log,
  and the next command merges them. vvcs only makes operation numbers race-free.
- **First-class conflicts.** A rebase never stops halfway: conflicts are recorded
  in commits and resolved later.
- **Commits that are easy to reshape.** `jj split`, `jj squash -i` and
  `jj commit PATHS` work on any commit, and the commits after it are rebased
  automatically.
- **Workspaces.** `jj workspace add` is the counterpart of git worktrees.

Why vvcs is not a front end over jj yet:

- jj has no index. In a colocated repository, jj rewrites git's index and HEAD
  to match its own working-copy commit. The sessions we protect use plain git,
  where staged-ness is the handoff signal, so jj would cost exactly the staged
  state vvcs exists to keep.
- All sessions in one checkout share one working-copy commit. jj snapshots it
  for everyone, so there is no per-agent attribution. Separate workspaces or
  worktrees are needed either way, and those are the real fix (`worktree new`).
- One more tool on every host, and one more storage format next to `.git`.

Decision: vvcs stays a git front end for now. Revisit once every agent commits
through vvcs and nothing relies on git's index directly. jj workspaces, one per
agent with vvcs as the front end, are then the natural next step. Tracked in the
follow-up issue linked from Industrial/nixos-dotfiles#1069.

## Not in 0.1

- Restoring only some paths from a snapshot (`undo OP -- PATH...`).
- Pruning old operations (`refs/vvcs/ops` keep their objects alive).
- Intent-to-add, skip-worktree and conflict entries do not survive a snapshot.
  `write-tree` refuses an index with conflicts, so resolve conflicts before a
  mutating call.

With Nix: `nix run github:Industrial/id_vvcs`. With cargo: `cargo install id_vvcs`.

## Development

```sh
devenv shell -- check       # fmt, clippy -D warnings, tests, cargo package
devenv shell -- check-nix   # alejandra, nix flake check
devenv shell -- coverage    # cargo llvm-cov, then id_vcov check against coverage.toml
devenv test                 # check and check-nix: the CI gate
```

The tests create temporary repositories only, and every git run in them ignores
the global and system git config.

## License

MIT
