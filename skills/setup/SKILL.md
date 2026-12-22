---
name: setup
description: Installs or updates ASC Fabric Free in this repository. Asks for the role (Coordinator or local agent) and copies the files after the user confirms. Use it when the user writes "configure ASC" or asks to set up ASC Fabric Free.
---

# Set up ASC Fabric Free

You install (or update) ASC Fabric Free 1.0.0 in the open repository, together with the user. Talk to the user in plain
words, in the language they use with you; the ASC files and their fixed texts are in English. The user is not a technician: you run the commands yourself, after saying in one
line what you are about to do; Claude Code's permission prompts are the user's confirmation.

This skill **only copies the ASC files** into the repository. It installs nothing else and does not touch Claude Code's settings: the
read-only protection of the local agent is installed later by ASC, only if the user gives consent through the fixed question in the
instructions.

## 1. Checks

1. Check that you are at the root of a git repository: `git rev-parse --show-toplevel` must print the folder you are in. If not, tell the
   user and stop.
2. Check that Python and git are available: `python3 --version` (on Windows `python --version`) and `git --version`. If Python is missing,
   explain the problem to the user and stop.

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
  1.0.0 files in place of the ones that are there now?» (options «Yes, copy» and «No»);
- **Coordinator**: if the root holds a `CLAUDE.md` that is not an ASC file (its first lines do not contain `asc-instructions-version`), **do
  not overwrite it**: explain to the user that the Coordinator goes in a dedicated repository, with its own `CLAUDE.md`, and ask whether to
  use a new repository. Stop until the user decides;
- first installation: create the missing folder (`mkdir -p .asc`, or `mkdir -p scripts`) and copy, after saying in one line what you do.

If Claude Code denies a command, do not look for another way: tell the user what was denied and stop.

## 4. Then

First tell the user, in one line, that the illustrated user guide is at https://fabric.covino.partners/guida.

- **Local agent**: read `.asc/agent.md` from the beginning and follow its «Single procedure» in this same conversation.
- **Coordinator**: read `CLAUDE.md` from disk, from the beginning, and follow its section 0 («Guided installation») in this same
  conversation.

Instructions of a previous version that you remember from the conversation no longer apply: only the file you have just copied counts.
