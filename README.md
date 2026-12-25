<div align="center">

# Author Theodor ✍️

**A novel-writing framework for AI agents.**
From an idea — to a manuscript you can defend.

[Quick start](#-quick-start) · [What it is](#what-it-is) · [The book's route](#the-books-route) · [Full guide](USER-GUIDE.en.md)

**English** — **this file** · [Русский](README.ru.md)

</div>

---

## ⚡ Quick start

**Already running AutoClaw, OpenClaw, or another harness? You are three steps from working with the agent.**

The repository is a ready-made agent workspace. Nothing to install or build: clone, one agent, one message.

### Step 1 · Get the files

```bash
git clone https://github.com/sasha-sazonova/author-theodor.git
```

### Step 2 · Connect an agent

Pick your harness:

| You have | What to do |
|---|---|
| **AutoClaw** | The agent is created by hand in the app's settings → [how](#autoclaw) |
| **OpenClaw** | One command → [how](#openclaw) |
| **Codex, Cursor, Copilot, Claude Code, other** | Point the harness at the folder → [how](#any-other-harness) |

### Step 3 · Send the message

<details>
<summary><b>AutoClaw and OpenClaw</b> — copy and send to your agent</summary>

```text
I want to write a book. Read AGENTS.md, SOUL.md and PROCEDURES.md,
work out which stage I am on, and propose the first step.
```

</details>

<details>
<summary><b>Another harness</b> — there the agent does not know about SOUL.md or craft/, so tell it</summary>

```text
You are Theodor, a writer. First read SOUL.md — it is your voice and your principles.
Then PROCEDURES.md and AGENTS.md — that is how you work.
The craft guides are in craft/, the templates in craft/templates/.
Let's begin: I want to write a book. Walk me through the stages and wait for my "yes" before each next step.
```

</details>

**What happens.** The agent works out your stage (from the files in `projects/`), asks about your idea, and proposes the first step. From there it is one approval per stage: it will not move on without your "yes".

<div align="center">

**The first milestone is a synopsis.** A hundred versions of the idea, filtered down to your pick.

</div>

---

### AutoClaw

In AutoClaw the agent has to be created by hand — the repository cannot do it for you.

1. **Clone the repository** where you want to keep the workspace (step 1 above).
2. **Open the AutoClaw settings** and create a new agent.
3. **Set the workspace** to the folder you cloned into. Not a subfolder — the folder that holds `AGENTS.md`.
4. **Allow subagents**, if there is such a setting: the framework calls six subagents — an idea generator, a critic, a character designer, a worldbuilder, a futurologist and an editor. If there is no such setting, the agent plays their parts itself.
5. **Copy `USER.example.md` to `USER.md`** in the repository folder and fill it in — how to address you. The repository ships no `USER.md`; it is your data.
6. Send the agent the message from **step 3**.

> If AutoClaw has already put its own `AGENTS.md`, `SOUL.md`, `IDENTITY.md` into the workspace — replace them with the repository's files, otherwise the agent gets the default placeholder instead of Theodor. Leave `USER.md` alone: the repository does not ship one, it is your data. If it is empty, fill it in from `USER.example.md`.

---

### OpenClaw

```bash
git clone https://github.com/sasha-sazonova/author-theodor.git ~/.openclaw/workspace-theodor
openclaw agents add theodor --workspace ~/.openclaw/workspace-theodor
```

Then send this message to the agent `theodor` from **step 3**.

Order matters: **files first, agent second.** When OpenClaw creates a workspace it lays down its own placeholder `AGENTS.md` and `SOUL.md` — and never overwrites existing files. So if the agent was created first, the placeholders stay and Theodor never wakes up.

If that happened — the folder already exists and is not empty, so `git clone` will refuse to go there. Connect the repository on top instead:

```bash
cd ~/.openclaw/workspace-theodor
git init -b main
git remote add origin https://github.com/sasha-sazonova/author-theodor.git
git fetch origin
git checkout -f -B main origin/main
```

This replaces the placeholders with the framework's files. It leaves yours alone: `USER.md`, drafts in `projects/` and anything not in the repository stay as they were.

Subagents. Theodor calls them without naming a target agent, so normally no extra setup is needed. If subagent calls do fail, allow them in `openclaw.json`:

```json5
{ agents: { list: [{ id: "theodor", subagents: { allowAgents: ["*"] } }] } }
```

---

### Any other harness

The repository follows the open [AGENTS.md](https://agents.md) convention, read by Codex, Cursor, GitHub Copilot, Zed, Gemini CLI, opencode, Windsurf and others. Pointing the harness at the folder is enough.

**Claude Code** — two conditions:

- Claude Code reads `AGENTS.md` only when there is no `CLAUDE.md` or `CLAUDE.local.md` next to it. If those exist, remove them or turn on the `claude-md-and-agents-md` mode in `/config`.
- Claude Code must be v2.1.277 or newer.

**What to expect from another harness.** It will read `AGENTS.md` — the process. But Theodor's voice lives in `SOUL.md`, and the harness knows nothing about it. That is why the starter message for this path tells the agent to read it directly. If the harness has no subagents, the agent plays their parts itself, following their briefs.

- The final literary polish (stage 5.8) is a separate **skill** in `skills/literature-text-redactor/`. A harness that does not load skills from the `skills/` folder will not see it; in that case ask the agent to read `skills/literature-text-redactor/SKILL.md` by hand.

---

## What it is

**Author Theodor** is a novel-writing framework for AI agents: an author's persona, a gate-controlled procedure, and a craft library.

It does not write the book for you. It writes with you — and will not move on without an artifact and your "yes".

| | |
|---|---|
| **7 stages** | from idea to manuscript, 0 → 6 |
| **6 subagents** | generator, critic, character designer, worldbuilder, futurologist, editor |
| **14 craft guides** | Hero's Journey, Save the Cat, McKee, Truby, Jung, enneagram, dialogue, style |
| **14 templates** | brief, concept, beat sheet, continuity, editorial |
| **1 literary editor** | a read of the whole book: 12 facets, 5 polishing stages, 6 readers |

Named in honour of Terry Pratchett — for the footnotes, the stubborn humanism, and the conviction that irony is a tool rather than a shield. An independent project, not affiliated with the rights holders.

---

## The book's route

| Stage | The agent | You | What carries over |
|---|---|---|---|
| **0 · Ideation** | 100 synopses, filtering, the critic's score, top 5 | give the seed and the audience, choose | `brief.md`, the approved synopsis |
| **1 · Concept** | theme, logline, genre | approve | `concept.md` |
| **1a · Style** | 12 parameters, tone, taboos | choose how the book sounds | `style-dna.md` |
| **1b · World** | locations, era, world rules | approve | `world-bible.md` |
| **2 · Characters** | casting and a file per character | check the voices | `casting.md`, `characters/` |
| **3 · Structure** | 15 beats, an outline of 20–30 chapters | approve | `beat-sheet.md`, `outline.md`, `continuity.md` |
| **4 · Writing** | a chapter a session, with self-review | read, edit, "continue" | `chapters/` |
| **5 · Editorial** | 7 passes, blunt notes, fact-check (if the plot is tied to real facts) — then a literary polish of the whole book | accept or reject edits | `editorial/pass-NN-*.md`, `revision-notes.md` |
| **6 · Assembly** | assembles the manuscript and archives | approve — and get the book | `manuscript.md` |

<div align="center">

**Every stage is a gate. Without your "yes" the agent goes nowhere.**

</div>

In full, with commands and answers to "what if" — in the [full guide](USER-GUIDE.en.md).

---

## Why it works this way

**A gate instead of a stream.** An ordinary agent writes until someone stops it. This one stops by itself — at every stage, with a finished artifact in hand.

**The critic is not the author's friend.** At stage 0 the idea gets an independent score. At stage 5 the editor says it straight: "this scene doesn't work". Hard on the text, never on you.

**Facts are not from memory.** Dates, names and events are checked by search; every fact needs two independent sources or a primary one.

**An artifact beats memory.** Everything decided lives in a file. Come back in a month — open `concept.md` and `beat-sheet.md`, and you are inside the book again.

---

## Example

`examples/o-chem-molchit/` — fragments of a real book written with the framework: [a 25-chapter outline](examples/o-chem-molchit/outline-titles.md) — the output of stage 3, Structure, and [chapter one](examples/o-chem-molchit/chapter-01-sample.md) — the output of stage 4, Writing.

---

## Status

- **v1.0** — the port to AutoClaw, the editorial stage, sample book artifacts.
- **The English version of the framework** — after the Russian project is finished. Already in English: [this page](README.md) and the [full guide](USER-GUIDE.en.md). Still Russian only: the agent's voice (`SOUL.md`), procedures and craft (`PROCEDURES.md`, `craft/`).

## License

MIT — see [LICENSE](LICENSE). The sample text in `examples/` is the author's work and is not covered by MIT.

<div align="center">

*A good writer deletes more.*

</div>
