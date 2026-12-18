# Install

You need two things on each AI platform you want to use:

1. **The skill:** one file, `skills/second-brain/SKILL.md`.
2. **Google Drive connected** in that platform, with permission to create and edit files.

The vault itself is created once, in your Google Drive, by the assistant on first run. Every other platform finds the same vault.

## The flow

1. **Install the skill** on the platform (see the list below). On most platforms you can also paste this repo's link and ask the assistant to install the skill for you.
2. **Call it.** Say "load my second brain" or call the skill by name.
3. **Connect Drive if asked.** If Google Drive is not connected on that platform yet, the assistant tells you. Open the platform's connector, plugin or extension settings, add Google Drive and authorize it. Then tell the assistant to continue.
4. **First platform only:** the assistant creates the `Second Brain` folder tree and core files in your Drive, asks you three short questions for `Core.md`, and writes `VAULT-MAP.md` so later sessions skip the search.
5. **Every other platform:** repeat steps 1 to 3. The assistant finds the existing vault and loads it. No second vault is created.

At the end of a piece of work, say "write the handoff". The next session, on any platform, starts from that card.

## Platforms

Status labels:
- **Tested by author:** the author runs the vault from this platform.
- **Not yet tested:** the platform has a Google Drive connector, but the author has not run this flow there.

### Claude Code (tested by author)
- Skill: copy `skills/second-brain/` to `~/.claude/skills/second-brain/` (all projects) or `.claude/skills/second-brain/` inside one repo.
- Drive: add Google Drive as a connector, then authorize.
- Docs: https://code.claude.com/docs/en/skills

### Google Antigravity (tested by author)
- Skill: copy `skills/second-brain/` to `~/.gemini/config/skills/second-brain/` (global) or `<workspace>/.agents/skills/second-brain/` (one workspace).
- Drive: add Google Drive in the plugin or connector settings, then authorize.
- Docs: https://antigravity.google/docs/skills

### Gemini desktop (tested by author)
- Skill: ask the assistant to install it from this repo, or add it through the app's own settings.
- Drive: connect Google Drive in the app's settings, then authorize.
- If you use Gemini CLI instead: copy `skills/second-brain/` to `~/.gemini/skills/second-brain/`, or run `gemini skills install` with this repo's URL. Docs: https://geminicli.com/docs/cli/using-agent-skills/

### Claude apps: web, desktop and phone (tested by author)
- Skill: add it as a custom skill in the app.
- Drive: connect Google Drive under connectors, then authorize.
- This is the route that gives the same memory on a phone.

### Codex (not yet tested)
- Has a Google Drive connector. Install the skill the way Codex expects skills, then follow the flow above.

### ChatGPT (not yet tested)
- Has a Google Drive app. Per OpenAI's help page, creating and updating files needs the matching Google permissions, must be available in your workspace, and ChatGPT may ask you to confirm each change.
- Docs: https://help.openai.com/articles/10929079

### Other tools
Any assistant that can read a `SKILL.md` and has read and write access to Google Drive should work. Not yet tested.

## Without the assistant: manual setup

If you prefer to build the vault yourself, create a `Second Brain` folder in Google Drive and upload the contents of `vault-template/`, keeping the folder structure (skip `optional/` unless you want it). Then fill in a few lines of `850-Companion/Core.md`. On first run the assistant writes `VAULT-MAP.md` with the Drive IDs.

Uploaded `.md` files stay plain text in Drive. If your platform's Drive tool creates Google Docs instead, that also works; see section 9 of the skill.
