# GSL Software Architecture

Architecture in the GSL style is engineering rather than assembly. Every seam in the
code should be able to answer three questions:

1. **Who owns this?** — one identifiable owner for the responsibility, the state, and
   the lifetime.
2. **What does it do that nothing else does?** — a responsibility that would be
   duplicated or scattered if this thing did not exist.
3. **How does it end?** — a defined teardown, and a defined path for the things it
   created.

A codebase assembled from disconnected scripts fails all three: nothing owns anything,
several things do the same job slightly differently, and nothing is ever stopped
because nothing was ever started anywhere in particular.

This skill teaches the GSL conventions, how to recognise their absence in an
unfamiliar project, and how to move a project toward them **without** doing damage.

## Bias of this skill: audit first, change only on instruction

Default posture is **read, reason, report**. Architectural authority is not implied by
a request to look, review, improve, modernise, clean up, fix the structure of, or
"see what you think". Those are audit requests.

You may edit only when the user explicitly authorizes implementation *and* names the
scope ("refactor the weapon scripts into a system", "implement the plan you proposed").
When in doubt about scope, produce the plan and ask which phase to start — do not
start mid-codebase.

Never modify a project as a side effect of producing a document about it.

---

## 1. When to apply this skill

Apply it when the work is about **shape**, not just behaviour:

- auditing an unfamiliar project's structure, or judging whether it is healthy;
- deciding where new code goes, or whether a new manager/class/module is warranted;
- several scripts that do near-identical things for different objects;
- initialisation logic spread across features, or `require`s with side effects;
- a refactor, migration, or "make this modular" request;
- reviewing an abstraction someone (human or agent) wants to introduce;
- a feature that keeps costing more with every variation shipped.

Do not turn an ordinary bounded task into an architecture review. If the change is
already inside a well-owned module and does not add a new responsibility, follow the
existing structure and skip this skill's ceremony. Say so briefly instead of
performing an audit nobody asked for.

---

## 2. The seven pillars

Each pillar has a test. Use the test in reports instead of adjectives.

### 2.1 Centralized orchestration

A clear primary entry point — one per execution realm — creates the shared context,
constructs the systems in dependency order, initialises them once, and starts the
world. It does **orchestration only**: it names systems and their order, it does not
implement gameplay, rendering, or IO.

**Test:** can you point at one file per realm that shows the whole startup sequence?
If startup is discoverable only by reading every feature, orchestration is missing.

**Failure mode:** every feature bootstraps itself. Ten features each grab the player,
each connect to `CharacterAdded`, each create their own timer — and no one can answer
"what runs when this application starts".

A typical spine:

```text
bootstrap (server | client | worker | main)
  create the shared context / bus
  register factories and data sources
  construct systems in dependency order (with the reason stated where it matters)
  initialise every system once, through the context
  publish the public surface
  start the clock / event loop
  hand control to the world
```

Rules that keep the spine honest:

- construction order states **why** it matters where a real dependency exists
  ("ballistics reads what equipment recorded, so equipment is constructed first");
- no module performs work at `require`/`import` time — requiring a module must be safe;
- one initialisation entry per system, invoked by the spine, not by whoever loads first;
- the spine never contains the implementation of a system it constructs.

A spine that does contain one is a **finding, not a sin**. When the project's own reasoning
for keeping a subsystem in the entry point is visible in the code or a design doc, quote
it, state the cost, and propose extraction — do not declare it wrong. The report must
distinguish *an entry point that lacks a system* from *a system that lacks a file*: the
first is missing structure, the second is structure in the wrong place, and they deserve
different recommendations.

### 2.2 Meaningful modularity

A module is justified by a responsibility and a boundary, not by line count or by the
existence of a similarly named script.

**Test:** delete the module. If the code that replaces it is a copy of it, the
boundary was real. If the callers simply inline three lines that forwarded onward, the
module was cosmetic.

**Failure mode:** one module per pre-existing script. The file tree looks tidy and
nothing improved: the same code, the same coupling, more indirection, and every change
now touches two files.

Related caps: if two modules always change together, they are one module. If a single
feature requires ten files, either the feature genuinely has ten responsibilities
(name them, one sentence each) or the boundaries were drawn by text editor rather than
by design.

### 2.3 Object-oriented instance management

When many objects share behaviour and differ by data, there is **one implementation**
that manages instances — not one implementation per object.

A `WeaponSystem` owns `Weapon` instances: it creates them from configuration, stores
their state, applies the shared behaviour, routes input, and destroys them. It is not
a rename of a single weapon's script, and it is not a thin object that forwards every
call to a per-weapon implementation.

**Test:** for a new variant, what changes? Configuration and assets only — good.
A new copy of the logic — the pillar is absent.

**Failure mode:** `GunAK47`, `GunM4`, `GunPistol` as three files that differ in four
numbers and two conditions. The taxonomy is pretending to be architecture.

A system that earns its name owns:

- creation from data (and validation of that data);
- the collection, and lookup by id/owner/slot;
- per-instance state records, separate from shared behaviour;
- delegation of optional capabilities (see 2.4);
- destruction, including everything the instance created.

If an object cannot answer "who created me and who destroys me", it is a wrapper,
not an instance.

### 2.4 Composition and behaviours

Optional, orthogonal capabilities are composed onto an instance. They are not
inherited down a hierarchy, and they are not `if` branches inside one giant class.

**Test:** remove the capability from the composition. The instance must still work,
without that capability, with no other code changed.

**Failure mode:** `class AssaultRifle extends Weapon extends Item extends Instance`
five levels deep, where the base class knows the names of the subclasses.

Inheritance budget: one shared base for the surface every instance genuinely has
(and never a base that names its children), no diamond, no mixin chains. Beyond that,
use data plus small packages with an explicit small contract:

```lua
-- a package is a table of optional hooks, not a class
local package = {
  setup    = function(host) ... end,        -- once, on install
  step     = function(host, state, dt) ... end, -- per frame, if it needs one
  events   = { fired = function(host, state, shot) ... end },
  teardown = function(host, state) ... end,
}
```

The host resolves which package to install from settings, and falls back to a default
package — with a warning, not a crash — when the named one is missing.

### 2.5 Configuration-driven variation

Differences that a designer, a level, a customer or a game mode could reasonably want
different should be **data**, not a fork of the implementation.

**Test for any new rule:** *could a reasonable project want the opposite?* If yes, it
is not an `if` in a module — it is a resolved value.

**Test for any new variant:** what does adding it cost? A row of configuration and its
assets — good. A new file containing a copy — the pillar is absent.

The resolution ladder, narrowest first, is the workhorse:

```text
instance/clip override  ->  runtime state  ->  item settings  ->  global policy  ->  constant fallback
```

Every level has a neutral answer, so a call site needs no branch and no special case,
and an unset field is never a crash.

Two rules that keep configuration from becoming a second programming language:

- **Policy, not mechanism.** A policy table may say *whether* a reload can be
  interrupted; it may never say *how* a reload works. If a flag would need new
  behaviour code to mean anything, it belongs in the behaviour, sampling between paths
  that already exist.
- **One template documents the shape.** Ship a commented template/config schema that
  lists required keys, defaults, and the mark that means "no opinion". Missing content
  degrades with a warning; it does not fail loudly.

### 2.6 Lifecycle ownership

Every running thing — system, instance, connection, timer, subscription, task,
cache entry, remote handler — has an owner who created it and an owner who ends it.
Usually the same one, and it is written down in one place.

**Test:** point at the line that destroys it. If the answer is "the process exits", the
resource has no owner, and long-running sessions will leak.

Ownership checklist for any system you accept:

- who constructs it, in what order, and why that order;
- the state it owns, and who else may write it;
- what it subscribes to, and when those subscriptions are released;
- what it caches, and the key lifetime (instance-keyed caches must be weak);
- how asynchronous work is invalidated (a generation/operation token, not a hope);
- what happens on respawn, reload, hot-rebuild, reconnect, or re-entry;
- whether init/teardown is idempotent (calling it twice must not double anything).

Two habits that make lifecycle failures rare:

- **Tokens for in-flight work.** Any operation that suspends must carry an id, and
  must verify the id before applying its result. Stale coroutines/timers then become
  no-ops instead of ghosts that fight the new state.
- **One writer per property.** When several systems have an opinion about one value
  (a camera field of view, a speed, a colour), they publish *contributions* to a
  composer, and one composer resolves and writes. Systems never write the property
  themselves. This removes "whoever fired last wins" bugs permanently.

### 2.7 Simplicity

Prefer the simplest structure that expresses the responsibilities.

**Test:** would a senior engineer reading the diff say this is overcomplicated? Would
one table of data and twenty lines replace two hundred lines of framework?

Reject: frameworks that provide no benefit over a function; registries that mirror a
table you already had; managers with no state and no lifetime; generic "core" layers
created before there is a second consumer.

Simplicity is not the same as centralisation. Independent features should stay
independent. A giant universal manager that owns everything is not the opposite of
fragmentation — it is the other failure.

---

## 3. Two habits that hold the pillars up

### 3.1 Resolve, don't branch

If a call site says `if mode == "arcade" then ... else ... end`, a value is missing.
Move the decision to resolution time (2.5) and the call site reads one value.

### 3.2 Capability names, not names of things

Systems should agree on **capabilities**, never on each other's identities.

```lua
-- bad: the action knows the activity
if activity.name == "stim" then return false end

-- good: the activity declares what it suppresses; the action asks about itself
locks.add("aim", { "reload", "sprint" })   -- the activity
if locks.isLocked("aim") then return false end -- the action
```

The payoff is combinatorial: a new activity is data, not an edit in every file it
touches. The same discipline applies to modifiers/effects: gameplay asks for a value
(`speed_scale`), never for the name of a perk that supplies it.

---

## 4. Operating modes and the authorization gate

### Mode A — Audit (default, read-only)

Deliver findings: the real patterns (not the intended ones), ownership and lifecycle
defects, fragmentation and duplication, and a target architecture with a migration
plan. No edits. Report format in §7. Full procedure:
`references/audit-workflow.md`.

### Mode B — Design review (read-only)

For a proposed feature or abstraction: name the responsibility, apply the boundary
framework (§5), state the simplest option that works, and either endorse it or replace
it. No edits. Say plainly when the proposal should not exist.

### Mode C — Migrate / implement (only on explicit instruction)

Only after the user authorizes a named scope. Then: phased, behaviour-preserving,
verified per phase. Procedure: `references/migration-workflow.md`.

Phrases that do **not** authorize Mode C: "look at this", "what do you think", "this
feels messy", "can you make it more modular" without a named target. In those cases do
Mode A/B and end with a proposed first phase.

---

## 5. Boundary framework: does this deserve to exist?

Run this before writing a new system, manager, class, wrapper, registry, module, base
class, or "core" layer. Also run it on abstractions that already exist and smell wrong.

### Step 1 — Name the responsibility

One sentence, without "and". If you need "and", it is either two things or an
orchestrator. Orchestrators may coordinate many things but must not implement any of
them.

### Step 2 — Interrogate it

Ask all of these, and write the answers down. "It feels cleaner" is not an answer.

1. What responsibility does this own?
2. Does it provide meaningful functionality?
3. Is that responsibility already owned elsewhere?
4. Does it reduce duplication or complexity — measurably, at ≥2 real call sites?
5. Does it improve encapsulation (callers stop reaching into internals)?
6. Does it establish a useful lifecycle boundary (something to create/destroy)?
7. Would the architecture be simpler without it?

### Step 3 — Apply the disproving tests

- **Forwarding test.** If every public method is `return other:sameMethod(...)`, it is
  a wrapper. Dissolve it, or give it real ownership (state, arbitration, lifetime).
  Forward *some* calls is normal for a facade; forwarding *all* of them is the tell.
- **Deletion test.** Delete it in your head. What breaks? If only the call sites, and
  the body would be inlined as three lines, delete it.
- **Death proof (files).** For an abstraction, deleting it in your head is enough. For a
  file, prove it mechanically: reference search *including name-based lookup*, whether the
  build maps its parent directory into the runtime tree, and whether a retired sibling
  exists nearby. A file with no static reference can still be reachable by name.
- **Duplication test.** Two copies that will always be edited together is one copy.
  Two copies that will genuinely diverge is two responsibilities. Decide which, and do
  not abstract on the first duplicate.
- **Change-locality test.** When this behaviour changes, how many files must change?
  One is good. Four is a boundary drawn in the wrong place.
- **File-count test.** A feature is allowed to be many files only if each file has a
  distinct responsibility you can name. Otherwise merge.
- **Registry test.** Does the registry answer a question the collection cannot? If it
  duplicates a table that already exists, remove it.
- **Lifecycle test.** Who destroys it? If nobody, it is unfinished.

### Step 4 — Choose the smallest sufficient outcome

| Outcome | Use when |
|---|---|
| Do nothing / inline | single use, small, one call site |
| Add a data row / config entry | same behaviour, different values |
| Add a behaviour/package | optional capability, orthogonal, removable |
| Extract a module | real logic at ≥2 call sites, stable contract, not forwarding |
| Managed instance class | many instances share logic, each has state and a lifetime |
| System (owner) | something must create, arbitrate and destroy instances |
| Bus / registry | ≥3 producers and ≥3 consumers, or a realm/process boundary |
| Base class | the surface is genuinely shared and the base never names its children |

### Step 5 — Write the contract

Before implementing, state: public functions; state it owns; what it reads and who owns
that; what it creates and destroys; the config keys it reads; what it does when data is
missing (degrade with a warning, or refuse — decide deliberately).

If you cannot write the contract in a few lines, the boundary is not ready.

### Step 6 — Counter-bias check

The framework is not an argument for centralising more. Centralisation is a cost paid
for coordination. If two features never interact, they should not share a manager. "One
place for everything" produces the universal manager that this skill exists to prevent.

---

## 6. Anti-patterns to detect

Detailed signatures, proof methods and rewrites: `references/anti-patterns.md`.

| Anti-pattern | First observable symptom |
|---|---|
| Wrapper system without ownership | every method forwards; state lives elsewhere |
| One module per existing script | same logic, twice the files, no new boundary |
| Duplicated implementations for similar instances | three near-identical files differing in constants |
| Independent feature initialisation everywhere | many `CharacterAdded`/`onReady`/top-level connects |
| Excessive file fragmentation | files that only call one other file |
| Giant universal manager | one class with unrelated responsibilities and every dependency |
| Unnecessary inheritance | deep chains; base class knows child names |
| Redundant registry | two indexes of the same objects, hand-synchronised |
| Hidden initialisation side effects | requiring a module starts work |
| Unclear lifecycle ownership | nothing disconnects, nothing is destroyed |
| Configuration duplicated across implementations | the same defaults copy-pasted per variant |
| Abstraction without demonstrated value | "flexibility" with one implementation and no caller |

Detection order that finds real damage fastest: **duplication → ownership →
initialisation → lifecycle**, then fragmentation and naming.

---

## 7. Output contracts

### Audit report

```text
1. What this codebase actually is        (realm(s), entry points, systems observed)
2. Architectural patterns found          (named conventions, deliberate vs incidental)
3. Ownership map                         (responsibility | owner | created by | destroyed by)
4. Findings                              (each: evidence path:line, why it hurts, severity)
5. Target architecture                   (systems, their contracts, why each exists)
6. What to keep                          (things that are right; do not "improve" them)
7. Justified exceptions                  (deliberate but costly: the author's argument + the cost)
8. Migration plan                        (phases, each with a verification and a rollback)
9. Open questions                        (only real blockers)
```

Every finding carries evidence. Mark each claim `OBSERVED` (read in the source, cite the
path) or `INFERRED` (deduced, state the inference). Never present an inference as an
observation, and never report a test result you did not run.

### Design proposal

```text
Problem in one paragraph -> responsibility being introduced -> options considered
-> chosen shape + contract -> what it replaces -> lifecycle -> config surface
-> what it deliberately does not do -> verification
```

### Migration plan

Per phase: goal, files touched, mechanical steps, what must not change, verification
command, rollback, exit criteria. One axis of change per phase.

---

## 8. Platform adaptation

The pillars are platform-independent; their expression is not. Never sacrifice platform
correctness for architectural uniformity: a design that ignores execution realms,
authority, or data ownership is not elegant, it is broken.

- **Execution realms.** Identify them first (server/client, main thread/worker,
  process/thread, build/runtime). One bootstrap and one context **per realm**; sharing a
  context across realms is a distributed-system problem, not a module problem.
- **Authority.** Decide who is allowed to write each piece of state, and make the other
  side request it. "Both sides run the same code" is not an authority model.
- **Data ownership.** Client/server, editor/runtime, or API/UI — configuration lives
  where it can be authoritative and is passed inward as data, not read from a global.
- **Platform-provided containers.** Do not fight the environment's module system,
  asset hierarchy, or dependency injection. Map the architecture onto its containers.

Platform-specific guidance (Roblox/Luau with client–server, replication,
ModuleScripts/LocalScripts/Scripts, Rojo, server authority and asset hierarchies;
plus Unity/Godot, Node/web, CLI/batch, and embedded mappings):
`references/platform-adaptation.md`.

---

## 9. Worked examples

Generic, deliberately not copied from any shipped project: dissolving a wrapper,
consolidating three per-object scripts into a system, retrofitting an orchestration
spine, composing a contested per-frame property, converting a duplicated variant into a
config row, and giving an object an owned lifetime. See `references/examples.md`.

---

## 10. Non-negotiables

- **Distinguish audit from implementation**, in every message. State which mode you are
  in when it is not obvious.
- **Never refactor beyond the authorized scope**, and never "while I was in there".
- **No cosmetic modularisation.** Splitting files, renaming, adding folders — none of it
  is architecture. If the change is only organisational, say what problem it solves.
- **No speculative abstraction.** "We might need it later" is not a justification; the
  second real consumer is.
- **Report what you could not check.** Unrun tests, inaccessible files, unverified
  behaviour: say so, do not paper over it.
- **Respect what is already right.** Do not rewrite a coherent module because you would
  have named it differently. Propose; do not churn.
- **Keep behaviour.** Architecture work that changes behaviour is a rewrite in disguise
  and needs a different plan, with different verification.

---

## 11. Provenance

The conventions in this skill are generalised from practice across the author's GSL
projects — most directly AGE/GEngine (engine-side modularisation, regions, channels) and
APGS (equipment as data-driven instances, behaviour composition, capability locks,
policy-vs-mechanism configuration, layered motion resolution). What is documented here
is the engineering philosophy those projects share: no private implementation details,
no proprietary source. Examples are generic on purpose so they transfer to any language
or platform.
