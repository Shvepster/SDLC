# UML-диаграммы ApiPulse

Исходники диаграмм динамического поведения и статических диаграмм хранятся в draw.io (`.drawio`), рядом лежат PNG для отчёта и просмотра на GitHub и PDF (одна страница на диаграмму). Диаграммы построены по SRS v0.7 и описаны в SDD (представления 009, 014, 020–024) и ADR-0010, ADR-0011.

| Диаграмма | Исходник | PNG | PDF | Назначение |
|---|---|---|---|---|
| Варианты использования | [`use-case.drawio`](use-case.drawio) | [`use-case.png`](use-case.png) | [`use-case.pdf`](use-case.pdf) | актёры (человек и системы `<<system>>`) и прецеденты UC-01…UC-07 |
| Активность проверки API | [`activity-check.drawio`](activity-check.drawio) | [`activity-check.png`](activity-check.png) | [`activity-check.pdf`](activity-check.pdf) | блочные дорожки: добавление API, проверка, статус, внутреннее уведомление |
| Состояния проверяемого API | [`state-api.drawio`](state-api.drawio) | [`state-api.png`](state-api.png) | [`state-api.pdf`](state-api.pdf) | PENDING → WORKING → UNAVAILABLE, удаление API |
| Последовательность проверки | [`sequence-check.drawio`](sequence-check.drawio) | [`sequence-check.png`](sequence-check.png) | [`sequence-check.pdf`](sequence-check.pdf) | управление списком API, планировщик, проба, статус, внутреннее уведомление |
| Классы | [`005-class.drawio`](005-class.drawio) | [`005-class.png`](005-class.png) | [`005-class.pdf`](005-class.pdf) | статическая структура типов, сервисов, портов и реализаций |
| Компоненты | [`006-component.drawio`](006-component.drawio) | [`006-component.png`](006-component.png) | [`006-component.pdf`](006-component.pdf) | подсистемы Frontend, Backend и Infrastructure, компоненты, интерфейсы и внешние зависимости |
| Развёртывание | [`007-deployment.drawio`](007-deployment.drawio) | [`007-deployment.png`](007-deployment.png) | [`007-deployment.pdf`](007-deployment.pdf) | устройства, среды выполнения, артефакты, протоколы и порты |

## Как пересобрать PNG и PDF

Локально с draw.io desktop:

```bash
draw.io -x -f png -s 2 -o use-case.png use-case.drawio
draw.io -x -f png -s 2 -o activity-check.png activity-check.drawio
draw.io -x -f png -s 2 -o state-api.png state-api.drawio
draw.io -x -f png -s 2 -o sequence-check.png sequence-check.drawio
draw.io -x -f png -s 2 -o 005-class.png 005-class.drawio
draw.io -x -f png -s 2 -o 006-component.png 006-component.drawio
draw.io -x -f png -s 2 -o 007-deployment.png 007-deployment.drawio

draw.io -x -f pdf --crop -o use-case.pdf use-case.drawio
draw.io -x -f pdf --crop -o activity-check.pdf activity-check.drawio
draw.io -x -f pdf --crop -o state-api.pdf state-api.drawio
draw.io -x -f pdf --crop -o sequence-check.pdf sequence-check.drawio
draw.io -x -f pdf --crop -o 005-class.pdf 005-class.drawio
draw.io -x -f pdf --crop -o 006-component.pdf 006-component.drawio
draw.io -x -f pdf --crop -o 007-deployment.pdf 007-deployment.drawio
```

Без локальной установки можно открыть `.drawio` в совместимом редакторе (например, diagrams.net) и сохранить PNG. После изменения `.drawio` PNG и PDF нужно обновить и закоммитить вместе с исходником.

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
| UC-04 Получить уведомление | ветка события | события сбоя/восстановления | `opt есть событие` | REQ-FUNC-004, REQ-FUNC-011 |
| UC-05 Управлять бюджетом и расходами | — | — | — | REQ-FUNC-005 … REQ-FUNC-009 |
| UC-06 Привязать Telegram | — | — | — | REQ-FUNC-011 |
| UC-07 Просмотреть панель статусов | — | — | — | REQ-FUNC-003 |

Диаграммы детализируют главный сценарий мониторинга (UC-02 → UC-03 → UC-04). Для UC-01, UC-05, UC-06 и UC-07 отдельные диаграммы не строятся: вход — предусловие, панель использует результаты проверки, а бюджет и привязка Telegram описаны в `docs/use-cases/`.
