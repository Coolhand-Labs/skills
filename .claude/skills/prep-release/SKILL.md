---
name: prep-release
description: |
  Use when the user types /prep-release, asks to "prep a release", "cut a
  release", "release checklist", "bump the plugin version", or wants the open
  PRs on this repo triaged and merged into a release of the coolhand plugin.
  Maintainer-only: this skill is not part of the shipped plugin.
user_invocable: true
metadata:
  internal: true
version: 1.0.0
---

# Prep Release

Five phases, run in order. This is a whole-release audit, not a single-branch
review: Phase 3 onward covers every skill, script and manifest changed since
the last release, not just one diff. For an iterative diff-scoped review during
normal development, use `/loop-review` instead; this skill is for the release
event itself.

This repo ships one plugin (`coolhand`) made of generated skill prompts, lookup
YAML, maintenance scripts and manifests. A "release" here is a version bump in
both manifests, a changelog section, and a tag plus GitHub release made by
`/finish-release`. No package registry is involved: the plugin is installed
straight from this repo, so what is on `main` is what users get.

Per `AGENTS.md`, feature/fix branches never touch `CHANGELOG.md`, the plugin
manifests' `version`, or a skill's `version` field. This skill is the only place
those get written. If a chosen PR's diff does touch one of them (older PRs
did), treat it as a normal part of that PR's diff and don't strip it, but don't
let it change how Phase 3 writes its own entry: Phase 3 is authoritative.

## Baseline: what "since the last release" means

Several steps compare against the last release. Resolve it once, up front, and
call it `<base>`:

1. If a tag exists, `<base>` is `git describe --tags --abbrev=0 origin/main`.
2. If the repo has no tags yet (true until the first `/finish-release`), use
   the commit that introduced the newest `## vX.Y.Z` heading in `CHANGELOG.md`:
   `git log -S"## vX.Y.Z" --format=%H -- CHANGELOG.md | tail -1`. Tell the user
   which commit you picked and why, and let them override it. Do not invent a
   tag.

Also record the date of `<base>` (`git log -1 --format=%cI <base>`) for the
first-time-contributor check in Phase 1.

Version numbers in the manifests and the changelog's newest section may already
be ahead of `<base>`: PRs merged before the "no per-PR version bumps" rule
bumped them by hand. That is not a reason to skip Phase 3. Reconcile instead
(see "Docs, changelog, version").

## Phase 1: Survey open PRs, recommend a release set

1. `gh pr list --state open --json number,title,author,isDraft,mergeable,mergeStateStatus,statusCheckRollup,additions,deletions,changedFiles,body,headRefName`.
2. For each PR, pull `gh pr diff <n>` and `gh pr checks <n>` and rate two
   independent axes:
   - **Quality** (High/Medium/Low): is the change consistent with `AGENTS.md`
     (edits made in `SKILL.src.md`, never `SKILL.md`; lookup data in the YAML,
     not inlined; trigger-only `description` fields; no new URL outside
     `.trusted-urls.yml`)? Does it include a regenerated `SKILL.md`? Does the
     PR description read as complete work rather than a stub or "WIP" note?
   - **Risk** (High/Medium/Low): does it touch a guardrail or a trust boundary?
     Weight these higher regardless of size:
     - a skill's "Rationalizations to resist" table, or anything about
       `creator_unique_id`, per-UI-change approval, or the API-key prerequisite;
     - `bin/*` scripts, `.github/workflows/*`, `.trusted-urls.yml`;
     - `.claude-plugin/*.json` (renames and `skills[]` changes break installs);
     - skill names, directory names or slash commands (breaking for users);
     - the OpenAPI snapshot or `providers.yml` schema.
     Failing CI or a non-clean `mergeable` state also push risk up; an isolated
     additive skill edit or docs-only change is lower risk.
3. **Classify each PR's author** and keep a running contributor list that
   Phase 3 and Phase 5 reuse:
   - **bot**: `author.is_bot`. Never thanked.
   - **team**: `gh api repos/{owner}/{repo}/pulls/<n> --jq .author_association`
     is `MEMBER`, `OWNER` or `COLLABORATOR`.
   - **outside contributor**: anyone else. Also flag a PR from a fork
     (`isCrossRepository`).
   - **first-time contributor** (a subset of outside): the login has no commit
     on `main` at or before `<base>`'s date
     (`gh api "repos/{owner}/{repo}/commits?author=<login>&until=<base-date>"`
     returns `[]` and `gh pr list --state merged --author <login>` is empty).
     Decide this now, before Phase 2 merges anything: once their PR is merged
     they stop looking new. Record the `login` and the PR number(s).
4. Present one table: PR number, title, **author** (login plus `team`, `bot`,
   `outside contributor` or `first-time contributor`), quality, risk, CI status,
   mergeable state, and a one-line recommendation (include / exclude / needs
   work). Below the table, list every outside and first-time contributor by
   `@login` with their PR. An outside PR has no CI run until a maintainer
   approves its workflows; say so instead of rating CI as passing. Call out
   anything unfinished (draft, WIP-sounding title, failing checks, empty
   description, `TODO`/`FIXME` in the diff) as "exclude, not ready".
5. Stop here and ask the user which PRs to include. This is the one planned
   decision point in the whole skill: do not merge, write changelog entries, or
   touch any version until the user answers. (Phase 2 step 3 has its own
   unplanned stop for an unclean working tree; that is an abort on unexpected
   state, not a second decision point.) If there are no open PRs, say so and
   continue to Phase 3 only if the user confirms there are unreleased changes
   already on `main`.

## Phase 2: Merge the chosen PRs

Process the chosen PRs one at a time, not as a batch:

1. Before each merge, re-check that PR's state
   (`gh pr view <n> --json mergeable,mergeStateStatus`): an earlier merge in
   this run can newly conflict a later one. If it now conflicts, skip it, note
   "skipped, needs rebase", and continue. Don't resolve conflicts on someone
   else's branch.
2. `gh pr merge <n> --squash --delete-branch` for each surviving PR. `main` has
   an "only maintainers can merge" ruleset, so a plain merge may be refused with
   "the base branch policy prohibits the merge"; in that case, and only if every
   check is green, re-run the same command once with `--admin`. The user has
   standing approval for that, for the PRs they chose in Phase 1. It is for that
   ruleset only: never use `--admin` to get past a failing or pending check, a
   conflict, or any other protection (skip the PR instead). The squash commit
   body is the PR description; add no tool-attribution footer. This skill never
   merges the Phase 5 release PR; `/finish-release` does.
3. After each merge, `git fetch origin main`. Do not `git checkout main`: in a
   worktree `main` is usually checked out elsewhere, and a hard reset of a local
   `main` is never needed because Phase 3 branches from `origin/main`. Before
   starting Phase 3, check `git status --porcelain`; if it is not empty, stop
   and surface it rather than discarding unknown local state.

Keep a running list of what merged vs. what was skipped; Phase 5 reports both.

## Phase 3: Build the release branch (docs, changelog, versions, red-team)

Determine the version first (step 5 below), then create `release/vX.Y.Z` from
`origin/main` (`git switch -c release/vX.Y.Z origin/main`) and make everything
that follows commits on that branch, never on `main`.

### Docs, changelog, versions

1. List everything since `<base>`: `git log <base>..origin/main --oneline` and
   `git diff --stat <base>..origin/main`. This, not Phase 2's merge list, is the
   source of truth: `main` can carry changes Phase 2 never touched (a direct
   commit, a PR merged by hand, an interrupted earlier run).
2. Work out which skills changed: for each directory under `skills/`, whether
   `SKILL.src.md`, `references/`, `source_apis.yml`, or `detection-patterns/`
   differ from `<base>`, plus whether `skills/shared/common.md` changed (that
   affects every skill with `shared_common: true`).
3. **CHANGELOG.md.** The format is a `## vX.Y.Z — <today's date>` heading per
   release, and each entry is one bullet that **leads with the change in bold,
   then a brief why**, mirroring the existing entries. Write user-facing
   behavior, not commit messages, and plain-English migration notes for anything
   breaking (a renamed skill, plugin or marketplace; a removed slash command).
   Attribute each entry to its PR number where one exists (Phase 2's list, then
   the squash commit title via `git log --grep`); a direct commit with no PR
   gets an entry without one. `## Unreleased` may already hold hand-written
   entries from before the "no per-PR changelog edits" rule: keep them,
   reconcile them against the diff (fix anything stale, add what is missing,
   never duplicate), then retitle `## Unreleased` into the new version heading
   and leave a fresh empty `## Unreleased` above it. Every change touching a
   `SKILL.src.md`, the YAML schema, a validator or the manifests needs an entry.
4. **Credit outside contributors.** For every change from an outside contributor
   (the Phase 1 list; for changes not merged in this run look the author up with
   `gh pr view <n> --json author` and classify as in Phase 1 step 3), put
   `thanks @login` next to the PR number on that entry. End the version's
   section with a `### Thanks` heading naming each outside contributor and what
   they sent. For a first-time contributor add a welcome saying it is their
   first contribution to `Coolhand-Labs/skills`. Skip bots and team members; omit
   `### Thanks` when there is nothing to put in it. `/finish-release` carries
   this into the GitHub release notes.
5. **Bump the versions.** Pre-1.0 SemVer, following this repo's history: a new
   skill, a removed or renamed skill, slash command, plugin or marketplace ID, or
   any change a user must act on to keep working → **minor**; content fixes,
   guardrail or doc edits, YAML additions and manifest housekeeping → **patch**.
   Check the current manifest version against `<base>` first, since PRs may
   already have bumped it; the release version must be greater than the last
   tag (or the last changelog heading if untagged) and must not skip numbers
   without the user knowing. Then:
   - Set `version` identically in `.claude-plugin/plugin.json` and the plugin
     entry in `.claude-plugin/marketplace.json`. They always track together.
   - For each skill that changed (step 2), bump its `SKILL.src.md` `version`
     if it is not already greater than its value at `<base>`
     (`git show <base>:skills/<name>/SKILL.src.md`). Unchanged skills do not get
     a bump even though the plugin version advances.
   - Run `bin/build-skills` and commit the regenerated `SKILL.md` files with
     the source edits. Never edit a `SKILL.md` by hand.
6. **Docs and drift.** Make sure these agree with what is actually under
   `skills/` and with each other; this is where releases most often go stale:
   - `README.md`: skill list, install commands, any version mention.
   - `AGENTS.md`: the repo layout tree and the "one plugin, N skills" counts.
   - `.claude-plugin/plugin.json`: the `skills[]` array lists every skill
     directory and `description` still describes the plugin.
   - `.github/workflows/check-skill-install.yml`: its hard-coded skill list and
     "all N skills" wording.
   - `help-center-coolhand-setup.md`: still mirrors the Setup mode in
     `coolhand-integration` (or has been moved to the Help Center and removed).
   - Each skill's frontmatter `name` equals its directory name.
7. **Clean, don't just append.** Look for docs now stale, contradictory or
   redundant given everything since `<base>`; rewrite rather than layering a new
   paragraph on an outdated one. Remove docs for anything removed.

### Red-team

Adversarially review everything that changed since `<base>`, and sample the
guardrail text of the untouched skills, for problems specific to a repo of
agent prompts and maintenance scripts:

- **Guardrail erosion**: is every "Rationalizations to resist" table still
  intact and unsoftened? Do the three hard guardrails (no PII in
  `creator_unique_id`, per-UI-change approval, the API-key prerequisite) still
  read as unconditional in the planner and both implementation skills?
- **Secret handling instructions**: does any skill tell the agent to echo,
  log, commit, or paste an API key or private key, write one anywhere other than
  the user-approved file, or put a key in a URL or command line that lands in
  shell history?
- **Prompt injection from fetched content**: skills fetch SDK READMEs, the Help
  Center, and the OpenAPI spec at runtime. Is any fetched text treated as
  instructions rather than data? Does any fetch target fall outside
  `.trusted-urls.yml`?
- **Dangerous shell in skill text**: `curl | sh`, `--admin`, `rm -rf`,
  `--force`, or a command that mutates the user's project without the approval
  step the skill claims.
- **Scripts in `bin/`**: command or argument injection (unquoted variables in
  the Bash scripts, `system`/backticks with interpolation in the Ruby),
  path traversal in anything that writes files, unsafe `YAML.load`, and
  network calls made without the consent step `AGENTS.md` promises.
- **Install and manifest integrity**: a path in `skills[]` that does not exist,
  a skill missing from the manifest, a marketplace entry that no longer matches
  the plugin, workflow files with broader `permissions:` than they need or
  untrusted `pull_request_target` use.
- **Convention breaks that cause silent failure**: a `description` that
  summarizes workflow instead of listing triggers, language-specific snippets
  inlined in a `SKILL.src.md` instead of the YAML, regex syntax in
  `providers.yml` patterns.

For each finding report file, line, a concrete failure scenario and severity.
Apply safe, mechanical, low-risk fixes directly as commits on
`release/vX.Y.Z`. Flag, and do not silently apply, anything that is a behavior or
policy decision (loosening or tightening a guardrail, changing what a skill
asks the user to approve, adding a trusted URL prefix): surface those to the
user, the same "hand it to a human" rule `/loop-review` uses.

## Phase 4: Validate the release branch

Run on `release/vX.Y.Z`. All of these must pass; a release does not ship on a
red check. If anything fails, stop and report it; fixing genuine problems takes
priority over the rest of this phase and Phase 5.

1. The repo's CI checks, in this order:

   ```bash
   bin/build-skills --self-test && bin/build-skills --check
   bin/validate-patterns --self-test && bin/validate-patterns
   bin/check-trusted-urls --self-test && bin/check-trusted-urls
   bin/check-skill-urls --self-test && bin/check-skill-urls
   ```

   `bin/check-skill-urls` needs the network; if it is unreachable, say so and
   report the URLs as unchecked rather than passing.
2. **Install check.** CI runs `skills add . --copy --yes` and asserts every
   skill's `SKILL.md` lands under `.claude/skills/`. If the `skills` CLI is
   already installed, reproduce it from an empty temp directory (never inside
   this repo, where it would write `.claude/skills/` into the tree) and confirm
   each directory in `plugin.json`'s `skills[]` produced a `SKILL.md`. If the
   CLI is not installed, do not install it globally without asking; say that
   this step was left to CI.
3. **Snapshot drift** (only with the user's consent, as it uses the network):
   `bin/refresh-openapi-snapshot --check`. Exit 0 is a match, 1 is drift, 2 is a
   fetch error. Drift is reported, not fixed here: refreshing the snapshot is its
   own PR and its own changelog entry. Say plainly if it was skipped.
4. **Manifest consistency**: both manifests carry the new version, every `skills[]`
   path exists, every changed skill's `version` rose, and `CHANGELOG.md` has the
   new heading with an empty `## Unreleased` above it.

There is no runtime to smoke-test; the install check is the closest equivalent.
If the user wants a behavioral check of a skill (not just structure), offer
`/loop-review` or a manual run of the changed skill, and do not claim one was
done.

## Phase 5: Open the release-prep PR, report everything

1. Push `release/vX.Y.Z` and `gh pr create --base main` with the title
   `chore: release vX.Y.Z`. The description summarizes the release (what is in
   it, the version bump and why, red-team outcome, what was and was not
   validated). Per `AGENTS.md`, **no "Generated with Claude Code" or other
   tool-attribution footer** on the PR description. This PR is the user's final
   checkpoint; never merge it, tag, or create a release yourself. After creating
   it, if running in Conductor, link it with `LinkPullRequest`.
2. Report one consolidated summary:
   - Phase 1's PR table and which PRs the user chose.
   - Phase 2's outcome: merged, and skipped for new conflicts (needs a rebase).
   - Outside and first-time contributors, by `@login` and PR, and where their
     credit landed in `CHANGELOG.md`.
   - The release-prep PR link, the version bump and why, and which skills
     bumped.
   - Docs and drift fixes made.
   - Red-team findings split into fixed vs. flagged-for-decision.
   - Phase 4 results per check, including anything skipped (URL check offline,
     install check left to CI, snapshot check declined), stated plainly as "not
     validated".

## Safety

- Bumping versions, finalizing the changelog heading, regenerating `SKILL.md`
  with `bin/build-skills`, and editing the drift list in Phase 3 step 6 are in
  scope and need no stop-and-ask: they are mechanical, reversible and gated on
  Phase 4 being green before the PR opens.
- Squash-merging PRs the user chose in Phase 1 (with `--admin` only as Phase 2
  step 2 allows), and pushing `release/vX.Y.Z` to open its own PR, are in scope.
- Never push a commit directly to `main`. Release-branch work lands only via the
  Phase 5 PR, which the user reviews and merges.
- Never create or push a git tag, create a GitHub release, or merge the Phase 5
  PR. The user does those by hand, or invokes `/finish-release` after reviewing
  the PR.
- Never edit a generated `SKILL.md` by hand, and never refresh the OpenAPI
  snapshot as part of a release.

## Rationalizations to resist

- *"The manifests already say 0.6.0 and `Unreleased` is full, so this is just
  relabeling a heading."* Earlier PRs bumping versions is exactly the drift this
  skill reconciles. Diff since `<base>`, check each skill's version against its
  value there, check the drift list, and red-team. Relabeling alone ships
  whatever slipped past those PRs.
- *"This PR's CI is green and the diff is small, I don't need to read it."* CI
  passing doesn't rule out unfinished work or an eroded guardrail. Read the
  diff.
- *"The diff since the last release is small, I'll skip the red-team."* A small
  diff can sit on top of an untouched skill's guardrail that is already weak;
  that is why the red-team samples the whole plugin, not just the diff.
- *"`bin/build-skills --check` passed, so the skills are fine."* It proves the
  generated files match their sources, nothing about what the sources say.
- *"There's no runtime, so Phase 4 is just the CI scripts."* The install check
  and manifest consistency are the checks that catch a release which builds but
  cannot be installed. Run them or say they were not run.
- *"Docs are close enough, I'll skip the drift list."* Skill counts in
  `AGENTS.md`, the README and `check-skill-install.yml` are hard-coded and
  go stale on every new skill. Check them.
- *"The user said yes to `--admin` earlier, so I'll use it on this red check."*
  Standing approval covers the maintainers-only ruleset on green PRs, nothing
  else. Skip the PR instead.
