# gellify-claude

Central repository for Gellify's Claude skills and plugins.

## Structure

- `code/` — Plugins for Claude Code (CLI and Desktop). Distributed automatically via managed settings.
  - `engineering/` — Skills for the engineering team
  - `devops/` — Skills for the devops team
- `chat/` — Skills for claude.ai and Claude Desktop chat. Each skill folder must be zipped individually and uploaded manually via Organization Settings > Skills.
  - `functional/` — Skills for the functional team
  - `marketing/` — Skills for the marketing team

## How skills are distributed

### code/ — automatic via GitHub

Skills inside `code/` are packaged as plugins and distributed automatically to all developers via Claude Code managed settings. The admin configures the repository reference once in claude.ai → Admin Settings → Claude Code → Managed settings. From that moment:

- **Claude Code Desktop**: plugins are received automatically at login, no action needed.
- **Claude Code CLI**: one-time manual install required, then updates are automatic.

Every time a `SKILL.md` is updated and merged to `main`, Claude Code on every developer's machine receives the update automatically within one hour (hourly polling). No admin intervention needed.

### chat/ — manual zip upload

Skills inside `chat/` are distributed manually. Each skill folder must be zipped individually (one zip per skill) and uploaded by the admin via claude.ai → Organization settings > Skills. Once uploaded, the skill is immediately available to all users in claude.ai and Claude Desktop chat.

Every time a skill is updated, the admin must re-zip the skill folder and upload it again. There is no automatic sync for this surface today.

| | **code/** | **chat/** |
|---|---|---|
| Target surface | Claude Code Desktop and CLI | claude.ai and Claude Desktop chat |
| Distribution | Automatic via GitHub + managed settings | Manual zip upload via Organization Settings |
| Updates | Push to `main` → all developers within 1 hour | Admin must re-zip and re-upload |
| Automation | ✅ Native | ❌ Not available today |

## Managed settings JSON (admin)

```json
{
  "extraKnownMarketplaces": {
    "gellify-tools": {
      "source": {
        "source": "github",
        "repo": "gellify/gellify-claude"
      }
    }
  },
  "enabledPlugins": {
    "engineering@gellify-tools": true,
    "devops@gellify-tools": true
  }
}
```

## How to update a chat skill

1. Edit the `SKILL.md` in the relevant folder
2. Open a PR, review, merge to `main`
3. Zip the skill folder: `zip -r skill-name.zip skill-name/`
4. Upload the zip via claude.ai → Organization settings > Skills

## Deployed skills

| Skill | Surface | Version | Last deployed |
|---|---|---|---|
| code-review | Claude Code | - | - |
| write-tests | Claude Code | - | - |
| deploy-checklist | Claude Code | - | - |
| write-spec | Chat | - | - |
| brand-voice | Chat | - | - |
| gellify-to-cards | Chat | 0.2.0 | 2026-06-05 |