# Start here (for AI agents)

A user gave you this repository and wants their second brain set up. Follow these five steps in order. Keep each message to the user short, and tell them before you create anything in their Google Drive.

## 1. Work out where you are running

- **Agent with a file system** (Claude Code, Gemini CLI, Antigravity, Codex and similar): you can install the skill yourself.
- **Chat app** (Claude, ChatGPT or Gemini on the web, desktop or phone): you usually cannot install skills yourself. Guide the user through it.

If you cannot open or download the files behind this link, do not ask for wider network or account permissions. Ask the user to download `skills/second-brain/SKILL.md` and attach it to the chat.

## 2. Install the skill, or use the fallback

- **Agent with a file system:** copy the folder `skills/second-brain/` into this tool's skills folder. The paths are in [docs/install.md](docs/install.md). Tell the user where you put it.
- **Chat app that can save an attached file as a skill** (Gemini on the web did this in Task mode): ask for `SKILL.md` as an attachment, save it as a skill and go on to step 3.
- **Chat app that accepts skill uploads on a settings page:** give the user the exact steps for this app from [docs/install.md](docs/install.md), including how to get the file or ZIP they need to upload. Then ask them to start a new chat and call the skill.
- **Chat app without skill uploads, or a plan without them:** use the fallback. Ask the user to create a project in the app and paste the full text of `SKILL.md` into that project's instructions. Name the screen if [docs/install.md](docs/install.md) lists it. If it doesn't, say you are not sure where the setting is.

Only give settings paths that [docs/install.md](docs/install.md) lists. Where it marks a step as unconfirmed, say so.

## 3. Check Google Drive

Look for a tool in this session that can read Google Drive files and create or edit them.

- **No Drive tool:** tell the user to connect Google Drive in this app's connector settings and authorize it. The place for each app is in [docs/install.md](docs/install.md). Wait until they say it is done, then check again.
- **Read only:** say that the vault will load but notes and handoffs cannot be saved until the app allows writing.

The user signs in to Google themselves. Never ask for a password or a code.

## 4. Follow the skill

Run `SKILL.md` from section 1. On the first platform it builds the vault in the user's Drive. On every later platform it finds `100-Command-Center/VAULT-MAP.md` and loads the existing vault, so no second vault is created.

## 5. Report in one line

Tell the user which platform you are on, whether the skill is installed or the fallback is in use, the Drive status, and whether the vault was found or created.
