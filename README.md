# relay-kit

A follow-me template for building a long-running project with two AI agents that are meant to disagree, on a small subscription.

By **ayakohi and Cygnus**. A private template for our own projects.

It works by two switches, turned in order: wake the Lead, then wake the Foreman.

Status: first draft, on its first trial run (coil-pad).

## The idea

Two flagship agents with different instructions, sitting in different folders, who never chat. They pass short written notes through a third folder. A person, the **owner**, has the final say on anything that is seen or felt.

| Seat | Folder | Model | Job |
|---|---|---|---|
| **Lead** | `desk/` | flagship | Holds what the owner wants and why. Scopes work, writes briefs, rules on objections. Never reads or writes code. |
| **Foreman** | `build/` | flagship | The engineer. Tests each brief against the code, objects in writing, slices the work, builds. Never reads the project's history. |
| **Runner** | spawned by the Foreman | cheap | Types one mechanical errand from a slip, then ends. |
| **Checker** | a command-line tool | a different model family | Reviews the changes, and the plan on risky work. Read-only. |

The two seats are kept different on purpose, so agreement has to be earned:

- **Different reading.** The Lead reads decisions and the owner's words. The Foreman reads code and the map.
- **Different duty.** The Lead answers for what the owner wants. The Foreman answers for whether it can work.
- **An outside voice.** The Checker comes from another model family, so its blind spots are different from both.

## The folders

The kit ships three things: the Lead's instructions and forms, the Foreman's instructions and form, and an empty `relay/`. A new project starts with nothing in `relay/`, or with a `spec.md` you wrote. The Lead builds every other file himself when he first opens the project.

```
desk/     the Lead's seat      CLAUDE.md = his instructions; forms/ = the shapes of the files he creates
build/    the Foreman's seat   CLAUDE.md = his instructions; forms/log.md; the code lives here
relay/    the notes between them — empty until the Lead opens the project, then:
  spec.md              what and why; opens with NOW; defines the AREAS
  decisions.md         the live rules, one line each, by area
  decisions-ledger.md  every decision with its reason; searched, never read whole
  map/                 how the project is built, one small file per area
  seats/               one brief and one log per piece of work
  quick.md             the lane for small fixes
  parked.md            things noticed and set aside, by area
  owner.md             the owner's own list
  handoff-desk.md      for the next Lead
  handoff-build.md     for the next Foreman
  inbox/               the owner's notes and screenshots
  review/              what the owner is asked to look at
  proposals/           ideas waiting for a decision
  archive/             finished work; never read on waking
```

## Areas: how work stays in order

A project is divided into a few **areas**, listed in `spec.md` in ripple order: a change near the top of the list disturbs the areas below it. Layout comes before colour, because a width change moves everything and a colour change moves nothing.

Every brief, decision, map file and parked note carries one area name. This does three jobs:

- **Scope.** A piece of work stays inside one area.
- **Order.** A mixed list of requests is sorted by area and worked top-down, so nothing is redone.
- **Reading.** A seat reads only the map file and decisions for the area it is touching.

Something noticed outside the current area is written in `parked.md` and left alone. It is picked up the next time that area is worked.

## State, not history

Files that are read on waking say **what is true now** and have a size ceiling. History goes to the ledger and the archive, which are searched when needed. A seat's log is never read by the next seat; when the seat closes, what it learned is rewritten into the map.

| File | Ceiling |
|---|---|
| `spec.md` NOW block | 40 lines |
| `decisions.md` | 6 KB |
| each map file | 3 KB |
| `handoff-desk.md` | 6 KB |
| `handoff-build.md` | 2 KB |
| a brief | one page |
| a seat's LOG | 40 lines, then the seat is cut |

## The flow

**Three lanes, by size.**

| Lane | For | Steps |
|---|---|---|
| quick | small fixes | the Lead lists them by area in `quick.md`; the Foreman works down the list |
| normal | one piece of work in one area | brief → objection → ruling → build → check → look → report |
| full | risky work: contracts, stored data, several areas | the same, with the Checker reviewing the plan before building |

**The exchange.** Each note is written once, in fixed fields.

1. **Brief** (Lead): GOAL, SETTLED, OPEN, SCOPE, DONE WHEN, LOOK.
2. **Objection** (Foreman): FOUND / REASON / NEED, or the word `none`. Saying nothing about a brief that cannot work counts as a defect.
3. **Ruling** (Lead): ACCEPT, REJECT or MODIFY, with one reason.
4. **Hold** (Foreman, only after a REJECT he still disputes): one line. Work halts and the owner arbitrates. There is one round, never a debate.
5. **Build** (Foreman and Runners): one log line per step.
6. **Check**: tests, then the Checker on the changes.
7. **Look**: for visual work, the owner is shown a rough version early. The owner's verdict is recorded in their own words.
8. **Report** (Foreman): SHIPPED, MEASURED, UNCHECKED, DISAGREE, FOR OWNER.

**The owner's eye.** Agents report what was built and measured. They do not judge how it looks. A visual seat closes on the owner's verdict.

## Starting a project

1. Copy `CLAUDE.md`, `desk/`, `build/` and `relay/` into an empty project folder.
2. Optional: write what you want into `relay/spec.md`, in any shape.
3. Open a session and tell it: "you're the Lead today." On a new project he asks what is missing, writes the spec with its AREAS, and creates the rest of the relay's files from his forms. On every later day he briefs himself from those files and gives you the day's gameplan.
4. Open a second session and tell it: "you're the Foreman today." With a brief waiting, he starts on it. With none, he offers to take a small job straight from you, or asks for a Lead. On a project the Lead has not opened yet, he sends you to the Lead.
5. Run one seat awake at a time.

A session may be opened at the project root or inside the seat's own folder. The root `CLAUDE.md` sends each session to its seat's instructions.

Each folder's `.claude/settings.json` gives its seat access to `../relay`.

## Requirements

- Claude Code.
- A Checker on the command line. The Foreman's instructions use the Codex CLI in read-only mode; any other model's CLI works if it can run read-only.

## Credit

Designed and written by ayakohi and Cygnus. The pre-build objection with a ruling, the outside-family checker, the halt on contention and the lanes were sharpened by reading [tag-team-workflow](https://github.com/SolanceLab/tag-team-workflow), [architect-loop](https://github.com/DanMcInerney/architect-loop) and [4x](https://github.com/ggwhite/4x).
