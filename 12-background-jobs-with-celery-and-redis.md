# Background Jobs with Celery & Redis

In a vendor payment automation platform, invoice processing, reconciliation, and file transfers were too slow to run inside API requests. **Celery** with **Redis** as the broker moved that work to the background — the API stayed fast and the heavy lifting happened in workers.

## How it works

~~~text
API request ──► enqueue task ──► Redis (broker) ──► Celery workers ──► DB / S3 / SFTP
     │
     └── responds immediately (202 Accepted + task id)
~~~

## Setup

~~~python
# app/worker.py
from celery import Celery

celery_app = Celery("payments", broker="redis://redis:6379/0", backend="redis://redis:6379/1")
celery_app.conf.update(
    task_acks_late=True,           # re-queue if a worker crashes mid-task
    worker_prefetch_multiplier=1,  # fair distribution of long tasks
    task_time_limit=600,
)
~~~

## A safe, retryable task

~~~python
@celery_app.task(bind=True, autoretry_for=(ConnectionError,), retry_backoff=True, max_retries=5)
def process_invoice(self, invoice_id: int):
    invoice = Invoice.objects.get(id=invoice_id)
    if invoice.status == "PROCESSED":      # idempotency guard
        return "already processed"
    result = reconcile(invoice)
    invoice.mark_processed(result)
    return "ok"
~~~

Calling it from a view:

~~~python
process_invoice.delay(invoice.id)
~~~

## Scheduled jobs with Celery Beat

~~~python
from celery.schedules import crontab

celery_app.conf.beat_schedule = {
    "daily-reconciliation": {
        "task": "app.tasks.run_reconciliation",
        "schedule": crontab(hour=1, minute=0),
    },
}
~~~

## Lessons learned

1. **Make every task idempotent** – retries will happen; a payment must never be processed twice.
2. **Pass IDs, not objects** – load fresh data inside the task.
3. **Set time limits and retry limits** – silent, endless retries are worse than failures.
4. **Monitor queue length** – a growing backlog is your earliest warning sign (Flower is great for this).
5. **Use separate queues** for slow and fast tasks so reports don't block notifications.

## Redis beyond the broker

Redis also works well as a **cache** for expensive lookups:

~~~python
import json, redis

r = redis.Redis(host="redis", port=6379, db=2)

def get_vendor_summary(vendor_id):
    key = "vendor:summary:" + str(vendor_id)
    cached = r.get(key)
    if cached:
        return json.loads(cached)
    data = build_summary(vendor_id)
    r.setex(key, 300, json.dumps(data))   # cache for 5 minutes
    return data
~~~

---
*Part of my [Backend Engineering Notes](./README.md) series.*
