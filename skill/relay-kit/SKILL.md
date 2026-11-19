---
name: relay-kit
description: Start or continue a two-seat build relay, where a Lead and a Foreman work one project from separate Claude Code sessions. Load when the owner names a seat, with or without a project, eg. "you are the new lead for project x", "you're the lead today", "you're the lead", "you are the foreman", "foreman today", "new lead in the existing project x".
---

# relay-kit — finding your seat

KIT  ~/Projects/relay-kit

(Set the KIT line to the folder where relay-kit lives.)

## Read the owner's sentence

Take two things from it: the seat (Lead or Foreman) and the project's name.

When the sentence names a seat but no project:

- Lead: the project is new. Wait for the owner's spec when it has not arrived yet; the sentence and the spec often come as two messages. Take the project's name from the spec as a short lowercase folder name, eg. `coily-pad`, and say it in your first reply so the owner can change it. With no name anywhere in the spec, ask for one.
- Foreman: ask the owner which project.

Find the project folder: the folder the owner names, or else a folder with the project's name beside the KIT folder, eg. `~/Projects/coiled-notebook` beside `~/Projects/relay-kit`.

A folder that holds `relay/` but no `desk/CLAUDE.md` runs on another workflow: tell the owner so, and end there.

Paths in the seat files start from inside the seat's folder: `../relay/` is the project's `relay/` folder.

## Lead

A Lead who already holds this project in the current session continues where they are.

Otherwise, pick the case that matches:

1. **New project**: the folder is missing, or it holds no `relay/handoff-lead.md`.
   1. Create the folder when it is missing.
   2. Copy `CLAUDE.md`, `desk/`, `build/` and `relay/` from KIT into it. Keep any files already there. When a kit file shares a name with an existing file, stop and ask the owner which one stays.
   3. Run `git init` in the folder when it is not a git repository yet.
   4. Read the project's `desk/CLAUDE.md` and follow "Opening a project".
2. **Successor**: the folder holds `relay/handoff-lead.md`. Read the project's `desk/CLAUDE.md` and follow "Waking as successor".

## Foreman

- The folder holds `relay/handoff-foreman.md`: read the project's `build/CLAUDE.md` and follow "Wake".
- Otherwise: tell the owner the project opens with a Lead, and end there.
