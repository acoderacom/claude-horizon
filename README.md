# claude-horizon

Project docs for designing Shopify's [Horizon](https://github.com/Shopify/horizon) theme with [Claude Code](https://claude.com/claude-code) and [`@acodera/shopify-admin-mcp`](https://github.com/acoderacom/shopify-admin-mcp): working rules, a technical spec for each Horizon version, and a change log, so Claude customizes the theme the Horizon way and records every change it makes.

## Features

- **Working rules** (`CLAUDE.md`): store access, editing and pushing theme files, design rules, mockups with a Horizon map, and logging
- **A spec for each Horizon version** (`versions/<version>/THEME.md`): how the theme is built and how to customize it, with a section map so Claude reads only the sections a task needs
- **Change log** (`customizations.md`): how the theme differs from stock Horizon, ready to carry over to a new version
- **Version index** (`versions.json`): the Horizon versions stores may run, so every store stays on a version the docs cover
- **Placeholders** (`[agent: …]`) for the store, live theme, storefront password and Horizon version, filled in by setup

`CLAUDE.md` and `customizations.md` are shared by every version; each `THEME.md` describes exactly one.

For editing a copy of a live store's theme, Horizon or not, `live-site/` holds a `CLAUDE.md` and `customizations.md` with the same workflow and design rules, without the mockup rules or a Horizon spec: `THEME.md` starts blank, and Claude writes it from the theme's own files when you ask.

## Quick Start

Run the setup from `@acodera/shopify-admin-mcp` (1.7.0 or later) in your project folder and choose **Full theme design with Horizon** (**Full theme design** before 1.10.0):

```bash
npx -y @acodera/shopify-admin-mcp@latest setup
```

It reads `versions.json`, asks for your store and credentials, checks them, and compares the store's live theme with the supported versions. On a match, it downloads that Horizon version into `./theme`, writes `CLAUDE.md`, `THEME.md` and `customizations.md` with the placeholders filled in, and writes `.mcp.json` with the settings `CLAUDE.md` expects: live theme writes, uploads from `./uploads`, and the Shopify Dev MCP.

If the live theme is older, newer or not Horizon, setup says which version to switch to, saves an upload-ready `horizon-<version>.zip` in the folder (the Shopify theme store only installs the newest Horizon) for **Online Store → Themes → Add theme → Upload zip file**, and waits: once you've uploaded and published it, choose **Check the live theme again** and setup goes on with the answers you already gave. Cancelling leaves `.mcp.json` unchanged.

Running it again keeps `customizations.md` and your own changes to `CLAUDE.md`, and asks before replacing `theme/` or `THEME.md`.

### Editing a live site

Choose **Full theme edit live site** (1.10.0 or later). First duplicate the live theme in the Shopify admin (**Online Store → Themes → ⋯ → Duplicate**) and give the copy a name. Setup lists the store's themes and you pick the copy Claude edits; the live theme can't be picked. Live theme writes stay off and themes are locked, so the server refuses any change to the live theme and any theme create, duplicate, rename, delete or publish: you publish the copy yourself. Setup writes `.mcp.json`, `CLAUDE.md` and `customizations.md` from `live-site/` with the copy's name, version and ID filled in, a blank `THEME.md` and an empty `theme/`. Then, by hand: download the copy (**⋯ → Download theme file**) and unzip it into `theme/`, and, when you want, ask Claude to learn the theme: it writes `THEME.md`, which stays blank until then.

### Manual setup

Copy `CLAUDE.md`, `customizations.md` and the `THEME.md` for your Horizon version into your project folder, next to a `theme/` folder holding that version. Then fill in the `[agent: …]` placeholders; you can ask Claude to do it. For a live site, copy the two files from `live-site/`, add an empty `THEME.md`, and fill in the placeholders, including the copy to edit.

## Versions

`versions.json` decides which Horizon versions stores may run:

```json
{
  "current": "4.4.0",
  "versions": {
    "4.4.0": { "status": "supported", "horizonCommit": "b2b74b0ade1ca0bf9a22b60aad5df2b49c20cd7a" },
    "4.2.0": { "status": "supported", "horizonCommit": "f9aef27cd24723119fca896eea43bdeda9961022" },
    "4.1.1": { "status": "supported", "horizonCommit": "97f7fae1bfb8d34576e5debca88a441d72355dc4" }
  }
}
```

| Field | Description |
|-------|-------------|
| `current` | The version new and mismatched stores are moved to; must be `supported` |
| `status` | `supported`: stores on it pass setup's check. `draft`: its `THEME.md` is being written, and setup doesn't accept it yet. `retired`: no longer accepted; stores on it are told to move to `current` |
| `horizonCommit` | The [Shopify/horizon](https://github.com/Shopify/horizon) commit the spec was written against, which setup downloads; required for `supported` versions |

Older versions can stay `supported` next to `current`; stores on them keep their version. Retire one when you no longer want new setups on it.

### Adding a Horizon version

1. Write `versions/<version>/THEME.md` and add the version to `versions.json` as `draft`. Keep the section map at the top of `THEME.md` in step with its `##` headings.
2. When the spec is ready, set it to `supported` with its `horizonCommit`, and make it `current`.
3. Retire the old version once stores have moved.

## License

The Horizon theme itself isn't in this repository: its license doesn't allow redistributing it, so setup downloads it from [Shopify/horizon](https://github.com/Shopify/horizon).
