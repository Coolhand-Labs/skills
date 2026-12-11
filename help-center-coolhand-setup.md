---
title: "Set up Coolhand with the /coolhand-setup skill"
answer: "Run /coolhand-setup in your coding agent (these steps use Claude Code) before you install anything. It checks what your project already has, asks whether you want managed or self-hosted Coolhand, lists the API keys, database tables, endpoints and environment variables that path needs, and then hands you to /feedback-collection to do the actual integration."
category: "Coding agents"
tags: ["setup","skills","claude-code","api-keys","self-hosted"]
---

# Set up Coolhand with the /coolhand-setup skill

Run `/coolhand-setup` in your coding agent (these steps use Claude Code) before you install anything. It checks what your project already has, asks whether you want managed or self-hosted Coolhand, lists the API keys, database tables, endpoints and environment variables that path needs, and then hands you to `/feedback-collection` to do the actual integration.

---

## Install the skills

The skills ship as one plugin from the Coolhand Labs skills repository.

```sh
skills add Coolhand-Labs/skills -g
```

If you do not have Node, use Claude Code's built-in marketplace instead:

```
/plugin marketplace add Coolhand-Labs/skills
/plugin install coolhand@coolhand-labs
```

When installed as a plugin, the command is `/coolhand:coolhand-setup`. Installed with the `skills` CLI, it is `/coolhand-setup`.

Repository: https://github.com/Coolhand-Labs/skills

---

## What /coolhand-setup does

Before anything else it asks what you are setting up: Coolhand on a production AI application, on your own local Claude Code and GitHub Copilot skills and sessions, or both. The local-skills path hands you to `/coolhand-capture`, which walks through capturing skill runs, uploading past Claude Code sessions, and testing that it works. The rest of this article is the production AI path.

The production path is a readiness check. It does not install SDKs, write database migrations or create endpoints. The only changes it can make to your project are adding an API key to an env file and, if you opt in at the end, adding the session nudge (below) to `.claude/settings.json`. It asks you first each time.

1. **Inspects your project.** It looks for Coolhand environment variable names in your `.env*` files (it reports names and file paths, never values), checks whether you are logged in with `coolhand status`, looks for an existing Coolhand integration, detects your database and ORM, and notes which LLM provider SDKs you use.
2. **Asks which path you want.** Managed sends your logs and feedback to coolhandlabs.com. Self-hosted sends them to endpoints on your own backend.
3. **Shows a checklist.** Each item is marked found, missing or not needed, with what creates it.
4. **Gets missing keys, with your approval.**
5. **Hands off** to `/feedback-collection`, which scans your code for LLM calls, proposes a feedback strategy for your approval, and then sets everything up. Before it finishes, `/coolhand-setup` offers the optional session nudge.

You can skip the question by passing the path: `/coolhand-setup managed` or `/coolhand-setup self-hosted`.

---

## Get a nudge when optimizations apply to a repository

Coolhand proposes optimizations for the AI features your team runs. `/coolhand-triage` (`/coolhand:coolhand-triage` in the plugin) lets your coding agent go through the ones that apply to the repository it has open: assign the ones worth doing, implement one as a pull request, or dismiss the rest with a reason. With no argument it triages the batch for the repository; `/coolhand-triage <optimization id>` implements that one. It never merges a pull request or pushes to your default branch.

The plugin can also tell Claude about them. When a Claude Code session starts in a repository that has open optimizations, it adds one line of context pointing at `/coolhand-triage`, which Claude then offers, for example `2 Coolhand optimizations apply to this repo (1 high impact, 1 assigned and stale), 3 not yet matched to a repo. Run the coolhand-triage skill.` The line comes from a local cache that a background process refreshes at most every 15 minutes, so session start never waits on the network. To refresh it, that process sends the repository's git remote address (credentials removed) to Coolhand, in every repository you open if you install at user level. It also runs in non-interactive `claude -p` sessions wherever the plugin is enabled. It shows nothing, and no error, when there are no optimizations to show, when you have no key, or when it has never been able to reach Coolhand (offline, or a server error); a cached answer is still shown for up to 7 days if a later refresh fails. It is capped at 10 seconds.

If your Coolhand account has no source-control access, every optimization starts unmatched to a repository, so until decisions are made the line reads `N Coolhand optimizations aren't matched to a repo yet. Run the coolhand-triage skill to review them.` The decisions made with the triage skill (claim, complete, or reject as not relevant, each with the repository) are what teach Coolhand which repository an optimization belongs to.

What each developer needs: the plugin installed (the `skills add` install carries skills but not hooks), the `coolhand` CLI, version 0.15.0 or later (`npm install -g coolhand-cli@latest`), and their own private key (`coolhand login --scope private`, approved in the browser). The key is never put in a hook or in a file you commit.

### Turn it on for the whole repository (recommended)

Add this to the repository's checked-in `.claude/settings.json`, merging it into the file if one exists:

```json
{
  "extraKnownMarketplaces": {
    "coolhand-labs": { "source": { "source": "github", "repo": "Coolhand-Labs/skills" } }
  },
  "enabledPlugins": { "coolhand@coolhand-labs": true }
}
```

The next time a developer opens the repository in Claude Code, they are asked to trust its settings and install the plugin, so everyone who works on that repository gets the nudge. `/coolhand-setup` offers to write this entry for you and does not commit it.

### Turn it on for yourself (fallback)

Install the plugin at user level (`/plugin marketplace add Coolhand-Labs/skills`, then `/plugin install coolhand@coolhand-labs`). The nudge then runs in every repository you open and only shows where optimizations apply.

---

## What the managed path needs

| Item | Notes |
|---|---|
| A Coolhand account and `COOLHAND_API_KEY` | The skill gets this for you with `coolhand login --write-env <file>`, which opens a browser to authorize. You choose which env file it writes to. If you would rather not use the browser flow, get a key at coolhandlabs.com and add `COOLHAND_API_KEY=` to your env file yourself. |
| `COOLHAND_PRIVATE_KEY` | Only if you want to read data back or use optimization commands. Server-side and CLI use only. Never put it in frontend code or commit it. |
| The Coolhand server SDK | Installed later by the integration step, not by setup. |
| The coolhand-js widget | Only if you approve adding a feedback widget to your UI. |
| Anything in your database | Not needed. |

---

## What the self-hosted path needs

Self-hosted means you own the data and the analysis. You need:

| Item | Notes |
|---|---|
| A database with migration tooling | Required. Without one, setup recommends managed. |
| Two tables: `llm_request_logs` and `llm_request_log_feedbacks` | Generated as a migration in your ORM's syntax by the self-hosted integration step. |
| Three endpoints: `POST /api/v2/llm_request_logs`, `POST /api/v2/llm_request_log_feedbacks` and `PATCH /api/v2/llm_request_log_feedbacks/{id}` | Mirror the Coolhand v2 API. |
| Auth middleware | Accepts the keys listed in `FEEDBACK_API_KEYS`. |
| `FEEDBACK_API_KEY` and `FEEDBACK_API_KEYS` | One opaque secret, set in both places: the SDK sends it, and the server must list it as accepted. `FEEDBACK_API_KEYS` is comma-separated so you can add more clients later. |
| `FEEDBACK_BASE_URL` | The https URL of your host, reachable from wherever the SDK runs. You provide this. |
| An SDK release with `base_url` support | Setup tells you which SDKs have shipped it and which are still pending. |
| A separate public key for the coolhand-js widget | Only if you approve adding a feedback widget to your UI, since it runs in the browser. You decide how it is issued. |

The exact table columns and endpoint shapes are in the self-hosted skill's API reference in the skills repository, so setup does not repeat them.

Moving from managed to self-hosted later means starting fresh: the v2 API does not yet have export endpoints, so historical data does not carry over.

---

## Troubleshooting

**`coolhand status` says I am not logged in.** That is expected on a new machine. Setup reports it as "not logged in" and, if `COOLHAND_API_KEY` is also missing from your env files, offers the browser login. A key already in your env file is still found and reported on its own.

**Setup says there is nothing for Coolhand to collect.** It found no LLM provider SDK imports or provider hostnames in the folder it checked. Run it from your project root, or continue anyway if your LLM calls are made some other way.

**I picked self-hosted and it recommended managed.** Self-hosted needs somewhere to store data. Add a database, or start on managed and re-run `/coolhand-setup self-hosted` later.

**I installed the plugin but never see the nudge.** It shows only when Coolhand has optimizations to show for the repository (or optimizations not yet matched to any repository), you have a private key, Coolhand has been reached at least once (the line comes from a cache that a background refresh fills), and the installed `coolhand` CLI is 0.15.0 or later, the first version with the `inbox` command (`npm install -g coolhand-cli@latest`). Any of those missing means it stays silent by design.

**My key is already in `.env` but setup lists it as missing.** It only reads the standard env file names (`.env`, `.env.local`, `.env.development`, `.env.production` and other `.env*` files) and the exact variable names above. Check the spelling, or tell it which file holds the key.

---

## Related

- Help Center index: https://coolhandlabs.com/help.md
- Skills repository: https://github.com/Coolhand-Labs/skills
