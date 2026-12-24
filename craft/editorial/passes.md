# Реестр проходов редактуры (Этап 5)

Единственное место со списком проходов. `AGENTS.md` ссылается сюда, а не перечисляет.
Порядок фиксированный: 01 → 07. Язык имён проходов и отчётов — язык проекта (RU для русской книги);
колонка Name EN — только для документации.

| # | slug | Название | Name EN | Чеклист | Отчёт | Вход | Обязателен |
|---|------|----------|---------|---------|-------|------|-----------|
| 01 | structural | Структурная | Structural | `checks/01-structural.md` | `editorial/pass-01-structural.md` | chapters, beat-sheet, outline, mckee-principles, save-the-cat | да |
| 02 | line | Линейная | Line edit | `checks/02-line.md` | `editorial/pass-02-line.md` | chapters, prose-techniques | да |
| 03 | consistency | Консистентность | Consistency | `checks/03-consistency.md` | `editorial/pass-03-consistency.md` | continuity, world-bible, characters, casting, drift-log | да |
| 04 | dialogue | Диалоги | Dialogue | `checks/04-dialogue.md` | `editorial/pass-04-dialogue.md` | dialogue-mastery, Voice Samples, style-dna | да |
| 05 | style | Стиль | Style check | `checks/05-style.md` | `editorial/pass-05-style.md` | style-dna, prose-style-guide (12 параметров) | да |
| 06 | theme | Тема | Theme | `checks/06-theme.md` | `editorial/pass-06-theme.md` | concept (тема/посыл), Transformation Spine | да |
| 07 | fact-check | Факты | Fact-check | `checks/07-fact-check.md` | `editorial/pass-07-fact-check.md` | world-bible, continuity, chapters, источники (web_search) | по умолчанию да* |

\* Проход 07 обязателен, если у книги есть событийная линия, привязанная ко времени и фактам внешней среды
(история, эпоха, профессия, город, даты, цены, законы, наука в сюжете). Для научной/нон-фикшн книги
или чистого фэнтези без привязки к реальным событиям проход можно отключить — с записью
`skipped` и причиной в `revision-notes.md`.

Порядок и правила:
- 01 → 07 идут последовательно; каждый проход — отдельный вызов `EDITORIAL_AGENT` (`sessions_spawn`).
- Новый проход = строка в этой таблице + `checks/NN-<slug>.md`; `AGENTS.md` не правится.
- Верификатор — `craft/CRITIC_AGENT.md`, режим «Оценка главы» (12 критериев × 1–5 = /60;
  48–60 публикуем, 36–47 мелкие правки, 24–35 переписать сцены, <24 переписать главу).
- Закрытие прохода: 0 blocker и ≤3 major с планом (major — в `revision-notes.md` раздел «Отложено»/«План»).
- Поздний проход, вскрывший структурную проблему, открывает 01 заново (`reopened`).
- Чеклист — заготовка: субагент дописывает под книгу 8–15 проверок «на лету» (см. `CHECKLIST_ON_THE_FLY.md`),
  старые пункты не удаляются; в отчёте — блок «Чеклист: что добавлено этим прогоном».
- Проход 07 работает по `SOURCES.md` (цепочка поиска, 2 независимых источника, статусы
  ПОДТВЕРЖДЁН / ПРОТИВОРЕЧИТ / НЕ НАЙДЕНО / Н/П, иерархия доказательств).
