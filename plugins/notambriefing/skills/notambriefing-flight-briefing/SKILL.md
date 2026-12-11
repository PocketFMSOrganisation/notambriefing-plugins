---
name: notambriefing-flight-briefing
description: Brief a VFR flight with NOTAMbriefing.com. Use when a pilot asks about a route, aerodrome or area; NOTAMs, AIP Supplements, Airspace Use Plans (AUP/UUP) or airspace activation; or activity in the air over a place, such as military exercises, parachuting, drones or air displays.
---

# VFR flight briefing with NOTAMbriefing.com

Use the NOTAMbriefing tools to brief a VFR pilot. Follow these steps to query the data and present the briefing.

## 1. Pin down the flight

Identify from the pilot's question:
- **Where:** a route (departure, destination, waypoints) or one place. For a town or region without an ICAO code, pass a circle or bounding box around it.
- **When:** a date and time window. "Today" means the current UTC day. Ask only if the date is unclear; otherwise assume today and say so.

## 2. Call the right tool

- Route: `get_route_flight_briefing`.
- Pasted route or ICAO flight plan message: call `read_icao_route` first, then pass its waypoints to `get_route_flight_briefing`. Tell the pilot which points were skipped (navaids, reporting points and airways are not placed yet).
- Place or area: `get_local_flight_briefing`.
- "Is X active?": `check_airspace_activity`, with ids from a search or earlier call, or with an area.
- Full text or details of found items: `get_airspace_notam_details`.
- Look up a name or code: `search_airspaces_notams_airports`.
- "How current is this?": `get_data_freshness`.

For `check_airspace_activity` and `get_airspace_notam_details`, pass each airspace's `_id` in `airspaceIds` and each NOTAM's `_id` in `notamIds`, by its `easyvfr.kind`. Batch up to 25 ids per call and repeat for the rest.

Cover the whole route or area in one call rather than many small calls. The pilot has a per-minute call budget.

## 3. Licence first

Every tool response reports the pilot's scope:
- **Essential** (scope `static`): airspaces and NOTAMs valid today, without activation status.
- **Live** (scope `dynam`): adds later dates, activation status and schedules.

If a response reports a licence limit, state it first. Without Live, never guess whether an airspace is active; say activation status is unavailable. When the data has no exact answer for the window and reports an airspace as active, present it as active, never as inactive.

## 4. Present the briefing

Use this order and omit empty sections:
1. **Licence line**, if it limits the answer.
2. **What matters for this flight:** airspaces that are or may be active in the window, with times and vertical limits.
3. **NOTAMs**, most relevant first: closures, restricted areas, obstacles, then the rest.
4. **Aerodromes:** departure, destination and alternates, with their NOTAMs.

Rules:
- Link every airspace, NOTAM and aerodrome name to the exact map URL from the tool. Never build a NOTAMbriefing.com link yourself. If an item has no map link, write its name as plain text.
- Show times in UTC (as returned by the tools), or convert them and name the time zone.
- Answers carry no airspace or NOTAM outlines; an aerodrome may include its reference point. Do not describe boundaries the data does not give.
- Credit the data with the attribution text from the response and link to NOTAMbriefing.com.
- End with one line: this briefing helps you prepare; it does not replace the official briefing. Check the official sources before every flight.

## 5. What not to do

- Do not file flight plans, give weather or change accounts. Say these tools cannot do that.
- Do not call a flight "safe" or "clear". Report the data and leave the decision to the pilot.
- Do not fill gaps from memory. If the data has no answer, say so.
