<!-- Generated from docs/guide by scripts/wiki-sync.mjs. Edit the guide, not this page. -->

# Settings

Open Settings from the app menu. Use the search box at the top. Search clears when you change section. Settings you changed are listed in the "changed" view.

Keyboard shortcuts: **Help > Keyboard shortcuts** opens Settings on Shortcuts. See [Settings deep links](https://github.com/philppplik/somnia/blob/main/docs/SETTINGS-DEEP-LINKS.md).

## Sections

The sidebar groups sections as follows (from `phase1/src/components/Settings.tsx`).

| Group | Sections |
| --- | --- |
| App | General, Appearance, Window (desktop only) |
| Editor | Canvas, Editing, Typography, Code editor |
| Workflow | Projects, Export & Publish, Collaboration, Preview, Shortcuts |
| Power-Ups | AI, Extensions, Frameworks |
| System | Updates, Advanced |
| Other | Modified (what you changed, with import and sync folder), About |

## Where things live

| You want to | Go to | More |
| --- | --- | --- |
| Change theme, glass, opacity, corner radius | Appearance | [Glass](https://github.com/philppplik/somnia/blob/main/docs/GLASS.md), [Window background](https://github.com/philppplik/somnia/blob/main/docs/WINDOW-BACKGROUND.md) |
| Rebind or reset shortcuts | Shortcuts | [Settings deep links](https://github.com/philppplik/somnia/blob/main/docs/SETTINGS-DEEP-LINKS.md) |
| Run models locally with Ollama | AI > Local | [Local AI](Local-Ai) |
| Connect an AI provider or MCP tools | AI | [Agent](https://github.com/philppplik/somnia/blob/main/docs/agent/README.md), [OpenRouter and Ollama](https://github.com/philppplik/somnia/blob/main/docs/agent/using-openrouter-and-ollama.md), [Privacy](https://github.com/philppplik/somnia/blob/main/docs/agent/PRIVACY.md), [MCP client](https://github.com/philppplik/somnia/blob/main/docs/agent/MCP-CLIENT.md) |
| Manage extensions | Extensions | [Extensions](Extensions) |
| Node runtime for framework projects | Frameworks | [Frameworks](Frameworks) |
| Publish settings | Export & Publish | [Deploy](Deploy) |
| Sync settings between machines | Modified | [Sync folder](https://github.com/philppplik/somnia/blob/main/docs/SYNC-FOLDER.md) |
| Live collaboration | Collaboration | [Collaboration](https://github.com/philppplik/somnia/blob/main/docs/collaboration.md) |

The app is translated into en, de, es, fr and pt-BR.

## AI

Use your own key or a local model. Keys are kept in the app's Rust host, not in project files. Cloud providers receive what you send them: read [Privacy](https://github.com/philppplik/somnia/blob/main/docs/agent/PRIVACY.md) first. Sign-in with an account instead of a key: [Auth](https://github.com/philppplik/somnia/blob/main/docs/auth/README.md).

The sync folder syncs project settings and profile or shortcuts, newer wins, and never API keys.

## Settings transfer and performance (Pre-release, beta.4)

- **Export and import setup**: a versioned export, classified by kind. Import offers Merge or Replace with a review step, makes a restore point first and can roll back. Secrets and permissions are never exported.
- **Settings > Advanced > Performance**: studios are kept warm, suspended or evicted to save memory. Session checkpoints let a suspended studio come back where you left it. Layout is restored per studio across restarts.
- **Updates**: on alpha and beta channels the update pill installs signed pre-release builds in the app.
