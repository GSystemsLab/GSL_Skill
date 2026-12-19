# Migration workflow

Only after explicit authorization, and only for a named scope. One axis of change per
phase, behaviour preserved, verification at every step. A migration that cannot be
stopped halfway without leaving the project broken is not a plan.

---

## Before phase 1 — baseline

Do these first, in this order, and record the results:

1. **Read the target files completely.** Not the headers, not a sample. Architectural
   decisions made from filenames are the reason refactors fail.
2. **Establish a baseline.** Whatever the project already uses: typecheck, build, test
   suite, a smoke scene, a recorded log of construction order. If there is no check, say
   so and define the cheapest observable behaviour you will preserve (a scenario a human
   can run, or a small harness).
3. **Write the target contract** for each new boundary: public functions, state owned,
   who creates it, who destroys it, config keys read, missing-data behaviour.
4. **List the behaviour that must not change**, explicitly. Feel, timing, network
   traffic, save format, public API, execution authority. These are the invariants every
   phase is checked against.
5. **Name the risks**: authority/replication, serialized data, save compatibility,
   public API, performance-critical paths, anything an agent cannot run locally.

If the baseline cannot run at all, the migration is a rewrite and needs a different
conversation. Say that.

---

## Phase 1 — Seams (no behaviour change)

**Goal:** make the code reachable from a spine without moving anything.

- add the context/bus and have existing modules accept it;
- add constructors/init where work currently happens at import time;
- register systems in dependency order in the entry point;
- leave every implementation body untouched.

**Verification:** the project behaves identically; the entry point now shows the whole
startup; no module does work at import.

**Rollback:** delete the spine and the constructors. Nothing else moved.

**Exit criteria:** every system is constructed and initialised from one place, and its
old call sites still work.

---

## Phase 2 — One instance, fully owned

**Goal:** prove the target architecture on the smallest real case — one variant of one
thing — before touching the rest.

- extract shared behaviour into one implementation with the contract written in the baseline step;
- move that variant's differences into a configuration row;
- give it an owner that creates and destroys it;
- keep the old path alive for every other variant.

**Verification:** run both paths if possible; compare observable behaviour (same outputs,
same order, same feel); check teardown twice (no double cleanup, no leak).

**Exit criteria:** the new instance is indistinguishable in behaviour, and its config row
is the only variant-specific code.

This phase is where a bad design is cheapest to discover. Do not skip it, and do not
proceed while it is still "almost working".

---

## Phase 3 — Migrate the remaining instances

**Goal:** convert the siblings one at a time, deleting each old implementation as its
replacement is verified.

For each variant: move its differences into data, confirm it against the invariants,
then delete the old file in the same commit. Never leave two live paths for a variant
"for safety" — that is how a codebase ends up with both forever.

**Verification after each variant:** the baseline check still passes; the variant is
exercised (spawned, used, destroyed); no warnings about missing data.

**Stop rule:** if a variant genuinely needs behaviour the shared implementation cannot
express, do not bolt a branch onto the shared class. Either it is a configurable
difference (data), or it is an optional capability (behaviour/package). If it is neither,
that variant has a different responsibility — keep it separate and say why in the report.

---

## Phase 4 — Ownership and lifecycle

**Goal:** the things the audit found unowned become owned.

- one place resolves entities on lifecycle events and publishes them;
- features stop re-deriving references; they read and subscribe;
- every subscription/timer/task/cache gains a release path that is the inverse of setup;
- in-flight async work gains an operation token;
- contested properties move to contribution + single-writer composition.

**Verification:** the awkward paths — respawn/reload/reconnect/re-entry, two cycles in a
row, an interrupt mid-operation. Watch for double playback, ghost effects, stale
listeners. This is where regressions actually appear, so test these paths first, not last.

---

## Phase 5 — Remove the scaffolding and record the shape

- delete dead code that the migration orphaned (only what the migration orphaned);
- delete compatibility shims whose callers are gone;
- update the template/schema documentation for the new data shape;
- if the project has a conventions document, record the new boundary there;
- optionally add a cheap **shape check**: a script asserting layer dependencies, forbidden
  imports, or a line budget. A behavioural test cannot catch a resolver that learned a
  special case; a text check can. Keep it blunt and strict, or it will be softened into
  uselessness.

**Exit criteria:** a reader can answer "who owns this, what does it do, how does it end"
from the code and one document — without reading the migration history.

---

## Rules that keep migrations from becoming rewrites

- **Behaviour preservation is the contract.** If behaviour must change, split it into a
  separate change with its own verification, before or after — never inside the structural
  phase.
- **Small commits, one intent each.** "Move" and "fix" in the same commit is unreviewable
  and unbisectable.
- **Delete as you go.** A migration that only adds is a migration that added a second
  architecture.
- **No parallel universes.** Two live implementations of the same thing, kept "just in
  case", will both survive. Retire old paths with the phase that replaces them.
- **Do not migrate two axes at once** (e.g. structure *and* language, or structure *and*
  networking). Each axis doubles the failure space.
- **Ask before crossing an authority boundary** (server/client, save format, public API).
  Those changes are not refactors, and they need the owner's explicit consent.
- **If a phase stalls, report it.** Do not "finish" a migration by weakening a check,
  skipping a variant, or leaving a TODO in place of the ownership work. A partial,
  honestly-labelled migration is fine; a claimed-complete one that is not is the failure.

---

## Reporting progress

For each phase, write:

```text
Phase N — <name>
Goal:        what this phase makes true
Changed:     files/areas, and why each
Unchanged:   the invariants
Verified:    the command/scenario actually run, and its result
Not verified: anything you could not run (say why)
Next:        the following phase, and its risk
```

If a verification could not run, it is not a pass. Say "not verified" plainly; the owner
can decide whether to proceed.
