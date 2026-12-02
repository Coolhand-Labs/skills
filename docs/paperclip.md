# Coolhand triage on Paperclip

How to set up Coolhand optimizations in a Paperclip company, so they arrive as issues for the coding agents you already run there. Your agents decide which optimizations are worth doing, implement the ones that are, and open pull requests under your own repositories and identities. Coolhand does not run an LLM on your behalf in this flow and does not need to reach your Paperclip server from the internet.

This page is for the person who administers Paperclip. If you use Claude Code locally instead, install the plugin and run `/coolhand-triage` (see the [README](../README.md)).

> **Availability.** This flow needs a `coolhand-cli` release that includes `coolhand paperclip install` and `coolhand paperclip heartbeat` plus the optimization commands (`triage-optimizations`, `claim-optimization`, `complete-optimization`, `close-optimization --reason-code`), and a Coolhand server that has the optimization assignment API. `coolhand paperclip install --help` is the authoritative flag spec for your installed version; if the command is missing, upgrade the CLI first.

## How it works

1. A daily routine in Paperclip wakes a small non-LLM agent named "Coolhand".
2. That agent runs `coolhand paperclip heartbeat` on your own machine. It pulls the proposed optimizations from Coolhand and creates Paperclip issues for your lead agent. It makes no judgment calls itself.
3. Your lead agent, using the `coolhand-triage` skill, assigns the optimizations worth doing, dismisses the ones that do not fit (with a reason), and implements the assigned ones as pull requests.
4. The heartbeat reads what your agents did (a pull request link on an issue, an issue marked done or cancelled) and records it in Coolhand.

The loop only moves work between Coolhand and Paperclip. Merging is always a person's decision.

## Prerequisites

- **Node.js and the `coolhand` CLI on the machine that runs Paperclip**, installed globally (`npm install -g coolhand-cli`) and available to the user that runs Paperclip. The routine runs the CLI by its absolute path, so a one-off `npx` run does not work.
- **A board operator** to run the install. Creating agents, secrets and routines is a board-only action in Paperclip, so an agent cannot do it for you. On a default local Paperclip (`local_trusted`, loopback only) you need no credential. On any other deployment, create a board key with `paperclipai auth login` and export it as `COOLHAND_PAPERCLIP_BOARD_KEY` for the install command.
- **A Coolhand private key**, from `coolhand login --scope private` (you approve it in the browser).
- **A lead agent** in Paperclip that has repository access and can open pull requests, such as your engineering lead. The `coolhand-triage` skill is attached to it.
- **A tested Paperclip version.** The install was tested against Paperclip `2026.1023.0`. Any other version stops with an error before anything changes, unless you pass `--allow-untested-version` and accept that it is untested.

### Keep the key out of the server's environment

The install stores your private key as a **Paperclip secret** and injects it only into the Coolhand agent when it runs. Do **not** also export `COOLHAND_PRIVATE_KEY` (or any other `COOLHAND_*` key) in the shell that starts Paperclip: process agents inherit the server's environment, so every one of them would see it. Anything that runs as the Paperclip server's user can read the stored secret; on a shared server, use an external secret provider in Paperclip rather than its local encrypted store.

## Install

Run it on the Paperclip host, as the user that runs Paperclip. Start with a dry run to see the plan; nothing is written and secret values are redacted.

```bash
npm install -g coolhand-cli
coolhand login --scope private
coolhand paperclip install --lead-agent "Engineering Lead" --dry-run
coolhand paperclip install --lead-agent "Engineering Lead"
```

### Choices you make

| Choice | Flag | Notes |
|---|---|---|
| **Lead agent** | `--lead-agent AGENT` (required) | The agent (id or name) that receives the issues and does the triage and implementation. The Coolhand agent reports to it, and the `coolhand-triage` skill is attached to it. |
| **Daily cap** | `--daily-cap N` | The most implementation issues opened per day (default 3). It keeps a backlog from flooding your lead agent. The rest stay assigned and are picked up on later days. |
| **Webhook trigger** | `--webhook` | Optional. Adds a webhook trigger to the routine in addition to the daily schedule, so you can start a sync on demand. Its URL and secret are printed once and cannot be shown again (rotate the secret in Paperclip if you lose it). Leave it off if you do not need it. |

Other flags you may need:

| Flag | Meaning |
|---|---|
| `--paperclip-url URL` | Paperclip server. Default `http://127.0.0.1:3100`. `http` is accepted only for localhost. |
| `--company ID\|NAME` | Company to install into. Optional when the server has only one. |
| `--project ID\|NAME` | Project for the routine and its issues. Default: an open project named "Coolhand optimizations". Use an open project, not a private one. |
| `--skill NAME` | Skill to import from `Coolhand-Labs/skills` (repeatable; replaces the default, `coolhand-triage`). |
| `--client-id ID` | Which stored Coolhand client's private key to use. |
| `--allow-untested-version` | Continue on a Paperclip version outside the tested range. |
| `--json` | Machine-readable output. |

Re-running the install is safe: it updates anything that drifted (for example after you move or upgrade the CLI or Node) and creates nothing twice. If your company requires board approval for new agents, approve the Coolhand agent in Paperclip before the routine can run.

### What the install creates

- a Paperclip secret holding your Coolhand private key;
- an agent named "Coolhand" (no model; it only runs the heartbeat command) that reports to the lead agent;
- an open project named "Coolhand optimizations", unless you named one;
- the `coolhand-triage` skill imported from `Coolhand-Labs/skills` and attached to the lead agent. Paperclip pins the commit at import time, so the skill does not change under you; update it explicitly in Paperclip when you want a newer version;
- a routine, "Coolhand optimization sync", assigned to the Coolhand agent, with a daily schedule at 09:00 in the host's time zone (and the webhook trigger if you asked for it);
- a small settings file at `~/.coolhand/paperclip.json` (ids and the daily cap; no credentials).

### Give your coding agent access to Coolhand

The install binds the private key to the Coolhand agent only, so this step is manual and is not covered by the install. Your lead agent runs the `coolhand-triage` skill, which uses either the Coolhand MCP tools or the `coolhand` CLI, so it needs its own way to reach Coolhand with a private key. A board operator can bind a Paperclip secret to that agent's environment; that was only tested for the Coolhand process agent, not for other adapters, and once bound the key is readable by that agent. Do not rely on Paperclip's agent permission settings to keep it from other agents, and do not put the key in the environment of the shell that starts Paperclip.

## What your team will see

- **The Coolhand agent on the org chart**, reporting to your lead agent, with a daily routine.
- **A weekly parent issue**, "Coolhand optimizations - week of <Monday>", created only in weeks when there is something to put in it. Everything below is a child of it.
- **A triage issue** for the lead agent, listing the optimizations that need a decision (impact, complexity, who they are assigned to). It asks the agent to assign, dismiss or leave each one. New arrivals during the week are added as comments; anything still undecided is listed again the following week.
- **Implementation issues**, one per assigned optimization, up to the daily cap, highest impact first. The issue description is the optimization's brief (what to change, how to verify it, the expected value) and ends with the line `Coolhand-Optimization: <id>`, which is how the heartbeat finds the issue again.
- **Pull requests from your own agents**, in your own repositories, for you to review and merge.
- **Stale-assignment reminders.** An assignment still unresolved after 7 days is stale, and the heartbeat comments on the related issue (at most once a week per issue) asking the lead agent to review it.
- **A closed run issue with a summary comment on every routine run (schedule or webhook)**, so runs do not pile up.

The heartbeat also keeps Coolhand in step with what happens in Paperclip: an open issue with a pull request link records that link as the optimization's work item; a done issue with a pull request (unless Paperclip says the pull request was closed unmerged) records the optimization as completed; a cancelled issue dismisses it with the reason `other`.

## How your coding agents use the triage skill

The lead agent follows the `coolhand-triage` skill when it picks up a Coolhand issue:

- **Triage issue.** It reads each optimization's instructions and assignment (stale assignments first: it checks the linked work item or pull request, then takes the item over, completes it or dismisses it), looks at the relevant code in your repository, and then assigns it (`claim-optimization`), dismisses it with a reason code (`close-optimization --reason-code`), or leaves it alone if it is unsure. Each decision is also posted as a comment on the Paperclip issue.
- **Implementation issue.** It makes the change on a branch, verifies it, and opens a pull request whose description has the expected value, what changed, how it was verified and the line `Coolhand-Optimization: <id>`. It never merges and never pushes to the default branch. Once a person merges, it reports the optimization complete (`complete-optimization --pr-url`), or the heartbeat does when the issue is marked done with the pull request attached.

Dismissal reason codes: `not_relevant`, `already_done`, `wrong_analysis`, `insufficient_context`, `too_risky`, `not_now`, `other`.

## Turning it off

```bash
coolhand paperclip install --uninstall [--company ID|NAME] [--dry-run]
```

This removes the routine's triggers, archives the routine, terminates and deletes the Coolhand agent, deletes the secret and removes the settings file. Issues it created, the project and the imported skill are left in place. If issues still reference the Coolhand agent, Paperclip refuses to delete it; it stays terminated and inert, and a later install creates a fresh one.

## Limits to know about

- Paperclip allows 20 cross-issue writes per run. When a heartbeat uses its budget, or its 10 minute timeout is close, it stops, says so in the run comment, and the next heartbeat continues from what already exists.
- A paused lead agent cannot be assigned work; the heartbeat reports it and tries again next time.
- Paperclip's static skill scan rejects skills that contain certain command patterns when it imports them. If the install cannot import a skill, it stops and prints Paperclip's reason.
- One machine tracks one Paperclip company: installing into a second one repoints the saved settings (use `--uninstall --company` to remove the first). Leaving `--webhook` off on a later run does not remove an existing webhook trigger.
- Attaching the skill to the lead agent depends on that agent's adapter; if Paperclip reports it cannot, the install prints the warning.
- Not yet covered by testing: a board key against a non-`local_trusted` deployment, Paperclip versions after `2026.1023.0`, giving the lead agent its own Coolhand key, and a full loop with a real coding agent.

## Later: a team template

A Paperclip team template that bundles the agent, routine and skill so the whole setup is a single import is future work and is not part of this flow yet.
