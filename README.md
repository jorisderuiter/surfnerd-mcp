# Surfnerd MCP server

Swell, wind and tide forecasts for 7,000+ surf spots. Make the call.

Ask your AI agent when and where to surf. Swell, wind, tide and the best surf windows for 7,000+ spots, at home or to find new spots when you travel.

> **The server is hosted and closed-source.** This repository holds the listing files, documentation and a place for issues. It contains no server code.

## What it is

Surfnerd is an independent, ad-free surf forecast app for iOS and web. This MCP server lets your AI agent use it. Ask in plain words when the surf is best at your spot, and the agent answers with the Surfnerd forecast: the swell, the wind, the tide and the best surf windows of each day.

Find spots by name, town, region or country, or nearest to a location. Read a spot's break type, best swell and wind directions, tide and ability levels. Check the forecast, or your own Timeline of watched spots with your wave, wind and tide filters. Surfnerd marks windows as uncertain when the forecast isn't sure.

Travelling? Explore a country, region or town, find new spots near where you're staying, and see which days are worth the drive. Free accounts get the next few days. Surfnerd+ members see up to 15 days ahead.

## Connect

- **URL:** `https://www.surfnerd.com/mcp`
- **Transport:** Streamable HTTP (remote, nothing to install)
- **Auth:** OAuth 2.1 with PKCE. Sign in with your Surfnerd account (free to create). There is no API key. Most agents connect with the URL only.

### Generic `mcpServers` JSON (Cursor and others)

```json
{
  "mcpServers": {
    "surfnerd": {
      "url": "https://www.surfnerd.com/mcp"
    }
  }
}
```

For Cursor, put this in `~/.cursor/mcp.json`, restart, then sign in.

### Claude

Add Surfnerd from the Claude connector directory, or go to Customize → Connectors → Add → Add custom connector and paste `https://www.surfnerd.com/mcp`. For Claude Code:

```bash
claude mcp add --transport http surfnerd https://www.surfnerd.com/mcp
```

Then run `/mcp` to sign in.

### ChatGPT

Plugins → + → Add custom MCP server, URL `https://www.surfnerd.com/mcp`, authentication OAuth.

Setup guides for more agents: https://www.surfnerd.com/ai-agents

## Tools (16)

**Browse spots** (public)
- `list_countries`: countries with public spots
- `list_regions`: regions of a country
- `list_towns`: towns of a region
- `list_spots_by_region`: spots in a region
- `list_spots_by_town`: spots in a town
- `search_spots`: search by name, town, region or country
- `find_nearby_spots`: spots closest to a latitude and longitude

**Spot info and forecast**
- `get_spot`: location, characteristics (break type, best swell and wind directions, tides, ability levels) and the spot guide
- `get_spot_forecast`: swell, wind, tide and surf windows, up to 15 days ahead depending on your plan

**Your account**
- `get_my_spots`: home spot, favorites and watched spots
- `get_my_timeline`: the best surf windows at your watched spots, with your wave, wind and tide filters
- `whoami`: the connected account and plan

**Changes your account**
- `add_favorite_spot` / `remove_favorite_spot`
- `watch_spot` / `unwatch_spot`

An agent can only change favorite and watched spots. It cannot change your settings, your subscription or your surf logs. You can remove access any time in Surfnerd under Settings → Connected apps.

## Example prompts

- "When is the surf best at my home spot in the next 3 days? Give me the wave height, the wind and the tide for that window."
- "Why is tomorrow afternoon better than tomorrow morning at Hossegor? Explain it with the swell, the wind and the tide."
- "I go to Fuerteventura from Saturday for a week. Which spots in the north of the island have surf for an intermediate surfer, and on which days?"
- "Make a table of my watched spots for the next 3 days with the best window of each day, and mark the days that are worth a drive."
- "Which surf spots are closest to Peniche, and what's the wind doing there tomorrow?"

## Links

- Website: https://www.surfnerd.com
- Setup guides: https://www.surfnerd.com/ai-agents
- Privacy: https://www.surfnerd.com/privacy
- Terms: https://www.surfnerd.com/terms
- iOS app: https://apps.apple.com/app/id6749267430

## Support

Email info@surfnerd.com, or open an issue in this repository.

## License

The documentation and listing files in this repository are MIT licensed (see `LICENSE`). The Surfnerd service, name, logo and data are not covered by that license.
