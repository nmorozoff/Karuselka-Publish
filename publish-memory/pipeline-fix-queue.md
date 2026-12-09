# Publish pipeline fix queue

Инциденты для Fixic после Cloud Agent / `publish_worker.py`.

Формат: `scripts/publish_incident.py` или автоматически из `publish_engine` при ошибке.

## INC-20261209-001

status: needs-human
run_at: 2026-12-09T16:01:41.772875+00:00
pair: pair1
stage: queue
carousel: —

### Error
```
queue empty at dry-run-first
```

### Context
```json
{
  "ready": 0,
  "failed": 0,
  "published": 164,
  "queue_folder": "/Content_Plan/Queue",
  "publish_status_at": "2026-12-09T16:01:21Z"
}
```

### fix_summary
Очередь `/Content_Plan/Queue` пуста (ready=0, failed=0) — не баг publish. Нужна дозагрузка каруселей с фабрики (Karuselka-emdr → export в Queue).

### Suggested files to inspect/change
- (none — cron/automation OK, preflight OK)

---
