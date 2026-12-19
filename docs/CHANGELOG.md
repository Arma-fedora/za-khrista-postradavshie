# Журнал значимых изменений

Формат: дата — что изменилось — ссылка на задачу/отчёт. Записи добавляет BDZXP
по существенным изменениям; обычные правки не фиксируются.

## 2026-12-19 — Публикация репозитория на GitHub

- Создан репозиторий `Arma-fedora/za-khrista-postradavshie`
  (https://github.com/Arma-fedora/za-khrista-postradavshie); по решению
  владельца 2026-12-19 видимость изменена с private на public; remote `origin`
  подключён по SSH.
- Первый коммит `273e9a0` («Initial commit: инфраструктура проекта, ТЗ v1.1,
  старт TASK-0001», 41 файл) отправлен в ветку `main`.
- По прямому указанию владельца 2026-12-19 permission-запреты на `git commit`/
  `git push` временно снимались для выполнения коммита/push и затем возвращены.
- Секреты (`local/secrets.env`) в Git не попали (каталог `local/` в
  `.gitignore`).

## 2026-12-19 — ТЗ v1.1: ответы владельца на Q-02…Q-09 (опросник)

- Владелец ответил на вопросы через опросник; ответы зафиксированы в
  `SPECIFICATION.md` v1.1 (Q-01…Q-09): целевой источник `all_dela`; права «можно
  публиковать всё» (со слов владельца); пользователи — все перечисленные;
  приоритет поиска — полнотекстовый (остальные фильтры уточнить); карточка —
  полная; правки — доверенные редакторы; язык — русский; доступ — публичный
  сайт + телефоны; RAG/API — позже; даты — как в источнике + новый стиль;
  ПДн — «всё публично» (со слов владельца); live API — статус «не знаю».
- TASK-0003 переведена в `IN_PROGRESS`.

## 2026-12-19 — Утверждение ТЗ v1.0, приёмка TASK-0000, старт TASK-0001

- Владелец утвердил `SPECIFICATION.md` (редакция 1.0) и принял TASK-0000
  (`DONE`); открытые вопросы Q-02…Q-09 остаются открытыми.
- TASK-0001 переведена в `IN_PROGRESS`; TASK-0002, TASK-0003 — `READY`.
- Получен первый исходный материал: на сервере `4fipm2.yss.su`
  (`/home/slokt/2_lab/all_dela/`) обнаружена JSON-выгрузка «За Христа
  пострадавшие» — 428 страниц, 21 396 записей, ~220 МБ; также доступен
  live-эндпоинт `https://fcswidget.pstgu.ru/json.php` (20 записей).
  Учебная БД `pstgu_students_2025` (`yss.su`) к историческим данным не
  относится.
- Доступы к серверу/БД хранятся локально в `local/secrets.env` (каталог `local/`
  добавлен в `.gitignore`, в Git не коммитится).

## 2026-12-19 — TASK-0000: инициализация системы управления проектом

- Создан отдельный Git-репозиторий `~/za-khrista-postradavshie` (ветка `main`;
  коммиты не выполнялись).
- Создан главный агент `BDZXP` (`primary`, `default_agent`) и четыре
  субагента: `researcher`, `architect`, `implementer`, `reviewer`
  (`subagent`).
- Созданы шесть проектных Skills: `project-planning`, `domain-modeling`,
  `historical-data-quality`, `data-migration`, `testing-review`,
  `context-handoff`.
- Создана проектная документация: `AGENTS.md`, `README.md`,
  `SPECIFICATION.md` (черновик v0.1-draft), `ROADMAP.md`,
  `docs/ARCHITECTURE.md`, `docs/DATA_MODEL.md`, `docs/DECISIONS.md` (ADR-0001…
  ADR-0003), `docs/TASKS.md`, `docs/STATUS.md`, `docs/HANDOFF.md`,
  `docs/DATA_GOVERNANCE.md`, `docs/CHANGELOG.md`, шаблоны в
  `docs/templates/`.
- Созданы карточки TASK-0000 (REVIEW), TASK-0001…TASK-0003 (PROPOSED),
  TASK-0004…TASK-0005 (BACKLOG).
- Настроен `opencode.jsonc`: BDZXP по умолчанию, permissions запрещают
  `git commit`, `git push`, `git reset --hard`, `git clean -f*`.
- Продуктовый код, схема БД, импорт и сбор исторических данных не создавались.

Отчёт: `reports/2026-12-19/TASK-0000.md`.
