# Publish pipeline fix queue

Инциденты для Fixic после Cloud Agent / `publish_worker.py`.

Формат: `scripts/publish_incident.py` или автоматически из `publish_engine` при ошибке.

## INC-20261229-001

status: needs-human
run_at: 2026-12-29T15:04:44.452467+00:00
pair: pair3
stage: queue
carousel: —
fix_summary: Глобальная очередь `/Content_Plan/Queue/` пуста (ready=0, queue_total=0, published_pair3=144, failed=0). Публикация не требуется — нужен новый export_publish_bundle из фабрики Karuselka-emdr.
files_changed: —

### Error
```
queue empty at dry-run-first
```

### Context
```json
{"queue_total": 0, "ready": 0, "published": 144, "failed": 0, "cron": "0 15 * * * UTC (pair3 slot)"}
```

### Suggested files to inspect/change
- `scripts/lib/publish_engine.py`

---
