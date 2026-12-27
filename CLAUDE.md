# Constellate knowledge

The knowledge base of [Constellate](https://github.com/Atomtomate/constellate), its owner's personal
system: the collector, the owner's collection, and the list of things and their ids. It is one
application, in a repository of its own. Nothing is built yet.

## Nothing private in here

This repository is public. Nothing the owner collected goes into a file, a commit, a pull request or
a test, and no name, private link, server address or tool of theirs: examples are invented, and the
real data lives only in the running program's store. No session ids or links to sessions either, the
line a tool adds under a commit or a pull request aside. A decision of the owner's is written as the
decision and its date, never in their own sentences.

## Working agreement

- **Ask before a major decision**: one that is expensive to reverse, changes a rule here, or
  contradicts Constellate's decisions. Every question comes with options and a recommendation.
- **Work starts from what the owner approved**, and what may be merged without asking them is
  small: [`coordinator.md`](.claude/agents/coordinator/coordinator.md), "The plan" and "Merging".
- **One short plan per piece, and no other plan documents.** It names the piece's size in lines and
  its test time, and is part of the pull request's text.
- **A branch per task, a pull request at its end, never a commit to `main`.** It opens as a draft.
  Its text is the only text of the change and becomes the message of the squash commit, the one way
  a pull request is merged: what was done and why, how it was checked, **Review**, **Measured**
  (lines added and test time, beside the plan's), what fought back, and what is left open.
- **Every pull request gets its `pr-review` pass**, by the manual's
  [rules](.claude/agents/CLAUDE.md#the-two-families). Its brief is the output of
  `python scripts/review_briefs.py` and nothing else. Say what was dismissed and why.
- **Ready means** green, going into `main`, waiting on nothing ("merge after #N"), and reviewed. The
  Review section opens "Reviewed at `<commit>`", or "Reviewed at `<commit>`, folded at `<commit>`"
  where findings were fixed. `scripts/check_pr.py` holds a ready pull request to this and lets a
  draft pass, so merge only once the run that the ready mark starts is green and its last line says
  "ready". It would also accept "Not run: <why>" for documents alone; the owner has exempted
  nothing here, so that is not used.

Implementation goes through the shared agents, by their manual,
[`.claude/agents/CLAUDE.md`](.claude/agents/CLAUDE.md). What that manual leaves to a project, and
which of its steps have no counterpart here, is in
[`.claude/agents.local.md`](.claude/agents.local.md).

## Decisions

One line each, dated. A decision that needs its reasons argued gets a file under `docs/` then.

- The knowledge base, the collector and the collection are one application, and what gets an id gets
  it from here (the owner, 2026-12-27; decisions 15 to 17 of the
  [general design](https://github.com/Atomtomate/constellate/blob/main/docs/design/general.md)).
- The phone's Share button belongs here (the owner, 2026-12-27). Bookmarks are part of this project
  (the owner, by 2026-12-27).
- In the collection a program never guesses that two things are the same; the owner joins entries
  (the owner, 2026-12-23).
- The collection is stored apart from the listening log. Each kind of entry has its own fields,
  which the owner adds to and takes from (the owner, 2026-12-23). A core common to all kinds is not
  seen yet, and stays open.
- Artists and channels are the first kinds of the collection (the owner, 2026-12-23).
- An existing, self-hosted bookmark tool is tried as the way in before one is built (the owner,
  2026-12-27). It is a trial: keeping the tool for good would touch the decision that all this is one
  application, and goes to the owner and through the shared design's changes first.
- [`ROLE.md`](ROLE.md) says what this project holds and what it leaves to the others (the owner's
  rule for every project, 2026-12-26).
- What binds every project of Constellate binds this one: the
  [shared design](https://github.com/Atomtomate/constellate/blob/main/docs/design/README.md)
  (2026-12-27). `ROLE.md` says which of its pages to read and up to which change this project
  follows it.
- What
  [ADR-0007's table](https://github.com/Atomtomate/constellate/blob/main/docs/adr/0007-separate-apps-over-a-broker.md#decision)
  keeps of ADR-0006 binds too (2026-12-27). Above all: no other part reads this project's
  database, and it reads no other part's; and one language per deployable.
- The app framework, once this project first uses it, is a submodule pinned to a commit (change 4 of
  the shared design, 2026-12-27).
- Whether the knowledge base answers over HTTP is its own choice. Where it does, it
  keeps to a committed OpenAPI file that the build checks, and to Constellate's
  [conventions](https://github.com/Atomtomate/constellate/blob/main/docs/03-architecture.md#conventions)
  for errors, request ids, paging and times (the session, 2026-12-27).

## Where things are

| Path | What |
|---|---|
| `ROLE.md` | What this project is for, and where it ends. |
| `scripts/` | The checks, and what makes a checkout ready: [`scripts/README.md`](scripts/README.md). |
| `docs/friction/` | One note per time the way of working failed an agent. |
| `.claude/agents/` | The shared agents, a submodule. Changed in `Atomtomate/agents`, never here. |
| `.claude/agents.local.md` | This project's answers to them. |
| `.githooks/` | `post-checkout` fills the submodule; `pre-commit` runs the build's checks. |

## Style

How code is written is the agents' [`coding.md`](.claude/agents/coding/coding.md). Lines wrap at 100
columns.
