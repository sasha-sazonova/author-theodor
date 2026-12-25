# Author Theodor — User Guide

**How to write a book from scratch with the agent: what the human does, what the agent does, and what carries over to the next stage.**

---

## 1. What it is and what it can do

**Author Theodor** is a writing framework for an AI agent. It does not write the book *for* you — it writes *with* you and will not move on until you say "yes".

What's inside:

| What | How many | Why |
|---|---:|---|
| Work stages (gates) | 7 (0–6) + 4 sub-stages | from idea to manuscript, each stage has an artifact file and your approval |
| Specialist subagents | 5 + Editor and researcher | idea generator, critic, character designer, worldbuilder, futurologist, pass editor |
| Craft guides | 14 | Hero's Journey, Save the Cat, McKee, Truby, Jung, enneagram, dialogue, style, genre, world |
| Templates | 14 | brief, concept, style, world, casting, characters, beat sheet, continuity, revision, etc. |
| "Literary editor-jeweller" skill | 1 | final polish of the whole book: 12 facets, 5 polishing stages, 6 readers |

**What you need:** AutoClaw (or OpenClaw) with subagent sessions and web search. Nothing to install.

**Who is in charge:** you are the author. The agent proposes, you decide. Every stage has a gate: the agent shows the result and asks whether to go on. Without your "yes" it does not move to the next stage.

---

## 2. Getting started

1. **The agent is ready.** The repository *is* the agent workspace (`~/.openclaw-autoclaw/agents/agent-theodor-author/workspace`).
2. **Fill in `USER.md`** (how to address you, time zone; template — `USER.example.md`). Session memory is handled by AutoClaw itself; no `memory/` files needed.
3. **Write to the agent:** "I want to write a book" — or with an idea: "I want a novel about …".
4. The agent then works out which stage you are on (by which files are not yet in the project folder) and proposes the next step.

**Project layout** — folder `projects/<book>/`:

```
projects/<book>/
├── brief.md          the seed of the idea + audience
├── synopses/         synopsis batches (batch-01…), filtered.md after the filter
├── scorecard.md      critic scores (winner only)
├── concept.md        concept: theme, logline, genre
├── style-dna.md      style: tone, references, taboos
├── world-bible.md    world and era
├── casting.md        who becomes the leads
├── characters/       detailed character files
├── beat-sheet.md     15 beats + Transformation Spine
├── outline.md        table of contents: 20–30 chapters
├── continuity.md     what has already been said (facts, names, dates)
├── drift-log.md      where the book left the plan
├── futures-analysis.md  (sci-fi) trend analysis from the futurologist
├── chapters/         chapters
├── editorial/        pass-NN-*.md — pass reports; checks/NN-*.md — per-book checks
├── reviews/          review-ch-NN.md — critic scores per chapter
├── revision-notes.md editorial ledger (stage 5 gate)
└── manuscript.md     manuscript (stage 6)
```

At most **two books** in progress at a time.

---

## 3. The route: who does what

At every stage there are three things: **what the agent does**, **what you do**, **which file carries over**.

### Stage 0. Ideation — from "I want a book" to a synopsis

| | |
|---|---|
| **Agent** | Creates the project folder and `brief.md`. Runs the generator subagent: 100 short synopses (batches of 20). Shortlists ~20–30 that pass the 10-second test (protagonist? conflict? hook? audience?) → `filtered.md`. Calls the critic: a 100-point score for each → `scorecard.md`. Shows you the top 5. |
| **Human** | Fills in `brief.md`: the seed (idea, theme, scene, emotion) and the audience. Reads the synopses and picks one — or mixes several. |
| **Result → next** | An approved synopsis — the basis of `concept.md`. |

> Generation does not start without a seed: `brief.md` needs at least one seed (idea, theme, scene or emotion).

### Stage 1 → 1a → 1b. Concept, style, world

**1. Concept (concept.md)**

| | |
|---|---|
| **Agent** | Discusses the idea, checks genre conventions, fills `concept-template.md`: theme, logline, genre, mandatory genre scenes, synopsis. |
| **Human** | Answers in substance: what the book is about, for whom, the theme, the ending. Approves. |
| **Result → next** | `concept.md` — a one-screen "map of the book". |

**1a. Style DNA (style-dna.md)** — *what's allowed and what's not in your text*

| | |
|---|---|
| **Agent** | Across 12 parameters (sentence length, vocabulary, rhythm, metaphor, dialogue, etc.) proposes options, tone, reference authors, a taboo list, a model paragraph. |
| **Human** | Chooses "how my book sounds"; edits the model paragraph. Approves. |
| **Result → next** | `style-dna.md` — every chapter is checked against it. |

**1b. World Bible (world-bible.md)** — *where and when this happens*

| | |
|---|---|
| **Agent** | For realism/history: locations with sensory detail, timeline, era markers (newspapers, music, fashion, prices); all facts checked via the research subagent. For fantasy/sci-fi: runs the worldbuilder (and the futurologist for sci-fi) — magic/tech rules, world history, peoples, plus real-world trends. |
| **Human** | Approves the Tier 1 world (the basics); decides which rules are "iron". |
| **Result → next** | `world-bible.md` — the world chapters are checked against (reviewed every 5 chapters). |

### Stage 2. Characters: casting → development

**2a. Casting (casting.md)**

| | |
|---|---|
| **Agent** | From the concept, proposes the cast: protagonist, antagonist, supporting — with reasoning (Jung archetype, enneagram, Hero's Journey). |
| **Human** | Decides who stays, who goes, who to add. Approves. |
| **Result → next** | `casting.md` — cast list with roles. |

**2b. Development (characters/)** — *one file per character*

| | |
|---|---|
| **Agent** | The character subagent for each: three layers of typing, need / desire / ghost, arc, five Voice Sample lines, relationship map. Shows a test dialogue (**voice-test**) between 2–3 characters. |
| **Human** | Reads, edits, checks the "voices": can you tell characters apart without tags? Approves. |
| **Result → next** | `characters/*.md` — every line of dialogue in the chapters is checked against them. |

### Stage 3. Structure: beat sheet → outline → continuity

| | |
|---|---|
| **Agent** | Using Save the Cat + McKee + Hero's Journey, builds `beat-sheet.md`: 15 beats and the **Transformation Spine** (lie → pressure → glimpse → broken → truth). Then `outline.md`: 20–30 chapters with what happens in each. Plus `continuity.md` — the starting "fact bible". |
| **Human** | Approves the structure. This is the key gate: after it the book is "ready to write". |
| **Result → next** | `beat-sheet.md`, `outline.md`, `continuity.md`. |

### Stage 4. Writing — with you, chapter by chapter

| | |
|---|---|
| **Agent** | Before each chapter: checks against outline, beat sheet, the previous chapter, continuity, world-bible, style-dna; reads the prose and dialogue guides. Writes 1 chapter per session (2,500–3,500 words), runs a self-review checklist. Afterwards updates continuity; if it deviated from the plan — writes `drift-log.md` and proposes revising the outline. Ends with a chapter summary (3–5 sentences) and asks: "Shall we continue?" |
| **Human** | Reads the chapter. Edits or asks for a rewrite. Say "continue" — the agent moves to the next. Say "stop" — you work through what's wrong. |
| **Result → next** | `chapters/NN-title.md` — a chapter; each new chapter appears only after your "yes". |

### Stage 5. Editorial — 7 passes, hard-nosed and by checklist

Starts when all chapters are written. First — **5.0 Intake**: the agent creates `revision-notes.md` from the template, checks all chapters are there, and asks "shall we start the edit?".

| # | Pass | What it looks for |
|---|---|---|
| 01 | Structural | chapters vs `beat-sheet.md` / `outline.md`, arc and pace |
| 02 | Line | sentence-level: show, not tell, clichés, extra words |
| 03 | Consistency | names, dates, ages, geography, timeline; `continuity.md`, `world-bible.md` |
| 04 | Dialogue | subtext, attribution, character voices (`dialogue-mastery`, Voice Samples) |
| 05 | Style | 12 parameters of `style-dna.md`, rhythm, repetition, clichés |
| 06 | Theme | theme in every act, the ending answers the book's question |
| 07 | Facts | dates, names, anachronisms, era realities, science, prices; every fact sourced |

*The list comes from `craft/editorial/passes.md`. Checklist items are stubs: before the first pass the editor subagent refines them for your book (`projects/<book>/editorial/checks/NN-<slug>.md`).*

| | |
|---|---|
| **Agent** | Runs the **editor subagent** on each pass (`EDITORIAL_AGENT`): it refines the checklist for your book (writes to `editorial/checks/NN-<slug>.md` in the project), goes through the chapters, finds violations, gives 2–3 fix options. Tone is **hard**: "this sags", "that's a cliché", "the metaphor's logic is broken". For facts — searches with built-in search / MCP, two independent sources per fact (or a primary source) with links. Verifier — `CRITIC_AGENT`: chapter score `NN/60 → NN/60`. |
| **Human** | Approves or accepts edits: accepted / rejected / deferred. Closes a pass (rule: 0 blockers and ≤3 majors with a plan). Decides if pass 07 is needed (by default — yes, for a book tied to time and facts). |
| **Result → next** | `editorial/pass-NN-<slug>.md` (pass report), `revision-notes.md` (`status: ready` — exit from stage 5). |

**After the passes — the final polish.** The `literature-text-redactor` skill: 12 facets, 5 polishing stages, 6 readers — not a pass but a literary polish of the whole book. By framework rules it comes before assembly.

### Stage 6. Assembly and archive

| | |
|---|---|
| **Agent** | Assembles `manuscript.md` from all chapters. On your "yes" — archives: manuscript + concept + style-dna + characters; asks you to confirm the working files can be removed. |
| **Human** | Reads the result, confirms. Say "stop" — you go back to the chapter you need. |
| **Result** | The finished manuscript `manuscript.md`. |

---

## 4. Gates: where you decide

| Stage | Gate question | What you approve |
|---|---|---|
| 0 | "Which of these synopses do we take?" | synopsis |
| 1 | "Is this how we phrase the theme and logline?" | `concept.md` |
| 1a | "Is this how your book sounds?" | `style-dna.md` |
| 1b | "This world — OK?" | `world-bible.md` |
| 2a | "This cast?" | `casting.md` |
| 2b | "Voices distinguishable?" | `characters/` |
| 3 | "Structure: more edits or approve?" | `beat-sheet.md`, `outline.md` |
| 4 | "Shall we continue to the next chapter?" | chapter |
| 5.0 | "Shall we start the edit?" | `revision-notes.md` (created, `status: in_progress`) |
| 5.1–5.7 | "Close the pass? Start the next?" | `editorial/pass-NN-*.md`, `revision-notes.md` |
| 5.8 | "Ready for the final polish?" | polish by the `literature-text-redactor` skill |
| 5.9 | "Is the edit closed?" | `revision-notes.md` (`status: ready`) |
| 6 | "Assemble the manuscript?" | `manuscript.md` |

Without your "yes" the agent does not move to the next stage.

---

## 5. Useful commands

| Say this | What happens |
|---|---|
| "I want to write a book" | agent starts stage 0: brief and idea generation |
| "Here's my idea: …" | agent picks up the seed in `brief.md` |
| "Show me the top 5 synopses" | goes back to the stage 0 choice |
| "Rewrite chapter 7" | edits `chapters/07-*.md` with self-review |
| "Check character <name>" | runs the character subagent in check mode |
| "Check chapter 7" | critic: 12 criteria, a score /60 |
| "Let's start the edit" | stage 5: 5.0 Intake → 7 passes |
| "Fact-check" | pass 07 by sources, 2 independent sources per fact |
| "Polish the book with the literary editor" | `literature-text-redactor` skill: 12 facets, 5 polishing stages, 6 readers (after the passes) |
| "Assemble the manuscript" | stage 6: `manuscript.md` |

---

## 6. Good to know

- **Two active projects max** — the rest go to `archive/`.
- **Don't manage memory** — AutoClaw does it; `memory/` and `MEMORY.md` files are not needed.
- **A hard tone is normal.** The editor says it straight: "this scene doesn't work". It's about the text, not about you.
- **Facts are not from memory.** Dates, names and events are checked with search; if search is unavailable the fact is marked as unverified.
- **Change the plan — change the file.** If the book drifts from the structure, it is recorded in `drift-log.md` and `outline.md`.
- **Stage 1 example** — `examples/o-chem-molchit/`: a chapter title list and chapter 1.

---

## 7. If something goes wrong

| Symptom | What to do |
|---|---|
| "The agent keeps asking the same thing" | say which stage is approved and give a clear "yes" |
| "The chapter came out wrong" | "rewrite chapter N" — or clarify `style-dna.md` |
| "The character is mute" | ask to revise `characters/<name>.md` and Voice Samples |
| "The editor is being harsh" | that's by design. Reject findings via accepted/rejected, don't ask to soften the tone |
| "I don't know where we are" | ask: "what stage are we on?" — the agent will tell from the project files |
| "I want a different title" | book title — `brief.md` / `concept.md`; chapter titles — `outline.md` |
