# homey-cli-skill

A [Claude](https://claude.com/claude-code) **skill** for operating the
[Homey](https://homey.app) smart-home hub from the command line via the Homey
CLI (`homey api ...`). It gives Claude a worked playbook for **troubleshooting
Energy monitoring** (live power draw, kWh reports, energy costs, dynamic
electricity prices) plus general orientation on Homey's `homey api` surface.

## Repo layout

```
homey-cli-skill/
  README.md                       <- you are here
  LICENSE
  skills/
    homey-cli/                    <- the portable skill — copy this folder anywhere
      SKILL.md                    <- entry point (loaded on recall)
      reference/
        energy-commands.md        <- full `homey api energy` catalog (read vs write)
        homey-api.md              <- generic `homey api` discovery guide
```

The unit you install/share is the self-contained `skills/homey-cli/` folder.

## Install

Copy (or symlink) `skills/homey-cli/` into one of:

- **Personal — available in every project:**
  `~/.claude/skills/homey-cli/`
- **Project-scoped — travels with a repo:**
  `<project>/.claude/skills/homey-cli/`
- **Plugin — to distribute to a team:** vendor it into a plugin's
  `skills/homey-cli/` directory.

Example (personal, macOS/Linux):

```bash
cp -r skills/homey-cli ~/.claude/skills/homey-cli
```

Windows (PowerShell):

```powershell
Copy-Item -Recurse skills\homey-cli "$env:USERPROFILE\.claude\skills\homey-cli"
```

Once installed, Claude will offer the skill for prompts about the Homey CLI or
Homey energy troubleshooting.

## Prerequisites

The skill drives the real Homey CLI, so it must be installed and authenticated:

```bash
homey --version     # install: see the Homey CLI docs below (developed against 4.3.0)
homey login         # authenticate with your Athom account
homey list          # see your Homeys
homey select        # select the Homey to operate on (required)
```

## Example usage

Ask Claude something like:

> "My Homey energy dashboard shows no cost — can you troubleshoot?"

and it will follow the playbook in
[`skills/homey-cli/SKILL.md`](skills/homey-cli/SKILL.md): check connectivity,
read `homey api energy get-live-report --json`, interpret `cost: null` vs
`W: null`, confirm history with `get-reports-available`, pull
`get-report-day --date <day>`, and verify currency/price configuration — all
read-only, with any state-changing command flagged for confirmation first.

## Links

- Homey CLI documentation:
  https://apps.developer.homey.app/the-basics/getting-started/homey-cli
- Homey Developer Tools: https://tools.developer.homey.app
