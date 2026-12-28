# ASC Fabric Free

**ASC Fabric Free** is the free edition of [ASC Fabric](https://fabric.covino.partners/): a Claude Code plugin that takes a census of the
software capabilities of all the repositories in your system and keeps them in a single registry, read-only. Your code never leaves your
repositories or your Claude subscription.

Version 1.0.2, derived from ASC Fabric 2.20.0. Published by COVINO & Partners STP a r.l.

**User guide:** [fabric.covino.partners/guida](https://fabric.covino.partners/guida): how the pieces fit together, how to install the Coordinator and the agents, and what to ask every
day, with diagrams.

> **Language.** Everything in the plugin is in English: instructions, scripts, messages and pages. The Coordinator and the agents answer you
> in the language you write to them in.

## What it does

ASC Fabric Free has two roles, chosen at setup:

- **Coordinator** (a dedicated repository, for example `asc-coordinator`):
  - **census**: asks every agent for the inventory of the capabilities of its repository (including business rules, definitions and test
    files);
  - **registry with easy approval**: the script computes each agent's row; routine changes go in on their own; you are asked only about
    changes that affect other repositories; you can roll a change back just by asking;
  - **registry completeness**: high, medium or low trust, the gaps, and a percentage computed by the script;
  - **reuse search in the registry**: "is there already a secure upload?"; the answer always says how it searched and how complete the
    registry is;
  - **"who uses this contract?"**: before you change a table, an API or a flow, the list of repositories that depend on it;
  - **four HTML pages**: registry and contract map, always up-to-date technical audit, registry completeness and test coverage, registry
    changes.
- **Local agent** (one per repository, or one per app in repositories with several apps): declares the capabilities of the repository by
  reading the code, read-only, and answers the Coordinator's census.

Agents and Coordinator talk to each other through messaging between Claude Code sessions (Remote Control, same claude.ai account).

## Getting started

The [user guide](https://fabric.covino.partners/guida) shows these steps with diagrams.

| Part | Where you can run it |
|---|---|
| Coordinator | Claude Code in a **terminal** |
| Local agents | Claude Code in a terminal **or** in the **graphical interface** (the Claude Code panel in VS Code) |

1. With git already installed (see Requirements), install the plugin, in the way you work:

   - **Terminal**: write this command and confirm the prompts:

     ```
     /plugin install asc-fabric-free --marketplace covinoandpartners/asc-fabric-free
     ```

   - **Graphical interface** (local agents): see the next section.

2. In the Coordinator repository, in a terminal, open Claude Code and write **"configure ASC"** (or ask to set up ASC): choose the
   "Coordinator" role and follow the questions.
3. In each repository of your system, open a Claude Code session dedicated to ASC, write **"configure ASC"** and choose "Local agent".
4. Go back to the Coordinator: it asks which agents to include in the census and prepares the registry and the pages.

Setup is guided step by step. The only commands you type yourself are `/rename` and `/remote-control`, which Claude Code cannot type for you.

## Local agent from the graphical interface (no terminal)

Tested with local agents in a GitHub Codespace.

1. In VS Code, open the Extensions view, search **Claude Code** and install the extension published by **Anthropic**.
2. Open a file, click the orange Claude icon at the top right and sign in with the **same claude.ai account** used by the Coordinator.
3. In the message box, ask Claude to install the plugin, and approve the request if one appears:

   ```
   Install this plugin for me: /plugin install asc-fabric-free --marketplace covinoandpartners/asc-fabric-free
   ```

4. Write `/reload-plugins`, then `/asc-fabric-free:setup`. Choose **Local agent** and answer the questions by clicking.
5. When ASC asks for the restart, press **F1** and choose **Developer: Reload Window**. The conversation comes back (if not, reopen it from
   the history, the clock icon). Then write `Read .asc/agent.md and configure ASC`.
6. At the end write `/rename <agent name>`, then `/remote-control`, then `done`.

Keep that conversation open: it is the agent. For your normal work on the code, open another tab (**F1**, **Claude Code: Open in New Tab**).

## Requirements

- Claude Code with Remote Control, on the same claude.ai account for all sessions.
- **git, installed before the plugin**: Claude Code needs it to download the plugin. If it is missing on Windows, run
  `winget install -e --id Git.Git` and open a new terminal.
- Python 3 and git on the computer or Codespace of each repository. Nothing else to download: the script uses only the Python standard
  library. If Python is missing, the setup tells you and, only if you say yes, installs it with the official command of your system.
- One ASC system per claude.ai account: ASC Fabric Free does not run next to ASC Fabric (the full version) and never replaces or removes it.
  If it finds ASC Fabric in the repository or on the computer, the setup stops and changes nothing.

## What the plugin runs, writes and sends

For transparency, this is everything the plugin does on your computer.

**Runs**
- The script `asc_tools.py` (Python, standard library only, readable source) and, for its self-test, `asc_selftest.py`. They validate
  messages, compute the registry, its completeness and the pages, and check that the repositories stay untouched.
- **Read-only** git commands on your repositories (`git status`, `git log`, `git diff`, `git ls-files`, `git rev-parse`...). No commit, push,
  pull, fetch or clone.
- Only if Python or git is missing and you say yes: the official installer of your system (`winget` on Windows, `xcode-select --install` on
  macOS, `sudo apt-get install` on Linux and Codespaces).

**Writes**
- Local agent: the `.asc/` folder of the repository (instructions, scripts, the agent profile, the setup state `asc-state.json`) and one line
  in git's local exclude file `.git/info/exclude`, so that `.asc/` never ends up in a commit. No other file of the repository is touched.
- Coordinator: `CLAUDE.md`, `scripts/` (including `asc-state.json`), `registry/`, `trace/`, `views/` and `.gitignore` in the Coordinator
  repository.
- Outside the repositories: the fingerprints of the read-only guard in `~/asc-exchange/guards/`.
- While the self-test runs: test repositories in a temporary folder of your system, deleted at the end.
- **Read-only protection (local agent only, only with your consent)**: after you authorize it through a question with a fixed text, ASC copies
  a trusted version of the script to `~/.asc-hook/` (where it also keeps `claims.json`, the list of the sessions registered as ASC sessions)
  and adds **one entry** (a check that runs before each action) to your personal Claude Code settings, `~/.claude/settings.json`, after
  making a backup copy (`settings.json.asc-backup`). The check applies only to the sessions that register as ASC sessions: it prevents them
  from writing to your source code. It can only **deny**: it never approves anything on your behalf and does not affect other sessions.
  Without your consent it is not installed. To remove it, ask the agent (command `hook-uninstall`): it removes only the ASC entry. The plugin
  itself contains no hooks and does not change your settings.

**Sends**
- The script sends nothing over the network: no telemetry, no external service, no download.
- The census messages with the inventory travel between your own Claude Code sessions through Remote Control, that is through Anthropic's
  service, on your claude.ai account. They contain only the registry data described below, never code.
- The HTML pages end with a link to the ASC Fabric website: it is only a link, the pages send no data and load no external resource.

**Data**
- The registry contains names and summaries of capabilities, paths, contracts (for example `db:orders`, `POST /login`) and counts of test
  files. Never code, secrets or customer data.

Privacy notice: [https://www.covino.partners/?page_id=11875](https://www.covino.partners/?page_id=11875). Security issues: see [SECURITY.md](SECURITY.md).

## Limits

- The registry knows only what the agents declare in the census: this is why every answer reports how complete the registry is.
- The reuse search looks in the registry, not in the code of the other repositories.
- The read-only protection is based on a list of allowed commands: it can be too strict, and it is not an absolute guarantee against an
  attack built on purpose.

## Full edition

The features that are not in ASC Fabric Free are described on [fabric.covino.partners](https://fabric.covino.partners/).

## License

Free use license: see the `LICENSE` file. Contact: info@covino.partners.
