# harvest

Claude Code plugin with skills for working with [Harvest](https://www.getharvest.com/) time tracking.

## Skills

### `harvest-update-timesheet`

Interactively review and fill out a Harvest timesheet for a week (or check for
gaps and submit it), driven entirely by the Harvest MCP server. Invoke it when
you want to log time, catch up on missing Harvest entries, or submit a
timesheet.

## Prerequisites

This plugin does not bundle the Harvest MCP server. Add it once, at whatever
scope you prefer (user scope shown below so it's available across all your
projects):

```sh
claude mcp add --transport http harvest https://api.harvestapp.com/mcp --scope user
```

Follow the OAuth prompt to authenticate with your Harvest account. Once
connected, the plugin's skill can call the server's tools.

## Installation

```sh
/plugin marketplace add stride-build/stride-plugins-official
/plugin install harvest
```

## License

MIT — see [LICENSE](./LICENSE).
