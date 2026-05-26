# git-spellcheck

Interactive spell-check for git commit messages. Catches typos in `git commit -m "..."` and offers to fix them — without forcing you into a modal editor.

## Install

```sh
brew tap bdoney20/tap
brew install git-spellcheck
git spellcheck install
```

That last step writes a `commit-msg` hook into `~/.git-template/hooks/`, so the spell-check activates in every new repo you `git init` or `git clone` from then on.

For repos that already exist on disk, run `git spellcheck install --here` inside each one.

## What it does

```text
$ git commit -m "fxi typo in user servce"

⚠ Possible misspellings in commit message:
  fxi                   →  fix, foxy, fix's, FBI
  servce                →  service, serve, serves, servos

[c]ommit as-is, [e]dit, [a]bort?
```

- **`c`** — commit unchanged.
- **`e`** — opens `aspell -c`, which walks through each typo with numbered suggestions; press a number to accept, `i` to ignore, `a` to add to your personal dictionary.
- **`a`** — abort the commit; nothing happens.

To skip the hook for a single commit: `git commit --no-verify -m "..."`.

## Personal dictionary

Project names, jargon, acronyms — add them once and never get flagged again:

```sh
git spellcheck add EasyPost
git spellcheck add kraken
```

The file lives at `~/.aspell.en.pws`. You can also press `a` while inside the `aspell -c` editor to add the current word.

## Commands

| Command | Effect |
|---|---|
| `git spellcheck install` | Set up for future `git init` / `git clone` (via `init.templateDir`). |
| `git spellcheck install --here` | Install into the current repo only. |
| `git spellcheck uninstall` | Remove from current repo. |
| `git spellcheck uninstall --global` | Remove the global template hook + clear `init.templateDir`. |
| `git spellcheck check <file>` | Run the spell-check on a file (internal — used by the hook). |
| `git spellcheck add <word>` | Add a word to your personal dictionary. |
| `git spellcheck --version` | Print the version. |

## How it works

The hook installed in each repo is a one-liner shim:

```sh
#!/bin/sh
exec git-spellcheck check "$@"
```

That means `brew upgrade git-spellcheck` updates the logic everywhere — you never need to re-install per-repo.

The hook safely skips:

- Merge commits (`Merge ...`)
- Fixup / squash commits (`fixup!`, `squash!`)
- Empty messages
- Comment lines and `Co-Authored-By:` trailers

## Requirements

- `bash`, `git`, `awk` (standard on macOS/Linux)
- `aspell` (Homebrew installs this automatically)

## License

MIT
