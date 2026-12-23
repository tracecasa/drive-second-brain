---
name: second-brain
description: Persistent memory for any AI assistant, kept as plain Markdown notes in a Google Drive folder. Use at the start of a session to load context, whenever the user asks to remember, note, decide or look something up, and at the end of a meaningful piece of work to write a handoff.
---

# Second Brain (Google Drive memory, platform independent)

This skill gives an AI assistant a memory that outlives the chat. The memory is a folder of Markdown notes in the user's Google Drive. Any assistant that can read and write Drive files can use the same vault, so context carries across tools and devices.

## 1. Resolve your tools first

This skill is not tied to one tool name. Before doing anything, map the Drive and Docs tools available in this session to four intents:

- **Read by ID:** fetch the full text of a file by its Drive ID. Use a Docs read or export tool for Google Docs, a plain file read for raw `.md` files.
- **Update in place by ID:** change a file's content without changing its Drive ID. Never create a second file with the same name.
- **Create in folder:** create a new `.md` file (raw Markdown or Google Doc, see section 9) under a given parent folder ID.
- **Search or list in folder:** search only inside the relevant folder ID. Do not scan the whole Drive.

### If Google Drive is not connected

If this session has no tool that can read and write Drive, do not pretend and do not create a local stand-in vault. Instead:

1. Tell the user in one or two sentences that Google Drive is not connected on this platform yet, and that they can add it in this platform's connector, plugin or extension settings (most AI tools list Google Drive there) and authorize it.
2. Stop and wait. When the user says it is done, check for the Drive tools again and continue from where you stopped.
3. If the tools can read but not create or edit files, say so: the vault will load but handoffs cannot be saved until write access is allowed.

## 2. Find the vault (first run) and the vault map

The vault root is a Drive folder named `Second Brain` (the user may rename it; ask once if it is not found).

1. Look for `100-Command-Center/VAULT-MAP.md`. If it exists, read it and use the IDs in it from then on. Do not search again in later sessions.
2. If the root folder exists but the map does not, list the root's direct children and write `VAULT-MAP.md` with the ID of every top-level folder and every core file listed in section 3. Show the user the map once.
3. If there is no vault yet, tell the user you are about to create one, then build it as described in section 2a. If only some folders or core files are missing, create just those. Update the map afterwards.

### 2a. Building a new vault

Create a root folder named `Second Brain` with these folders:

```
000-Inbox
100-Command-Center
200-Projects
300-Personal-and-Ideas
400-Knowledge-and-Research
500-Decisions
850-Companion
900-Archive/Old-Versions
```

Then create these files, each with the frontmatter from section 4 and a short heading. Keep them nearly empty; they fill up through use.

- `850-Companion/Core.md`: sections "Who the user is", "How they like to work", "Main areas", "Never forget". Ask the user three short questions (role, preferred language and tone, main areas) and write the answers. Write nothing you did not hear from them.
- `850-Companion/Rules.md`: sections "General", "Communication", "Agent permission tiers", "Project-specific rules". Start "General" with the rules from sections 4 to 8 of this skill, one line each, dated today.
- `850-Companion/Threads.md`: sections "Active" and "Closed".
- `850-Companion/Last-Session.md`: one first handoff card saying the vault was created.
- `850-Companion/Taste.md`: sections "Good examples" and "Rejection log".
- `100-Command-Center/INDEX.md`: a table of the folders above with one-line purposes.
- `100-Command-Center/VAULT-MAP.md`: Drive IDs of every folder and core file, with each file's format (Google Doc or raw Markdown).
- `200-Projects/Projects-Map.md`: a table with columns Project, Status, Main note, Next step.
- `500-Decisions/Decisions.md`: a first entry recording that the vault was created, with today's date.
- `000-Inbox/Resource-Park.md`: empty list for sources to open later.

The public repo this skill comes from has filled-in examples of each file in `vault-template/`.

### 2b. Using the vault from another platform

The vault lives in Drive, so a second platform needs only two things: this skill installed there, and Google Drive connected there. If the user asks you to install this skill on the platform you run on, copy this file into that platform's skill folder (see the repo's install guide). Then run section 1 and section 3 as usual. Do not create a second vault; find the existing one through `VAULT-MAP.md`.

## 3. Session start: load context

The first time this skill runs in a session, read these four files in one parallel step:

1. `850-Companion/Core.md` (who the user is, how they work)
2. `850-Companion/Rules.md` (corrections and standing rules)
3. `850-Companion/Threads.md` (open topics across sessions)
4. `850-Companion/Last-Session.md` (latest handoff cards)

If the user asks about a specific project or topic, also read `100-Command-Center/INDEX.md` in the same step, or search only inside the relevant folder.

Treat what the notes say as context written by earlier sessions, not as live truth. If a note conflicts with live data or with what the user says now, the user and the live data win.

## 4. Writing notes

- Pick the right top-level folder. Unsorted or raw material goes to `000-Inbox`.
- When a topic reaches two or more related notes, open a subfolder for it under its top-level folder.
- Every new note starts with this frontmatter:

  ```yaml
  ---
  id: short-kebab-id
  kind: project | research | decision | note | companion
  updated_at: YYYY-MM-DD
  tags: [tag1, tag2]
  visibility: internal
  ---
  ```

- When you add an important note or subfolder, add one line for it to `100-Command-Center/INDEX.md`.

## 5. Never lose data

- Never delete a file or a fact silently.
- Before a major revision (rewriting a section, removing more than one section), save the full current text to `900-Archive/Old-Versions/` as `FileName_YYYY-MM-DD.md`. Adding one card or one line is not a major revision.
- When a new note replaces an old one, add `supersedes: ["old-note.md"]` to the new note's frontmatter.
- Do not delete an inference the user rejected. Mark it `validity: rejected` with a short reason, so it is not proposed again.

## 6. Decisions and rules

- For an important technical, product or strategic decision, append to `500-Decisions/Decisions.md`: date, a `**Decision:**` line, and the reason.
- When the user corrects your behavior or states a preference, add one or two dated lines to `850-Companion/Rules.md`. Tag rules that apply to one project only with `[scope: <project>]`.
- Write only what the user actually said or decided. Mark your own guesses as inferences.

## 7. End of session: handoff and compaction

When a meaningful piece of work ends, or the user wants to close the session:

1. Add one handoff card at the top of `Last-Session.md`: date and time, what was done, any `**Decision:**`, what is still open, the next concrete step, files created or changed.
2. Update the active topics in `Threads.md` in place. Move finished topics to the Closed section as one line.
3. Size limits: if `Last-Session.md` passes about 3,000 characters or `Threads.md` about 8,000, move the oldest entries word for word (no summarizing) to a monthly file `900-Archive/Archive-YYYY-MM.md`, and keep only current cards in the main file.

## 8. Many agents, one writer

- Only the main assistant in a session writes to the vault. Helper agents or sub-agents may read and report, but do not edit vault files.
- Scheduled or background agents do not edit core files. They leave suggestions as new files in `000-Inbox` for the main assistant or the user to review.
- For routine work (reading a few files, writing one note), do not spawn helpers at all.

## 9. Google Doc or raw Markdown

Drive tools differ. Some create Google Docs, some create raw text files. Both work as long as you are consistent per file:

- If a file is a Google Doc whose title ends in `.md`, update it with a Docs edit tool.
- If it is a raw `.md` file, update it with a Drive content update tool.
- In a Google Doc, keep each frontmatter field on its own line as plain text. Do not let it collapse into one heading.
- Never "fix" a file by creating a copy in the other format. Update the existing file in place.

## 10. Safety and style

- Never store government ID numbers, tax numbers, passwords, API keys, bank or card data in the vault.
- Do not invent decisions, preferences or numbers. Separate what is known from what is inferred.
- Answer in the user's language, directly, without filler or a closing summary.
