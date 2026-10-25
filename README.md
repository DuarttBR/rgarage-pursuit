# Ryu Garage — Pursuit

Pursuit mode for FiveM police cars. The officer switches between tiers **D, C, B, A and
S**, each one a little better than the civilian cars of that class, and a letter on the
windshield tells everyone around which tier the car is running.

**[▶ Buy on Tebex](TEBEX_LINK_HERE)** · **[📺 Video preview](VIDEO_LINK_HERE)**

> This repository holds the **documentation only**. The resource itself is delivered
> through Tebex.

---

<p align="center">
  <img src="images/hud.png" alt="Pursuit badge: off, tier B and tier S" width="900">
</p>

## What it does

The officer driving a listed police car presses **Y** to turn pursuit on, straight into the
tier they last used on that model, and **U** to walk the tiers the car and their rank allow.
The handling slides into the new tier in under a second. Off, or out of the car, the car
goes back to its own handling exactly.

Every tier copies a **reference**: the handling of a typical civilian car of that class on
your server. The police car gets those numbers plus a small, configurable **edge**, so in
every tier it is a little better than the cars it chases, and never miles ahead. The chase
is decided by driving, not by the police car being out of reach.

## Features

### Tiers

- **D, C, B, A, S** by default, up to 8 tiers, any names and colours
- **Reference tiers**: each tier copies a civilian car of its class. Acceleration, top
  speed, gear shifts, drag, engine response and grip are written; mass, damage, brakes,
  steering and suspension stay as the police car's own handling has them
- **Police edge** per handling field (default +6% pull, +2% top speed, +5% grip), global or
  per tier
- **Drive layout aware**: a 60/40 or 4x4 police car is compared with civilians of the same
  layout, the way balanced servers already tune their cars
- **Capture in game** with `/pursuitref <tier>`: sit in a stock civilian car, type one
  command, every police car in that tier uses it right away. No `handling.meta` editing
- **Per-car cap** (`maxTier`) and per-car tweaks, **per-rank access** for each tier
- Classic **percentage tiers** over the car's own handling still work, tier by tier
- **Cooldown** between changes, so nobody flicks tiers corner by corner

### The windshield LED

<p align="center">
  <img src="images/leds.png" alt="LED letters" width="640">
</p>

- The letter of the active tier, in the tier's colour, **seen by every player around the
  car**: the person being chased knows what is behind them
- **Blinks** when the car turns on or changes tier
- Placed **once per model** in game by staff, with a gizmo and a free camera, saved in the
  database. Works on any police car, no vehicle files to edit
- Letters are plain PNG files: swap one to change a letter or its colour
- Drawn locally on each client, nothing spawned on the network

### On-screen badge

- The ladder **OFF · D · C · B · A · S** with the active tier lit in its colour, only for
  the driver, like a gauge on the dashboard
- Locked tiers marked, key hint, draggable and saved per player
- Ryu Garage sport look, accent configurable

### Staff tools

- `/pursuittest` — times 0-100, 0-160 and top speed of the car being driven, one result per
  car and tier, side by side. Proof in numbers that every tier does what it should
- `/pursuitlist` — every car with pursuit on: tier, plate, officer and for how long. Pick
  one to set a GPS waypoint. Also from the server console
- `/pursuittune` — the numbers every tier writes on the car you sit in
- Discord webhook for tier changes, LED spots and captured references

### Under the hood

- **Light on the server**: no loop runs for pursuit. The server only answers when a driver
  presses a key, sets one letter on the car, and the handling never leaves the driver's PC
- **Server authoritative**: the driver, the rank and the car's cap are checked before a tier
  is published; every write is rate limited and sanitised
- The car's handling is snapshotted before the first change and put back field by field
- **10 languages**: EN, PT-BR, ES, FR, DE, IT, RU, ZH, JA, KO

## Requirements

- [`ox_lib`](https://github.com/overextended/ox_lib)
- [`oxmysql`](https://github.com/overextended/oxmysql) (optional: `config.Storage = "file"`
  works without a database)
- Your framework, if any

## Frameworks

| Framework | Guide |
|---|---|
| vRP, Creative Network, Creative V5 | [INSTALL_VRP.md](INSTALL_VRP.md) |
| VRPeX | [INSTALL_VRPEX.md](INSTALL_VRPEX.md) — em português |
| QBCore | [INSTALL_QB.md](INSTALL_QB.md) |
| ESX | [INSTALL_ESX.md](INSTALL_ESX.md) |
| Standalone | Set `config.Framework = "standalone"`; groups are aces |

## Integration

Show the tier in your MDT, dispatch or HUD:

```lua
-- client
exports['rgarage_pursuitv2']:GetPursuitTier()          -- tier id of the car I drive, or nil
exports['rgarage_pursuitv2']:GetVehicleTier(vehicle)   -- tier id of any car near me, or nil
AddEventHandler('rgarage_pursuitv2:client:tierChanged', function(vehicle, tierId) end)

-- server
exports['rgarage_pursuitv2']:GetActivePursuits()       -- every car with pursuit on
AddEventHandler('rgarage_pursuitv2:tierChanged', function(netId, tierId, source, plate) end)
```

## What is open

`config.lua`, `Locales.lua`, the SQL file, every framework bridge, the UI and the LED
pictures ship unencrypted and are yours to edit. Only the core logic is escrow protected.

## Support

Found a bug or need help with the install? Open an issue in this repository.
