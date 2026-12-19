# Platform adaptation

The pillars transfer; the shapes do not. This file says how to express the same
architecture in different execution models without breaking platform correctness.

Rule zero: **never trade platform correctness for architectural uniformity.** A design
that ignores realms, authority, replication, or the platform's data model is not elegant —
it is broken, and it will be discovered in production.

---

## Universal axis 1 — Execution realms

Before any structural decision, answer: *how many independent execution contexts does this
system have?*

| Realm model | Examples | Consequence |
|---|---|---|
| Two realms, one authoritative | Roblox server/client; authoritative game server + client | one spine and one context **per realm**; authority decides who writes |
| One process, many threads | desktop app, native game loop | shared context is fine; ownership of state across threads is not free |
| Many stateless processes | web API behind a load balancer | no in-process registry is authoritative; state lives in a store |
| Client + background workers | web app + queue workers | separate spines; message contracts between them |
| Editor + runtime | game engine tooling, IDE plugins | the editor's model is not the runtime's; do not share mutable state |

Each realm gets its own bootstrap. Sharing state across realms is a protocol design, not a
module design — put a boundary with an explicit message shape there.

## Universal axis 2 — Authority

Write down, per piece of state, **who may write it**. Then:

- the non-authoritative side *requests*, it does not set;
- validation of a request happens on the authoritative side, against data the requester
  cannot forge;
- "the same code runs on both sides" is a sharing strategy, not an authority model.

If a design has two writers and no arbiter, it will produce divergence that looks like an
intermittent bug forever.

## Universal axis 3 — Data ownership and configuration

Configuration lives where it can be authoritative and versioned, and is **passed inward**
as data. Reading configuration from a global at the point of use is how a "configurable"
system ends up with three sources of truth.

Map the resolution ladder onto the platform:

```text
instance/clip override -> runtime state -> item/variant settings -> project policy -> constant
```

The platform decides the *form* (asset attributes, JSON, ScriptableObject, resource file,
DB row, environment variable) — not the *order*.

---

## Roblox / Luau

The platform's constraints are architectural inputs, not annoyances.

### Realms and entry points

| Realm | Container | Bootstrap |
|---|---|---|
| Server | `Script` in `ServerScriptService` | one server spine; constructs server systems, starts the server clock |
| Client | `LocalScript`/`Script` in `StarterPlayerScripts` | one client spine; installs input, camera, presentation |
| Character | `StarterCharacterScripts` | *not* a second bootstrap: character behaviour belongs to a system that already owns the character lifecycle |
| Shared | `ModuleScript`s in `ReplicatedStorage` | declarations only; requiring one must be safe on both realms |

- Anything a client can read is public. Never place rules, secrets, or authoritative
  gameplay values in `ReplicatedStorage` and then trust the client to obey them.
- Shared modules must be **realm-agnostic**: guard client-only work behind an explicit
  `IsClient()` check *inside an init function*, not at module scope, and never assume
  `Players.LocalPlayer` exists on the server.
- One system may run on both realms when its authority story is clear (e.g. the same
  equipment system driving NPCs server-side and the local player client-side). Keep the
  *code* shared and the *authority* explicit; do not maintain a separate NPC copy.

### Replication

- Server owns authoritative state; the client predicts/presents and reconciles.
- Remotes are boundaries: validate payloads, rate-limit, and derive identity from the
  connection — never from a client-supplied user id.
- Fire **events**, not whole state, where possible; publish resolved state on a cadence
  when many small events would be noisier.
- A replicated object is not a shared mutable table. If both sides write it, it is a
  divergence bug with a delay.

### Modules, Rojo and the tree

- The asset tree *is* a dependency-injection container: `ReplicatedStorage.Modules.X`,
  `ServerStorage.Assets.<Category>`. Map the architecture onto it rather than inventing a
  parallel registry.
- With Rojo, the filesystem is the source of truth: a new module must exist in
  `default.project.json`'s mapped paths or it does not exist in the place. `init.lua` in a
  folder makes the folder a module — use it deliberately, not as a way to hide a file
  count.
- Do not require an instance that might be absent from the tree (unmapped, or only present
  in the place file). `WaitForChild` at the top of a module required by everything is the
  worst place to discover a missing dependency; prefer degradation where the dependency is
  optional, and a clear failure at the spine where it is not.
- `require` caching means a `ModuleScript` is a singleton per realm. Per-entity state
  belongs on instances, not on the module table — otherwise the second player inherits the
  first player's ammo.

### Lifecycle specifics

- `PlayerAdded`/`CharacterAdded`/`CharacterRemoving`/`PlayerRemoving` are the entity
  lifecycle. Resolve the character in **one** place per realm and publish it; do not have
  every feature connect and re-resolve.
- Respawn hands over a new `Humanoid` and `HumanoidRootPart`. Any listener on the old ones
  must be disconnected first, or it keeps a destroyed character alive and fights the new one.
- `Maid`/`Trove`-style cleanup is fine; a hand-written teardown that mirrors setup is also
  fine. What is not fine is neither.
- Animation tracks, tweens, sounds and `BindableEvent` connections all need owners. A track
  or a sound that outlives its actor is the most common leak in this platform.
- `task.spawn`/`task.delay`/coroutines continue after the thing that started them dies:
  validate an operation token before applying results.
- Caches keyed by instances must be weak (`setmetatable({}, {__mode = "k"})`), or destroyed
  characters are pinned forever.

### Presentation is composed, not owned

Camera field of view, view-model offsets, arms, HUD readouts: several systems have an
opinion, so use contribution + one resolver per frame. A system that writes
`Camera.FieldOfView` directly is competing with every other system that does.

### Client/server data shape

- `BindableEvent:Fire` copies tables and drops their metatables; functions and other
  non-serialisable values may not survive the trip (check the current Roblox docs for the
  exact rules). Signals carrying live objects need a pure-Lua implementation instead —
  decide per event, and document which backing a name uses.
- Instance identity survives; table identity does not. Do not compare a fired table against
  a module-level constant and expect equality.

### Testing honestly

Roblox APIs need the engine. Headless testing is possible only for pure layers
(arithmetic, arbitration, config resolution) — extract those so they can be tested without
the engine, and say plainly which parts cannot be. A test harness that reads the same
functions the game runs (not a copy) is worth more than broad mock coverage.

---

## Unity / Godot (and similar scene-graph engines)

- **Composition over deep inheritance**: engines encourage `MonoBehaviour`/`Node`
  inheritance; resist it. One component per responsibility, wired by the scene/owner.
- **Systems vs components**: a manager that owns many instances is a plain class
  (or an autoload/service) with an explicit init order; it should not be a scene node that
  also renders.
- **Lifecycle**: `Awake/OnEnable/Start/OnDestroy` (Godot: `_ready/_enter_tree/_exit_tree` in GDScript,
  `_Ready/_EnterTree/_ExitTree` in C#) is the lifecycle; do not start work in `Start` that another component's `Awake` assumes is done.
  Prefer an explicit initialisation order in one bootstrap scene.
- **Configuration**: `ScriptableObject`/`Resource` files are the config rows. One schema,
  many assets — not one prefab script per variant.
- **Prefabs are assets, not classes.** A variant is a data asset that references a prefab,
  plus numbers; a duplicated prefab with a duplicated script is anti-pattern 3.

---

## Node / web / services

- **Realms**: browser and server are different programs. Shared code is a package with no
  side effects; `process.env` reads belong in one config module at the edge, not at point
  of use.
- **Orchestration**: `main`/`server.ts` constructs services (db, cache, mailer), injects
  them, then starts listening. Handlers receive dependencies; they do not import singletons.
- **Instances**: per-request/per-session state belongs to an object with a lifetime (a
  request context), not to module-level maps. Module-level caches need eviction and an owner.
- **Composition**: middleware/hooks are capabilities; keep them orthogonal and removable,
  and never let one middleware own unrelated policy.
- **Configuration**: one schema, validated at startup, defaults in one place, per-tenant
  overrides resolved narrowest-first. Fail at boot on invalid config, not on the first
  request that happens to need it.

---

## CLI / batch / automation

- One entry point, one argument parser, one config resolver, then run the job.
- A "system" here is a step with an input contract and an output contract; ordering is
  explicit, not implicit through file order.
- Idempotence is the lifecycle story: a re-run must not double-apply. State the invariant
  and verify it by running twice.
- Do not build a plugin framework for one command.

---

## Mapping the pillars, condensed

| Pillar | Roblox | Unity/Godot | Web service | CLI |
|---|---|---|---|---|
| Orchestration | one server + one client spine | bootstrap scene / autoload | `main.ts` composition root | one entry file |
| Modularity | ModuleScript with a contract | one component/system per responsibility | one module per capability | one step per job |
| Instances | one class + data rows + system owner | class + config assets | class + per-request context | step + validated input |
| Composition | behaviour/packages | components/strategies | middleware/hooks | flags/pipeline stages |
| Configuration | item settings + policy table | ScriptableObject/Resource | env + tenant config | args + config file |
| Lifecycle | Maid/teardown, tokens, weak caches | `OnDestroy`, DI scope | request/session scope | run scope, idempotence |
| Simplicity | no manager for one caller | no framework for one component | no abstraction for one route | no plugin system for one command |

---

## Portability checklist

Before calling a design "portable", confirm:

- [ ] Every realm has exactly one bootstrap.
- [ ] Authority per piece of state is written down.
- [ ] Shared modules have no import/require-time side effects.
- [ ] Variants are data, and the data shape is documented once.
- [ ] Instances are created and destroyed by an owner that names both.
- [ ] Async work is invalidated, not merely hoped-about.
- [ ] Contested properties have one writer.
- [ ] Nothing important depends on file order, load order, or directory naming.
- [ ] The parts that cannot run on this machine are labelled as unverified.
