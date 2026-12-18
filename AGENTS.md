# Sprint Planner Community — рабочие правила агента

Этот файл — указатели и поведенческие правила для ИИ-агентов. Подробности — в документах, на которые он ссылается.

## SDD workflow

Роли агентов, гейты и шаблоны описаны в `docs/workflow/` и `docs/templates/`.
- Правила вызова агентов: `docs/workflow/orchestrator.md`.
- Маршрут задачи по размеру: `docs/workflow/sizes.md`.
- Артефакты задачи, папки и имена: `docs/workflow/exchange.md`.
- Гейты и утверждение человеком: `docs/workflow/gates.md`.
- Двойное ревью кода: `docs/workflow/dual-review.md`.
- Корпус спек и дельты: `docs/workflow/spec-corpus.md`.

Артефакты задач лежат в `work/<номер задачи>/` и в git не попадают.
Рабочие копии задач лежат в `.worktrees/`, тоже вне git.
Корпус спек лежит в `openspec/specs/` и коммитится вместе с кодом.
