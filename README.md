# NOTAMbriefing.com plugins for AI assistants

Bring NOTAMbriefing.com VFR flight briefings into your AI assistant. Ask about a route, an aerodrome or an area to get the airspaces, NOTAMs, temporary airspaces from AIP Supplements (AIP SUP) and aerodromes in 40+ European and surrounding countries, and growing. Every item links to the NOTAMbriefing.com map.

## Plugins

Each folder under `plugins/` is one plugin.

- `plugins/notambriefing`: the NOTAMbriefing MCP connector and VFR flight-briefing skill for Claude, ChatGPT and Codex (`plugin.json` and `mcp.json` for Agent Plugins; `.claude-plugin/` and `.mcp.json` for Claude).
- `gemini-extension.json` and `GEMINI.md`: the same connector and briefing instructions for Gemini CLI.

## Install

- **Claude Code:** `/plugin marketplace add PocketFMSOrganisation/notambriefing-plugins`, then `/plugin install notambriefing@notambriefing`.
- **Gemini CLI:** `gemini extensions install https://github.com/PocketFMSOrganisation/notambriefing-plugins`.

The first time the assistant uses NOTAMbriefing, it opens the EasyVFR sign-in. Sign in with your EasyVFR account and approve access. The connector only reads briefing data. For developers, it can also create an API app on your account, always after you confirm.

[Preview](https://docs.dynam.easyvfr.stream/public#preview): it works and you can build on it. We're still adding features, and details may change.

## What you see

Your NOTAMbriefing licence sets what the assistant can see:

- **Essential (free):** airspaces and NOTAMs valid today, without activation status.
- **Live:** adds later dates and activation times from Airspace Use Plans (AUP/UUP), NOTAMs and published schedules.

In Claude and ChatGPT, briefings and airspace details also appear as an MCP App card next to the answer. The card shows airspaces and NOTAMs, plus activations on a UTC timeline with Live.

## Help

- How to connect and disconnect: https://notambriefing.com/docs/ai-assistants
- Email: team@notambriefing.com

NOTAMbriefing.com helps you prepare. It does not replace the official briefing. Check the official sources before every flight.
