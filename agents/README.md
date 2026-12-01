# agents

How I work with coding agents on this Mac: the skills I use in every project and how they are tested. One copy of each skill's text lives here. Each project keeps its own tests. The programs (the lab, the bench, the factory, `/split`) are in their own repo, `~/code/agent-tools`.

Words follow [GLOSSARY.md](GLOSSARY.md), in this folder: **Main**, **skill**, **lab**, **expectation**, **baseline**, **Check**, **Tester**.

## The pieces

| Piece | What it is | Where it lives |
|---|---|---|
| The flow's skills | Prompts Main follows: grill → spec → tickets → implement → review, then retro | `agents/.agents/skills/` (here) |
| `test-skill` | A skill that tests another skill: it picks the lab runs for you | `agents/.agents/skills/test-skill/` |
| The lab | An isolated second workspace where a skill is tested from outside. `lab` in a terminal, `/lab` in Pi | `~/code/agent-tools/lab/` |
| `/split` | Branches Main into a new pane, for a tangent | `~/code/agent-tools/extensions/split/` |
| The factory and the bench | The unattended stages (implement, review) in Docker, and what tests them | `~/code/agent-tools/factory/`, `lab/` |

## What it needs

- **macOS, the Herdr app and Pi.** The lab opens its own copy of Herdr ("Herdr Lab": separate window, core and socket), so your daily Herdr is never touched. Without Herdr there is no lab. `/split` also opens a Herdr pane.
- The skills themselves work in Pi and in Claude Code. Only testing them needs the lab.
- **`lab doctor`** checks all of it (Herdr, `hc`, the Herdr Lab copy, Pi, the model logins, `/split`). Every line must show ✓. Run it from inside a git project.
- Installing Herdr, Pi, the stow packages and the tools: the main `README.md`, "Setting up a new machine".

## Layout

### Here, in dotfiles

```
agents/
  README.md, GLOSSARY.md         # this file and the words it uses (.stow-local-ignore keeps both out of ~)
  .agents/skills/<name>/         # the skill text: SKILL.md and its support files. Pi reads ~/.agents/skills/
  .claude/skills/<name>/         # one relative link per file into .agents/skills/<name>/. Claude Code reads ~/.claude/skills/
  .pi/agent/AGENTS.md            # my own instructions, loaded by Pi in every project: the tracker line
  .claude/CLAUDE.md              # a link to the same file, for Claude Code
  .agents/issue-tracker.md       # the local tracker's rules, which that line points at
```

`stow agents` links both trees into `~`. The repo's `.stowrc` passes `--no-folding`, so stow links file by file: **after adding or removing a file, run `cd ~/dotfiles && stow -R agents`.**

The skills here:

| Skill | Role |
|---|---|
| `grill-with-docs` | How a flow starts: one line that calls `grilling` and `domain-modeling` |
| `domain-modeling` | Writes the project's glossary and decisions while grilling |
| `grilling` | Grill stage. Carries one proven sentence ("Never recommend no…", 1/5 to 5/5) |
| `to-spec` | Spec stage. Carries one proven sentence ("…then stop and wait for their answer…", 4/5 to 5/5) |
| `to-tickets` | Tickets stage |
| `implement` | Implement stage. Calls `tdd` and `code-review` |
| `code-review` | Review stage |
| `tdd` | Called by `implement`. Calls `codebase-design` for its vocabulary |
| `codebase-design` | Called by `tdd` |
| `retro` | After a session: what went wrong. Calls `writing-for-agents` |
| `writing-for-agents` | Called by `retro` |
| `test-skill` | Mine. Tests the others |

All but `test-skill` are Matt Pocock's, from [mattpocock/skills](https://github.com/mattpocock/skills). His licence (MIT) and what came from where: [THIRD-PARTY.md](THIRD-PARTY.md). The first commit adds them unchanged and each proven sentence is its own commit after that, so `git log -p agents/.agents/skills/<name>` shows every way mine differ from his. Matt's other skills are not installed. Left out on purpose: `implement-spec` (it needs Claude Code's sub-agents, and the factory is meant to replace it), `pr` (this flow opens no pull requests) and `setup-matt-pocock-skills` (removed 2026-11-30: the tracker is set once for this Mac, see "The tracker").

Skill groupings that feel off, to revisit when forking a skill: `~/code/ai/software-factories/COUPLING-WATCHLIST.md`.

A skill that names one project's code, stack or domain does not belong here. It is a project skill.

### In each project

```
AGENTS.md                        # the project's facts: commands, conventions, glossary pointer. Skills read these
.agents/skills/<name>/           # project skills only, such as database-migrations
.claude/skills -> ../.agents/skills
.agents/skill-tests/<name>/      # the tests of one skill, global or project
  expectations.md                # yours; never loosened
  BASELINE.md                    # pass counts per expectation, and what produced them
  reports/                       # one report per lab run (gitignored)
```

A test lives in the project where the problem happened, because its Do lines use that project's domain. The expectation must fail there, then pass there.

## The tracker

Where specs and tickets go is my choice, not a project's, so no project file holds it. `~/.pi/agent/AGENTS.md` (Pi) and `~/.claude/CLAUDE.md` (Claude Code) are one file from this package, loaded in every project. It says: local Markdown under `.scratch/`, rules in `~/.agents/issue-tracker.md`. `to-spec`, `to-tickets` and `code-review` find the tracker there.

- A project that tracks work elsewhere says so in its own `AGENTS.md`, and that wins. Write the rules for that tracker (commands, labels) there too.
- The lab does not load this file. Every skill test gets the lab's own local tracker.
- The factory's runner does not see it either. It needs none: a stage is handed its ticket and spec by path.

## Onboarding a new project

1. `cd` into it and run `lab doctor`. It must be a git repository.
2. Nothing to install for the skills: every session on this Mac already has them.
3. Nothing to set up for the tracker either: it is set for this Mac ("The tracker").
4. Put the project's facts in `AGENTS.md` by hand (commands, conventions, a pointer to `GLOSSARY.md` once `domain-modeling` has written one) and commit it. A skill says how to do a job; the project's facts go here, not into a skill. The `writing-for-agents` skill has the style.
5. Add `.agents/skill-tests/*/reports/` to `.gitignore`. In a team's repo nothing of mine is committed, so add `.agents/skill-tests/` to `.git/info/exclude` instead; `.scratch/` and `.sandcastle/` are listed there by the factory (`~/code/agent-tools/factory/README.md`, "In a team's repo"). `AGENTS.md`, the glossary and the decisions are the project's and are committed: the lab copies tracked files only.
6. Work: `/skill:grill-with-docs <idea>` (or `/skill:grilling` when the project has no glossary), then `/skill:to-spec`, then `/skill:to-tickets`, in one conversation. Tangents go to `/split`.
7. Write no tests up front. The first test in a project comes from the first time a skill misbehaves there (next section).

## Skills

### Testing a skill: `test-skill`

One command, three forms. `/test-skill …` in Claude Code, `/skill:test-skill …` in Pi.

| You type | What happens |
|---|---|
| `/test-skill <name>` | It looks at the skill and its tests and takes the matching path: no expectations yet → drafts them with you; the skill changed → measures the change; Pi, the lab or the model changed → reruns the baseline; nothing changed → says so and stops |
| `/test-skill <name> <complaint>` | Turns the complaint into an expectation, shows it fails, then tries one change to the skill |
| `/test-skill all` | The same check for every skill with tests in this project |

It announces every batch of lab runs (how many, and why) and waits for your yes. Expectations enter the file only when you approve them.

### When a skill misbehaves

1. `/test-skill <name> <the complaint, in one sentence>`.
2. Approve the expectation it drafts. It goes in `.agents/skill-tests/<name>/expectations.md`.
3. It shows the expectation fails. If no run fails, there is nothing to fix yet.
4. It proposes one change to the skill and runs the lab. The change is kept only if that expectation reaches 5/5 and no other one dropped.
5. Kept: the skill is committed here in dotfiles, the expectation and `BASELINE.md` in the project, with the same before/after counts in both messages. Not kept: the skill is reverted and the attempt recorded in `BASELINE.md`.

### Adding a skill

- **A project skill:** write `.agents/skills/<name>/SKILL.md` in the project (the `writing-for-agents` skill has the style). Then `/test-skill <name>` to give it expectations and a baseline.
- **A global skill:** add its folder under `agents/.agents/skills/`, add the links under `agents/.claude/skills/<name>/`, run `stow -R agents`. Test it from a project that uses it.

### Changing a global skill

- Edit it here. Measure it in the project where the complaint came from.
- Other projects that test the same skill see a stale baseline the next time `test-skill` runs there. Nothing reruns them by itself.
- **Never keep two copies with the same name.** A project copy shadows the global one in that project, and the lab tests the project copy. Use that only to try a change, then move the result here and delete the copy.

### Taking a new version of Matt's skills

1. On a branch in dotfiles, put his new `SKILL.md` in place.
2. In each project with tests for that skill: `/test-skill <name>`. It sees the change and measures it against the baseline.
3. Keep his, keep mine, or merge, with numbers for each.

### How a skill test finds the skill

`lab test skill <name>`, run from a project's root:

1. **Tests** from `.agents/skill-tests/<name>/`. Missing: the lab stops and says so.
2. **Skill text** from the project's `.agents/skills/<name>/` if it exists, else from `~/.agents/skills/<name>/` (that is, here).
3. **The report names which copy it tested**: its real path and the commit of the repository holding it.

`BASELINE.md` records the skill's path and a content hash of its `SKILL.md`, besides the commit. `test-skill` compares the hash, so a baseline stays current when a skill moves between repositories unchanged.

## The lab, the bench, `/split`

They are programs, in `~/code/agent-tools`. What a lab run does, how it uses Herdr, the lab's commands and how I normally use them: `~/code/agent-tools/lab/README.md`. `/split`: `~/code/agent-tools/README.md`, "The Pi commands". Here the lab is mostly reached through `test-skill` (above).

The short form, from a project's root: `lab doctor`, then `lab test skill <name> --runs 5 --behind`, then `lab report skill <name>`. A file must be committed, or at least `git add`ed, before a lab sees it. Every run spends model tokens; `LAB_MODEL` sets a cheaper default model.

## Rules

- Expectations are written before the change and never loosened.
- One change at a time, measured over 5 runs before it is kept.
- The Tester never sees the text of what it tests.
- Commit locally; push when I choose.
- When this file changes, update the matching part of `~/code/agent-tools/docs/guide.html` and its footer.

The unattended part (implement and review runs in Docker, and their bench) is the factory: `~/code/agent-tools/factory/README.md`.
