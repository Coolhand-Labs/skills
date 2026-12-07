---
name: finish-release
description: |
  Use when the user types /finish-release, asks to "merge and tag the
  release", "publish the release notes", or "ship vX.Y.Z" after reviewing the
  release-prep PR opened by /prep-release on this repo. Maintainer-only: this
  skill is not part of the shipped plugin.
user_invocable: true
metadata:
  internal: true
version: 1.0.0
---

# Finish Release

The counterpart to `/prep-release`. That skill stops at an open release PR and
never merges, tags or creates a release; this one starts once the user has
reviewed that PR. Running it is the user's go-ahead to **merge, tag and publish
release notes**. Three steps, in this order: **merge, tag, release notes**. The
tag is cut on the merge commit and the release is created with `--verify-tag`,
so each step needs the one before it.

**What tagging does here:** nothing automatic. There is no publish workflow and
no package registry; users install the plugin straight from this repo, so the
code was already live when the release PR merged to `main`. The tag and GitHub
release are the permanent, citable record of that version. `main` also has an
"only maintainers can tag" ruleset, so the tag push needs a maintainer account.
Say all of this in the final report so nobody waits for a publish run that will
not happen.

## Phase 1: Preconditions (abort on any failure, change nothing)

1. `git fetch origin --tags`.
2. Find the release-prep PR: head branch `release/vX.Y.Z`, title
   `chore: release vX.Y.Z`
   (`gh pr list --state open --search "release in:title" --json number,title,headRefName,isDraft,mergeStateStatus`).
   Take `X.Y.Z` from it; the tag is `vX.Y.Z`. If there is no open PR, look for a
   merged one (`--state merged`); if it is merged but untagged, skip Phase 2 and
   continue from its merge commit. If there is neither, stop.
3. Read everything from the PR head (`git fetch origin release/vX.Y.Z`, then
   `git show origin/release/vX.Y.Z:<path>`), never the working tree:
   - `.claude-plugin/plugin.json` and the plugin entry in
     `.claude-plugin/marketplace.json` both say `X.Y.Z`.
   - `CHANGELOG.md` has a `## vX.Y.Z` heading and `## Unreleased` above it is
     empty.
   - `X.Y.Z` is greater than the latest tag, when one exists
     (`git describe --tags --abbrev=0 origin/main`). With no tags yet it must be
     greater than the previous `## vX.Y.Z` heading in the changelog.
4. The PR is open, not a draft, and every check passes (`gh pr checks <n>`).
   `mergeStateStatus` is `CLEAN`, or `BLOCKED` solely because of the "only
   maintainers can merge" ruleset: the checks are all green, no review is
   outstanding or requesting changes, and an active ruleset of that name exists
   (`gh api repos/{owner}/{repo}/rulesets --jq '.[] | select(.enforcement == "active") | .name'`).
   Record which of the two it is; Phase 2 needs it. A red or pending check, a
   conflict, a `BLOCKED` state with any other cause, or a `BEHIND`/`DIRTY` state
   stops the run: report it, don't merge around it.
5. The tag does not already exist, locally (`git tag -l vX.Y.Z`) or on the
   remote (`git ls-remote --tags origin 'vX.Y.Z*'`), and no release exists
   (`gh release view vX.Y.Z` fails). If the tag exists but the release does not,
   skip to Phase 4 after confirming the tag points at the release merge commit.

## Phase 2: Squash-merge the release PR

1. Save the PR description verbatim to a gitignored scratch file:
   `gh pr view <n> --json body --jq .body > .context/release-pr-body.md`.
2. `gh pr merge <n> --squash --delete-branch --subject "release vX.Y.Z (#<n>)" --body-file .context/release-pr-body.md`.
   The `(#<n>)` is added by hand because `--subject` is used verbatim. The PR
   description is the squash commit body; add no other text and no tool
   attribution. Try the plain merge first. If it is refused with "the base
   branch policy prohibits the merge" and Phase 1 step 4 found the "only
   maintainers can merge" ruleset to be the only blocker, run the same command
   once more with `--admin`: that ruleset is the one thing `--admin` may bypass.
   Never use `--admin` for a failing or pending check, a conflict, a missing
   review, or any other ruleset or protection, and never retry it a second time.
   For any other refusal, stop and report.
3. `git fetch origin main --tags`. Take the merge commit from
   `gh pr view <n> --json mergeCommit --jq .mergeCommit.oid` and check
   `git show <sha>:.claude-plugin/plugin.json` still says `X.Y.Z`.

## Phase 3: Tag

1. If earlier tags exist, check how they were made (`git cat-file -p v<previous>`)
   and match it; otherwise use an annotated tag.
   `git tag -a vX.Y.Z <merge commit sha> -m "vX.Y.Z"`. The target is the merge
   commit, not `origin/main` HEAD, in case something merged after it.
2. `git push origin refs/tags/vX.Y.Z`. Push only that ref, never `--tags`. If
   the "only maintainers can tag" ruleset refuses it, stop and report; do not
   try another route to create the tag (not the web API, not a release created
   without `--verify-tag`).
3. Verify with `git ls-remote --tags origin 'vX.Y.Z*'`. Shell output filters can
   swallow `git push` output, so don't trust its silence; the `^{}` line must
   show the merge commit.

Tags for versions before this one (for example v0.3.2 through v0.5.0) do not
exist. Do not backfill them unless the user asks.

## Phase 4: Release notes

1. Find a format template. If this repo has a previous release, use
   `gh release view v<previous> --json body --jq .body`. If it does not (the
   first run), use the latest release of a sibling repo as a structural guide
   only: `gh release view -R Coolhand-Labs/coolhand-cli --json body --jq .body`.
   Match its tone and structure, never its content: a one-paragraph "What's new"
   summary, a section per theme with the PR numbers linked, and sections for
   anything users must act on. Always include **Upgrading** (breaking changes
   with the exact migration steps; say "nothing to do" when there are none),
   **Install** (the two supported routes: `skills add Coolhand-Labs/skills -g`,
   and `/plugin marketplace add Coolhand-Labs/skills` then
   `/plugin install coolhand@coolhand-labs`), and **Resources**. Include other
   sections only when they have content.
2. Source the content from the `## vX.Y.Z` CHANGELOG section and the merged PRs
   since the previous release or baseline (`git log <base>..vX.Y.Z --oneline`),
   reading the PRs and diff for anything the changelog compresses. Write for
   users of the plugin: what each skill now does, and the slash command to use
   it. Use full `https://github.com/Coolhand-Labs/skills/...` URLs (blob links
   pinned to the tag for docs), not relative links, because the notes render on
   the Releases page.

   **Carry contributor credit across.** The notes are written from the
   changelog, not copied, so the credit has to be written in again. Take the
   `thanks @login` entries and the `### Thanks` section from the changelog
   section: put `thanks @login` next to the PR on each of those entries, and add
   a `## Thanks` section (after the theme sections, before Resources) naming
   each outside contributor and what they sent, with a welcome for any
   first-time contributor.
3. **Verify every claim and link before publishing.** Don't describe a behavior
   you haven't read in the skill source or the PR. For any issue or follow-up the
   notes mention, `gh issue view <n> --json state`: drop closed ones. A release
   note that misstates scope is worse than a short one.
4. Write the notes to `.context/release-notes-vX.Y.Z.md` (gitignored).
5. **Check contributor credit before publishing.** For every `(#N)` in the
   changelog section, `gh pr view N --json author`; for each author who is
   neither a bot nor a team member (`gh api repos/{owner}/{repo}/pulls/N --jq .author_association`
   is not `MEMBER`, `OWNER` or `COLLABORATOR`), the notes file must carry
   `thanks @login` on that change and a `## Thanks` section naming them, plus a
   first-contribution welcome if they had no commit on `main` before the
   previous release. If any of it is missing from the notes or the tagged
   changelog, stop and tell the user before publishing; don't edit the tagged
   changelog silently.
6. `gh release create vX.Y.Z --verify-tag --title "vX.Y.Z" --notes-file .context/release-notes-vX.Y.Z.md --latest`.
   Not a draft and not a prerelease. Confirm with
   `gh release view vX.Y.Z --json name,tagName,isDraft,url`. Per `AGENTS.md`,
   no tool-attribution footer in the notes.

## Phase 5: Report

State, in the final message:
- The merged PR number, its squash commit, and the tag (which points at it).
- The release URL.
- Outside and first-time contributors credited, by `@login` and PR (or that
  there were none).
- That no publish run exists for this repo: the plugin was already live from
  `main`, and the tag and release are the record.
- Anything the user must do next, such as announcing a breaking change.

## Rationalizations to resist

- *"The manifest on my branch says X.Y.Z, close enough."* Read it from the PR
  head before merging and from the merge commit after. Tagging a stale checkout
  records the wrong code under the version.
- *"`--admin` got the merge through last time, so I'll just use it."* Only for
  the "only maintainers can merge" ruleset, only after the plain merge was
  refused and every check is green. Any other block is not a ruleset to bypass:
  stop and report.
- *"Checks are probably green, I'll merge."* Run `gh pr checks`. A release does
  not ship on a red or pending build.
- *"The default squash message is fine."* The title (`release vX.Y.Z (#n)`) and
  the PR description as the body are the permanent record; set both explicitly.
- *"I'll publish the notes first and tag after."* `--verify-tag` exists so a
  release can't point at nothing; otherwise GitHub creates the tag itself from
  the default branch tip, unannotated and unreviewed.
- *"No tags exist, so I'll tag the earlier versions too while I'm here."* Only
  on request. Tagging a guessed commit under an old version number creates a
  false record.
- *"`git push` printed nothing, so it probably worked."* Verify with
  `git ls-remote`.
