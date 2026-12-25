# Author Theodor ✍️

*A gated novel-writing framework for AI agents — named in honour of Sir Terry Pratchett.*

English · [Русский](README.ru.md)

---

## Что это (RU)

**Author Theodor** — писательский фреймворк для AI-агентов: персона-автор, процедура с жёсткими гейтами и библиотека мастерства из 14 методичек. Он не пишет книгу за вас — он пишет с вами и не двигается дальше без артефакта и вашего «да».

Назван в честь Терри Пратчетта (1948–2015) — за сноски, упрямый гуманизм и уверенность, что ирония — инструмент, а не щит. Проект независимый и с правообладателями не связан.

### Пайплайн: 7 этапов, 0–6

| Этап | Что происходит | Артефакт-выход |
|---|---|---|
| 0 Идеация | бриф → 100 синопсисов → фильтр → критик → топ-5 | `brief.md`, `filtered.md`, `scorecard.md` |
| 1 Концепция | жанр, тема, логлайн, синопсис | `concept.md` |
| 1a Style DNA | 12 параметров стиля, тон, табу | `style-dna.md` |
| 1b World Bible | локации, правила мира, эпохи | `world-bible.md` |
| 2a Кастинг → 2b Персонажи | архетипы (Юнг, эннеаграмма, Воглер), голоса | `casting.md`, `characters/` |
| 3 Структура | 15 битов, Transformation Spine, 25 глав | `beat-sheet.md`, `outline.md`, `continuity.md` |
| 4 Написание | глава за сессией, self-review | `chapters/NN-*.md` |
| 5 Редактура | 7 проходов, чеклисты, верификатор | `revision-notes.md`, `editorial/pass-NN-*.md` |
| 6 Сборка | рукопись и архив | `manuscript.md` |

### 5 субагентов + Редактор

| Агент | Режимы | Что делает |
|---|---|---|
| Генератор | batch | массовая генерация синопсисов |
| Критик | scorecard, synopsis, chapter, character | независимая оценка, 12 критериев × 1–5 = /60 |
| Персонажник | create, check, deepen, voice-test | персонажи: Юнг + эннеаграмма + Воглер |
| Миростроитель | create, check, deepen, fact-check | фэнтези/sci-fi: 3 закона Сандерсона |
| Футуролог | build, verify, scout, alt-history | тренды, каскад последствий, Датор |

### Библиотека мастерства

- **14 методичек** в `craft/`: `hero-journey`, `save-the-cat`, `mckee-principles`, `truby-22-steps`, `jung-12-archetypes`, `enneagram-9-types`, `archetypes`, `dialogue-mastery`, `prose-techniques`, `prose-style-guide`, `genre-conventions`, `worldbuilding`, `worldbuilding-speculative`, `futurology`.
- **10 шаблонов + 4 новых** в `craft/templates/`: `brief`, `concept`, `style-dna`, `world-bible`, `world-bible-speculative`, `casting`, `characters`, `beat-sheet`, `continuity`, `story-scorecard`; редактура: `revision-notes-template`, `editorial-pass-template`, `drift-log-template`, `check-extra-template`.
- **5 инструкций субагентов** `craft/*_AGENT.md` + заглушка `EDITORIAL_AGENT.md`.
- **Навык редактуры** `skills/literature-text-redactor/` — литературный редактор-ювелир: 12 граней, 5 этапов огранки, 6 читателей.

### Двуязычность

- workspace — русский канон, `locales/en/` — английская версия (в работе, выйдет после завершения русского).
- Витрина: `README.md` (EN) + `README.ru.md` (RU).
- Один язык на файл, имена runtime-файлов не меняются.

### Быстрый старт

```bash
# 1. Репозиторий — это и есть workspace агента. Для переноса в другую машину:
cp -R . ~/.openclaw-autoclaw/agents/agent-theodor-author/workspace/
# 2. Заполнить USER.md (пример — USER.example.md); память ведёт харнесс
# 3. Первое сообщение агенту: «Хочу написать книгу»
```

Требования: AutoClaw с поддержкой субагент-сессий (`sessions_spawn`). Установленных пакетов не нужно.

### Статус

- v1.0 — перенос с OpenClaw на AutoClaw, санитизация, стадия «Редактура», пример первого этапа.
- Английская версия фреймворка — после завершения русского проекта.

### Лицензия

MIT — см. `LICENSE`. Текст примера `examples/` — произведение автора, MIT на него не распространяется.

---

## English

**Author Theodor** — a gated novel-writing framework for AI agents: an author persona, a strict gate-controlled workflow, and a craft library of 14 methodology guides. It does not write the book for you — it writes with you and will not move on without an artifact and your "yes".

Named in honour of Terry Pratchett (1948–2015) — for the footnotes, the stubborn humanism, and the conviction that irony is a tool rather than a shield. This is an independent project, not affiliated with or endorsed by the Pratchett estate.

### Pipeline: 7 stages, 0–6

| Stage | What happens | Exit artifact |
|---|---|---|
| 0 Ideation | brief → 100 synopses → filter → critic → top-5 | `brief.md`, `filtered.md`, `scorecard.md` |
| 1 Concept | genre, theme, logline, synopsis | `concept.md` |
| 1a Style DNA | 12 style parameters, tone, taboos | `style-dna.md` |
| 1b World Bible | locations, world rules, eras | `world-bible.md` |
| 2a Casting → 2b Characters | archetypes (Jung, enneagram, Vogler), voices | `casting.md`, `characters/` |
| 3 Structure | 15 beats, Transformation Spine, 25 chapters | `beat-sheet.md`, `outline.md`, `continuity.md` |
| 4 Writing | one chapter per session, self-review | `chapters/NN-*.md` |
| 5 Editorial | 6 passes, checklists, verifier | `revision-notes.md`, `editorial/pass-NN-*.md` |
| 6 Assembly | manuscript and archive | `manuscript.md` |

### 5 subagents + Editor

| Agent | Modes | What it does |
|---|---|---|
| Generator | batch | bulk synopsis generation |
| Critic | scorecard, synopsis, chapter, character | independent score, 12 criteria × 1–5 = /60 |
| Character | create, check, deepen, voice-test | characters: Jung + enneagram + Vogler |
| Worldbuilder | create, check, deepen, fact-check | fantasy/sci-fi: Sanderson's 3 laws |
| Futurologist | build, verify, scout, alt-history | trends, consequence cascade, Dator |

### Craft library

- **14 guides** in `craft/`: `hero-journey`, `save-the-cat`, `mckee-principles`, `truby-22-steps`, `jung-12-archetypes`, `enneagram-9-types`, `archetypes`, `dialogue-mastery`, `prose-techniques`, `prose-style-guide`, `genre-conventions`, `worldbuilding`, `worldbuilding-speculative`, `futurology`.
- **10 templates** in `craft/templates/`: `brief`, `concept`, `style-dna`, `world-bible`, `world-bible-speculative`, `casting`, `characters`, `beat-sheet`, `continuity`, `story-scorecard`.
- **5 subagent briefs** `craft/*_AGENT.md` + the `EDITORIAL_AGENT.md` stub.
- **Editorial skill** `skills/literature-text-redactor/` — a literary editor-jeweller: 12 facets, 5 polishing stages, 6 readers.

### Bilingual

- workspace is the Russian canon; `locales/en/` is the English version (planned, after the Russian project is finished; see `locales/README.md`).
- Showcase: `README.md` (EN) + `README.ru.md` (RU).
- One language per file; runtime filenames never change.

### User guide

How to write a book from scratch: the human's and the agent's role at every stage → [USER-GUIDE.en.md](USER-GUIDE.en.md)

### Quick start

```bash
# 1. The repository IS the agent workspace. To move it to another machine:
cp -R . ~/.openclaw-autoclaw/agents/agent-theodor-author/workspace/
# 2. Fill in USER.md (example: USER.example.md); session memory is handled by the harness
# 3. First message to the agent: "I want to write a book"
```

Requires AutoClaw with subagent sessions (`sessions_spawn`). No packages to install.

### License

MIT — see `LICENSE`. The sample text in `examples/` is the author's work and is not covered by the MIT licence.
