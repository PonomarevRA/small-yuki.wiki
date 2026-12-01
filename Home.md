# Small Yuki

Small Yuki — автономный локальный помощник для коротких задач. Он запускает GGUF-модель через локальный `llama-server`, хранит явные знания в LanceDB и предоставляет внешним агентам MCP по stdio. ACP существует как отдельный экспериментальный текстовый адаптер.

Эта папка — компактное, навигационное зеркало будущей GitHub Wiki. Канонические инженерные документы остаются в [`docs/`](https://github.com/PonomarevRA/small-yuki/tree/master/docs); публикация в отдельный GitHub Wiki-репозиторий — отдельный релизный шаг.

## С чего начать

1. [Быстрый старт](https://github.com/PonomarevRA/small-yuki/wiki/Quick-start) — установка bundle и запуск локальной модели.
2. [Входящее MCP-подключение](https://github.com/PonomarevRA/small-yuki/wiki/Incoming-MCP) — как дать Codex, Cursor или Rider доступ к инструментам Yuki.
3. [Справочник инструментов](https://github.com/PonomarevRA/small-yuki/wiki/Tool-reference) — возможности и границы каждого MCP-инструмента.

## Карта возможностей

| Возможность | Для чего | Граница |
| --- | --- | --- |
| Входящее MCP | Агент вызывает Yuki | stdio, явный текст и заданный workspace |
| Сценарии и делегирование | Короткие последовательные проверки для малой модели | фиксированные этапы и явные evidence |
| Исходящее MCP | Yuki вызывает доверенный локальный сервер | allowlist, отдельное подтверждение, выключено по умолчанию |
| ACP | Текстовая интеграция с ACP-совместимой средой | отдельный stdio adapter, экспериментально |

Подробности: [сценарии](https://github.com/PonomarevRA/small-yuki/wiki/Scenarios-and-delegation), [исходящее MCP](https://github.com/PonomarevRA/small-yuki/wiki/Outbound-MCP), [ACP](https://github.com/PonomarevRA/small-yuki/wiki/ACP), [безопасность и данные](https://github.com/PonomarevRA/small-yuki/wiki/Security-and-data), [эксплуатация](https://github.com/PonomarevRA/small-yuki/wiki/Operations-and-troubleshooting), [разработка](https://github.com/PonomarevRA/small-yuki/wiki/Development-and-quality).
