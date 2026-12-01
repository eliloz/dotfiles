# Setting up a second Mac that already has its own dotfiles

The main `README.md`, "Setting up a new machine", covers a fresh Mac. This file is for a Mac that is already in use: it has its own shell files, its own Homebrew packages and perhaps its own stow links. The goal is to switch it to this repo without losing anything that machine needs.

Do the steps in order. Each one ends with a check. A session on that Mac can start from this file alone: "Read ~/dotfiles-new/docs/second-mac.md and start at step 1."

## The rule

**Every config in this repo is used on the second Mac as it is**: zsh, git, mise, uv, nvim, tmux, ghostty, herdr-app, scripts, sbx, agents. This repo wins. The Mac's old dotfiles are replaced, not merged.

Only two kinds of thing carry over from the old setup:

- **What that Mac needs to function and no other machine does.** It stays on that Mac, outside this repo: settings in `~/.zshrc.local`, packages in `Brewfile.local`, secrets in a password manager. Git ignores `*.local`.
- **What I want on every Mac.** It goes into this repo, from the main Mac (see "Changes" at the end).

Nothing that describes that one machine goes into this repo.

## The three Brewfiles

| File | Holds | Tracked |
|---|---|---|
| `Brewfile` | What every Mac needs. Plain `brew bundle` uses it (`HOMEBREW_BUNDLE_FILE` in `.zprofile`) | yes |
| `Brewfile.personal` | Apps for the main Mac only. Never run on the second Mac | yes |
| `Brewfile.local` | That Mac's own packages. Created there, in step 3 | no |

## Steps

**1. Get the repo without touching the current setup.** Both repos are public, so no login is needed:

```sh
git clone https://github.com/eliloz/dotfiles.git ~/dotfiles-new
```

Leave the existing dotfiles and their links alone for now.
Check: `ls ~/dotfiles-new/README.md` works, and the old shell still starts as before.

**2. Find what the old setup has that this Mac cannot do without.** Do not merge file by file. Read the old shell files only for lines this Mac needs and no other machine does: environment variables, PATH entries for tools installed outside Homebrew, the machine's git identity, anything an installer added. Each one goes to one of three places: `~/.zshrc.local` (settings; `.zshrc` sources it last), a password manager (secrets), or `Brewfile.local` (packages; step 3).
Check: a written list of what was carried over and where each item went.

**3. Fill `Brewfile.local` from the difference.**

```sh
brew bundle dump --force --file=/tmp/Brewfile.installed          # everything installed here
names() { grep -E '^(tap|brew|cask) ' "$1" | sed 's/,.*//' | sort -u; }
names /tmp/Brewfile.installed > /tmp/installed
names ~/dotfiles-new/Brewfile  > /tmp/shared
comm -23 /tmp/installed /tmp/shared     # installed here, not in the shared list  → candidates for Brewfile.local
comm -13 /tmp/installed /tmp/shared     # in the shared list, missing here         → `brew bundle` will install these
```

Go through the first list by hand. A line is either *this Mac only* (into `~/dotfiles-new/Brewfile.local`), *wanted on every Mac* (note it for the main Mac), or *not needed any more* (leave it out). A tool that brew lists under its full name (`docker/tap/sbx`) and the Brewfile under a short one shows up in both lists; treat it as the same.

Then `brew bundle --file ~/dotfiles-new/Brewfile` and `brew bundle --file ~/dotfiles-new/Brewfile.local`.
Check: `brew bundle check --no-upgrade` passes for both files. Without `--no-upgrade` it also fails on packages that only need `brew upgrade`.

**4. Switch over.** In the old dotfiles, if they were stowed: `stow -D <each package>`. Move the old folder aside; do not delete it yet. Rename `~/dotfiles-new` to `~/dotfiles`. Dry run first:

```sh
cd ~/dotfiles && stow -n -v zsh git mise uv nvim tmux ghostty herdr-app scripts sbx agents
```

A conflict means a real file is in the way. Move it aside. Never use `--adopt`: it would overwrite the repo's copy with that Mac's file. Then run the command without `-n`.

Then create `~/.zshrc.local` from the list made in step 2, and add the git include from step 3 of the main README:

```sh
git config --global --add include.path ~/.config/git/personal-repos.gitconfig
```

The Mac's own git identity stays in `~/.gitconfig`. The include only applies inside `~/dotfiles` and `~/code/agent-tools`.
Check: a new shell starts without errors; `readlink ~/.zshrc` points into `~/dotfiles`; a command that depends on a line from step 2 still works.

**5. The rest of "Setting up a new machine"** in the main `README.md`, steps 4 to 11: mise, Python, rustup, Herdr, Claude Code, agents, the agent tools, nvim. Step 10 there is the agent tools: clone to `~/code/agent-tools` and run `./install`.

Two things are in no repo and must be made on each Mac: `~/.pi/agent/auth.json` (the model login) and the default model in `~/.pi/agent/settings.json`.
Check: `mise ls` shows no missing tools; `nvim` opens and `:Mason` shows everything installed.

**6. Prove the lab.**

```sh
cd ~/code/agent-tools && npm test                    # 59 pass
cd <any git project> && lab doctor                   # every line ✓; a ○ on "checked versions" means: run the selftest
lab selftest --behind                                # passes; uses tokens
```

If this Mac's model login cannot use the default model, set `LAB_MODEL` in `~/.zshrc.local`. The lab runs its own re-signed copy of Herdr.app; if the Mac refuses to run it, or Herdr cannot be installed, there is no lab there. The skills still work; only testing them does not.

The factory also needs Docker Desktop and a model key inside its runner: `factory doctor` in a project says what is missing.

## Then: working in a project

In a project: `lab doctor`, write `AGENTS.md` (the project's facts only), then `/grill-with-docs <idea>`, `/to-spec`, `/to-tickets`. The tracker needs no setup: it comes from `~/.pi/agent/AGENTS.md`, and specs and tickets go in the project's `.scratch/`. The first time a skill misbehaves: `/test-skill <name> <complaint>`. Details: `agents/README.md`, "Onboarding a new project".

Baselines measured on one Mac say nothing about another model or another project. The first baseline on the second Mac comes from the first complaint there.

## Changes

The second Mac only pulls: `cd ~/dotfiles && git pull`, then `stow -R` any package that gained files, then `brew bundle`. Same for `~/code/agent-tools`: `git pull && ./install`.

A change wanted on every Mac is made on the main Mac, pushed, and pulled here. `Brewfile.local` and `~/.zshrc.local` are never tracked and stay where they are.
