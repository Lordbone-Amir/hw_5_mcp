# ДЗ 5. MCP-сервер для расписания клубов

Сервер ищет аудиторию по идентификатору клуба. Расписание лежит в `starter/schedule.json`.

- [Отчет с командами и результатами](report.md)
- [Условие задания](https://github.com/Nikfilk2030/missing_semester_hse_cs/tree/main/2026/amcs/year_1/hw_5)

## Запуск

```bash
cd starter
python3.14 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python server.py --host 127.0.0.1 --port 8000
```

Адрес MCP: `http://127.0.0.1:8000/mcp`.
