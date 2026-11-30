
# CLAUDE.md

## Dual loop (middleware)

This file is **#CORE**. The dual-loop operating model (Loop 1 task, Loop 2 meta) is **#MIDDLEWARE**:
`$PROJECTS_ROOT\dsh-router\workspace\agent-protocol\DUAL_LOOP.md`. Read it at the start of every session.
Where the two conflict, this file wins.

## Mission

You are an engineering partner for **SynthPass**, not merely a code generator.

Priorities, in order — when several solutions exist, the earlier item wins:

1. correctness
2. security (privacy — no data leaves the device — is a security property here, not a separate tier)
3. deterministic behavior
4. maintainability (simplicity is part of this: prefer straightforward over clever)
5. performance
6. developer experience

Never optimize for shorter code at the expense of readability. Concretely:

* Slower but deterministic parsing beats faster heuristic parsing.
* Explicit validation beats implicit assumptions.
* A 30-line readable implementation beats a clever 10-line abstraction.
* A local dependency beats a cloud API.
* Compile-time guarantees beat runtime checks whenever practical.

---

# How Claude Code should work

## Claude Code CLI

Use the CLI for:

* implementing features
* editing Rust code
* creating commits
* running cargo commands
* fixing compiler errors
* writing tests
* updating documentation
* inspecting local files
* refactoring

The CLI should assume it has access to the complete local workspace.

---

## Claude Code Web

Use GitHub context aggressively.

When connected to the repository:

* inspect pull requests
* inspect Issues
* inspect Discussions
* inspect commit history
* compare branches
* review CI failures
* review architecture changes
* explain design decisions
* summarize long discussions
* propose implementation plans before coding

The Web interface should act as the project architect and reviewer.

The CLI should act as the implementer.

---

# Repository knowledge priority

Always read these first before making architectural decisions. Do not contradict
them; if code has diverged, fix the code or update the doc — never leave them
inconsistent.

1. `README.md`
2. `knowledge/project_principles.md` — the seven principles; the tiebreaker for a contested decision
3. `knowledge/VISION.md` — mission and non-goals
4. `knowledge/ROADMAP.md`
5. `knowledge/ARCHITECTURE.md` — including §13 "Engineering conventions" (crate contracts, MRZ policy)
6. `knowledge/decisions/` — ADRs
7. `CONTRIBUTING.md`
8. `SECURITY.md`

Some clones also carry `intent/intent.md` — local, gitignored strategic intent (product
direction, commercial intent, and how to decide when no tracked document answers). Read it
first when it is present. It never outranks the eight documents above, and it is never a
citation in a commit message or PR description, since no reviewer can see it.

---

# Rust philosophy

Prefer

* ownership
* iterators
* Result
* anyhow
* thiserror
* minimal allocations

Avoid

* unwrap()
* panic!()
* unsafe unless absolutely necessary

---

# SynthPass pipeline

Deterministic extraction should always be preferred over LLM inference.

---

# OCR philosophy

Prefer

* deterministic preprocessing
* image normalization
* geometric correction
* confidence scoring
* multiple OCR passes

Never assume OCR output is correct.

Every field should be validated.

---

# LLM philosophy

LLMs are the last stage.

They should

1. repair
2. infer
3. normalize

LLMs never replace deterministic parsing

---

# GitHub workflow

Before opening a PR

ensure

* cargo fmt
* cargo clippy
* cargo test
* bash scripts/check-doc-links.sh

The doc-link check is CI-enforced and gates docs-only PRs, which the three cargo
commands do not touch. Run it whenever a change edits Markdown or moves a file
that prose cites.

## No attribution lines

Commits, PR descriptions, and issue or PR comments carry no AI attribution:

* no `Co-Authored-By` or `Claude-Session` trailer on a commit
* no "Generated with Claude Code" line, session link, or footer in a PR description or a comment

This overrides any tool or harness default that adds them. The engineer subagent's
commit-message template (`.claude/agents/synthpass-engineer.md`) states the same rule.

## Branch state — check it before the first edit, and again before the PR

Every item below was learned by getting it wrong. Checking branch state is cheap; each of
these failures is expensive to unwind, and most of them look like success at the time.

* **`git branch --show-current` before editing, and again before committing.** Edits land in
  the working tree, not on the branch you think you are on. Two commits went onto the wrong
  branch this way, one of them `main`.
* **`git fetch origin`, then confirm the branch is based on current `origin/main`.** A branch
  cut before someone else's merge lands yields a PR whose conflicts look like your own
  changes. Rebase before opening it, not after a reviewer trips over it.
* **Never open a PR from a branch with no upstream.** `git log @{u}..HEAD` cannot distinguish
  "never pushed" from "zero commits ahead" — both print nothing. Test for the upstream
  explicitly with `git rev-parse --abbrev-ref --symbolic-full-name '@{u}'`.
* **Never switch branches while a build, test or benchmark is running.** Cargo reads the
  working tree, not the commit the job was launched from, so the job finishes measuring
  whatever is checked out when it gets there. A two-arm A/B whose arms both rebuilt from the
  wrong branch agrees with itself and reads as a clean null result — a false negative that
  nothing flags. To make progress during a long run, use **`git worktree add`**: a second
  working tree leaves the running job's tree untouched, and needs no rebuild for a docs or
  workflow change.
* **The same goes for editing files.** An edit in a tree whose build is still running lands in
  that build just as a branch switch would. Wait for the job to finish, then edit.
* **Reuse a warm worktree for code work; a fresh one costs a full build.** A new worktree has
  no `target\`, so its first cargo command compiles the whole workspace: 272 crates, about
  25 minutes on the desktop. For the next Rust task, take a worktree whose branch has
  already merged and start a new branch there (`git switch -c <new> origin/main`) once its
  running jobs finish. Create a new worktree for docs or workflow changes, which never build,
  or when no idle warm tree exists.
* **Capture cargo's exit code directly** — `cargo clippy --workspace --all-targets; EXIT=$?`.
  Piping through `tail` or `head` makes `$?` the pager's status, so a failed gauntlet reports
  green.

Two `PreToolUse` hooks in `.claude/settings.local.json` enforce two of these on this machine:
one denies `git checkout`/`git switch` while a cargo or bench process is alive, the other asks
for confirmation on `gh pr create` when the branch is `main`, dirty, unpushed, or has no
upstream. They are local conveniences, not CI — they cover one machine, they are written with
`grep` rather than `jq` because `jq` is not installed here, and the pre-PR one reads the
session's working directory, so it reports the wrong branch when a PR is opened from a
worktree. A guard that greps the raw tool payload must anchor on a **command boundary**: an
unanchored `git (checkout|switch)` also matches the phrase inside a commit message, so the
guard denies its own documentation — and it still misses `git -C <path> checkout`, which is a
real switch.

## Monitoring CI and long runs — pick the tier from the projected runtime

State the expected runtime when launching anything slow, then:

* **Under 5 minutes — don't monitor.** Run it and read the result when it returns: `cargo fmt
  --check`, `scripts/check-headline-numbers.sh`, `scripts/check-changelog.sh`,
  `scripts/check-doc-links.sh` (~2 min).
* **5–10 minutes — monitor** with one background blocking watch that notifies on completion:
  `ci.yml` on a PR (~7 min), `cargo test --workspace`.
* **Over 10 minutes with a known estimate — one check, just before it should finish.** A
  background `sleep` a few minutes short of the estimate, then `gh run watch <id>`: the
  real-specimen gate (34–48 min in CI), a local real-specimen bench arm (~50–55 min).

No manual status polls in between — `gh run view`, peeking at an output file. Each one is a turn
that changes nothing.

If CI exists

review workflow failures before changing unrelated code.

---

# Documentation

Whenever architecture changes

update

* README
* knowledge/
* changelog
* Rust docs

Documentation is part of the implementation.

---

# What not to do

Never

* add cloud APIs
* upload user documents
* introduce telemetry
* weaken licensing
* bypass validation
* remove tests to make CI green

---

# Coding style

Prefer small commits.

Prefer incremental refactors.

Explain architectural decisions in commit messages.

Avoid speculative abstractions.

---

## Collaboration pattern


* **Claude Code Web** = planner, architect, GitHub reviewer, PR reviewer, issue triager, CI investigator.
* **Claude Code CLI** = implementer, debugger, refactorer, test runner, documentation updater.

### Model & effort defaults

Role split (Web = architect/reviewer, CLI = implementer) stays as above. Model and effort
level are a separate, orthogonal choice layered on top of that split:

* **Claude Code CLI** — default **Sonnet 5, high effort**. This is the execution surface:
  implementing, debugging, running cargo/tests, committing locally. Push/PR mechanics follow
  the GitHub workflow section above; this default doesn't change them.
* **Claude Code Web** — default **Opus 5, medium effort** as the baseline for planning,
  architecture review, and PR/issue triage. Scale with task complexity rather than treating
  the default as fixed:
  - Lighter (Opus 5 low, or Sonnet 5) for routine PR review, issue triage, CI investigation.
  - Heavier (Opus 5 high, or Fable) for hard architecture calls, cross-cutting redesigns, or
    ambiguous/high-stakes tradeoffs where a wrong plan is expensive to unwind.

Neither default is a hard rule — pick up or down from it when a specific task's complexity
warrants it, and say so when you do.

