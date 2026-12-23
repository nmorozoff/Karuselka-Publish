# Publish pipeline fix queue

Инциденты для Fixic после Cloud Agent / `publish_worker.py`.

Формат: `scripts/publish_incident.py` или автоматически из `publish_engine` при ошибке.

## INC-20261223-001

status: needs-human
run_at: 2026-12-23T17:02:15.352177+00:00
pair: pair2
stage: queue
carousel: —
fix_summary: глобальная Queue без ready-папок (ready=0, failed=0, published=144). Публикация не выполнялась (dry-run-first aborted). Нужно пополнить очередь фабрикой Karuselka-emdr (export_publish_bundle).

### Error
```
queue empty at dry-run-first
```

### Context
```json
{"publish_status_at": "2026-12-23T17:02:09Z", "ready": 0, "next_fifo": null}
```

### Suggested files to inspect/change
- `scripts/lib/publish_engine.py`

---
