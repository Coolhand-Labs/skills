---
name: coolhand-triage
description: |
  Use when the user types /coolhand-triage (or /coolhand:coolhand-triage), or
  asks a coding agent to go through the Coolhand optimizations that apply to the
  repository it has open: triage them, accept or dismiss them, assign one,
  implement one and open a PR for it, or review optimizations that someone
  assigned and never finished. Also use when a SessionStart or inbox line says
  Coolhand optimizations apply to this repo, when a Paperclip task asks for
  Coolhand optimizations to be evaluated or implemented, or when the user
  mentions triage-optimizations, claim-optimization, complete-optimization,
  close-optimization or a Coolhand-Optimization PR trailer. Do not use for
  setting up Coolhand capture (use /coolhand-setup), for browsing
  optimizations without acting on them (use coolhand search-optimizations), or
  for writing or editing optimizations.
user_invocable: true
argument-hint: "[optimization id]"
version: 0.2.0
---

# Coolhand Triage (evaluate, implement or dismiss optimizations)

Coolhand proposes optimizations for the AI features a team runs. This skill lets the coding agent that already has the team's repository open decide what to do with them: assign the ones worth doing, implement one as a pull request, or dismiss the ones that do not fit, with a reason. Two modes:

- **Triage a batch** only reads code and records decisions on the optimizations (assigning, dismissing, and completing stale ones that are already done). Use it when the user wants a quick pass over what is waiting.
- **Implement one** changes the code and opens a pull request. Use it when the user names an optimization, or after a triage pass when they pick one.

A line at the start of a session saying Coolhand optimizations apply to this repository is only a prompt to offer this skill. Do not start either mode from it until the user agrees.

Arguments to the slash command: `$ARGUMENTS`. When the user typed `/coolhand-triage` (or `/coolhand:coolhand-triage`), they pick the mode:

- **Nothing after the command:** run Triage a batch for this repository.
- **One optimization id** (the id as `triage-optimizations` and `get-optimization` print it): run Implement one for that optimization.
- **Anything else:** treat it as the user's request.

If the skill was loaded some other way (the user asked in their own words, or a session-start line), take the mode from what the user said, and if it does not say which, ask which one they want before doing anything. Inside a Paperclip task (see below) take the mode from the task text, and if it does not say, run Triage a batch.

An **assignment** is a note on the optimization: who said they would work on it, when, and where (`work_item_url`). It is not a lock and not a status. The optimization stays `proposed`, anyone can take it over, and an assignment older than 7 days with no resolution is marked `stale`.

## Rationalizations to resist

| Excuse | Counter |
|---|---|
| "`get-optimization` failed, but the search results show enough to summarize it." | A live session did exactly this and invented a full analysis and plan from search results. `search-optimizations` and `triage-optimizations` list items; the analysis, plan and instructions only exist in the `get-optimization` response. Report the exact error and stop. |

If you find yourself constructing a second rationalization, surface it to the user instead of acting on it.

## Tools

Prefer the Coolhand MCP tools when they are configured in this session (`triage_optimizations`, `get_optimization`, `claim_optimization`, `complete_optimization`, `close_optimization`). Otherwise use the `coolhand` CLI with `--json` so the output is parseable:

| Step | MCP tool | CLI |
|---|---|---|
| List a batch | `triage_optimizations` | `coolhand triage-optimizations --repo-auto --json` (`--limit N` for more than 10) |
| Read one | `get_optimization` | `coolhand get-optimization <id> --json` |
| Assign | `claim_optimization` | `coolhand claim-optimization <id> --repo-auto [--work-item-url <url>] --json` |
| Dismiss or reject | `close_optimization` | `coolhand close-optimization <id> --repo-auto --reason-code <code> [<note>] --json` |
| Complete | `complete_optimization` | `coolhand complete-optimization <id> --repo-auto --note <text> [--pr-url <url>] --json` |

`coolhand help <command>` is the flag spec; do not guess flags. Use the latest CLI: `npx coolhand-cli@latest <command>`, or `npm install -g coolhand-cli@latest`, and check `coolhand --version`: it must be 0.15.0 or later, the first version with these commands, a non-zero exit when the server rejects the arguments, and complete (untruncated) large piped `--json`. These commands use the client's private key (a stored client's, or `COOLHAND_PRIVATE_KEY`; server-side and CLI use only: never print it, never put it in a file that is committed).

**Use the right client.** Run `coolhand clients` to see the clients stored on this machine (the default is marked `*`). If there is more than one, pass `--client-id <id>` on every command, with the id of the client the optimizations belong to (ask the user if you do not know it; in a Paperclip task use the client the task names; if it names none and several are stored, comment and stop). With none stored, do not pass it: that disables the `COOLHAND_PRIVATE_KEY` fallback. Each command prints `Client: <name> (<id>)` to stderr when it uses a stored client: check that it is the right one. A stored client's key is used before `COOLHAND_PRIVATE_KEY`, which is only a fallback when no client is stored and `COOLHAND_CLIENT_ID` is unset, so the environment variable does not choose the client for you. Never act as a client that is not the one the optimizations belong to. If the key is missing and you are not in a Paperclip task, `coolhand login --scope private` provisions it; the user approves that in the browser.

`--repo-auto` uses the git remote of the current directory (`git remote get-url origin`) as the repository. Triage then lists the optimizations matched to this repository plus the ones not yet matched to any repository (each marked `repo_match: unmapped`, shown as "(not yet matched to a repo)"), and leaves out the ones already rejected for this repository. Claim, complete and close with it teach Coolhand which repository an optimization belongs to. With the MCP tools, pass `repo` (the same remote URL, with any `user:token@` part removed first; never print it raw) on `triage_optimizations`, `claim_optimization`, `complete_optimization` and `close_optimization`, and `include_unmapped: true` on `triage_optimizations`. If the CLI does not know the flag, upgrade it rather than running without it. If a command with the flag fails and the CLI says to run it again without it, the server does not support repository mapping yet: report that and stop instead of dropping the flag. If the triage output has `unmapped_supported: false`, unmapped items were left out: say so in your summary.

Reason codes for `close-optimization`: `not_relevant`, `already_done`, `wrong_analysis`, `insufficient_context`, `too_risky`, `not_now`, `other`.

With the repo flag (`--repo-auto`, or `repo` on `close_optimization`), `not_relevant` on a `proposed` optimization rejects it for this repository only: it stays `proposed` for the team's other repositories. A close for the whole client is a call without the repo flag, or any reason code other than `not_relevant`. Report the result's `rejected_for_repo` value for a rejection, and do not read `reason_code` or `dismissed_by` from it (a rejection has none). If the result has `status: dismissed` and no `rejected_for_repo`, it is a client-wide close or an older server: report it as dismissed. An older CLI still works but prints "dismissed" for a rejection; go by the JSON's `rejected_for_repo` and `status`, not the printed text.

**If `get-optimization` (or any optimization command) fails, report the exact error to the user and stop.** A command that exits non-zero printed `[MCP_ERROR]` or another error. If the server rejected it, nothing was changed; after a timeout or dropped connection on a claim, complete or dismiss, re-read the optimization with `get-optimization` to see whether it was applied (a `not_relevant` rejection leaves it `proposed`, so list again with `triage-optimizations --repo-auto`: a rejected item is no longer offered). Do not retry with guessed values and do not rebuild an optimization from list or search results. Suggest checking the id and `coolhand help get-optimization`.

For background on what optimizations are, how they are produced, or what a score means, do not answer from memory: fetch the Coolhand Help Center index at `https://coolhandlabs.com/help.md`, pick the relevant article and fetch that.

## Triage a batch

If the user asked only to look, do steps 1 to 5 as a read-only pass, report what you would decide, and make no assignment, dismissal, rejection or completion until they say so.

1. **List.** Fetch a batch with the tool above. Report the total available versus the number returned; if more are waiting, offer the next batch. The CLI's `--json` output also carries `stale_ids` (ids whose assignment is stale), `unmapped_ids` (ids not yet matched to a repository) and `guidance` (the stale-assignment review instructions) next to `result`.
2. **Read every item, stale ones first.** For each item run `get-optimization` and read `agent_instructions` and `assignment`. Handle the items whose `assignment.stale` is true before the rest.
3. **Review each stale assignment.** Check whether the work is real before deciding anything else: open `assignment.work_item_url` (an issue or a pull request, with `gh` or the host's own tools) and look at its state, and read what the instructions ask for. If the code the instructions point to is not in this repository, report it as stale and not in this repo and change nothing. Otherwise choose one:
   - the work is alive (an open PR, recent activity): leave it alone and report it as already assigned, noting that the link was checked and the work is in progress;
   - the work stalled or the link is missing or dead: take it over (`claim-optimization --repo-auto`, with a new `--work-item-url` if there is one), complete it (`complete-optimization --repo-auto`, only if a merged PR actually makes the change the instructions describe), or dismiss it (`close-optimization --repo-auto` with a reason code other than `not_relevant`, which dismisses it for every repository). Say what you found in the `complete-optimization` note or the `close-optimization` note; `claim-optimization` takes no note, so put it in the report.
4. **Check the code** for each remaining item. Using the instructions' "Where to look", open the relevant code in this repository. The decision rests on what you see there, not on the title. An assignment that is not stale is someone's: report it and move on unless the user asks to take it over. Agents that share one API key appear as the same assignee, so treat any non-stale assignment as someone else's unless its `work_item_url` is the issue or pull request you are working in. An assignment made with the client's shared private key (rather than a person's own key) is shown as "Your coding agent (API key)": a label for the key, not a specific person or agent. "Coolhand reviewer" now means Coolhand's own jobs or admin-minted credentials, though an assignment made with the client's key before that label existed may still show it.
5. **Decide each item, one of three:**
   - **Assign.** The change applies to this repository, is understood and is worth doing: `claim-optimization <id> --repo-auto` (add `--work-item-url` if an issue for it exists).
   - **Dismiss or reject.** The optimization does not apply here or should not be done: `close-optimization <id> --repo-auto --reason-code <code>` (`not_relevant` rejects it for this repository only; any other code dismisses it for every repository), adding a note when there is something useful to say (what you saw in the code that makes it moot, or what is missing). Pick the code that fits: `not_relevant` (this code does not do that, or it is about another codebase), `already_done`, `wrong_analysis` (the diagnosis does not hold), `insufficient_context` (the code is here but the brief lacks what is needed), `too_risky`, `not_now`, `other`.
   - **Leave unassigned.** If you are unsure, change nothing and report it as unsure with the question that would settle it. Do not guess in either direction.

   For an item marked unmapped, Coolhand has not matched it to any repository yet, so this decision is also how it learns. Decide whether it applies to this repository. If it does, assign it (this confirms the match). If it is clearly about another codebase or irrelevant here, reject it with `--reason-code not_relevant` and the repo flag: it is rejected for this repository and stays proposed for the team's other repositories. For an unmapped item whose code is not here, `not_relevant` is the only code to use: the other reason codes dismiss the optimization for every repository, so use them only for code you checked in this repository. If you are unsure, leave it unassigned and report it.
6. **Summarize** with one table covering every item, including the ones you left alone:

   | Optimization | Impact / complexity | Decision | Reason or next step |
   |---|---|---|---|

   Decision is one of: assigned, dismissed (with code), rejected for this repo (`not_relevant`: the code is in another codebase; still proposed for the others), left unassigned (unsure), already assigned (who, how long ago; for a stale one, what the link showed), stale and not in this repo (left alone), stale and taken over, completed or dismissed (what you found and did).

## Implement one

1. **Read it.** `get-optimization <id>`; read `agent_instructions` and `assignment`. If it has an assignment that is not stale, it is someone else's unless its `work_item_url` is the issue or pull request you are working in (agents sharing one API key appear as the same assignee): tell the user and ask before taking it over. If the code the instructions point to is not in this repository, stop and tell the user, and offer to reject it with `--reason-code not_relevant --repo-auto` (rejected for this repository only; it stays proposed for the others); do not claim it. If it is stale, review it as in step 3 of the batch steps first.
2. **Assign it.** `claim-optimization <id> --repo-auto --work-item-url <url>` where the URL is the issue or pull request you are working in, if there is one. The URL can be added later by claiming again.
3. **Make the change** the instructions describe, on a branch (never on the default branch), following this repository's own conventions (tests, lint, commit style). If the instructions turn out to be wrong or unsafe for this code, stop and dismiss it for every repository (`close-optimization --repo-auto`) with `wrong_analysis`, `insufficient_context` or `too_risky` and a note, rather than forcing a change.
4. **Verify** as the instructions' "How to verify" says, and run the repository's own checks. If a check cannot be run here, say so in the PR.
5. **Open a pull request** (not merged, not pushed to the default branch). Its description contains:
   - the **expected value**, in the client's terms, from the instructions' "Expected value";
   - **what changed** and where;
   - **how it was verified**, including anything not verified;
   - the trailer line from the end of the instructions, on a line of its own: `Coolhand-Optimization: <id>` (in a Paperclip issue it is the same line, see below).

   Keep request and response bodies, prompts, secrets and customer data out of the description.
6. **Link the PR.** `claim-optimization <id> --repo-auto --work-item-url <pr-url>`: claiming again by the same assignee keeps the assignment and sets the link.
7. **Complete when merged.** Once the pull request is merged: `complete-optimization <id> --repo-auto --note "<what changed and where>" --pr-url <pr-url>`. Until then leave it assigned with the PR as its work item; do not complete it on an unmerged PR. If the user will merge later, say that completing is the remaining step and offer to do it then.

**Never merge a pull request and never push to the default branch.** A person reviews and merges.

## Inside a Paperclip task

If `PAPERCLIP_*` environment variables are set, you are running inside a Paperclip task. Also comment each decision (assigned, dismissed with its code or rejected for this repo, left unassigned, PR opened, completed) on the task's Paperclip issue, using the Paperclip tools available in that task, so the people watching that issue can see it. If no way to comment is available, say so in your final report rather than skipping it silently.

There is no browser and no person to approve a login in a Paperclip task, so never run `coolhand login` there. If a command reports that it has no credential or that the key was rejected, or the `Client:` line it prints names a different client than the one the task names, comment that on the Paperclip issue and stop. Do not guess, and do not use another client that happens to be stored. A task often has no stored client at all, only an injected `COOLHAND_PRIVATE_KEY`: then no client is listed and no `Client:` line is printed, which is normal, so only a failing command counts as no credential. An issue from the heartbeat names no client, and a stored client is used before the injected key: when a `Client:` line is printed, check that the optimizations the issue is about are the ones the commands return (or that `get-optimization` finds); if they are not, comment that on the issue and stop instead of reporting a bad id or working on other optimizations.

In an issue created by the Coolhand heartbeat, the line `Coolhand-Optimization: <id>` is the first line of the description and also the last line of the brief. It is the same line as the pull request trailer: use the id from either.

## Wrap up

End every run by telling the user: what was decided and what was left, links to anything opened (pull request, issue), what is still waiting on a human (merge, then `complete-optimization`; an unsure item), and anything you could not verify.
