# UML-диаграммы ApiPulse

Исходники диаграмм `use-case`, `activity-check` и `state-api` хранятся в текстовом формате PlantUML (`.puml`), диаграмма последовательности и статические диаграммы — в draw.io (`.drawio`). Рядом с исходниками лежат PNG для отчёта и просмотра на GitHub. Диаграммы построены по SRS v0.7 и описаны в SDD (представления 009, 014, 020–024) и ADR-0010, ADR-0011.

| Диаграмма | Исходник | PNG | Назначение |
|---|---|---|---|
| Варианты использования | [`use-case.puml`](use-case.puml) | [`use-case.png`](use-case.png) | актёры (человек и системы `<<system>>`) и прецеденты UC-01…UC-07 |
| Активность проверки API | [`activity-check.puml`](activity-check.puml) | [`activity-check.png`](activity-check.png) | добавление API, проверка, статус, внутреннее уведомление, дорожки ответственности |
| Состояния проверяемого API | [`state-api.puml`](state-api.puml) | [`state-api.png`](state-api.png) | PENDING → WORKING → UNAVAILABLE, удаление API |
| Последовательность проверки | [`sequence-check.drawio`](sequence-check.drawio) | [`sequence-check.png`](sequence-check.png) | управление списком API, планировщик, проба, статус, внутреннее уведомление |
| Классы | [`005-class.drawio`](005-class.drawio) | [`005-class.png`](005-class.png) | статическая структура типов, сервисов, портов и реализаций |
| Компоненты | [`006-component.drawio`](006-component.drawio) | [`006-component.png`](006-component.png) | слои приложения, компоненты, внешние зависимости и тесты |
| Развёртывание | [`007-deployment.drawio`](007-deployment.drawio) | [`007-deployment.png`](007-deployment.png) | устройства, среды выполнения, артефакты, протоколы и порты |

## Как пересобрать PNG

Локально с PlantUML и Java:

```bash
plantuml -tpng use-case.puml activity-check.puml state-api.puml
```

Локально с draw.io desktop (диаграмма последовательности, классы, компоненты и развёртывание):

```bash
draw.io -x -f png -s 2 -o sequence-check.png sequence-check.drawio
draw.io -x -f png -s 2 -o 005-class.png 005-class.drawio
draw.io -x -f png -s 2 -o 006-component.png 006-component.drawio
draw.io -x -f png -s 2 -o 007-deployment.png 007-deployment.drawio
```

Без локальной установки можно открыть `.puml` или `.drawio` в совместимом редакторе (например, diagrams.net) и сохранить PNG. После изменения `.puml`/`.drawio` PNG нужно обновить и закоммитить вместе с исходником.

## Связь с документацией

- Актёры и прецеденты — [`../use-cases/README.md`](../use-cases/README.md).
- Требования — `srs/project-srs.md`.
- Представления и решения — `sdd/project-sdd.md`, `adr/0010-uml-dynamic-behavior-modeling.md`, `adr/0011-uml-structural-models-drawio.md`.

## Трассируемость UML-модели

| Прецедент | Activity (AD-01) | State (SM-01) | Sequence (SD-01) | Требования SRS |
|---|---|---|---|---|
| UC-01 Вход в систему | — | — | — | REQ-FUNC-010, REQ-SEC-001 |
| UC-02 Управлять списком API | блок пользователя | создание `PENDING`, удаление | ветки добавления и удаления API | REQ-FUNC-001, REQ-SEC-003, REQ-SEC-005 |
| UC-03 Проверить доступность API | основной поток | переходы статусов | цикл планировщика | REQ-FUNC-002 … REQ-FUNC-004, REQ-PERF-002, REQ-REL-001 |
| UC-04 Просмотреть панель статусов | — | — | — | REQ-FUNC-003 |
| UC-05 Получить уведомление | ветка события | события `API_DOWN`/`API_UP` | `opt dispatch` | REQ-FUNC-004, REQ-FUNC-011 |
| UC-06 Управлять бюджетом и расходами | — | — | — | REQ-FUNC-005 … REQ-FUNC-009 |
| UC-07 Привязать Telegram | — | — | — | REQ-FUNC-011 |

Диаграммы детализируют главный сценарий мониторинга (UC-02 → UC-03 → UC-05). Для UC-01, UC-04, UC-06 и UC-07 отдельные диаграммы не строятся: вход — предусловие, панель использует результаты проверки, а бюджет и привязка Telegram описаны в `docs/use-cases/`.
