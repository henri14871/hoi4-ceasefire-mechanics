# Ceasefire Mechanics (Hearts of Iron IV)

Gameplay mod + lightweight script API for starting, breaking, and ending ceasefires in HOI4.

https://steamcommunity.com/sharedfiles/filedetails/?id=3644095024

## What this is

- Adds ceasefire mechanics (diplomatic actions, wargoals, on_actions, localisation).
- Exposes a small, stable **Submod API** so other mods can script historical ceasefires via events/effects.

## Docs

- Submod API: `SUBMOD_API.md`
- Copy/paste template: `submod_templates/historical_ceasefire_template/`

## Load order

Submods must load **after** `CeasefireMechanics` to call the API.

