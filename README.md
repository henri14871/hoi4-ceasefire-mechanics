# Ceasefire Mechanics

A Hearts of Iron IV gameplay mod that adds ceasefire diplomacy — propose, accept, break, and script historical ceasefires.

<<<<<<< HEAD
**Version:** 2.0.0 | **HOI4:** 1.17.3.0 | **[Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3644095024)**
=======
https://steamcommunity.com/sharedfiles/filedetails/?id=3644095024

## What this is
>>>>>>> 1ccd0b2c0243969f0c736bc729d1924b8c9f31fc

---

## Features

**Diplomatic actions**
- Propose a ceasefire to any country you're at war with
- Break an active ceasefire and resume hostilities
- Faction-aware: when a faction leader signs, the whole faction (or just active participants) is bound

**Game rules** (configurable in the lobby)

| Rule | Default | Options |
|---|---|---|
| Break cooldown | 90 days | 30 / 60 / 90 / 180 days |
| AI may send ceasefires | Allowed | Allowed / Blocked |
| AI may break ceasefires | Allowed | Allowed / Blocked |
| Who can break | Faction leaders only | Leaders only / After truce expires |
| Truce duration multiplier | x3 | x1 / x2 / x3 / x4 |
| Ceasefire events | Enabled | Enabled / Disabled |
| Territory on ceasefire | Transfer ownership | Transfer / Escrow |

**Submod API** — other mods can script historical ceasefires (e.g. triggered by date, focus, or event) by calling a small set of API events. See [SUBMOD_API.md](SUBMOD_API.md).

---

## Load order

This mod has no hard dependencies. Submods that use the API must load **after** `CeasefireMechanics`.

---

## For submod authors

The API is exposed as hidden country events under the `ceasefire_api` namespace.

**Quick reference:**

| Event | Effect |
|---|---|
| `ceasefire_api.100` | Start ceasefire — faction rules enforced, faction leaders sign (whole faction) |
| `ceasefire_api.101` | Start ceasefire — faction rules enforced, participants only |
| `ceasefire_api.102` | Start ceasefire — two countries only |
| `ceasefire_api.103` | Force start ceasefire — two countries only, ignores faction enforcement |
| `ceasefire_api.200` | Break ceasefire and resume war — initiator restriction enforced |
| `ceasefire_api.201` | Force break ceasefire and resume war |
| `ceasefire_api.210` | End ceasefire (no war resume, cleanup only) — initiator restriction enforced |
| `ceasefire_api.211` | Force end ceasefire |

Scoping convention: `ROOT` = receiver/breaker, `FROM` = the other signatory.

A copy-paste starter submod is in [submod_templates/historical_ceasefire_template/](submod_templates/historical_ceasefire_template/).

Full documentation: [SUBMOD_API.md](SUBMOD_API.md)
