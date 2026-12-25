# Author Theodor ✍️

*A gated novel-writing framework for AI agents — named in honour of Sir Terry Pratchett.*

Русский · [English](README.md)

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

### Инструкция для пользователя

Как написать книгу с нуля: роль человека и агента на каждом этапе → [USER-GUIDE.md](USER-GUIDE.md)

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
