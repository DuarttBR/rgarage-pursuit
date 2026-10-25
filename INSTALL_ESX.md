# rgarage_pursuitv2 — Installation on ESX

---

## 1. Dependencies

Start these **before** `rgarage_pursuitv2` in `server.cfg`:

- `es_extended`
- `oxmysql`
- `ox_lib`

```cfg
ensure es_extended
ensure oxmysql
ensure ox_lib
ensure rgarage_pursuitv2
```

## 2. Database

Nothing to run: the two tables are created on the first start.

- `rgarage_pursuit_led` — the LED spot of each vehicle model
- `rgarage_pursuit_ref` — the tier references captured in game

`rgarage_pursuitv2.sql` is there for manual installs. No database at all? Set
`config.Storage = "file"` and everything goes to JSON files inside the resource.

## 3. config.lua

```lua
config.Framework = "esx"
config.Language  = "en"   -- en, pt_br, es, fr, de, it, ru, zh, ja, ko
```

## 4. fxmanifest.lua — REQUIRED

The vRP line must stay **commented out**. There is no `vrp` resource on your server, so
leaving it active stops the resource from starting:

```lua
server_scripts {
    -- '@vrp/lib/utils.lua',   -- <= MUST stay commented
    'modules/bridge/server.lua',
    'server/main.lua'
}
```

The file ships like this already. Only check it if you replaced the manifest.

## 5. Who can turn it on

```lua
config.Access = {
    groups     = { ["police"] = true },   -- {} = anyone driving a listed car
    tierGroups = {
        ["S"] = { ["admin"] = true },
    },
}
```

An ESX **group** (`"admin"`, `"superadmin"`...) or a **job name** (`"police"`). The value is always `true`; job grades are not checked.

`tierGroups` is optional: an extra requirement for one tier. A tier without an entry only
needs `groups`.

The staff tools (`/pursuitled`, `/pursuitref`, `/pursuittest`, `/pursuitlist`) each have
their own `groups` in `config.lua`. **Server admins with the ace `admin` can always use
them**, so on most servers nothing needs to change. To add someone:

```lua
config.StaffList = {
    enabled = true,
    command = "pursuitlist",
    groups  = { ["admin"] = true },
}
```

## 6. The police cars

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

## 7. The tiers

The default ladder is **D, C, B, A, S** (weakest first). Each tier copies a **reference**:
the handling of a typical civilian car of that class on your server. The police car gets
those numbers **plus a small edge** (`config.PoliceEdge`, by default +6% pull, +2% top
speed, +5% grip), so in every tier it is a little better than the cars it chases and never
far ahead.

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

## 8. The windshield LED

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

## 9. Check it works

1. In a police car, `/pursuittune` prints in F8 the numbers of every tier on that car.
   The first line is the drive layout the script read.
2. Stop on a long flat straight, `/pursuittest`, floor it, lift off. Do it once per tier
   (press **U** between runs) and once in a civilian car: F8 shows a table with 0-100,
   0-160 and top speed side by side.

## 10. Commands and keys

| Key / command | Who | What it does |
|---|---|---|
| **Y** (`pursuittoggle`) | the driver | Pursuit on / off. On goes straight to the tier last used on that model |
| **U** (`pursuitmode`) | the driver | Next tier the car and the officer may use (only while on) |
| `/pursuithud` | the driver | Drag the on-screen badge. `/pursuithud reset` puts it back |
| `/pursuittune` | anyone in a listed car | Prints in F8 what every tier writes on that car |
| `/pursuitled` | staff | Place the windshield LED of the model you sit in. `/pursuitled remove` deletes it |
| `/pursuitref <tier>` | staff | Copy the car you sit in as that tier's reference. `reset` goes back to config |
| `/pursuittest` | staff | Times 0-100, 0-160 and top speed of the car you drive. `clear` / `show` |
| `/pursuitlist` | staff (and console) | Every car with pursuit on: tier, plate, officer, for how long. Pick one for GPS |

Players can rebind **Y** and **U** in GTA's settings (Key Bindings > FiveM).

## 11. Other settings worth knowing

| Setting | What it does |
|---|---|
| `config.Switch.cooldownMs` | Minimum time between two changes (on, off, tier). Default 5 s |
| `config.Switch.maxSpeedToSwitch` | Only allow tier changes below this speed. 0 = any speed |
| `config.Switch.blendMs` | The handling slides into the new tier over this time |
| `config.Feedback` | LED blinks on every change, and the driver's sounds |
| `config.Led.drawDistance` | How far away the LED is drawn |
| `config.Storage` | `"database"` (default) or `"file"` |
| `config.Webhook` (`shared/webhook.lua`) | Discord log of tier changes, LED spots and references |

## 12. Integration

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
