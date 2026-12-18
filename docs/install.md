# Install

You need two things on each AI platform you want to use:

1. **The skill:** one file, `skills/second-brain/SKILL.md`.
2. **Google Drive connected** in that platform, with permission to create and edit files.

The vault itself is created once, in your Google Drive, by the assistant on first run. Every other platform finds the same vault.

The author has tested this flow on Claude Code, Google Antigravity, Gemini desktop, the Claude apps and ChatGPT on the web (Plus plan). Every other step below comes from the vendor's own documentation, linked under each platform, and is marked where the docs do not confirm it.

## The flow

1. **Install the skill** on the platform (see the list below). On agents that can write files, you can paste this repo's link and ask the assistant to install the skill for you. It reads [START-HERE.md](../START-HERE.md) first.
2. **Call it.** Say "load my second brain" or call the skill by name.
3. **Connect Drive if asked.** If Google Drive is not connected on that platform yet, the assistant tells you. Open the platform's connector, plugin or extension settings, add Google Drive and authorize it. Then tell the assistant to continue.
4. **First platform only:** the assistant creates the `Second Brain` folder tree and core files in your Drive, asks you three short questions for `Core.md`, and writes `VAULT-MAP.md` so later sessions skip the search.
5. **Every other platform:** repeat steps 1 to 3. The assistant finds the existing vault and loads it. No second vault is created.

## Daily use

1. Open a new chat after setup, once the skill is installed.
2. Call the skill with any message, even "hi" (for example **@** plus the skill's name on ChatGPT, or **/** on Gemini).
3. The assistant reads the skill, opens your vault in Drive, follows the core files and starts by telling you where you left off.
4. At the end of a piece of work, say "write the handoff". The next session, on any platform, starts from that card.

## Which platforms work

It should work on any AI platform that lets you upload a custom skill and has a Google Drive connector that can read and write files. The platforms marked "tested by author" below are the only ones the author has run it on.

## Getting the files for an upload

Chat apps need you to upload the skill yourself. Do not upload GitHub's "Download ZIP" of the whole repo; the app expects the skill alone.

- **Single file (Gemini, ChatGPT):** open `skills/second-brain/SKILL.md` on GitHub and use the download button to save just that file.
- **Folder ZIP (Claude):** make a ZIP of the `skills/second-brain` folder only, so the ZIP holds a folder named `second-brain` with `SKILL.md` inside.

## Platforms

Status labels:
- **Tested by author:** the author runs the vault from this platform.
- **Not yet tested:** the steps come from the vendor's docs, but the author has not run this flow there.
- **Unconfirmed:** the vendor's docs do not describe this step, or the page could not be checked.

### Claude Code (tested by author)
- Skill: copy `skills/second-brain/` to `~/.claude/skills/second-brain/` (all projects) or `.claude/skills/second-brain/` inside one repo.
- Drive: add Google Drive as a connector, then authorize.
- Docs: https://code.claude.com/docs/en/skills

### Google Antigravity (tested by author)
- Skill: copy `skills/second-brain/` to `~/.gemini/config/skills/second-brain/` (global) or `<workspace>/.agents/skills/second-brain/` (one workspace).
- Drive: add Google Drive in the plugin or connector settings, then authorize.
- Docs: https://antigravity.google/docs/skills

### Gemini CLI (not yet tested)
- Skill: copy `skills/second-brain/` to `~/.gemini/skills/second-brain/`, or run `gemini skills install` with this repo's URL.
- Docs: https://geminicli.com/docs/cli/using-agent-skills/

### Claude apps: web, desktop and phone (tested by author)
- Before you start, turn on code execution: **Settings > Capabilities > Code execution and file creation** (called **Create and edit files** in newer layouts). On Team and Enterprise plans an owner turns skills on first.
- Skill, on the web: open **Plugins** in the sidebar, choose **Add**, then **Upload plugin**, and pick the ZIP of the `second-brain` folder. It then shows under **Your plugins**. In the older sidebar the path is **Customize > Skills > + > Create skill > Upload a skill**. The folder name must match the skill name, `second-brain`.
- The author uses the same skill from the phone app. Uploading a skill from the desktop or phone app is not described in the docs, so that step is unconfirmed.
- Drive: in a chat, open the **+** menu, then **Connectors**, and connect Google Drive. On Team and Enterprise plans an owner enables it first. Claude's Drive connector can create folders and upload files, and can move or trash only files it created.
- Docs: https://support.claude.com/en/articles/12512180-use-skills-in-claude and https://support.claude.com/en/articles/10166901-use-google-workspace-connectors

### Gemini: web, desktop and phone (tested by author on desktop)
- Skill: on gemini.google.com, open **Customise** in the sidebar (under **More** on some layouts), then **Skills**, **Create**, **Upload**. Upload `SKILL.md`, review it, then choose **Create**. You must be 18 or older and signed in. Skills then work on the web, the Mac app and the phone app.
- Call it by typing **/** and picking the skill, or let Gemini use it when it fits.
- Drive: open **Customise** (or **More**), then **Connectors**, and add Google Drive. Connected apps do not work while Keep Activity is turned off. Whether Gemini's Drive connection can create and edit files for this flow is unconfirmed.
- Gems: Google says Gems leave personal accounts in November 2026 and move to skills, so use a skill, not a Gem, as the fallback.
- Docs: https://support.google.com/gemini/answer/17094296, https://support.google.com/gemini/answer/18977944, https://support.google.com/gemini/answer/13695044 and https://support.google.com/gemini/answer/15146780

### ChatGPT on the web (tested by author on Plus)
- Plan: tested on Plus. The Free plan has no Google Drive connector, so the flow does not work there. Pro, Business and other plans are not yet tested.
- Skill: upload it on ChatGPT's skill screen. In the author's test it accepted a single `SKILL.md`, a `.zip` or a `.skill` file and installed the skill for the whole account. A workspace admin can also upload a plugin ZIP in the admin console under **Plugins > Add > Upload plugin**.
- Call it with **@** and the skill's name.
- Fallback: paste the text of `SKILL.md` into a ChatGPT project's instructions. The exact screen is unconfirmed, because the help page could not be checked.
- Custom GPTs: OpenAI is retiring them in favor of plugins, so a custom GPT is not a good long-term home for this skill.
- Drive: connect the Google Drive app. In the author's test ChatGPT read the vault and wrote to it. Per OpenAI's help page, writing needs the matching Google permissions, must be available in your workspace, and ChatGPT may ask you to confirm each change.
- Docs: https://help.openai.com/en/articles/20001256-plugins-in-chatgpt, https://help.openai.com/en/articles/20001519, https://academy.openai.com/public/clubs/work-users-ynjqu/resources/skills and https://help.openai.com/articles/10929079

### Codex (not yet tested)
- Has a Google Drive connector. Install the skill the way Codex expects skills, then follow the flow above.

### Other tools
Any assistant that can read a `SKILL.md` and has read and write access to Google Drive should work. Not yet tested.

## Without the assistant: manual setup

If you prefer to build the vault yourself, create a `Second Brain` folder in Google Drive and upload the contents of `vault-template/`, keeping the folder structure (skip `optional/` unless you want it). Then fill in a few lines of `850-Companion/Core.md`. On first run the assistant writes `VAULT-MAP.md` with the Drive IDs.

Uploaded `.md` files stay plain text in Drive. If your platform's Drive tool creates Google Docs instead, that also works; see section 9 of the skill.
