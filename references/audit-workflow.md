# Audit workflow

Read-only. The output is a report, not a diff.

The goal is to describe a codebase as it is, then say what it should be — with enough
evidence that the owner can disagree with you on facts rather than on taste.

---

## Step 0 — Establish scope and mode

Confirm what you are allowed to read and which project(s) are in scope. State the mode
("audit only, no changes"). If the codebase spans repositories or an engine plus content
(assets, data files, scenes), say which parts you actually read and which you inferred.

If access is partial, the audit is still useful: label coverage explicitly.

## Step 0b — Run the project's own checks before forming an opinion

Find out what the project already verifies, and run it:

- typecheck / compile / lint commands;
- the test suite;
- any architecture or shape gate — a script asserting dependencies, layer purity or line
  budgets. These exist more often than people expect, and they encode the owner's own
  architectural intent, which outranks yours;
- the documented build/boot command.

Record the **real exit status**, and never through a pipeline that hides it: `cmd | tail`
reports `tail`'s status, not `cmd`'s. Use `set -o pipefail`, or capture the status
separately.

This is not ceremony. A failing shape gate is often the single most valuable fact in the
audit: it tells you the project has an architectural contract, that the contract is
currently broken, and exactly where. It also changes the report's tone — you are
confirming a problem the owner already tracks, not discovering one.

If a check cannot run (missing toolchain, no engine, proprietary SDK), say so in the
report; that is a coverage limit, not a pass.

## Step 1 — Find the entry points

Search for bootstraps before anything else, because they define the realms and the
startup order.

```bash
# generic
rg -n "function main|def main|^int main|if __name__|bootstrap|createRoot|\.mount\(" -g '!node_modules'
# Lua / Roblox
rg -n "^\s*require\(|GetService\(" --glob '*.server.lua' --glob '*.client.lua' --glob 'Script'
# Node / TS
rg -n "new .*Service\(|createApp\(|listen\(" -g '*.ts' -g '!*.test.ts'
# Python
rg -n "FastAPI\(|Flask\(|argparse|asyncio.run|__main__"
# Unity / Godot
rg -n "void Awake|void Start|_ready\(|_enter_tree\(|_Ready\(|_EnterTree\(|SceneManager.LoadScene"
```

For each entry point record: realm (server/client/worker/CLI), what it constructs, in
what order, and what it starts (loops, listeners, clocks). Note whether construction is
separated from initialisation or mixed.

**Signals of a missing spine**

- no file shows the startup sequence; you must read five features to reconstruct it;
- work happens at import/require time (module-level `Connect`, `spawn`, file IO);
- several features each react to the same lifecycle event independently;
- startup order is implied by directory order, load order, or luck.

## Step 2 — Find the shared context

Look for the thing every system is handed: a context, container, registry, service
locator, or a pile of globals.

```bash
rg -n "Context|Registry|Container|Services|globals|_G\b|Injection" -g '!node_modules'
rg -n "^local [A-Z][A-Za-z]+ = require" src/  # what everything depends on
```

Record what the context exposes: system handles, factories, events, published state,
locks/capabilities, configuration. Note whether that surface is small and intentional or
a dumping ground.

Then find **global mutable state**: module-level tables written by several systems,
singletons holding per-entity data, environment/global variables. Each is an ownership
hole; list who writes it.

## Step 3 — Build the ownership map

This is the core artefact of the audit. One row per responsibility.

```text
responsibility | owner (file) | created by | destroyed by | state written | config read | depends on
```

Fill it from the code, not from names. A responsibility with no owner, or two owners, is
a finding. So is a responsibility whose owner is a file named after the feature but
which actually just forwards to a different one.

Practical method: for each entry in the context/system list, read its constructor and
its public functions, and write what it *actually* mutates. Where two systems mutate the
same thing, mark it — that is the contention list.

## Step 4 — Trace instance management

For each "many of the same thing" concept (weapons, enemies, panels, jobs, sessions,
connections):

1. What creates one? From what data?
2. Where does its per-instance state live? A field on an object, a keyed table, or a
   closure per instance?
3. Is the shared logic one implementation or one per variant? Diff the siblings to find
   out — do not trust file names.
4. What destroys it, and does destruction cover everything it created?
5. Is there a cache keyed by the instance? Is it weak?

Duplicated siblings are usually the most expensive finding in a game/engine codebase,
because every bug fixed in one is a bug left in the others.

## Step 5 — Audit lifecycle

Search every way work can be started. Each needs a stop.

```bash
rg -n "\.Connect\(|addEventListener|subscribe\(|setInterval|setTimeout|task\.spawn|coroutine|Thread|StartCoroutine|Invoke\(|on\(" -g '!node_modules' | wc -l
rg -n "Disconnect|Dispose|Destroy|teardown|cleanup|unsubscribe|cancel|Stop\(" -g '!node_modules'
```

Then check the awkward paths, which is where ownership fails first:

- respawn / reload / re-entry / reconnect — is init idempotent?
- does an in-flight async operation verify it is still wanted before applying results?
- are instance-keyed caches weak, or do they pin destroyed objects forever?
- do subscriptions survive the object that made them?
- is there anything that cannot be turned off once started?

Also check for **multiple writers to one property** (camera, speed, visibility, colour,
input mode, time scale). More than one writer is a guaranteed order-dependent bug; the
fix is contribution composition with a single resolver, not a bigger lock.

## Step 6 — Audit the configuration surface

```bash
rg -n "^\s*[A-Za-z_]+\s*=\s*-?[0-9]" --glob '*.lua' --glob '*.ts' --glob '*.json' | head -100
rg -n "TODO|FIXME|HACK|magic" -g '!node_modules'
```

Questions:

- Where do tunable numbers live? One place, or scattered at call sites?
- Do two variants duplicate the same defaults instead of overriding a shared value?
- Do policy flags exist that would require new code to mean anything (policy pretending
  to be mechanism)?
- Is there a documented template/schema for a new variant, or is the newest file the
  de-facto documentation?
- What happens on missing/invalid config: degrade with a warning, or crash?

### Data ownership: where do variant definitions live?

Code ownership can be clean while data ownership is not, and the data layer is where
"configuration-driven" systems quietly fail. Ask:

- Is there exactly **one** authoritative tree for item/variant definitions, or several?
  Search for the same item name appearing under more than one root.
- Do the trees have different readers — a loader that clones templates from one, a factory
  that resolves assets from another? Two readers with no written precedence is an
  ownership gap, not a layout preference.
- Is a new variant a row in the existing tree, or does it need a new tree, file or class?
- Is there a schema/template a row must satisfy, and is it **enforced** (validation,
  defaults) or merely documented?
- Do rows duplicate defaults instead of overriding them? Count how many files restate the
  same key: if one new required key means editing N files, defaults are missing.
- Are asset/template folders and their runtime definitions kept in sync by hand?

Report split or duplicated data trees at the same severity as duplicated code: the drift
is the same class of bug, and it is harder to see.

## Step 7 — Map duplication and coupling

```bash
# near-identical siblings: hashes of normalised source are a fast first pass
find src -name '*.lua' -exec sh -c 'sed "s/[0-9]\+/N/g" "$1" | md5sum | cut -c1-8 | tr -d "\n"; echo " $1"' _ {} \; | sort | uniq -c -w8 | sort -rn | head
# who requires whom
rg -n "require\(" src/ | sed 's/:.*require(/: /' | head -200
```

Read the couples you find. Two modules that always change together are one module; a
module required by everything is either a context (fine, if it is small and passive) or
a god object (not fine).

## Step 8 — Gather runtime evidence when you can

Structure is provable from source. Order is not. If the project can run, prefer
observed startup/teardown over inferred: logs of construction order, a smoke run, an
existing test suite. If it cannot run (no engine, missing assets, proprietary SDK), say
that the runtime order is inferred and from what.

## Step 9 — Write the report

Use the template in `SKILL.md` §7. Add:

- **Severity** (blocker / high / medium / low) with a one-line reason that references
  consequence, not style.
- **Effort** (small / medium / large) and **risk** (does the change touch authority,
  replication, save data, or public API?).
- **What to keep.** Naming the parts that are already coherent protects them from the
  next refactor, including from you.

End with the migration plan (`references/migration-workflow.md`), ordered so the first
phase is small, reversible, and produces visible value.

---

## Judgement calls the audit must make explicitly

**Deliberate convention vs incidental accident.** A repeated `if not self.humanoid then
return end` may be a defensive convention, or leftovers. Evidence: is it applied
consistently, is it commented, does the same file handle the missing case elsewhere? Do
not recommend removing a guard because it looks redundant; ask what it was bought for.

**Absence as a decision.** A missing behaviour (no cancellation, no queue, no retry) is
sometimes a commitment, not an oversight. Say "this is absent and here is what that
implies", then let the owner decide.

**Proving death (files, not abstractions).** The deletion test in `SKILL.md` §5 works on
abstractions; for files it needs evidence, because a file can be reachable without a
static reference:

- search for the name as a *string*, not only as a `require`/`import` — folder-name
  lookup, config keys, `FindFirstChild(name)`, dynamic imports;
- check whether the build maps the file's **parent directory** into the runtime tree: an
  untracked file in a mapped folder ships even though version control does not know it;
- check for a retired sibling with a suggestive name ("copy", "old", "backup", "v2") —
  evidence of intent, not of use;
- confirm with the owner before deleting anything whose name is data-selectable.

Say "no static references found; dynamically loadable by name" when that is the truth.
"Dead" is a claim, and a wrong one deletes someone's work.

**Consistency with the project's own style.** If the project consistently uses one
pattern, do not propose a second one for elegance. Architecture that fights its own
codebase loses.
