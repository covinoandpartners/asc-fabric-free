---
name: setup
description: Installs or updates ASC Fabric Free in this repository. Asks for the role (Coordinator or local agent), copies the files and asks before replacing existing ones. Use it when the user writes "configure ASC" or asks to set up ASC Fabric Free.
---

# Set up ASC Fabric Free

You install (or update) ASC Fabric Free 1.0.2 in the open repository, together with the user. Talk to the user in plain
words, in the language they use with you; the ASC files and their fixed texts are in English. The user is not a technician: you run the commands yourself, after saying in one
line what you are about to do; Claude Code's permission prompts are the user's confirmation.

This skill **only copies the ASC files** into the repository (and, only if the user agrees, installs Python or git when they are missing). It
does not touch Claude Code's settings: the read-only protection of the local agent is installed later by ASC, only if the user gives consent
through the fixed question in the instructions.

**First of all**, before any command, tell the user in one line that the illustrated user guide is at https://fabric.covino.partners/guida.

## 1. Checks

Run the checks with commands that do not fail when something is missing, so that Claude Code does not show a red «Error» for a normal
situation. If Claude Code still shows a red «Error» for a check, tell the user in one line that it is part of the check and not a problem.

1. **Python and git** (always first, the next check needs git): `python3 --version || python --version || echo "python: missing"` and
   `git --version || echo "git: missing"`.
   If one of them is missing, tell the user in one line, then ask with AskUserQuestion, once: «Python (or git) is missing on this computer.
   Shall I install it?», with the options «Yes, install it» and «No». With «Yes», run the official command for the system, one at a time:
   - Windows: `winget install -e --id Python.Python.3.12` for Python, `winget install -e --id Git.Git` for git;
   - macOS: `xcode-select --install` (it installs git and Python; a window opens and the user confirms it there);
   - Linux and Codespaces with `apt`: `sudo apt-get install -y python3 git`; on other systems tell the user what to install, and stop.
   After installing, a new terminal is needed: tell the user «Close Claude Code, open a new terminal in this folder, run `claude --continue`
   and write: configure ASC» (in the Claude Code panel of VS Code: «Close VS Code, open it again, reopen this conversation and write:
   configure ASC»), and stop here. With «No», or if the command fails, explain in one line why ASC needs it and stop.
2. **Git repository**: `git rev-parse --show-toplevel` must print the folder you are in. If not, tell the user and stop.
3. **ASC Fabric (the full version) already present**: ASC Fabric Free never replaces or removes ASC Fabric, and only one ASC system can run on
   the same account. Check, with `grep -c 'PRODUCT_NAME = "ASC Fabric Free"' <file> || true` and `head -1 <file>`:
   - in this repository, `.asc/asc_tools.py`, `scripts/asc_tools.py`, `.asc/agent.md` and `CLAUDE.md`, if they exist;
   - on this computer, `~/.asc-hook/asc_tools.py`, if it exists (it is the read-only check of ASC).

   A script that does not contain that line, or an instructions file whose first line contains `asc-instructions-version` but whose text does
   not contain «ASC Fabric Free», belongs to ASC Fabric. In that case **stop**: copy nothing and tell the user, in one line, «ASC Fabric is
   already installed here (version X): ASC Fabric Free does not replace it. Only one ASC system can run on the same account.» (X is the version
   in the first line of the file, or the value of `TOOLS_VERSION` in the script).

## 2. Role

Ask the user with AskUserQuestion, once: «What role does this repository have in ASC Fabric Free?», with the options:
- «Coordinator» (the dedicated repository that keeps the registry of all the others; usually a new repository, for example `asc-coordinator`);
- «Local agent» (one of the repositories of the user's system, whose capabilities ASC declares read-only).

## 3. Copying the files

The files are in the plugin, in the folder `${CLAUDE_PLUGIN_ROOT}/files/`. **Never transcribe them by hand** and never change them: copy
them with `cp`, one command per file (on Windows write paths with forward slashes).

**Local agent** → into the `.asc/` folder of the repository:
- `${CLAUDE_PLUGIN_ROOT}/files/agent/agent.md` → `.asc/agent.md`
- `${CLAUDE_PLUGIN_ROOT}/files/asc_tools.py` → `.asc/asc_tools.py`
- `${CLAUDE_PLUGIN_ROOT}/files/asc_selftest.py` → `.asc/asc_selftest.py`

**Coordinator** → into the root of the repository:
- `${CLAUDE_PLUGIN_ROOT}/files/coordinator/CLAUDE.md` → `CLAUDE.md`
- `${CLAUDE_PLUGIN_ROOT}/files/asc_tools.py` → `scripts/asc_tools.py`
- `${CLAUDE_PLUGIN_ROOT}/files/asc_selftest.py` → `scripts/asc_selftest.py`

Before copying, look at what is already there:
- if the files are already there and identical (`cmp`), do not copy them: say so in one line and go to step 4;
- if they are there but different, it is an **update**: ask the user with AskUserQuestion, once, «Shall I copy the ASC Fabric Free
  1.0.2 files in place of the ones that are there now?» (options «Yes, copy» and «No»);
- **Coordinator**: if the root holds a `CLAUDE.md` that is not an ASC file (its first lines do not contain `asc-instructions-version`), **do
  not overwrite it**: explain to the user that the Coordinator goes in a dedicated repository, with its own `CLAUDE.md`, and ask whether to
  use a new repository. Stop until the user decides;
- first installation: create the missing folder (`mkdir -p .asc`, or `mkdir -p scripts`) and copy, after saying in one line what you do.

If Claude Code denies a command, do not look for another way: tell the user what was denied and stop.

## 4. Then

- **Local agent**: read `.asc/agent.md` from the beginning and follow its «Single procedure» in this same conversation.
- **Coordinator**: read `CLAUDE.md` from disk, from the beginning, and follow its section 0 («Guided installation») in this same
  conversation.

Instructions of a previous version that you remember from the conversation no longer apply: only the file you have just copied counts.
