# UML-диаграммы ApiPulse

Исходники диаграмм хранятся в текстовом формате PlantUML (`.puml`), рядом лежат PNG для отчёта и просмотра на GitHub. Диаграммы построены по SRS v0.7 и описаны в SDD (представления 009, 014, 020, 021).

| Диаграмма | Исходник | PNG | Назначение |
|---|---|---|---|
| Варианты использования | [`use-case.puml`](use-case.puml) | [`use-case.png`](use-case.png) | актёры и прецеденты UC-01…UC-07 |
| Активность проверки API | [`activity-check.puml`](activity-check.puml) | [`activity-check.png`](activity-check.png) | проверка, статус, уведомление, дорожки ответственности |
| Состояния проверяемого API | [`state-api.puml`](state-api.puml) | [`state-api.png`](state-api.png) | PENDING → WORKING → UNAVAILABLE |
| Последовательность проверки | [`sequence-check.puml`](sequence-check.puml) | [`sequence-check.png`](sequence-check.png) | управление списком API, планировщик, проба, статус, внутреннее уведомление |

## Как пересобрать PNG

Локально с PlantUML и Java:

```bash
plantuml -tpng use-case.puml activity-check.puml state-api.puml sequence-check.puml
```

Без локальной установки можно отправить исходник в любой совместимый рендерер PlantUML (например, Kroki) и сохранить ответ как PNG. После изменения `.puml` PNG нужно обновить и закоммитить вместе с исходником.

## Связь с документацией

- Актёры и прецеденты — [`../use-cases/README.md`](../use-cases/README.md).
- Требования — `srs/project-srs.md`.
- Представления и решения — `sdd/project-sdd.md`, `adr/0010-uml-dynamic-behavior-modeling.md`.
