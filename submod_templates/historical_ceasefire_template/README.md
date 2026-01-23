# Historical Ceasefire Submod Template

This folder is **not loaded by HOI4** as part of the main mod. It’s a template you can copy into a separate mod to script historical ceasefires using the Ceasefire Mechanics API.

## Suggested structure for your submod

Copy these folders into a new mod:

- `common/`
- `events/`
- `localisation/` (optional; HOI4 typically expects localisation files saved as UTF-8 with BOM)

Then make sure your submod loads **after** `CeasefireMechanics`.

## Using the API

API event IDs and calling patterns are documented in `SUBMOD_API.md` (in the main mod root).

This template includes a very small example using `on_daily` + date gating.
