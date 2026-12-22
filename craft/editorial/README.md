# craft/editorial — библиотека редактуры (Этап 5)

Как добавить проход:

1. Добавь строку в `passes.md` (№, slug, RU-название, EN-название, чеклист, отчёт, вход).
2. Создай `checks/NN-<slug>.md` по образцу соседних.
3. Отчёт прохода появится в `projects/<book>/editorial/pass-NN-<slug>.md` (шаблон — `craft/templates/editorial-pass-template.md`).

Статусы прохода: `todo` → `in_progress` → `closed` | `skipped` | `reopened`.

Не менять: имя `revision-notes.md` (на него завязан детектор этапа) и порядок уже закрытых проходов.
