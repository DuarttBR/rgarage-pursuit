# rgarage_pursuitv2 — Installation

Pursuit mode for police cars: tiers **D, C, B, A, S**, each one a little better than the
civilian cars of that class, and a letter on the windshield that every player sees.

---

## 1. Files and dependencies

Put the `rgarage_pursuitv2` folder in your `resources` and start it after your framework, `oxmysql`
and `ox_lib`:

```cfg
ensure oxmysql
ensure ox_lib
ensure rgarage_pursuitv2
```

The two database tables are created on the first start (`rgarage_pursuitv2.sql` is there
for manual installs; `config.Storage = "file"` works with no database).

The server also needs **OneSync** enabled and **GTA game build 1604 or newer**:

```cfg
set sv_enforceGameBuild 1604
```

A newer build than this one is fine: keep yours.

## 2. Framework

| Framework | config.lua | fxmanifest.lua (`server_scripts`) |
|---|---|---|
| vRP, Creative Network and Creative V5 | `config.Framework = "vrp"` | keep `'@vrp/lib/utils.lua'` |
| QBCore | `config.Framework = "qb"` | comment out `'@vrp/lib/utils.lua'` |
| ESX | `config.Framework = "esx"` | comment out `'@vrp/lib/utils.lua'` |
| VRPeX | `config.Framework = "vrpex"` | keep `'@vrp/lib/utils.lua'` |
| Standalone | `config.Framework = "standalone"` | comment out `'@vrp/lib/utils.lua'` |

On QBCore, ESX and Standalone the vRP line has to stay commented out (the zip ships it
that way), or the resource does not start. Standalone: a group is the ace `rgarage_pursuitv2.<group>`
(`add_ace group.police rgarage_pursuitv2.police allow`).

## 3. Language

`config.Language`: en, pt_br, es, fr, de, it, ru, zh, ja, ko.

## 4. Who can turn it on

```lua
config.Access = {
    groups     = { ["police"] = true },   -- {} = anyone driving a listed car
    tierGroups = {
        ["S"] = { ["police"] = 3 },   -- grade 3 or higher
    },
}
```

What a group is on each framework:

| Framework | A group is | Value |
|---|---|---|
| vRP / Creative / VRPeX | a permission or group name | `true` |
| QBCore | a job or gang name | `true`, or the minimum grade (`3`) |
| ESX | an ESX group or a job name | `true` |
| Standalone | the ace `rgarage_pursuitv2.<group>` | `true` |

`tierGroups` is optional: an extra requirement for one tier. A tier without an entry only
needs `groups`.

The staff tools (`/pursuitled`, `/pursuitref`, `/pursuittest`, `/pursuitlist`) each have
their own `groups` in `config.lua`. **Server admins with the ace `admin` can always use
them**, so on most servers nothing needs to change. To add someone:

```lua
config.StaffList = {
    enabled = true,
    command = "pursuitlist",
    groups  = { ["police"] = 4 },
}
```

## 5. The police cars

One line per spawn name in `config.Vehicles`:

```lua
config.Vehicles = {
    ["police"]  = { maxTier = "A" },   -- reaches A at most
    ["police3"] = { maxTier = "S" },
    ["police2"] = { maxTier = "S", adjust = { S = { grip = -5 } } },   -- 5% less grip on S
}
```

Or give every Emergency car all tiers with `config.AllowClasses = { [18] = true }`.

Mass, damage, brakes, steering and suspension always come from the car's own
`handling.meta`. The script only changes acceleration, top speed, gear shifts, drag,
engine response and grip.

## 6. The tiers

The default ladder is **D, C, B, A, S** (weakest first). Each tier copies a **reference**:
the handling of a typical civilian car of that class on your server. The police car gets
those numbers **plus an edge** (`config.PoliceEdge`, by default +9% pull, +3% top speed,
+6% grip), so in every tier it is a little better than the cars it chases and never far
ahead. A tier can carry its own `edge`: by default A (+15% pull, +4% top speed) and S
(+22% pull, +7% top speed), the classes where civilian A and S cars pull the same.

**The easy way: capture the references in game.** Sit in a stock civilian car that is
typical of the class (no tuning chip, no remap) and type:

```
/pursuitref A
```

The script copies that car's numbers as tier A and every police car in A uses them right
away. Do it once per tier. `/pursuitref` alone lists what each tier uses, and
`/pursuitref A reset` goes back to the numbers in `config.lua`.

A 4x4 civilian works as a sample too: the drive layout is taken out of the numbers and put
back for each police car (`config.DriveLayout`), so a 60/40 police car is compared with a
60/40 civilian, not with a rear-wheel-drive one.

**Or by hand:** write the numbers of the civilian car in the `reference` table of each
tier in `config.Tiers`. A tier without `reference` works as percentages over the police
car's own handling (`power`, `topSpeed`, `grip`...), the way older versions did.

## 7. The windshield LED

Every car with pursuit on shows the letter of its tier to **every player around it**, so
the person being chased knows what is behind them. The officer driving sees the tier on
the on-screen badge.

Place it once per model:

1. Sit in the police car and type `/pursuitled`.
2. **E** move, **R** rotate, **Q** local / world axes, **right mouse** camera,
   **PgUp/PgDn** zoom, **Shift/Ctrl** height.
3. **ENTER** saves, **BACKSPACE** cancels.

Every car of that model uses the spot from then on. When all models are placed you can set
`config.LedEditor.enabled = false`: the saved spots keep loading.

The letters are `led/<tier>.png` (128x128, transparent background). Swap a file to change a
letter or its colour, no 3D tools needed.

## 8. Check it works

1. In a police car, `/pursuittune` prints in F8 the numbers of every tier on that car.
   The first line is the drive layout the script read.
2. Stop on a long flat straight, `/pursuittest`, floor it, lift off. Do it once per tier
   (press **U** between runs) and once in a civilian car: F8 shows a table with 0-100,
   0-160 and top speed side by side.

## 9. Commands and keys

| Key / command | Who | What it does |
|---|---|---|
| **Y** (`pursuittoggle`) | the driver | Pursuit on / off. On goes straight to the tier last used on that model |
| **U** (`pursuitmode`) | the driver | Next tier the car and the officer may use (only while on) |
| `/pursuithud` | the driver | Drag the on-screen badge. `/pursuithud reset` puts it back |
| `/pursuithelp` | the driver | Shows the pursuit tutorial card again |
| `/pursuittune` | anyone in a listed car | Prints in F8 what every tier writes on that car |
| `/pursuitled` | staff | Place the windshield LED of the model you sit in. `/pursuitled remove` deletes it |
| `pursuitled_reset <model \| all>` | server console | Deletes the spot placed on this server: the model goes back to its base spot (`led_defaults.json`). The spots in use before go to `led_backup.json` |
| `pursuitled_import [file]` | server console | Loads LED spots for many models at once from a JSON file in the resource (`{ "model": { "x", "y", "z", "rx", "ry", "rz", "bone" } }`, `bone` optional: `forks_u` / `handlebars` / `forks_l` for a bike screen that turns with the bars). The spots in use before go to `led_backup.json` |
| `/pursuitref <tier>` | staff | Copy the car you sit in as that tier's reference. `reset` goes back to config |
| `/pursuittest` | staff | Times 0-100, 0-160 and top speed of the car you drive. `clear` / `show` |
| `/pursuitlist` | staff (and console) | Every car with pursuit on: tier, plate, officer, for how long. Pick one for GPS |

Players can rebind **Y** and **U** in GTA's settings (Key Bindings > FiveM).

## 10. Other settings worth knowing

| Setting | What it does |
|---|---|
| `config.Switch.cooldownMs` | Minimum time between two changes (on, off, tier). Default 0 (none) |
| `config.Switch.maxSpeedToSwitch` | Only allow tier changes below this speed. 0 = any speed |
| `config.Switch.blendMs` | The handling slides into the new tier over this time |
| `config.Exit.keepTier` | `true` (default): the tier stays on the car when the driver gets out, and the car comes back on in that tier when a driver who may use it gets in. `false`: getting out turns pursuit off |
| `config.Exit.parkedLed` | The LED while nobody is at the wheel, always on the car: `"dim"` (default, still lit, softer glow) or `"lit"` (as when driving) |
| `config.Feedback` | LED blinks on every change, and the driver's sounds |
| `config.HUD.layout` | `"compact"` (default): one small square with the active tier, plus "like civil S" while off. `"ladder"`: the whole ladder |
| `config.HUD.idleOpacity` / `idleAfterMs` | The badge fades to this opacity after this long without a change, full again on the next one. `1` / `0` = never fades |
| `config.HUD.position` | Where the badge sits until the player moves it (right edge in px, top in % of the screen) |
| `config.Tutorial` | Card that explains pursuit the first time a player drives a listed car (once per player) |
| `config.StockTier.likeTier` | Tells the driver what the car is like with pursuit off (e.g. `"S"`: a civilian tier S car): a thin line under the badge for as long as it is off, plus a notice when it is switched off. `false` = neither |
| `config.Led.drawDistance` | How far away the LED is drawn |
| `led_defaults.json` | Base LED spot per vehicle model (same format as `pursuitled_import`). Used while nobody placed one on the server; a spot placed in game wins |
| `config.Storage` | `"database"` (default) or `"file"` |
| `config.Webhook` (`shared/webhook.lua`) | Discord log of tier changes, LED spots and references |

## 11. Integration

```lua
-- client
exports['rgarage_pursuitv2']:GetPursuitTier()          -- tier id of the car I drive, or nil
exports['rgarage_pursuitv2']:IsPursuitOn()             -- true / false
exports['rgarage_pursuitv2']:GetVehicleTier(vehicle)   -- tier id of any car near me, or nil
AddEventHandler('rgarage_pursuitv2:client:tierChanged', function(vehicle, tierId) end)  -- nil = off

-- server
exports['rgarage_pursuitv2']:GetVehicleTier(vehicle)   -- tier id, or nil
exports['rgarage_pursuitv2']:GetActivePursuits()       -- { { netId, tier, plate, source, onMinutes, tierMinutes }, ... }
AddEventHandler('rgarage_pursuitv2:tierChanged', function(netId, tierId, source, plate) end)  -- false = off
```

Use them to show the tier in your MDT, dispatch or HUD.

## Troubleshooting

**"rgarage_pursuit is running... v2 stays inactive"** in the console: an older Pursuit
resource is started. Stop or remove it; both use the same keys.

**The LED does not show:** the model has no spot yet (`/pursuitled`), or the LED models did
not load. Run `refresh` and `ensure rgarage_pursuitv2` after copying the files.

**The car feels the same in every tier:** measure it with `/pursuittest`. If the numbers do
not change, another script is rewriting the car's handling (tuning chip, remap). Leave the
police cars out of it.
