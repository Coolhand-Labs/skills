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
version: 0.1.0
---

# Coolhand Triage (evaluate, implement or dismiss optimizations)

Coolhand proposes optimizations for the AI features a team runs. This skill lets the coding agent that already has the team's repository open decide what to do with them: assign the ones worth doing, implement one as a pull request, or dismiss the ones that do not fit, with a reason. Two modes:

- **Triage a batch** is read-only apart from assigning and dismissing. Use it when the user wants a quick pass over what is waiting.
- **Implement one** changes the code and opens a pull request. Use it when the user names an optimization, or after a triage pass when they pick one.

If the user's request does not say which, ask which one they want before doing anything.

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
| Assign | `claim_optimization` | `coolhand claim-optimization <id> [--work-item-url <url>] --json` |
| Dismiss | `close_optimization` | `coolhand close-optimization <id> --reason-code <code> [<note>] --json` |
| Complete | `complete_optimization` | `coolhand complete-optimization <id> --note <text> [--pr-url <url>] --json` |

`coolhand help <command>` is the flag spec; do not guess flags. Use the latest CLI: `npx coolhand-cli@latest <command>`, or `npm install -g coolhand-cli@latest`, and check `coolhand --version`. These commands use the client's private key (`COOLHAND_PRIVATE_KEY`, server-side and CLI use only: never print it, never put it in a file that is committed). If it is missing, `coolhand login --scope private` provisions it; the user approves that in the browser.

`--repo-auto` limits the list to optimizations that apply to the repository in the current directory, from its git remote. If the CLI does not know that flag, upgrade it before listing without it.

Dismissal reason codes: `not_relevant`, `already_done`, `wrong_analysis`, `insufficient_context`, `too_risky`, `not_now`, `other`.

**If `get-optimization` (or any optimization command) fails, report the exact error to the user and stop.** Do not rebuild an optimization from list or search results. Suggest checking the id and `coolhand help get-optimization`.

For background on what optimizations are, how they are produced, or what a score means, do not answer from memory: fetch the Coolhand Help Center index at `https://coolhandlabs.com/help.md`, pick the relevant article and fetch that.

## Triage a batch

1. **List.** Fetch a batch with the tool above. Report the total available versus the number returned; if more are waiting, offer the next batch.
2. **Review stale assignments first.** For each item whose `assignment.stale` is true, check whether the work is real before deciding anything else: open `assignment.work_item_url` (an issue or a pull request, with `gh` or the host's own tools) and look at its state. Then choose one:
   - the work is alive (an open PR, recent activity): leave it alone and report it as "assigned, in progress";
   - the work stalled or the link is missing or dead: take it over (`claim-optimization`), complete it (`complete-optimization`, if a merged PR already did it), or dismiss it (`close-optimization` with a reason code), and say what you found in that call's note.
3. **Read every other item.** For each item, `get-optimization` and read `agent_instructions` and `assignment`. An item assigned and not stale is someone's: report it and move on unless the user asks to take it over.
4. **Check the code.** Using the instructions' "Where to look", open the relevant code in this repository. The decision rests on what you see there, not on the title.
5. **Decide each item, one of three:**
   - **Assign.** The change applies to this repository, is understood and is worth doing: `claim-optimization <id>` (add `--work-item-url` if an issue for it exists).
   - **Dismiss.** It does not apply or should not be done: `close-optimization <id> --reason-code <code>`, adding a note when there is something useful to say (what you saw in the code that makes it moot, or what is missing). Pick the code that fits: `not_relevant` (this code does not do that), `already_done`, `wrong_analysis` (the diagnosis does not hold), `insufficient_context` (cannot tell from here), `too_risky`, `not_now`, `other`.
   - **Leave unassigned.** If you are unsure, change nothing and report it as unsure with the question that would settle it. Do not guess in either direction.

   If the user asked only to look, report your intended decisions and ask before making them.
6. **Summarize** with one table covering every item, including the ones you left alone:

   | Optimization | Impact / complexity | Decision | Reason or next step |
   |---|---|---|---|

   Decision is one of: assigned, dismissed (with code), left unassigned (unsure), already assigned (who, how long ago), stale (what you found and did).

## Implement one

1. **Read it.** `get-optimization <id>`; read `agent_instructions` and `assignment`. If it is assigned to someone else and not stale, tell the user and ask before taking it over. If it is stale, review it as in the batch steps above first.
2. **Assign it.** `claim-optimization <id> --work-item-url <url>` where the URL is the issue or pull request you are working in, if there is one. The URL can be added later by claiming again.
3. **Make the change** the instructions describe, on a branch (never on the default branch), following this repository's own conventions (tests, lint, commit style). If the instructions turn out to be wrong or unsafe for this code, stop and dismiss it with `wrong_analysis`, `insufficient_context` or `too_risky` and a note, rather than forcing a change.
4. **Verify** as the instructions' "How to verify" says, and run the repository's own checks. If a check cannot be run here, say so in the PR.
5. **Open a pull request** (not merged, not pushed to the default branch). Its description contains:
   - the **expected value**, in the client's terms, from the instructions' "Expected value";
   - **what changed** and where;
   - **how it was verified**, including anything not verified;
   - the trailer line from the end of the instructions, on a line of its own: `Coolhand-Optimization: <id>`.

   Keep request and response bodies, prompts, secrets and customer data out of the description.
6. **Link the PR.** `claim-optimization <id> --work-item-url <pr-url>`: claiming again by the same assignee keeps the assignment and sets the link.
7. **Complete when merged.** Once the pull request is merged: `complete-optimization <id> --note "<what changed and where>" --pr-url <pr-url>`. Until then leave it assigned with the PR as its work item; do not complete it on an unmerged PR. If the user will merge later, say that completing is the remaining step and offer to do it then.

**Never merge a pull request and never push to the default branch.** A person reviews and merges.

## Inside a Paperclip task

If `PAPERCLIP_*` environment variables are set, you are running inside a Paperclip task. Also comment each decision (assigned, dismissed with its code, left unassigned, PR opened, completed) on the task's Paperclip issue, using the Paperclip tools available in that task, so the people watching that issue can see it. If no way to comment is available, say so in your final report rather than skipping it silently.

## Wrap up

End every run by telling the user: what was decided and what was left, links to anything opened (pull request, issue), what is still waiting on a human (merge, then `complete-optimization`; an unsure item), and anything you could not verify.
