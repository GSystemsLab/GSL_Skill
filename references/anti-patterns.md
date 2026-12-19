# Anti-patterns: detection, proof, and the fix

Each entry: what it looks like, how to prove it is there, why it costs, and the shape of
the fix. Code is generic pseudocode.

---

## 1. Wrapper system without meaningful ownership

**Looks like:** `WeaponManager`, `AudioService`, `netProxy` whose methods are all one
line: `return other:thing(...)`.

**Proof:** count public methods; count those that do anything other than forward. If
every method forwards, and no state or lifetime lives here, it is a rename.

**Cost:** every change now has three names to trace, and nothing is more encapsulated —
callers still need the wrapped object's semantics.

**Fix:** delete it and use the wrapped object, **or** give it real ownership: state
(which object is active), arbitration (two callers want different values), or lifetime
(it creates and destroys the wrapped objects). A facade over *some* calls plus real
ownership is legitimate; a pure forwarder is not.

```lua
-- before: no ownership, no state, no lifetime
function Manager:fire() return self.gun:fire() end
function Manager:reload() return self.gun:reload() end

-- after: owns the collection and the arbitration that used to be everywhere
function Arsenal:create(config)
  local weapon = Weapon.new(config, self.context)
  self.byOwner[config.owner] = weapon
  return weapon
end
function Arsenal:destroy(owner) ... end
```

---

## 2. One module per existing script (cosmetic modularisation)

**Looks like:** a refactor where `GunScript.lua` becomes `Gun/init.lua`, `Gun/Fire.lua`,
`Gun/Aim.lua`, `Gun/Config.lua`, with the same code, same coupling, same globals.

**Proof:** the new files have no independent callers, no independent tests, and no
responsibility you can name in one sentence. `Gun/Fire.lua` is required only by
`Gun/init.lua` and is 30 lines.

**Cost:** the diff is large, the risk is real, and the architecture is unchanged. Review
cost is paid twice — once now, once when the coupling surfaces later.

**Fix:** do not split for the look of it. Either extract a boundary with a contract and
a second consumer, or improve the existing module (name its config, give it a lifecycle,
separate shared logic from per-instance state). File count is not modularity.

---

## 3. Duplicated implementation for similar instances

**Looks like:** `RifleA.lua`, `RifleB.lua`, `Pistol.lua` — 90% identical, differing in
constants, two conditions and asset names. Bug fixes land in one of them.

**Proof:** normalise numbers and identifiers, then diff. Measure how much is shared
versus different. Grep for a distinctive line across siblings.

**Cost:** every variant is a fork of the behaviour. N variants means N places a fix can
be forgotten, and N chances for the game to feel inconsistent.

**Fix:** one managed class + configuration rows. The class owns creation, shared
behaviour, state and teardown; each variant is a data file validated against a template.

```lua
-- after: a variant is data, not a module
local rifle = { name = "RifleA", damage = 24, rpm = 780, spread = 1.4, model = "rifle_a" }
```

Only keep a separate implementation when the behaviour genuinely differs — and then it
is a *behaviour*, composed onto the instance, not a copy of the instance.

---

## 4. Independent feature initialisation everywhere

**Looks like:** every feature connects to the same lifecycle events itself:
`player:CharacterAdded` handled in five modules, each with its own wait, its own guard,
its own cleanup.

**Proof:** grep for the lifecycle event; count independent handlers. Check whether they
each resolve the same references (character, humanoid, root) separately.

**Cost:** no defined order, duplicated waits/failures, and state that disagrees between
features after a respawn. Nobody can answer "what happens when this starts".

**Fix:** one orchestration spine; one place that resolves the entity on lifecycle events
and publishes it on the shared context; features read the published reference and
subscribe to change, instead of re-deriving it.

---

## 5. Excessive file fragmentation

**Looks like:** a feature expressed as 12 files, half of which are 15-line accessors;
`Helpers/`, `Utils/`, `Core/`, `Shared/` folders with three unrelated functions each.

**Proof:** for each file, name its responsibility without referencing another file's
name. Count files that only call one other file. Count "util" modules with no shared
theme.

**Cost:** navigation cost, import noise, and boundaries that hide real coupling behind
directory structure.

**Fix:** merge orchestrated fragments; keep splits only along named responsibilities.
Rename "helpers" by what they actually do (`Coroutine`, `Table`, `Ray`, `Time`).

---

## 6. Giant universal manager

**Looks like:** `GameManager`/`Core` that owns input, camera, weapons, audio, saving,
effects and time. 2,000+ lines. Everything requires it.

**Proof:** list its responsibilities; if they do not belong to one noun, it is several
systems fused. Check who writes each piece of state it holds — often everyone.

**Cost:** untestable, un-parallelisable, and every feature edit risks every other
feature. This is fragmentation's twin: the same absence of boundaries, centralised.

**Fix:** split along *ownership of state and lifetime*, not along line count. Introduce a
context that holds systems, not a system that holds everything. Keep only genuine
cross-cutting arbitration in the orchestrator.

---

## 7. Unnecessary inheritance

**Looks like:** `BaseEntity -> Actor -> Character -> Player -> PlayerWithInventory`;
bases that reference subclass names; overrides that only call `super`.

**Proof:** draw the chain; for each level, ask what it adds that is not already in the
level below. Look for `super` calls that add nothing, and for base methods with
`if self.type == "..."` branches.

**Cost:** every shared change touches a class used by everything; per-instance variation
becomes a type switch; the hierarchy ossifies as the game grows in the wrong direction.

**Fix:** one shallow base for the genuinely shared surface (never naming children) plus
composed capabilities. Variation by configuration. Cap inheritance at one or two levels.

---

## 8. Redundant registries

**Looks like:** a list of objects plus a lookup table plus an id map, hand-synchronised
in three places; or a service registry that mirrors the module tree.

**Proof:** find where each is inserted/removed; if there are more than one write path per
registry, they will disagree.

**Cost:** silent desync — objects in the collection but not the index, stale entries pinning
memory, and "works until it reloads".

**Fix:** one collection, one index derived from it, one mutation path (create/destroy)
that maintains both. If the registry answers no question the collection cannot, delete it.

---

## 9. Hidden initialisation side effects

**Looks like:** requiring/importing a module connects listeners, spawns loops, creates
instances or reads files; or a constructor that starts gameplay.

**Proof:** read module top level. Anything other than declarations is a side effect.
Check whether tests require the module without an engine.

**Cost:** import order becomes behaviour; impossible to test or to instantiate twice; the
orchestrator's stated order lies.

**Fix:** constructors construct; an explicit `init()`/`start()` does the side-effectful
work, called by the spine. Data modules export data. Requiring anything is safe.

---

## 10. Unclear lifecycle ownership

**Looks like:** subscriptions never released; timers that outlive the object; instance
caches that are strong-keyed; two systems both writing one property; teardown that
clears half the state.

**Proof:** for each resource the module creates, find the line that ends it. For each
suspended operation, check whether it validates it is still relevant. Reproduce by
respawning/reloading twice.

**Cost:** leaks, ghost animations, effects firing for dead entities, and bugs that only
appear after ten minutes or two respawns.

**Fix:** the owner creates and destroys; a teardown path that is the exact inverse of
setup; operation tokens for in-flight work; weak keys for instance caches; one writer per
property via a composer.

---

## 11. Configuration duplicated across implementations

**Looks like:** the same defaults copy-pasted into each variant; two config tables that
must be kept equal by hand; magic numbers at call sites because "it's just this one".

**Proof:** grep a default value; count definitions. Compare variants field by field.

**Cost:** tuning one variant silently diverges the game; the "same" feature behaves
differently in two places and nobody knows why.

**Fix:** one template with documented defaults; variants override only what differs;
one resolution ladder (instance → state → item → policy → constant) so unset fields
resolve instead of being absent.

---

## 12. Abstraction introduced without demonstrated value

**Looks like:** an interface with one implementation; a plugin system with one plugin; a
"flexibility" layer introduced for a future that has not arrived; a generic solver for
one concrete case.

**Proof:** count implementations and call sites. Ask what would break if it were a
function or a data row. Ask what the second consumer would need that the first does not.

**Cost:** indirection without payload; every future reader pays for it, and the eventual
real requirement rarely matches the guess.

**Fix:** inline it. Reintroduce it when the second real consumer arrives, and let that
consumer shape the contract — that is when the boundary becomes informed rather than
invented.

---

## Detection order that finds real damage fastest

1. **Duplication** — costs the most, cheapest to prove, uncontroversial to fix.
2. **Ownership** — who writes what; contention and missing owners.
3. **Initialisation** — where work starts; duplicated lifecycle handling.
4. **Lifecycle** — what is never stopped.
5. **Fragmentation / giant managers** — shape and navigation.
6. **Naming and folders** — last, and only when it actively misleads.

A refactor that fixes 1–4 changes the codebase. A refactor that fixes 6 changes the
screenshot.
