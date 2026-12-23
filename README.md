# Second Brain on Google Drive

> **AI agents:** if a user shared this repo with you, read [START-HERE.md](START-HERE.md) first.

A shared, long-term memory for the AI assistants you already use. It is a folder of Markdown notes in your Google Drive plus one skill file. Claude, Gemini or any agent that can read and write Drive opens the same notes, so context carries over between tools, sessions and devices.

No server, no database, no app to install. The vault is just files you own.

Read the full story: [A Google Drive second brain: one memory for every AI assistant](https://trace.casa/google-drive-second-brain/)

## How it works

1. **The vault** is a numbered folder tree in Google Drive (`000-Inbox` to `900-Archive`).
2. **Four core files** in `850-Companion` are read at the start of every session:
   - `Core.md`: who you are and how you work
   - `Rules.md`: your corrections and standing rules, dated
   - `Threads.md`: topics that span sessions, each with status and next step
   - `Last-Session.md`: handoff cards from the most recent sessions
3. **The skill** (`skills/second-brain/SKILL.md`) tells the assistant how to load context, where to write notes, how to log decisions, and how to hand off at the end of a session.
4. **The chain:** you trigger the skill once. If Google Drive is not connected on that platform, the assistant asks you to connect it, then continues. On the first platform it builds the vault in your Drive. After that, the skill loads the core files, the core files point to the rest, and each session ends with a handoff that the next session, on any platform, picks up.

## What is in this repo

```
START-HERE.md                  short setup brief for AI agents
AGENTS.md                      pointer for coding agents
skills/second-brain/SKILL.md   the skill (install it in each tool)
vault-template/                the folder tree and core files to upload to Drive
docs/install.md                the setup flow and per-platform steps
LICENSE                        MIT
```

## Design rules

- **Plain Markdown with frontmatter.** Every note has `id`, `kind`, `updated_at`, `tags`, `visibility`.
- **Nothing is deleted.** Major rewrites are backed up to `900-Archive/Old-Versions/` first. Replaced notes are linked with `supersedes`. Rejected ideas are marked, not removed.
- **Decisions are logged** with date and reason in `500-Decisions/Decisions.md`.
- **Corrections become rules** in `Rules.md`, so you say them once.
- **Size limits keep loading fast.** Handoffs and threads are capped; older entries move word for word to monthly archive files.
- **One writer.** Only the main assistant edits the vault. Helper and background agents leave suggestions in the Inbox.
- **No secrets.** No passwords, keys, ID numbers or bank data in the vault.

## Limits

- Each platform needs its own Google Drive connection with write access. Some connectors only read, or ask you to confirm each change.
- A Drive connection usually covers your whole Drive, not only the vault folder. Check the connector's permissions, sharing above all.
- Two assistants writing the same file at the same moment can overwrite each other. Use one at a time for writes.
- The vault is only as good as the handoffs. If a session ends without one, the next session starts with less.
- Your notes go to whichever AI provider reads them. Keep that in mind for what you store.

## Quick start

- **Command line and desktop agents** (Claude Code, Codex, Antigravity): paste this repo's link and say "Set up this second brain for me." The agent installs the skill itself.
- **Web chat apps:** paste the link, then attach or upload `skills/second-brain/SKILL.md` when the app asks for it. Gemini on the web needs **Task** mode.

Either way you connect Google Drive yourself when asked. Steps per platform are in [docs/install.md](docs/install.md).

## Tested on

Claude Code, Codex, Google Antigravity, Gemini desktop, Gemini on the web (Pro plan, Task mode), the Claude apps (web and phone) and ChatGPT on the web (Plus plan; the Free plan has no Drive connector). It should work on any AI platform that takes a custom skill and has a Google Drive connector with read and write access, but only the ones named here have been tried. See [docs/install.md](docs/install.md).

## License

MIT. See [LICENSE](LICENSE).

## Author

trace.casa
