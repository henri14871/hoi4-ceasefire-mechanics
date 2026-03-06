# Ceasefire Mechanics — Submod API

This mod exposes a small, stable API so separate “historical ceasefire” submods can start/end/break ceasefires via script (for example, based on date, focuses, decisions, or events).

## Load order

Your submod must load **after** `CeasefireMechanics` so it can call the API events/effects.

## How to call the API

The API is exposed as hidden country events under the `ceasefire_api` namespace.

Important: event scoping matters.

### Start ceasefire events

Start events expect:
- `ROOT` = receiver (the country the event is fired on)
- `FROM` = initiator (the country that is “calling” it)

Example (USA forces a ceasefire with GER as the receiver):

```
USA = {
    GER = {
        country_event = { id = ceasefire_api.100 }
    }
}
```

### Break/end ceasefire events

Break/end events expect:
- `ROOT` = breaker/ender (the country the event is fired on)
- `FROM` = the other ceasefire signatory

Example (USA breaks its ceasefire with GER and resumes war):

```
GER = {
    USA = {
        country_event = { id = ceasefire_api.200 }
    }
}
```

## Event reference

Start ceasefire:
- `ceasefire_api.100` — Start ceasefire, faction rules enforced (faction leaders sign; drags whole factions)
- `ceasefire_api.101` — Start ceasefire, faction rules enforced (participants-only: only members actually fighting)
- `ceasefire_api.102` — Start ceasefire, two countries only
- `ceasefire_api.103` — Force start ceasefire, two countries only (ignores faction-leader enforcement)

Break ceasefire (resumes war):
- `ceasefire_api.200` — Break ceasefire and resume war (initiator-only enforced)
- `ceasefire_api.201` — Force break ceasefire and resume war (ignores initiator restriction)

End ceasefire (no war resume; cleanup only):
- `ceasefire_api.210` — End ceasefire (initiator-only enforced)
- `ceasefire_api.211` — Force end ceasefire (ignores initiator restriction)

## Notes / guardrails

- Start events do nothing unless the two signatories are actually at war (`ROOT has_war_with FROM`).
- Faction-rule start events (`.100`/`.101`) also require faction leaders if a signatory is in a faction.
- “Force” events are intended for historical edge-cases; use them sparingly.
- The break cooldown is a single flag per country, not per-ceasefire. Starting a new ceasefire resets the cooldown timer for all existing ceasefires on that country.

## Files implementing the API

- `common/scripted_effects/ceasefire_api_effects.txt`
- `events/ceasefire_api_events.txt`

## Template

See `submod_templates/historical_ceasefire_template/` for copy/paste examples you can turn into a standalone submod.
