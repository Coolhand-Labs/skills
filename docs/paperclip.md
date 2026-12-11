# Coolhand triage on Paperclip

How to set up Coolhand optimizations in a Paperclip company, so they arrive as issues for the coding agents you already run there. Your agents decide which optimizations are worth doing, implement the ones that are, and open pull requests under your own repositories and identities. Coolhand does not run an LLM on your behalf in this flow and does not need to reach your Paperclip server from the internet.

This page is for the person who administers Paperclip. If you use Claude Code locally instead, install the plugin and run `/coolhand-triage` (see the [README](../README.md)).

> **Availability.** Install and heartbeat need `coolhand-cli` 0.15.0 or later, and so do the triage commands your lead agent runs (`triage-optimizations`, `claim-optimization`, `complete-optimization`, `close-optimization --reason-code`). The Coolhand server must have the optimization assignment and repository-mapping API. `coolhand paperclip install --help` is the authoritative flag spec for your installed version; if the command is missing, upgrade the CLI first. One flag below, `--bind-key-to-lead`, needs a CLI release newer than 0.15.0.

## How it works

1. A daily routine in Paperclip wakes a small non-LLM agent named "Coolhand".
2. That agent runs `coolhand paperclip heartbeat` on your own machine. It pulls the proposed optimizations from Coolhand and creates Paperclip issues for your lead agent. It makes no judgment calls itself.
3. Your lead agent, using the `coolhand-triage` skill, assigns the optimizations worth doing, dismisses the ones that do not fit (with a reason), and implements the assigned ones as pull requests.
4. The heartbeat reads what your agents did (a pull request link on an issue, an issue marked done or cancelled) and records it in Coolhand.

The loop only moves work between Coolhand and Paperclip. Merging is always a person's decision.

## Prerequisites

- **Node.js and the `coolhand` CLI on the machine that runs Paperclip**, installed globally (`npm install -g coolhand-cli`) and available to the user that runs Paperclip. The routine runs the CLI by its absolute path, so a one-off `npx` run does not work.
- **A board operator** to run the install. Creating agents and secrets is a board-only action in Paperclip, so an agent cannot do it for you. On a default local Paperclip (`local_trusted`, loopback only) you need no credential. On any other deployment, create a board key with `paperclipai auth login` and export it as `COOLHAND_PAPERCLIP_BOARD_KEY` for the install command. Do not use `PAPERCLIP_API_KEY` for it: inside an agent run that name holds the run token.
- **A Coolhand private key**, from `coolhand login --scope private` (you approve it in the browser).
- **A lead agent** in Paperclip that has repository access and can open pull requests, such as your engineering lead. The `coolhand-triage` skill is attached to it. See [The lead agent's credential](#the-lead-agents-credential) for how it reaches Coolhand, and [After the install: attach the repository](#after-the-install-attach-the-repository) for how it gets the code.
- **A project only people you trust can write to.** The heartbeat counts an issue as Coolhand's if Coolhand's agent created it, or if a person created it in this project, and it takes a pull request link from the newest comment on such an issue whoever wrote the comment, so anyone who can create issues or comment on them there can cause pull requests, completions or dismissals to be recorded in Coolhand. Use an open project, not a private one (the heartbeat cannot read the issues of a private project), and keep write access to it to people you trust.
- **A tested Paperclip version.** The install was tested against Paperclip `2026.1023.0`. Any other version stops with an error before anything changes, unless you pass `--allow-untested-version` and accept that it is untested.

### Keep the key out of the server's environment

The install stores your private key as a **Paperclip secret** and injects it only into the Coolhand agent when it runs (and into the lead agent too if you pass `--bind-key-to-lead`; see [The lead agent's credential](#the-lead-agents-credential)). Do **not** also export `COOLHAND_PRIVATE_KEY` (or any other `COOLHAND_*` key) in the shell that starts Paperclip: process agents inherit the server's environment, so every one of them would see it. Anything that runs as the Paperclip server's user can read the stored secret; on a shared server, use an external secret provider in Paperclip rather than its local encrypted store.

This also protects the key you bind to the lead. In a real run (Paperclip `2026.1023.0`, a Claude lead agent), a Coolhand key exported by the host user's shell startup file ended up in the lead's shell tool in place of the one bound to it, so the lead saw another client's optimizations. Whether it got there through the Paperclip server's environment, which every agent inherits, or because the lead's shell read the startup file again was not determined, and this guide has not checked how Paperclip merges the two for each adapter. Either way, remove any `COOLHAND_PRIVATE_KEY`, `COOLHAND_CLIENT_ID` or other `COOLHAND_*` export from the startup files of the user that runs Paperclip (for example `~/.zshenv`, `~/.zshrc`, `~/.zprofile`, `~/.bashrc`, `~/.bash_profile`, `~/.profile`, or the service's environment file), then restart Paperclip, because a process only receives its environment when it starts. Because both carry the same variable name, the lead's own environment cannot show you which one it received: follow [Check which client the lead acts as](#check-which-client-the-lead-acts-as) to test it by the data it returns.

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
| **Lead credential** | `--bind-key-to-lead` | Optional, off by default, and needs a CLI release newer than 0.15.0. Also gives the lead agent the Coolhand private key. Read [The lead agent's credential](#the-lead-agents-credential) first. |
| **Webhook trigger** | `--webhook` | Optional. Adds a webhook trigger to the routine in addition to the daily schedule, so you can start a sync on demand. Its URL and secret are printed once and cannot be shown again (rotate the secret in Paperclip if you lose it). Leave it off if you do not need it. |

Other flags you may need:

| Flag | Meaning |
|---|---|
| `--paperclip-url URL` | Paperclip server. Default `http://127.0.0.1:3100`, or the URL from a previous install. `http` is accepted only for localhost. |
| `--company ID\|NAME` | Company to install into. Optional when the server has only one. |
| `--project ID\|NAME` | Project for the routine and its issues. Default: an open project named "Coolhand optimizations", which install creates without a workspace (see [After the install: attach the repository](#after-the-install-attach-the-repository)). Use an open project, not a private one; if you name your own, it should already have the repository attached. |
| `--skill NAME` | Skill to import from `Coolhand-Labs/skills` (repeatable; replaces the default, `coolhand-triage`). Paperclip's import scan rejects some skills (see [Limits to know about](#limits-to-know-about)); `coolhand-capture` is one of them today ([Coolhand-Labs/skills#46](https://github.com/Coolhand-Labs/skills/issues/46)). |
| `--client-id ID` | Which stored Coolhand client's private key to use. |
| `--adopt` | Take over a routine and a secret that already have the Coolhand names but were not created by install (see [Objects install did not create](#objects-install-did-not-create)). It sets the routine's project and assignee to this install, replaces the secret's value with your Coolhand private key, and marks both as managed. Not allowed with `--uninstall`. |
| `--allow-untested-version` | Continue on a Paperclip version outside the tested range. |
| `--json` | Machine-readable output. |

Re-running the install is safe (repeat the flags you installed with: leaving out `--bind-key-to-lead` removes the lead's key): it updates anything that drifted (for example after you move or upgrade the CLI or Node) and creates nothing twice. Every run does write a new version of the secret, because Paperclip cannot return the stored value to compare with. If your company requires board approval for new agents, approve the Coolhand agent in Paperclip before the routine can run.

### What the install creates

- a Paperclip secret holding your Coolhand private key;
- an agent named "Coolhand" (no model; it only runs the heartbeat command) that reports to the lead agent;
- an open project named "Coolhand optimizations", unless you named one. An earlier install's project, or an existing one with that name, is reused as it is. A project install creates has no workspace: install never creates or attaches one;
- the `coolhand-triage` skill imported from `Coolhand-Labs/skills` and attached to the lead agent. Paperclip pins the commit at import time, so the skill does not change under you; update it explicitly in Paperclip when you want a newer version;
- a routine, "Coolhand optimization sync", assigned to the Coolhand agent, with a daily schedule at 09:00 in the host's time zone (and the webhook trigger if you asked for it);
- a small settings file at `~/.coolhand/paperclip.json` (ids, the daily cap and a few other settings; no credentials);
- with `--bind-key-to-lead` only, a reference to the same secret in the lead agent's environment as `COOLHAND_PRIVATE_KEY`.

### After the install: attach the repository

Install creates the project with a name, a description and open visibility, and nothing else; a project that already exists is reused as it is. In the real run described under [Keep the key out of the server's environment](#keep-the-key-out-of-the-servers-environment), the lead could not triage or implement until the repository was attached to the project. So after the first install, attach the repository the lead should work in as that project's workspace in Paperclip, or install with `--project` naming a project that already has it. Re-running install leaves an existing project's workspace alone, so you do this once.

### Objects install did not create

The secret and the routine carry a `Managed-By: coolhand-cli` line in their description, and the agent carries a `managed_by: coolhand-cli` mark in its metadata. Install and uninstall act only on objects with the mark, because a name is not proof that Coolhand created something.

- **Install refuses** a secret with the key `coolhand_private_key`, or a routine titled "Coolhand optimization sync", that already exists without the mark, before it writes anything. Rename or remove it in Paperclip and run install again, or pass `--adopt`. Likewise it will not create its agent while an unmanaged agent named "Coolhand" exists.
- **`--adopt`** takes over the one such routine and the one such secret. It sets the routine's project and assignee to this install, **replaces the secret's value** with your Coolhand private key and marks both as managed, so the next install needs no flag. With more than one candidate of a kind, it refuses.
- **Uninstall touches only marked objects,** or the ones an earlier install recorded (below). Any other routine or secret is reported and left alone.
- Installs made by a pre-release build of the CLI have no mark; they are recognised by the routine id saved in `~/.coolhand/paperclip.json` and by the secret the Coolhand agent is bound to, adopted, and marked on the next install. If `paperclip.json` is gone, an old unmarked routine is refused like any other: use `--adopt`.

### The lead agent's credential

The Coolhand agent holds the key, but the **lead agent** is the one that runs the `coolhand-triage` skill, and the triage issue tells it to run commands such as `coolhand claim-optimization <id>` without `--client-id`. Those commands need a Coolhand credential for the same client. There are two ways to give the lead one:

| | What it does | Trade-off |
|---|---|---|
| `--bind-key-to-lead` | Binds the same Paperclip secret to the lead agent's environment as `COOLHAND_PRIVATE_KEY`. The CLI uses it only when no client is stored for the user the lead runs as, because a stored client takes precedence (see the second row). Needs a CLI release newer than 0.15.0, and a lead that runs a local process and takes environment variables (such as `claude_local`); for an `http` or `openclaw_gateway` lead it stops with an error before changing anything. Re-running install without the flag removes the binding, and so does `--uninstall`. | The private key can read everything for the client (logs, feedback, optimizations), and the lead is an LLM agent that can run commands, so the lead can read it. Leave the flag off unless you accept that. |
| Give the lead a credential for this client by another route | A stored client on the machine that runs the lead (`coolhand login --scope private`). Exporting `COOLHAND_PRIVATE_KEY` in the shell that starts Paperclip also works, but it reaches every process agent, which is why the section above says not to. | The same exposure to the lead. A stored client takes precedence over `COOLHAND_PRIVATE_KEY`, and with several stored clients the CLI may pick a different client than this install uses, so this applies to either row. The triage commands must act as the right client, and the `coolhand-triage` skill checks that only when a command prints a `Client:` line, so an injected key with no stored client is not caught by the lead itself: see [Check which client the lead acts as](#check-which-client-the-lead-acts-as). |

This is the client's private key, not a narrower credential: there is no scoped or per-agent key.

The `coolhand login` in the install steps is itself the second route: it leaves a stored client in `~/.coolhand` for the user that runs Paperclip, so a lead that runs on the same host as that user can already act as this client even without `--bind-key-to-lead`. If you do not want that, run `coolhand logout --client-id <id>` after the install (log in again before you re-run install).

**Without any key available to it,** the lead agent can still read the brief in its issue and open a pull request. The heartbeat then records the pull request link, and the completion once the issue is done, in Coolhand from the issue's state. What the lead cannot do is claim or dismiss optimizations from the triage issue, so implementation issues appear only for optimizations someone assigns in Coolhand itself; until then the triage issue is the only output. In a Paperclip task there is no browser either, so `coolhand login` cannot be approved there. A lead that was not given a key may also pick up whatever the Paperclip server's shell exported, possibly for a different client (see [Check which client the lead acts as](#check-which-client-the-lead-acts-as)).

#### Check which client the lead acts as

Three things can make the lead act as a different client than the one this install uses. Work out which applies in the lead's own shell (ask the lead to run these in a task, or run them as the same user with the lead's environment):

- **Variables.** `env | cut -d= -f1 | grep '^COOLHAND_'` lists only the names of the `COOLHAND_*` variables the shell has, never their values (do not print the values). A `COOLHAND_CLIENT_ID`, a `COOLHAND_CONFIG_DIR` you did not set, or a `COOLHAND_PRIVATE_KEY` when you did not bind one to the lead, comes from the host (`COOLHAND_CONFIG_DIR` changes which stored logins the lead sees): remove it as described in [Keep the key out of the server's environment](#keep-the-key-out-of-the-servers-environment). When you did bind the key, `COOLHAND_PRIVATE_KEY` is there either way, so its presence proves nothing: check the startup files and service environment file of the user that runs Paperclip for an export, and use the data check below.
- **Stored clients.** `coolhand clients` (default marked `*`) and `coolhand whoami` read only the logins in the CLI's config directory (`COOLHAND_CONFIG_DIR`, or `~/.coolhand` for that user by default). They never show an exported key, so a key from the environment is invisible to them. If any client is listed here, `COOLHAND_PRIVATE_KEY` is not used at all, and the CLI never uses `COOLHAND_PRIVATE_KEY` when `COOLHAND_CLIENT_ID` is set or `--client-id` is passed. A command that uses a stored client prints `Client: <name> (<id>)` on stderr; one that falls back to the key variable prints no such line.
- **The data itself.** Take an optimization id from the triage issue and run `coolhand get-optimization <id>`. If it is not found, or returns a different optimization, the lead is acting as another client, whatever the checks above showed. (Do not compare whole lists: `coolhand triage-optimizations` returns only a limited number of items, including ones already assigned, so it will not match the triage issue.)

If a stored client is the cause, pick one:

- run the lead with its own `COOLHAND_CONFIG_DIR`: set it, in the lead agent's environment in Paperclip, to the path of a new or empty directory (an empty value does nothing; a missing directory counts as no logins), so the bound key is the only credential it has. `COOLHAND_CLIENT_ID` must not be set for the lead either, or the CLI stops instead of using the key;
- remove the stored logins for the user that runs the lead (`coolhand logout --client-id <id>`; log in again before you re-run install, which reads the stored key, and log out again afterwards, or the lead picks the stored client up again; the `COOLHAND_CONFIG_DIR` option above is the one that lasts);
- or tell the lead to pass `--client-id <id>` of the right stored client on every command. The triage issue's commands omit it, so this means adding it to the lead's instructions, and it fails if that client is not stored on the lead's machine.

## What your team will see

- **The Coolhand agent on the org chart**, reporting to your lead agent, with a daily routine.
- **A weekly parent issue**, "Coolhand optimizations — week of <Monday>", created only in weeks when there is something to put in it. Everything below is a child of it.
- **A triage issue** for the lead agent, listing the optimizations that need a decision (impact, complexity, who they are assigned to). It asks the agent to assign, dismiss or leave each one. New arrivals during the week are added as comments (or go in a new triage issue if the earlier one is closed); anything still undecided is listed again the following week.
- **Implementation issues**, one per assigned optimization, up to the daily cap, highest impact first. The issue description begins with the line `Coolhand-Optimization: <id>`, followed by the optimization's brief (what to change, how to verify it, the expected value), which also ends with that line. The heartbeat finds the issue again by it, and re-reads an issue in full only when the 1,200-character cut in Paperclip's list hides the line (older issues have it only at the end). An assigned optimization that already carries a work item link (someone is working on it elsewhere) gets no issue until its assignment goes stale.
- **Pull requests from your own agents**, in your own repositories, for you to review and merge.
- **Stale-assignment reminders.** An assignment still unresolved after 7 days is stale, and the heartbeat comments on the related issue (at most once a week per issue) asking the lead agent to review it.
- **A closed run issue with a summary comment on every routine run (schedule or webhook)**, so runs do not pile up. A run started by hand on the agent has no run issue: it creates issues but posts no comments.

The heartbeat also keeps Coolhand in step with what happens in Paperclip: an open issue with a pull request link (from a pull request work product, or else the newest comment with a link, whoever wrote it) records that link as the optimization's work item, and the claim also records the key's holder as the assignee; a done issue with a pull request (unless Paperclip says the pull request was closed unmerged) records the optimization as completed; a cancelled issue dismisses it with the reason `other`. A done issue with no pull request changes nothing in Coolhand; it only becomes a stale reminder once its assignment is 7 days old. Only `https` pull request links are accepted. The heartbeat counts only issues Coolhand's own agent created (or, if a person created one, that sit in the Coolhand project), and ignores a look-alike made by another agent.

## How your coding agents use the triage skill

The lead agent follows the `coolhand-triage` skill when it picks up a Coolhand issue. Assigning and dismissing need a Coolhand credential for the lead (see [The lead agent's credential](#the-lead-agents-credential)):

- **Triage issue.** It reads each optimization's instructions and assignment (stale assignments first: it checks the linked work item or pull request, then takes the item over, completes it or dismisses it), looks at the relevant code in your repository, and then assigns it (`claim-optimization`), dismisses or rejects it with a reason code (`close-optimization --repo-auto --reason-code`; `not_relevant` rejects it for this repository only and it stays proposed for your other repositories), or leaves it alone if it is unsure. Each decision is also posted as a comment on the Paperclip issue.
- **Implementation issue.** It makes the change on a branch, verifies it, and opens a pull request whose description has the expected value, what changed, how it was verified and the line `Coolhand-Optimization: <id>`. It never merges and never pushes to the default branch. Once a person merges, it reports the optimization complete (`complete-optimization --note ... --pr-url`), or the heartbeat does when the issue is marked done with the pull request attached.

Reason codes for `close-optimization`: `not_relevant`, `already_done`, `wrong_analysis`, `insufficient_context`, `too_risky`, `not_now`, `other`.

## Turning it off

```bash
coolhand paperclip install --uninstall [--company ID|NAME] [--dry-run]
```

This removes the routine's triggers, archives the routine, terminates the Coolhand agent and tries to delete it, deletes the secret, removes the lead agent's key binding if `--bind-key-to-lead` added one, and removes the settings file if it belongs to this install. It touches only the routine and secret that install created. Issues it created, the project and the imported skill are left in place. On the tested Paperclip version the agent delete currently fails with a server error ([coolhand-cli#286](https://github.com/Coolhand-Labs/coolhand-cli/issues/286)): the agent stays terminated and inert and uninstall says so. A later install still works. When it creates a fresh agent, issues created by the old agent no longer count as Coolhand's own, so assigned optimizations without a pull request link get new implementation issues (within the daily cap); close the old ones.

## Limits to know about

- Each heartbeat pulls at most 50 proposed optimizations; when more are proposed, the rest wait and are neither reconciled nor opened until earlier ones are resolved.
- Paperclip allows 20 cross-issue writes per run, and the heartbeat counts every write except closing its run issue. When it uses its budget, or its 10 minute timeout is close, it stops, says so in the run comment, and the next heartbeat continues from what already exists.
- If the run comment says Coolhand rejected the key (a 401), the key in the Paperclip secret is the one to replace: run `coolhand login --scope private`, then run `coolhand paperclip install --lead-agent <your lead>` again with the same flags as before (leaving out `--bind-key-to-lead` removes the lead's key). A stored login on the machine is not what the heartbeat uses.
- A paused lead agent cannot be assigned work; the heartbeat reports it and tries again next time.
- Paperclip's static skill scan rejects skills that contain certain command patterns when it imports them. If the install cannot import a skill, it stops and prints Paperclip's reason.
- One machine tracks one Paperclip company: installing into a second one repoints the saved settings (use `--uninstall --company` to remove the first). Leaving `--webhook` off on a later run does not remove an existing webhook trigger.
- Attaching the skill to the lead agent depends on that agent's adapter; if Paperclip reports it cannot, the install prints the warning.
- Not yet covered by testing: a board key against a non-`local_trusted` deployment, Paperclip versions after `2026.1023.0`, and a full loop with a real coding agent (including a lead using a Coolhand key to claim, dismiss or complete). A real run with a Claude lead agent found the host-environment and missing-workspace problems described above; this guide does not report a complete loop from it. The CLI documentation reports the heartbeat run by Paperclip against a local `2026.1023.0` server with a stand-in Coolhand server, so it was not run against the real optimization API from this flow; the paused-agent and write-limit cases are covered only by unit tests with a fake Paperclip. `--bind-key-to-lead` was not part of those tests; the (unreleased) documentation of that flag reports it tested on a `claude_local` lead.

## Later: a team template

A Paperclip team template that bundles the agent, routine and skill so the whole setup is a single import is future work and is not part of this flow yet.
