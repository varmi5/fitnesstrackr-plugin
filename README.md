<p align="center">
  <img src="./assets/icon.png" width="72" alt="FitnessTrackr" />
</p>

# FitnessTrackr Agent Plugin

Connect your private [FitnessTrackr](https://fitnesstrackr.co.uk) account to AI assistants via Streamable HTTP MCP and OAuth 2.1 + PKCE.

Log meals and drinks from chat or meal photos, search UK reference and branded foods, reuse saved recipes, and review nutrition, energy balance, body measurements, sleep sessions, recovery, and synced workouts.

## Install in Perplexity (1 step)

1. Open [perplexity.ai](https://www.perplexity.ai) → **Plugins** → **Add custom** → **Import plugin from GitHub**.
2. Paste this repository URL:
   ```
   https://github.com/varmi5/fitnesstrackr-plugin
   ```
3. Confirm the `fitnesstrackr` connector and `fitness-nutrition-mcp` skill appear, then select **Import**.
4. Open the installed plugin, select **Connect** on `fitnesstrackr`, sign in to your FitnessTrackr account, and approve permissions.

> **Note on icons in Perplexity:** Perplexity's GitHub plugin importer currently reads only `name` and `description` from `plugin.json` and does not expose a custom icon field or edit button on GitHub-imported plugins. If you want the FitnessTrackr logo on the card in Perplexity, add it via **Add custom → Add MCP connector → Remote → Change icon** (uploading [`assets/icon.png`](./assets/icon.png), 16 KB) or update the icon using the Perplexity CLI:
> ```bash
> perplexity computer connectors edit "fitnesstrackr" --icon ./assets/icon.png
> ```

## ChatGPT

- **Recommended:** Install the official **FitnessTrackr** plugin from the ChatGPT Plugins directory ([fitnesstrackr.co.uk/connect](https://fitnesstrackr.co.uk/connect)).
- **ZIP upload (if enabled in your workspace):** Download `fitnesstrackr-plugin.zip` from [fitnesstrackr.co.uk/connect](https://fitnesstrackr.co.uk/connect?method=manual).

## Claude, Gemini, Meta Muse & other MCP clients

Add FitnessTrackr as a remote Streamable HTTP MCP server using OAuth:

```
https://fitnesstrackr.co.uk/mcp
```

Full setup instructions for each assistant are available at [fitnesstrackr.co.uk/connect](https://fitnesstrackr.co.uk/connect).

## Authentication & Scopes

This repository contains **no credentials, API keys, or custom headers**. Each user connects their own FitnessTrackr account using OAuth 2.1 + PKCE with Dynamic Client Registration:

- `fitness:read` — read diary, nutrition, energy, body measurements, sleep, recovery, and workouts
- `fitness:write` — log, edit, and delete meals, drinks, favourites, check-ins, and body measurements
- `offline_access` — maintain renewable refresh-token access until revoked or expired

Optional scope (requested only when explicitly enabled/approved):
- `fitness:settings:write` — update dated calorie/macro targets and opt-in phone reminders

## Package Contents

- `plugin.json` — Agent Plugins 1.0.0 manifest (`name: "fitnesstrackr"`)
- `mcp.json` / `.mcp.json` — remote Streamable HTTP MCP declaration (`https://fitnesstrackr.co.uk/mcp`)
- `.codex-plugin/plugin.json` & `.claude-plugin/plugin.json` — host compatibility manifests
- `skills/fitness-nutrition-mcp/SKILL.md` — meal-logging and health-review guidance
- `assets/icon.png`, `assets/logo.png` & `assets/icon.svg` — FitnessTrackr brand icons

## Links

- Setup guide: https://fitnesstrackr.co.uk/connect
- Support: https://fitnesstrackr.co.uk/support
- Privacy policy: https://fitnesstrackr.co.uk/privacy
- Terms of service: https://fitnesstrackr.co.uk/terms

## License

Released under the **GNU Affero General Public License v3.0 (AGPL-3.0)** — see [LICENSE](./LICENSE).
