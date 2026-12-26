# Ryu Garage — Pursuit System

Pursuit tiers D, C, B, A and S for your police fleet: the officer switches the tier while driving and the car answers right away.

**[▶ Buy on Tebex](https://ryugarage.tebex.io/package/7871095)** · **[💬 Discord](https://discord.gg/WutjUKnpsa)** · **[🌐 Website](https://ryugarage.com)**

> This repository holds the **documentation only**. The resource itself is delivered
> through Tebex and the CFX Portal.

---

<p align="center">
  <img src="images/cover.jpg" alt="Pursuit System" width="900">
</p>

## What it does

The officer driving a listed police car turns pursuit on and walks the tiers the car and their rank allow. Each tier copies a typical civilian car of its class plus a small edge, so the police car is always a little better than the cars it chases and never miles ahead. A light with the tier letter on the car tells everyone around which tier is behind them.

## Features

### Tiers

- **5 tiers**: D, C, B, A and S, with a **maximum tier per vehicle**
- **Job permissions**: decide who can use pursuit mode and each tier (minimum grade on QBCore)
- **Stays on the car**: the tier is still there when you get back in

### Badge & LED

- **Compact badge**: on-screen indicator that fades while you are stopped
- **Vehicle LED**: a light with the tier letter on the car, placed once per model with an in-game editor

### Staff

- **Tutorial and staff tools**: built-in help for officers and tools to set up your fleet
- **Your vehicles**: add your police models in config.lua, one line each
- **10 languages**: EN, PT-BR, ES, FR, DE, IT, RU, ZH, JA, KO

<p align="center">
  <img src="images/screens.jpg" alt="Pursuit System screens" width="900">
</p>

The tier letters the car shows on its LED:

<p align="center">
  <img src="images/leds.png" alt="Vehicle LED letters" width="700">
</p>

## Requirements

- [`ox_lib`](https://github.com/overextended/ox_lib)
- [`oxmysql`](https://github.com/overextended/oxmysql) (or `config.Storage = "file"`, no database)
- **OneSync** enabled on the server
- **GTA game build 1604 or newer** (`sv_enforceGameBuild`)
- Your framework, if any

## Frameworks

- vRP (Creative Network, Creative V5 and the other Creatives)
- VRPeX
- QBCore
- ESX
- Standalone

Step by step for every framework: **[INSTALL.md](INSTALL.md)**

## What is open

`config.lua`, the locales, the SQL file, every framework bridge and the whole UI ship
unencrypted and are yours to edit. Only the core logic is escrow protected.

## Support

Need help with the install? Open a ticket on our [Discord](https://discord.gg/WutjUKnpsa).
