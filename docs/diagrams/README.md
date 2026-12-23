# UML-диаграммы ApiPulse

Исходники диаграмм динамического поведения хранятся в текстовом формате PlantUML (`.puml`), исходники статических диаграмм — в формате draw.io (`.drawio`). Рядом с исходниками лежат PNG для отчёта и просмотра на GitHub. Диаграммы построены по SRS v0.7 и описаны в SDD (представления 009, 014, 020–024) и ADR-0010, ADR-0011.

| Диаграмма | Исходник | PNG | Назначение |
|---|---|---|---|
| Варианты использования | [`use-case.puml`](use-case.puml) | [`use-case.png`](use-case.png) | актёры и прецеденты UC-01…UC-07 |
| Активность проверки API | [`activity-check.puml`](activity-check.puml) | [`activity-check.png`](activity-check.png) | проверка, статус, уведомление, дорожки ответственности |
| Состояния проверяемого API | [`state-api.puml`](state-api.puml) | [`state-api.png`](state-api.png) | PENDING → WORKING → UNAVAILABLE, удаление API |
| Последовательность проверки | [`sequence-check.puml`](sequence-check.puml) | [`sequence-check.png`](sequence-check.png) | управление списком API, планировщик, проба, статус, внутреннее уведомление |
| Классы | [`005-class.drawio`](005-class.drawio) | [`005-class.png`](005-class.png) | статическая структура типов, сервисов, портов и реализаций |
| Компоненты | [`006-component.drawio`](006-component.drawio) | [`006-component.png`](006-component.png) | слои приложения, компоненты, внешние зависимости и тесты |
| Развёртывание | [`007-deployment.drawio`](007-deployment.drawio) | [`007-deployment.png`](007-deployment.png) | устройства, среды выполнения, артефакты, протоколы и порты |

## Как пересобрать PNG

Локально с PlantUML и Java:

```bash
plantuml -tpng use-case.puml activity-check.puml state-api.puml sequence-check.puml
```

Локально с draw.io desktop (диаграммы классов, компонентов и развёртывания):

```bash
draw.io -x -f png -s 2 -o 005-class.png 005-class.drawio
draw.io -x -f png -s 2 -o 006-component.png 006-component.drawio
draw.io -x -f png -s 2 -o 007-deployment.png 007-deployment.drawio
```

Без локальной установки можно открыть `.puml` или `.drawio` в совместимом редакторе (например, diagrams.net) и сохранить PNG. После изменения `.puml`/`.drawio` PNG нужно обновить и закоммитить вместе с исходником.

## Связь с документацией

- Актёры и прецеденты — [`../use-cases/README.md`](../use-cases/README.md).
- Требования — `srs/project-srs.md`.
- Представления и решения — `sdd/project-sdd.md`, `adr/0010-uml-dynamic-behavior-modeling.md`, `adr/0011-uml-structural-models-drawio.md`.
