# Обзор workflow

Спецификация первична, код производен. Каждый этап оставляет файлы, следующий этап читает только их.

## Схема

```mermaid
flowchart LR
    A[Задача из трекера] --> B[Specify]
    B --> G1{{G1 спека}}
    G1 --> C[Plan]
    C --> G2{{G2 план}}
    G2 --> D[Tasks]
    D --> G3{{G3 нарезка}}
    G3 --> E[Implement]
    E --> F[Verify]
    F --> G4{{G4 ревью}}
    G4 --> G5{{G5 приёмка}}
    G5 --> H[Release]
    H --> G6{{G6 релиз}}
```

## Этапы, участники, артефакты

| Этап | Участники | Ключевые артефакты | Гейт |
|---|---|---|---|
| Specify | `product-anna`, `analyst-boris`, `design-dina`, `spec-vera` | `spec/product-brief.md`, `spec/spec.md`, `spec/ux-spec.md` | G1 |
| Plan | `architect-gleb`, `architect-review-roman` | `plan/plan.md`, `plan/contracts/`, `decisions/ADR-*` | G2 |
| Tasks | главный агент | `tasks/task-<N>.md` | G3 |
| Implement | `dev-mark`, `integr-igor`, `devops-viktor` | код в worktree задачи, `evidence/impl-<task>.md` | — |
| Verify | одной волной: `qa-lena`, `code-denis`, `code-oleg`, `logic-lidia`, `security-sergey`, `tests-timur` | `evidence/qa-<круг>.md`, `reviews/*` | G4, G5 |
| Release | оркестратор, `docs-nina` | `release/spec-apply.md`, `release/notes.md` | G6 |

## Принципы

1. Один этап — один вид артефакта. Спека не содержит кода, план не содержит требований.
2. Ревью отделено от реализации: автор не проверяет себя.
3. Двойное ревью кода обязательно: две модели, два независимых отчёта.
4. Приёмка по уликам: дифф, вывод тестов, логи. Отчёт агента уликой не является.
5. Человек утверждает каждый гейт. Агенты готовят материал и рекомендацию.
6. Всё общение — через файлы. Памяти между вызовами нет.
7. Проверки Verify идут одной волной, не больше шести ролей одновременно. Отчёты независимы.
8. Корпус спек — постоянный источник истины о поведении системы. Задача меняет его только через дельту.

## Порядок чтения для нового участника

1. `AGENTS.md` — карта и правила.
2. `orchestrator.md` — как вызываются агенты.
3. `sizes.md` — какой маршрут выбрать.
4. `exchange.md` — структура папок.
5. `spec-corpus.md` — корпус спек и дельты.
6. Документ нужного этапа: `01-specify.md` … `06-release.md`.
