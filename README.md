# QuickStage for AI assistants

AI virtual staging for real-estate listing photos, as an MCP server and plugin for ChatGPT, Claude, Gemini, Codex, Cursor and more.

QuickStage plugin version 0.2.10. This folder has the files that connect QuickStage to ChatGPT, Claude Code, Gemini CLI and other AI apps.

## What it does

QuickStage puts furniture into photos of empty rooms, so a vacant listing looks like a home. You send a real photo of the room and get the same room back, furnished in the style you chose. It works from your photo; it does not make up a room from a description.

## What QuickStage can and can't do

### Can

- Check your credits and your QuickFix balance.
- Show every style before you pick, with example photos of the core styles (international examples coming).
- Stage a photo of a room with furniture and decor in the style you choose.
- Brighten an outdoor photo (Curb Appeal) or turn it into an evening shot (Twilight).
- Follow your wishes, like “add more plants” or “use a queen bed”.
- Work with rooms that already have furniture: keep it, and tidy up as much as you choose.
- Match the same furniture across 2 to 4 photos of one empty room (Multi-angle, available on eligible connections only).
- Fix a staged room in plain words, like “make the sofa smaller” (QuickFix).
- Check a photo before staging, using no credits: too small, dark, blurry or tinted.
- Give you a download link for each finished photo. Ask for a fresh link any time.
- Resize a finished photo for your MLS and add a “Virtually Staged” label, using no credits.
- Ask before every credit it uses.

### Can't

- Buy credits or change a subscription.
- Remove or swap furniture that's already in the room (yet).
- Use QuickFix on outdoor photos or on photos staged on the website.
- Make up a room from a description: it needs your real photo.
- Promise a perfect result: always compare with your original.
- Take a photo straight from your phone or computer: your assistant needs a direct link to the picture.

## MCP server address

https://www.quickstage.io/api/mcp

## Before you start

- A QuickStage email with staging credits.
- Your listing photos. In ChatGPT and hosted Codex you can attach photos or use supported local files. In Claude Code, Gemini CLI and other apps, give each photo as a direct HTTPS link to the picture itself. See "What QuickStage can and can't do" above.

## Install

### ChatGPT

Open https://www.quickstage.io/integrations/chatgpt and follow the steps on that page.

### Claude Code

From a terminal, run these two commands:

```sh
claude plugin marketplace add aviq777/quickstage-virtual-staging
claude plugin install quickstage@quickstage
```

Start Claude Code, run `/mcp`, choose `plugin:quickstage:quickstage` and authenticate. A browser window asks for your QuickStage email and the 6-digit code QuickStage emails you.

### Gemini CLI

Gemini CLI installs from a folder on your computer, so clone the repository first, then install from its `gemini-cli` folder:

```sh
git clone https://github.com/aviq777/quickstage-virtual-staging
gemini extensions install ./quickstage-virtual-staging/gemini-cli
```

### Codex, Cursor, VS Code, OpenCode and Muse

Each app has an example settings file in the `connectors/config` folder: `codex.config.toml`, `cursor.mcp.json`, `vscode.mcp.json`, `opencode.json` and `muse.settings.json`. Use the file for your app and follow that app's help for adding a server. See `connectors/README.md` for the full list.

The Codex configuration (`codex.config.toml`) is experimental and has not yet been verified against the production QuickStage connection. If sign-in fails, use the support link under Help below, or stage from quickstage.io instead.

## Try it

Say what you want in plain words, for example "Stage these two empty bedrooms in Scandinavian style", and paste the photo links.

## Help

- Website: https://www.quickstage.io
- Support: https://www.quickstage.io/support
- Privacy: https://www.quickstage.io/privacy

## What is in this folder

- `connectors/` - setup files for each app
- `chatgpt/` - the ChatGPT plugin file, icon and skill copy
- `.claude-plugin/` and `plugins/quickstage/` - the Claude Code plugin
- `gemini-cli/` - the Gemini CLI extension
- `skills/` - the stage-property-photo instructions
- `CHANGELOG.md` - what changed in each version
- `LICENSE` - Apache License 2.0
- `NOTICE` - the name and logo exception

## License

The files in this repository are licensed under the Apache License 2.0, except the QuickStage name and the logo artwork (`chatgpt/assets/icon.png` and `plugins/quickstage/assets/icon.png`). The name and logo are not licensed under Apache-2.0. Permission is granted to copy and redistribute these two icon files, unmodified, only as part of this plugin. No trademark rights are granted, and all other rights in the name and logo are reserved. The plugin only works with a QuickStage account; this repository contains no QuickStage server code.
