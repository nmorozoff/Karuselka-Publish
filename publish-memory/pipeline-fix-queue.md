# Publish pipeline fix queue

Инциденты для Fixic после Cloud Agent / `publish_worker.py`.

Формат: `scripts/publish_incident.py` или автоматически из `publish_engine` при ошибке.

## INC-20261209-001

status: needs-human
run_at: 2026-12-09T15:00:49.284391+00:00
pair: pair3
stage: queue
carousel: —

### Error
```
queue empty at dry-run-first
```

### Context
```json
{
  "ready_before": 0,
  "queue_total_before": 1,
  "stale_purged": "crsl_k3_20261205_0810_bordo_5931",
  "junk_purged": "crsl_k3_20261203_1533_bordo_7702"
}
```

### fix_summary
Очередь без publishable каруселей. Операционно удалены stale (уже в published) и пустая папка без слайдов. Требуется новый экспорт фабрики в `/Content_Plan/Queue/`.

### files_changed
нет изменений в репозитории (очистка очереди на стороне хранилища)

---
