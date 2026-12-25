# PROCEDURES.md — Примеры вызовов субагентов

> Все пути относительно workspace агента. WS = корень workspace (например, `~/.openclaw-autoclaw/agents/agent-theodor-author/workspace`).

## Генератор (Этап 0b)
```
WS="${WS}"
sessions_spawn({
  "runtime": "subagent", "mode": "run", "runTimeoutSeconds": 300,
  "task": "Прочитай ${WS}/craft/GENERATOR_AGENT.md.\nПрочитай brief: ${WS}/projects/<book>/brief.md\nСгенерируй синопсисы 1-20.\nСохрани: ${WS}/projects/<book>/synopses/batch-01.md"
})
```
Повторить для batch-02..batch-05 (запускать ПАРАЛЛЕЛЬНО).

## Критик (Этап 0d)
```
WS="${WS}"
sessions_spawn({
  "runtime": "subagent", "mode": "run", "runTimeoutSeconds": 300,
  "task": "Прочитай ${WS}/craft/CRITIC_AGENT.md.\nРежим: scorecard\nПрочитай шаблон: ${WS}/craft/templates/story-scorecard.md\nОцени: ${WS}/projects/<book>/synopses/filtered.md\nСохрани: ${WS}/projects/<book>/scorecard.md"
})
```

## Критик — Оценка главы (Этап 4/5, по запросу)

```
WS="${WS}"
sessions_spawn({
  "runtime": "subagent", "mode": "run", "runTimeoutSeconds": 300,
  "task": "Прочитай ${WS}/craft/CRITIC_AGENT.md.\nРежим: chapter review (Оценка главы)\nГлава: ${WS}/projects/<book>/chapters/<NN>-*.md\nBeat sheet: ${WS}/projects/<book>/beat-sheet.md\nПерсонажи: ${WS}/projects/<book>/characters/\nОцени по 12 критериям (1–5, итого /60).\nСохрани: ${WS}/projects/<book>/reviews/review-ch-<NN>.md"
})
```

## Миростроитель (Этап 1b, фэнтези/sci-fi)
```
WS="${WS}"
sessions_spawn({
  "runtime": "subagent", "mode": "run", "runTimeoutSeconds": 300,
  "task": "Прочитай ${WS}/craft/WORLDBUILDER_AGENT.md.\nРежим: create\nПрочитай concept: ${WS}/projects/<book>/concept.md\nПрочитай: ${WS}/craft/worldbuilding-speculative.md\nШаблон: ${WS}/craft/templates/world-bible-speculative-template.md\nСохрани: ${WS}/projects/<book>/world-bible.md"
})
```

## Футуролог (Этап 1b, sci-fi/постапок/альт.история)
```
WS="${WS}"
sessions_spawn({
  "runtime": "subagent", "mode": "run", "runTimeoutSeconds": 300,
  "task": "Прочитай ${WS}/craft/FUTUROLOGIST_AGENT.md.\nРежим: build\nПрочитай concept: ${WS}/projects/<book>/concept.md\nПрочитай: ${WS}/craft/futurology.md\nЗапусти субагента-исследователя (sessions_spawn без agentId, внутри — web_search) для реальных трендов.\nСохрани: ${WS}/projects/<book>/futures-analysis.md"
})
```

## Персонажник — Создание (Этап 2b)
```
WS="${WS}"
sessions_spawn({
  "runtime": "subagent", "mode": "run",
  "task": "WS=${WS}\nПрочитай ${WS}/craft/CHARACTER_AGENT.md.\nРежим: create\nПрочитай concept: ${WS}/projects/<book>/concept.md\nПрочитай шаблон: ${WS}/craft/templates/characters-template.md\nИспользуй: ${WS}/craft/ (jung-12, enneagram-9, archetypes, truby, dialogue-mastery).\nСоздай персонажа: [имя, роль, описание]\nСохрани: ${WS}/projects/<book>/characters/[role]-[name].md"
})
```

## Персонажник — Проверка (каждые 5 глав)
```
WS="${WS}"
sessions_spawn({
  "task": "WS=${WS}\nПрочитай ${WS}/craft/CHARACTER_AGENT.md. Режим: check.\nПерсонаж: ${WS}/projects/<book>/characters/<name>.md\nГлавы: ${WS}/projects/<book>/chapters/11-15\nПрочитай ${WS}/craft/dialogue-mastery.md.\nПроверь голос, поведение, арку, факты."
})
```

## Редактор — EDITORIAL_AGENT (Этап 5)

Один проход = один вызов субагента. Проходы: `structural` (01), `line` (02), `consistency` (03), `dialogue` (04), `style` (05), `theme` (06), `fact-check` (07).

**5.0 Intake (делает основной агент, до первого прохода):** если `projects/<book>/revision-notes.md` нет — скопировать `craft/templates/revision-notes-template.md` в `projects/<book>/revision-notes.md`, заполнить раздел «Вход», поставить `status: in_progress`. Поле `passes_id` — 01–07.

```
WS="${WS:-$PWD}"
sessions_spawn({
  "runtime": "subagent", "mode": "run",
  "task": "Прочитай ${WS}/craft/EDITORIAL_AGENT.md (режим: pass) и ${WS}/craft/editorial/CHECKLIST_ON_THE_FLY.md.\nПроход: <NN> <slug>. Книга: <book>, папка ${WS}/projects/<book>/\nОбщий чеклист: ${WS}/craft/editorial/checks/<NN>-<slug>.md (не редактируй)\nГлавы: ${WS}/projects/<book>/chapters/\nТон: жёсткий. Язык отчёта: язык проекта.\nУточни чеклист «на лету» В ФАЙЛ ПРОЕКТА: ${WS}/projects/<book>/editorial/checks/<NN>-<slug>.md (шаблон craft/templates/check-extra-template.md).\nДля 07 — источники по ${WS}/craft/editorial/SOURCES.md (встроенный web_search/web_fetch или MCP-поиск; 2 независимых источника).\nСохрани отчёт: ${WS}/projects/<book>/editorial/pass-<NN>-<slug>.md"
})
```

Факт-чек (07) — обязателен по умолчанию для книг с событийной линией; отключается только решением пользователя с записью `skipped` в `revision-notes.md`.

Чеклист: общий `craft/editorial/checks/NN-<slug>.md` не правится; уточнения под книгу — в `projects/<book>/editorial/checks/NN-<slug>.md`. Если книги лежат в одной папке без `projects/<book>/` — уточнения рядом с главами (`<папка>/editorial/checks/NN-<slug>.md`), в отчёте указать книгу.

## Финальная литературная вычитка — навык literature-text-redactor (после 5.7, перед Этапом 6)

Запускается **после закрытия всех проходов 01–07**, на полную книгу (`manuscript.md` или все главы):
навык `literature-text-redactor` — 12 граней, 5 этапов огранки, 6 читателей. Это НЕ проходы 01–07:
проходы — контроль по чеклистам, навык — художественная огранка полного черновика.
