# Publish pipeline fix queue

Инциденты для Fixic после Cloud Agent / `publish_worker.py`.

Формат: `scripts/publish_incident.py` или автоматически из `publish_engine` при ошибке.

## INC-20261214-001

status: needs-human
run_at: 2026-12-14T17:01:49.208976+00:00
pair: pair2
stage: queue
carousel: —
fix_summary: Глобальная очередь `/Content_Plan/Queue` пуста (ready=0, failed=0). Публикация корректно остановлена на dry-run-first. Нужен экспорт каруселей с фабрики (Karuselka-emdr) в Queue — publish не генерирует контент.
files_changed: —

### Error
```
queue empty at dry-run-first
```

### Context
```json
{"ready": 0, "published": 136, "failed": 0, "next_fifo": null}
```

### Suggested files to inspect/change
- `scripts/lib/publish_engine.py`

---
