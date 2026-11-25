# NOTAMbriefing.com plugins for AI assistants

Plugins that bring NOTAMbriefing.com into your AI assistant. This repository holds plugins only: each folder under `plugins/` is one plugin, and more will follow.

## Plugins

- `plugins/notambriefing`: VFR flight briefing from NOTAMbriefing.com. It covers airspaces, NOTAMs, temporary airspaces from AIP Supplements (AIP SUP) and aerodromes in 40+ European and surrounding countries, and growing. Every item links to the NOTAMbriefing.com map. It has the NOTAMbriefing MCP connector and the flight-briefing skill, for Claude, ChatGPT and Codex. `plugin.json` and `mcp.json` are the Agent Plugins manifest (ChatGPT, Codex); `.claude-plugin/` and `.mcp.json` are for Claude.
- `gemini-extension.json` and `GEMINI.md`: the same connector and briefing guidance for Gemini CLI.

## Install

- **Claude Code:** `/plugin marketplace add PocketFMSOrganisation/notambriefing-plugins`, then `/plugin install notambriefing@notambriefing`.
- **Gemini CLI:** `gemini extensions install https://github.com/PocketFMSOrganisation/notambriefing-plugins`.

The first time the assistant uses NOTAMbriefing, it opens the EasyVFR sign-in. Sign in with your EasyVFR account and approve the assistant. The connector only reads data. For developers, it can also create an API app on your account, always after you confirm.

[Preview](https://docs.dynam.easyvfr.stream/public#preview): it works and you can build on it. We're still adding features, and details may change.

## What you see

Your NOTAMbriefing licence decides what the assistant can see:

- **Essential (free):** every airspace and NOTAM valid today, without activation status.
- **Live:** also later dates, and when airspaces are active, from Airspace Use Plans (AUP/UUP), NOTAMs and published schedules.

In assistants that show MCP Apps (Claude, ChatGPT), briefings and airspace details also show as a card next to the answer: airspaces and NOTAMs, and with Live their activations on a UTC timeline.

## Help

- How to connect and disconnect: https://notambriefing.com/docs/ai-assistants
- Email: team@notambriefing.com

NOTAMbriefing.com helps you prepare. It does not replace the official briefing. Check the official sources before every flight.
