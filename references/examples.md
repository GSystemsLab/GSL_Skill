# Worked examples (generic)

Seven scenarios that cover most of what this skill is used for. Code is illustrative
pseudocode; adapt names and idioms to the target project.

---

## 1. Three near-identical scripts become a system

**Before**

```text
Weapons/RifleA.lua      -- input, animation, ammo, firing, 300 lines
Weapons/RifleB.lua      -- the same, different numbers
Weapons/PistolC.lua     -- the same, plus a "quick draw" branch
Weapons/Config.lua      -- unused
```

Each file resolves the character itself, connects to input itself, holds its own ammo
table, and duplicates the firing logic. A fix to reload ordering must be made three times.

**Step 1 — name the responsibilities** (from the diff, not the file names):
variant configuration, per-instance state (ammo, mode, equipped), shared behaviour
(fire/reload/equip), input routing, lifecycle (equip/unequip/destroy).

**Step 2 — decide the outcome**: shared behaviour with per-instance state and variation
by data → managed instance class + one owner.

**After**

```text
Weapons/System.lua        -- owns instances: create/equip/destroy, routes input
Weapons/Weapon.lua        -- shared behaviour over (config, state)
Weapons/Behaviours/*.lua  -- optional capabilities: burst, quickdraw, scoped
Weapons/Data/RifleA.lua   -- a row: numbers, asset ids, behaviour names
Weapons/Data/PistolC.lua
Weapons/_TEMPLATE.lua     -- documented shape of a row, with defaults
```

```lua
-- System owns the collection and the lifetime
function System:equip(owner, id)
  local config = self.data[id]
  if not config then warn(("unknown weapon '%s'"):format(id)) return nil end
  local weapon = self.byOwner[owner] or Weapon.new(config, self.context)
  weapon:equip()
  self:setActive(owner, weapon)
  return weapon
end

-- Weapon holds behaviour and state, no per-variant copies
function Weapon:fire()
  if not self:can("fire") then return false end
  self.ammo = self.ammo - 1
  self.context.events.ShotFired:Fire(self, self:spread())
  return true
end
```

Adding a fourth weapon is now a data file. Adding *quick draw* is a behaviour installed
by name in the data file — the class does not know it exists until it is installed.

---

## 2. Retrofitting an orchestration spine

**Before:** every feature bootstraps itself.

```lua
-- Hud.lua
local player = Players.LocalPlayer
player.CharacterAdded:Connect(function(c) self.character = c end)

-- Camera.lua
Players.LocalPlayer.CharacterAdded:Connect(...)

-- Stamina.lua
game:GetService("RunService").RenderStepped:Connect(...)
```

Nobody knows the startup order; respawn leaves stale references; the HUD sometimes binds
to the previous character.

**Phase 1 — add a spine that only constructs** (no behaviour change yet). It creates a
context, constructs each existing module unchanged, and calls their `init()`:

```lua
-- main.client
local Context = require(script.Context)
-- construction order is explicit: an array, not a dictionary, so it is deterministic
local order = {
  { "Camera",  require(script.Camera)  },
  { "Hud",     require(script.Hud)     },
  { "Stamina", require(script.Stamina) },
}
for _, entry in ipairs(order) do
  Context.Handlers[entry[1]] = entry[2].new(Context)
end

for _, entry in ipairs(order) do Context.Handlers[entry[1]]:Init() end
for _, entry in ipairs(order) do
  local handler = Context.Handlers[entry[1]]
  if handler.RegisterSignals then handler:RegisterSignals() end
end
```

**Phase 2 — move entity resolution to one owner.** The spine (or a single dedicated
handler) connects to `CharacterAdded` once and publishes the resolved character:

```lua
Context.Character.Model     = character
Context.Character.Humanoid  = humanoid
Context.Character.RootPart  = root
```

Features delete their own lifecycle handlers and read `Context.Character`, subscribing to
a change signal if they need to react. Behaviour is identical; the duplication is gone.

**Phase 3 — move the feature-specific leftovers** (a HUD readout, a stamina bar) onto the
shared owner as data/bindings rather than a script each.

Order matters: add the spine, then move ownership, then simplify. Never do all three in
one commit.

---

## 3. Dissolving a wrapper

**Before**

```lua
local Manager = {}
function Manager:playSound(name) return self.audio:play(name) end
function Manager:stopSound(name) return self.audio:stop(name) end
function Manager:setVolume(v)    self.audio.volume = v end          -- forwards a write
```

**Interrogation:** owns no state (the audio object does), no lifetime, no arbitration; it
is a second name for the same thing. Three call sites import it only because it exists.

**After:** delete it; call sites use the audio module. If the manager had instead been
the thing that resolved *which* audio object is current (menu vs world vs cinematic) and
handled muting/priority, it would have earned its place — ownership is the difference.

---

## 4. One property, three writers

**Before:** sprint tweens the field of view; aiming tweens it; a cinematic sets it
directly. Whichever fires last wins, and cancelling one leaves the value stranded.

**After:** contributions plus a composer.

```lua
-- each system states its wish, never writes the property
view:set("sprint", { fov = 7, sens = 0.85 })
view:clear("sprint")

-- the composer runs once per frame, resolves, and writes exactly once
function Composer:step()
  local fov = self.base.fov
  for _, c in pairs(self.contributions) do fov = fov + (c.fov or 0) end
  self.camera.FieldOfView = fov
end
```

Rules that make this safe: contributions are keyed by their owner (so a system can
replace or clear its own); resolution order is deterministic; clearing is the only way to
remove one; a system that stops without clearing is a lifecycle bug caught by the
composer's own assertions in development.

---

## 5. A variant per fork becomes a configuration row

**Before**

```lua
-- AssaultReload.lua
local RELOAD_TIME = 2.2
local CANCELLABLE = false
-- ... 60 lines of reload, branching on RELOAD_TIME and CANCELLABLE
-- PistolReload.lua: the same 60 lines, 1.6 and true
```

**After**

```lua
-- policy: defaults for the whole project
Rules = { CANCEL_RELOAD_INTO_ITEM = false, RELOAD_COMMIT_STAGE = "magIn" }

-- variation: a fact about this variant
data.assault = { reload = { clip = "reload_tac", time = 2.2 } }
data.pistol  = { reload = { clip = "reload",     time = 1.6, cancellable = true } }

-- one implementation, resolving narrowest-first.
-- `or` would skip an explicit `false`, so resolve on nil instead.
local function resolve(...)
  for i = 1, select("#", ...) do
    local v = select(i, ...)
    if v ~= nil then return v end
  end
end

local time      = resolve(clip.time, item.reload.time, Rules.RELOAD_TIME, 2.0)
local canCancel = resolve(clip.cancellable, item.reload.cancellable,
                          Rules.CANCEL_RELOAD_INTO_ITEM, false)
```

Test applied: *could a reasonable project want the opposite?* Yes for both values — so
neither may be an `if` in the reload code. Note what stayed out of the policy table: there
is no `RELOAD_IMPLEMENTATION` flag. Policy says whether; the behaviour says how.

---

## 6. Giving an object an owned lifetime

**Before:** a spawned effect plays an animation and a sound, and schedules a cleanup.
On interrupt, the animation stops but the sound and the timer keep going; on respawn, a
second instance starts while the first is still alive.

**After:** the object owns everything it created, and in-flight work is invalidated.

```lua
function Effect:start()
  self:stop()                       -- supersede any earlier run; this bumps the token
  local myToken = self.token
  self.track = self.rig:play(self.clip)
  self.sound = self.audio:play(self.cue)
  self.timer = self.clock:after(self.length, function()
    if self.token ~= myToken then return end   -- stale: a newer start superseded us
    self:finish()
  end)
end

function Effect:stop(fade)
  self.token = (self.token or 0) + 1
  if self.timer then self.timer:cancel() end
  if self.track then self.rig:stop(self.track, fade) end
  if self.sound then self.audio:stop(self.sound, fade) end
  self.timer, self.track, self.sound = nil, nil, nil
end
```

Properties worth copying into any language: teardown is the exact inverse of setup;
starting twice is defined (the older attempt is invalidated, not left running); the
object never relies on the caller remembering to clean up.

---

## 7. When the right answer is "leave it alone"

A module that is long, ugly, and does exactly one thing for exactly one caller is not an
architecture problem. A single-file tool with three functions does not need a system, a
registry and a context. A 400-line module with one clear responsibility and an obvious
lifecycle is healthy regardless of its length.

Say so. Refusing to add structure is part of the skill.
