# relay-kit

A follow-me template for building a project with two Claude Code sessions: a **Lead** who holds the design and talks with you, and a **Foreman** who plans and builds. They argue with each other so you don't have to referee every step, and they bring you finished work and complete question lists instead of interrupting you mid-build.

By **ayakohi and Cygnus**.

Status: second draft, on its first trial run.

## The idea

| Seat | Folder | Job |
|---|---|---|
| **Lead** | `desk/` | Turns your messy spec into a build design, has it reviewed, argues with the Foreman, approves his plans, talks with you, decides when the project pauses. Never touches code. |
| **Foreman** | `build/` | Argues with the design, writes how it fits the structure and the build plan, builds section by section, summons helpers, keeps the worklogs. |
| **Runner** | `build/.claude/agents/runner.md` | Sonnet. The Foreman sends it on one mechanical errand. |
| **Scout** | `build/.claude/agents/scout.md` | Haiku. Finds where things live and summarizes long files, so the Foreman spends his context on building. |
| **Reviewer** | `build/.claude/agents/reviewer.md` | A Claude model larger than the seats' (set in the file; Fable over Opus). Reviews the build plan once per stage, when that model is available. Without one, the slot stays empty: a same-size or smaller Claude adds little next to the checker. |
| **Checker** | a command-line tool | A model from another family that reviews the design, the plan and the code. Read-only. |
| **Extra reviewers** (optional) | free command-line tools | A words reviewer reads the design as a newcomer; an adversary reviewer attacks the riskiest roadmap section. Free seats are slow and sometimes busy, so work never waits on them. |

Send outside reviewers only the design, the system relationship and roadmap sections. The owner's own words stay home: `spec.md`, `to-owner.md`, decisions, handoffs and worklogs.

Run both seats on your strongest model. The helpers carry the cheap work, and the checker runs outside your Claude quota.

You talk with the Lead. You talk to the Foreman only to open or reopen his session.

**The Lead enters first and leaves last.** A project opens with a Lead and rests with a Lead. A Foreman works only while a Lead holds the desk: one who wakes to an empty desk sends you to wake a Lead. When the project pauses or rests, the Foreman retires first and the Lead turns off the lights.

## Stages

A project is built one stage at a time — eg. the frame of a house, then the exterior, then the interior. The whole kit runs on one stage: its own spec, design, plan and build. When a stage is done its design is sealed, and the next stage's design has to fit inside it.

## Who owns what

| File | Lead | Foreman |
|---|---|---|
| `spec.md` (yours, per stage) | reads as the source of truth | reads as the source of truth |
| `build-design.md` | writes and governs | argues; changes go through the Lead |
| `system-relationship.md` | reviews and approves | writes and keeps true to the code |
| `roadmap/` | reviews and approves | writes and works through |
| the code | no access | owns |
| `worklog/` and project memory | — | owns |
| `decisions.md` (per stage) | design decisions | technical decisions; design conflicts go to the Lead |
| `constraints.md` | design-level lines | owns |
| helpers | — | summons and checks |
| `handoff-lead.md` | writes | — |
| `handoff-foreman.md` | writes the first version | writes from then on |
| `inbox/`, `to-owner.md` | talks with you through them | sends his questions to the Lead |

## The folders

The kit ships the two seats' instructions and forms, and an empty `relay/`. The Lead fills `relay/` when he opens the project.

```
CLAUDE.md   sends each session to its seat
desk/       the Lead: CLAUDE.md, forms/
build/      the Foreman: CLAUDE.md, forms/, .claude/agents/, and the code
relay/      shared between the seats, empty until the Lead opens the project:
  constraints.md        known limitations, constraints, dependencies
  handoff-lead.md       for the next Lead
  handoff-foreman.md    for the next Foreman
  inbox/                your notes and files for the seats
  to-owner.md           the one place the seats bring things to you
  seats.md              which session sits in each seat; each seat keeps its own line
  worklog/              the Foreman's worklogs
  stages/NN-name/
    spec.md                  your words for this stage, kept as written
    build-design.md          the Lead's design, sealed at v1.0.0
    decisions.md             this stage's design and technical decisions; rejections stay
    system-relationship.md   the one full account of the code as built, updated every section
    roadmap/                 one file per section, in build order
skill/relay-kit/  the skill that starts a seat from one sentence
```

## The lifecycle

**Opening.** You say "you are the new lead for project x" and give him your spec. He copies the kit into the project folder, writes the build design, has the checker review it, asks you everything unclear in one message, and seals it at v1.0.0. He writes the Foreman's first handoff and tells you to open a Foreman.

**Planning.** The Foreman reads his handoff, argues with the design until he and the Lead agree, writes the system relationship and the roadmap, and has the checker review the plan. The Lead approves it and brings it to you. Building starts on your yes.

**Building.** The Foreman builds the roadmap one section at a time, testing and checking each one, and reports each finished section to the Lead.

**Questions.** When a decision is missing, the Foreman pauses only the sections that depend on it and keeps building the rest. His questions go to the Lead as one list at a stop. The Lead adds his own and brings you the whole list in `to-owner.md`, each question with a default answer.

**Closing a session.** The Foreman updates his handoff, decisions, constraints and worklog. The Lead decides when the project pauses and updates his own handoff.

**Coming back.**
- Same Lead, same Foreman: carry on; nothing is reread.
- New Foreman: he reads his handoff, constraints, the newest worklog and the open stage's files, its decisions among them.
- New Lead: say "you're the lead for project x". He reads his handoff, the stage's design and roadmap, then asks you for a Foreman.

**Save points.** Each seat refreshes the top of its own handoff at every stop: the Foreman when a section is done, the Lead when an event lands (a section done, your verdicts, a design change). A session that ends without warning leaves a handoff at most one stop behind.

**Fixing a finished section.** A bug in something a finished section promised reopens that section: its STATUS becomes `revising`, a REVISION block records the fix, and every finished section's checks run again. Something no section promised goes into the open section or becomes a new one.

**Keeping it lean.** Handoffs are rewritten, never appended, and point to `system-relationship.md` instead of describing the code again. Decisions live with their stage, so a waking seat reads only the open stage's and searches the rest.

**Closing a stage.** The Foreman finishes the last section and brings `system-relationship.md` to the final design version; then the Lead seals the design and clears the stage's answered items from `to-owner.md`.

**Next stage, or an add-on.** Bring a new spec, even for something the first spec never had. The Lead opens the next stage folder and designs it to fit inside the sealed ones.

**Resting the project.** When nothing is next, the Lead tells the Foreman to retire, waits for him, writes his own handoff and retires too. Both sessions end up named "… (retired)". To add to the project later, wake a new Lead: he takes the next number (Lead 3) and opens the next stage (stage 03). Seats count who sat in the chair; stages count what was built.

**Updating a running project.** When you copy newer seat files into a project while its seats are awake, tell each one: "The kit changed. Reread your seat file." A seat follows what it read when it woke.

## Setting up

1. Put this repo somewhere, eg. `~/Projects/relay-kit`.
2. Copy `skill/relay-kit/` into `~/.claude/skills/`, and set its KIT line to where this repo lives.
3. Have a checker on the command line. The instructions use the Codex CLI in read-only mode; any CLI from another model family works if it can run read-only.
4. If you use a memory system with Claude Code, the Foreman also writes his worklogs and project memory there. Without one, `relay/worklog/` holds them.

Then open a session and say "you are the new lead for project x".

Open each seat's session from inside the project folder when your app lets you choose: `desk/` for the Lead, `build/` for the Foreman. Claude Code reloads the CLAUDE.md files of a session's own folder after compaction, so the seat keeps its instructions; a session opened elsewhere keeps only the compaction summary. Seats are meant to be short-lived; the reread for a compacted or trimmed context is a just-in-case, and untested.

Each seat names its own session when it signs in, numbered in turn: "Lead 1 · project x", then "Lead 2 · project x" for the next Lead, and the same for Foremen. It overwrites whatever title the app gave the chat, and writes the name into `relay/seats.md` so the other seat can find it. In Claude Desktop the seat renames itself; elsewhere it asks you to rename the session and waits for your word. Leave the names to the seats.

To retire a seat, tell it so. It closes, sets its line in `seats.md` to `none (last: …)`, and renames its session to "… (retired)", so the sidebar shows who is live.

Each seat's `.claude/settings.json` gives it access to `../relay`. The seats message each other directly between sessions; when a message cannot get through, the seat tells you and you restart the other session.

## Credit

Designed and written by ayakohi and Cygnus. The objection before building, the outside-family checker and the helper errands were sharpened by reading [tag-team-workflow](https://github.com/SolanceLab/tag-team-workflow), [architect-loop](https://github.com/DanMcInerney/architect-loop) and [4x](https://github.com/ggwhite/4x).
