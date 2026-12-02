# Publish pipeline fix queue

Инциденты для Fixic после Cloud Agent / `publish_worker.py`.

Формат: `scripts/publish_incident.py` или автоматически из `publish_engine` при ошибке.

## INC-20261202-001

status: needs-human
run_at: 2026-12-02T16:03:29.325921+00:00
pair: pair1
stage: queue
carousel: —
fix_summary: Очередь пуста — код publish в порядке; нужен refill Karuselka-emdr → /Content_Plan/Queue + Airtable ready.
files_changed: —

### Error
```
ready=0 failed=0 queue_total=0 — глобальная очередь /Content_Plan/Queue пуста, требуется refill фабрики
```

### Context
```json
{"published": 158, "queue_folder": "/Content_Plan/Queue"}
```

### Suggested files to inspect/change
- `scripts/lib/publish_engine.py`

---
