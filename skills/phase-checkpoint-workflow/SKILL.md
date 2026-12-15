---
name: phase-checkpoint-workflow
description: "Use when planning, freezing, or resuming a phased project."
version: 1.0.0
---

# Phase + checkpoint workflow (the house convention)

Trent's development loop, stated as a reusable rule rather than inferred per project. GSD Core
automates this loop; this skill is what the projects still follow when GSD is not being used, and
what the artifacts must look like for a GSD migration to read them.

## When to Use

- Starting a new project or a new milestone/program.
- Resuming work after a gap, or handing a repo to a fresh session.
- Freezing a finished phase and opening the next one.
- Deciding where a durable decision gets written.
- Answering "which phase will X happen?" — auditing scheduling claims across the docs.
- Answering "what should we build next?" between phases — summarizing status and recommending one.
- Not for the Godot-specific mechanics of a freeze (version ritual, tags, push) — that is
  the Godot skills in this collection → "Freezing a phase and opening the next".

## The loop

1. **Plan with an outline**, not a spec: what the thing is, then the build order.
2. **Work one phase at a time** — but never confuse a phase with a session (see below).
3. **Write a checkpoint at every phase boundary** — the record a stranger, or he from a phone or another machine, can resume from.
4. **Start sessions freely** and re-onboard from the docs on disk, never from chat history. Keep a
   context only while it is still earning its place.
5. **Freeze before advancing**: the finished phase becomes done and non-goals get named.

Durable state lives on disk. Chat history is not a place to keep a decision.

## The four artifacts

| Artifact | Answers | Rule |
|---|---|---|
| `DESIGN.md` (or `IDEA.md`) | **What** is this thing | Stable across phases; open questions marked *open*, never silently invented |
| `ROADMAP.md` | **When** — phase order + a definition of done per phase | The source of truth for progress; each row has a status marker |
| `docs/checkpoints/phase-N.md` | **What happened** — built, verified, decided, left open | Written at the end of the phase, in the same session that did the work |
| `AGENTS.md` / `README.md` | **How to work here** — entry point, doc map, conventions, verification | Read first by any agent; carries the "start here" table |

Every project has some variant of these; the names are not sacred, the roles are.

## Where they actually live (verified 2026-11-22)

| Project | Root | Documents |
|---|---|---|
| MIRA / `cyberpunk_sidescroller_godot` | `~/Projects/godot_dev/cyberpunk_sidescroller_godot` | `AGENTS.md`, `docs/DESIGN.md`, `docs/ROADMAP.md`, `docs/checkpoints/` (`preparation-pass.md`, `movement-lab.md`, `container-panel.md`, `gun-body-animations.md`, `aiming-overlay.md`, `combat-core.md`); design authority is `docs/design/*.pdf` |
| Wildward / `wildward_godot` | `~/Projects/godot_dev/wildward_godot` | `README.md` (Start here), `DESIGN.md`, `ROADMAP.md`, `docs/checkpoints/phase-2.md` … `phase-9.md` |
| Exo Exterminator | `~/Projects/exo_exterminator` (**not** under `godot_dev`) | `README.md`, `IDEA.md`, `ROADMAP.md`, `PORTING-SPEC.md`, `docs/checkpoints/phase-0.md` … `phase-8.md`; Godot root is `godot/` |
| Space Station Keeper | `~/Projects/godot_dev/space-station-keeper` (repo root = Godot root) | scaffolded: `README.md` (Start here) + `docs/checkpoints/`; `DESIGN.md`, `ROADMAP.md`, `AGENTS.md` are written from the idea discussion, not before it |

## Resuming a session (onboarding order)

1. The repo's own entry point: `AGENTS.md`, or `README.md`'s "Start here" table.
2. `DESIGN.md` — what the thing is, so you do not re-litigate the vision.
3. `ROADMAP.md` — the status table decides which phase is open; the highest non-done phase wins.
4. The newest `docs/checkpoints/` entry — what the last session actually built and verified.
5. Any owed-human list (`docs/HAND_CHECK.md`), then the project's own tooling (`ls tools/`).

Then **derive state from disk before trusting any of it**: `git log -1`, `git status --porcelain`,
and the project's own checkers. Precedence when they disagree: filesystem and HEAD beat the newest
checkpoint, the newest checkpoint beats `README.md`, and `README.md` beats `ROADMAP.md`'s prose.
Docs drift — these ones have, repeatedly.

## Recommending the next phase ("what should we build next?")

He asks this between phases; the answer is a recommendation for him to pick, not a phase you open.

1. **Read the roadmap, then verify it against the code before repeating it.** Each status row is
   a claim: grep for the milestone's named pieces (function, node, signal, resource field) and
   judge by what the code holds, not by the marker. A `☐` row can hide a half-wired piece
   elsewhere and a `✓` name can hide an empty stub. **The DATA is evidence too:** a `.tres`/config
   field present with a `0`/empty default (every weapon's `damage = 0`) is a gap no status table
   shows, and it decides whether the phase is "wire the code" or "fill the data first".
2. **Chain the dependencies explicitly.** Say which non-done phase is the earliest whose
   prerequisites exist, which half-finished phase it completes or unblocks, and which items are
   blocked on the owner's own decision (an enemy roster, an art pick) so the recommendation never
   pretends to be fully actionable.
3. **Recommend ONE, and name 2–3 alternatives with the trade-off** in a line or two each (the
   distinctive-but-premature system; the read-only pass that needs his eyes), then offer the rows
   through `clarify` with the recommendation first and the choices as short labels. Keep the
   status summary as bullets — no tables unless he is at a full-screen session (desktop app or IDE).
4. **Do not write the phase's design doc, roadmap rows or code until he picks.** A timed-out
   choice card leaves the recommendation standing in chat only: reply with one line that nothing
   on disk changed and open the phase when he answers. Outline in chat first, docs on go.

## Writing a checkpoint

Record, in this order, with numbers taken from the run you just did:

- What was built (features, files, decisions) — not a process diary.
- How it was verified, quoting the summary line of each gate that actually ran; name every
  verification you did **not** run, because a missing suite is not a pass.
- **Name the gate with the number.** A bare "548 checks, 0 failures" is ambiguous the moment a
  project ships two gates (Exo Exterminator has the tree-less suite *and* `run_loop_probe.gd`): read
  on its own it says "everything passed", and the unnamed gate can be red for weeks while every
  checkpoint and commit message repeats the green line. Quote each gate's own summary and say
  plainly when only one of them ran.
- Decisions taken on the owner's behalf, and the measurement or evidence behind each.
- Open questions, addressed to the owner, with the option you recommend.
- The entry point for the next phase.

A decision written only in chat is a decision the next session reopens; a decision written in one
file only is reopened when a different file is read.

## Scheduling a deferred item (the "which phase?" audit)

A deferred feature slips through the docs unless exactly one file owns it.
Treat "which phase will X happen?" as an audit request, not a lookup:

1. Grep `DESIGN.md`, `ROADMAP.md` and every `docs/checkpoints/*.md` for the
   item's name and for "phase N will…" / "recommended for phase N". Separate
   where the item is *promised* from where it was *deferred*.
2. Report the gap plainly: which doc still claims an earlier phase, which
   checkpoint deferred it, and whether any definition of done actually
   contains it. A checkpoint's open question is a suggestion, not a
   commitment — never present it to the owner as the phase.
3. Offer clickable scheduling options via `clarify` and let the owner pick;
   do not unilaterally assign a phase to their roadmap.
4. In one commit: add the item to the `ROADMAP.md` phase row **and its
   definition of done** (naming the gate that will verify it), correct the
   stale forward-looking sentence in `DESIGN.md`, resolve the matching open
   question in the newest checkpoint (strike it, state the decision, point at
   the roadmap), and mark older checkpoints **superseded with a pointer** —
   do not rewrite what a phase honestly believed at the time.
5. Close with a one-line terminal command the owner can run to confirm the
   docs on disk, so the answer is verifiable without re-reading chat.

Rules that prevent the drift repeating:

- **Forward-looking phase promises belong only in `ROADMAP.md`.** A "phase N
  will do X" sentence in `DESIGN.md` or a checkpoint decays the moment the
  phase slips; those docs describe current state, not schedule.
- **When a phase defers an item, correct every earlier doc that promised it
  for that phase in the same commit.** A deferral note in the newest checkpoint
  alone leaves false pointers that a fresh onboarding session will trust.
- **An answered open question that stays open in the checkpoint gets reopened
  next session** — resolve it in the checkpoint or the decision only lives in
  chat.
- **A doc table's "Used for" column is a claim, not evidence.** If an asset is
  staged but never drawn, label it staged-but-unused and give it a roadmap
  line item; otherwise the next session assumes the art is already applied.
- **Name the gate in the definition of done** (the same rule as naming it in a
  checkpoint), so `[x]` cannot be flipped on a visual claim nobody verified.

## Sessions and phases are not the same unit

The phase/session mapping is deliberately many-to-many and is a judgement call each time:

- **A phase may span sessions** (a big phase, or work split across a home session and later a
  short remote one on a phone).
- **A session may span phases** (two small phases in one sitting, continuing past a boundary).
- **A session may be compressed and continued** when the remaining work genuinely needs the
  precedent of what was just built or debugged.

What drives the call:

1. **Phase size** — how much code and verification the phase carries.
2. **Where he is working** — full desktop/IDE sessions can hold a long phase; short phone-based sessions
   are short, and read the repo on a phone, so the disk record has to carry everything.
3. **Context pressure** — whether the next step is derivable from disk or only from the live thread.
4. **What kind of work it is** — read-only onboarding, verification and evidence (a screenshot or
   a clip) fit a short phone-based session; visual and geometry judgement (sprite canvas
   alignment, animation tweaks, "does this feel right") waits for a desktop/IDE session where he can
   actually see it. Produce the evidence now; leave the tuning for later.

**Decision rule for continue-in-session vs start-fresh:**

- **Continue (compress if needed)** when the next work *cannot* be derived from
  `DESIGN.md` + `ROADMAP.md` + checkpoint + code: in-flight debugging, a design judgement that
  builds on what was just tried, a decision half-made. Its `## Resume point` block carries the
  exact next action, the gate still red, and any decision already made so the next session does
  not re-open it.
- **Start fresh** when it *can*: if a competent agent with only the repo would do the next step
  correctly, the context is no longer earning its tokens.
- Compressing keeps the decisions and loses fidelity — a fair trade when a phase spans sessions and
  the alternative is re-reading five files; a bad trade when the thread still contains the only copy
  of a decision, in which case write it to disk first, then compress.

**Consequences for the artifacts:**

- **Progress is recorded per phase, not per session.** Session count is not progress; the ledger is
  `ROADMAP.md` statuses plus `docs/checkpoints/`. Do not write a checkpoint per session.
- **Stopping mid-phase** is normal. Append a short `## Resume point` block to that phase's checkpoint
  file (create it early rather than at the end) so a compaction or a new session does not lose it.
  Keep it to one screen — a phone session reads it on a small screen.
- **Several phases in one session** still means a checkpoint per boundary. The boundary is where
  statuses flip and every number gets re-derived; batching three checkpoints at the end of a long
  session is how a record gets written from memory instead of from disk.

## Freezing a phase

All four rules live in the Godot skills in this collection → "Freezing a phase and opening the next"
(flip statuses, name non-goals, re-derive every number, `pre-phase-<N>` tag, version bump, push the
tag). The generic part is: **do not let a finished phase keep a partial marker** — it reads as work
outstanding and the next session reopens an answered question.

## Pairing with GSD Core

GSD Core automates exactly this loop, so run one or the other per project, never both as equals.

| Convention | GSD Core equivalent |
|---|---|
| `DESIGN.md` + `ROADMAP.md` | `PROJECT.md` + `ROADMAP.md` in `.planning/`, plus per-phase `PLAN.md` |
| `docs/checkpoints/phase-N.md` | phase summary artifacts written by `/gsd-verify-work` and the phase transition |
| fresh session + manual onboarding | `/gsd-discuss-phase` → `/gsd-plan-phase` → `/gsd-execute-phase`, each in fresh subagent context |
| freeze + version ritual | phase transition writes the summary and closes the phase |

Rules when both exist:

- **One source of truth per project.** Once GSD owns a repo, `.planning/` is authoritative and the
  `docs/` documents become reference material; do not maintain two roadmaps that can disagree.
- **Seed `.planning/` from the existing docs, don't re-invent them.** `PROJECT.md` is the
  `DESIGN.md` distilled, `ROADMAP.md` is the existing roadmap's phases as GSD phases.
- **Keep writing the owner-facing checkpoint** in `docs/checkpoints/` if he reads it there; GSD's
  own summaries are written for the next agent, not for him.
- **GSD's fresh-context boundary is finer than a phase.** It spawns a subagent per plan/wave/task,
  so the variable "when do I need a new context" decision above is automated at task granularity —
  which is exactly the judgement being offloaded. Do not also hand-split GSD phases to imitate your
  old session sizes; let the plan's waves carry it.
- The one-way migration is `/gsd-path-migrate` (Core → Path). There is no Path → Core direction, so
  a project that outgrows the habit does not have to be re-planned from scratch.

## Pitfalls

- **A scaffold is not a design.** A brand-new repo gets `README.md` (start-here table + the honest
  "no design decisions recorded yet" line) and an empty `docs/checkpoints/`, and nothing else.
  `DESIGN.md`/`ROADMAP.md` are distilled from the owner's idea discussion — inventing them so the
  repo looks complete is the "do not invent design" failure with a nicer file name.
- **Naming drift is normal, roles are not.** MIRA uses `docs/DESIGN.md`; Wildward uses root
  `DESIGN.md`; Exo Exterminator uses `IDEA.md` + `PORTING-SPEC.md`. Read the entry point's doc map before
  assuming a path, and never create a second `DESIGN.md` beside the existing one.
- **A checkpoint is not a changelog.** `git log` already holds commits; the checkpoint holds what a
  fresh session cannot derive — why, what was verified, what is still owed.
- **A green record does not mean every gate was green.** The verification line describes the
  commands that were typed in that session, not the set of commands the repo defines. Before
  resuming from a checkpoint that claims green, run the project's full gate list (`ls tools/`,
  `ls tests/`) and treat any unrun one as unknown, not passing.
- **The newest checkpoint wins, but only against prose.** Code and filesystem beat it. When a
  checkpoint quotes a number (suite count, file count, digest, version), it was true at that commit
  and only that commit.
- **A checkpoint belongs to a phase, a session is disposable.** Writing one per session produces
  noise; writing none until the phase ends loses the resume point that makes a remote session
  possible. Open the phase's checkpoint at its first commit and keep appending.
- **A status marker describes work done, not work about to start.** Writing a phase's plan, rules
  or definition of done does not make it `[~]`; those docs land with the phase still `[ ]`, and the
  marker flips only when code and its gate exist. Marking ahead makes the roadmap claim progress
  the next session cannot find on disk.
- **Do not let a long phase hide a frozen one.** If two phases ran in one session, the first one's
  status flip and version/tag ritual happen before the second phase's code lands, or the later
  work silently rides in the earlier phase's window.
- **Inserting a phase renumbers every later one — sweep the pointers in the same commit.** The
  inserted phase's row, the renumbered rows, `DESIGN.md`/`README.md` sentences citing an old
  phase number for a deferred feature, and the *previous* checkpoint's "next phase entry point"
  all go stale at once; annotate the old pointer as superseded rather than rewriting it.
- **Patch the procedural skill that carried the work when a phase teaches something reusable**
  (a gate pattern, an asset lesson) — the checkpoint records what happened for this repo; the
  skill records how to do it again elsewhere.
- **A `clarify` that times out is not a yes.** When a scope question goes unanswered, do not
  promote the recommended option into an assumed approval and start the multi-file
  implementation. Deliver the read-only report (or the smallest fully reversible step), say
  which part is waiting on his answer, and leave the tree as he left it — he may be reading on a
  phone with no time to reply, and a rewrite that has to be reverted wastes the session and
  leaves the tree disagreeing with the repo he is reasoning about.
- **A new work item added late goes at the END of the table as a new letter row (P4, P5 …), not
  inserted among the numbered phases.** Inserting renumbers every later phase and sweeps
  pointers; a letter row costs none.
- **When a prep/workstream row delivers a planned milestone, flip BOTH markers in the same pass
  and say which delivered which** (e.g. P4 ✓ and M0 “✓ done via P4”, with the old M0 plan kept
  below as the record). Changing the milestone's heading to say so breaks the roadmap's
  `<!--toc:start-->` anchor — leave the heading alone and put the done line under it.
- **A checkpoint that records two milestones is named for the work, not `phase-N.md`**
  (`movement-lab.md`), and gets a dated line under the roadmap's `## Checkpoints` list. Keep
  the runnable comprehension front (what was verified, what was not, open gaps) at the top; a
  fresh session reads it on a phone.
- **A later session that extends a shipped phase re-derives the numbers in every file that
  quotes them.** Adding one ability and nine checks turns the checkpoint's `87/87`, the roadmap
  row's "2 suites, 87 checks", README's suite line and the skill's project row into stale
  claims the same day. Grep the old count across `README.md`, `AGENTS.md`, `docs/ROADMAP.md`
  and the phase checkpoint before closing, edit them in the same pass, and verify the edit
  landed (grep the new number) — if that docs pass is blocked or deferred, the reply must name
  which files still carry the old count, not just say "docs pending". An EARLIER phase's own
  record section in the roadmap (its dated verification paragraph) is history: keep its at-close
  numbers but qualify them with the date/at-close tag and the current count ("at P4's close;
  6/6 suites, 303 checks now — see P5") instead of silently rewriting what it measured.
