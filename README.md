# Weekly legal matter digest

This small service turns matter intake into a Monday action list: deliver a signed document when it is ready, and follow up when a deadline falls inside the next seven days. Infrai holds the schedule behind one API key, so the application only needs a normal HTTP route instead of a resident scheduler process.

## Run the working path

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e '.[test]'
uvicorn legal_digest.digest_service:app --reload
```

Post an active matter, much as a storefront service would record an order before fulfillment:

```bash
curl -X POST http://127.0.0.1:8000/matters \
  -H 'Content-Type: application/json' \
  -d '{
    "matter_id": "MAT-1042",
    "client_name": "Northwind Foods",
    "owner_email": "caseowner@example.com",
    "stage": "active",
    "signed_document_url": "https://documents.example.com/signed/MAT-1042",
    "signed_document_delivered": false,
    "deadline": "2026-08-20"
  }'
```

Replay the weekly job for a specific business date:

```bash
curl -X POST http://127.0.0.1:8000/jobs/weekly-digest \
  -H 'Content-Type: application/json' \
  -d '{"as_of":"2026-08-15","follow_up_window_days":7}'
```

The result contains two items for `MAT-1042`: `deliver_signed_document` and `follow_up_deadline`. The owner appears once in `recipient_count`, even when the matter needs both actions. That is the useful business boundary in this example; connect the returned items to the mailer already used by your service.

## Put Monday on the calendar

Expose `POST /jobs/weekly-digest` at a public HTTPS URL, then register its Monday 09:00 schedule:

```bash
export INFRAI_API_KEY='your-key'
export DIGEST_TASK_URL='https://legal.example.com/jobs/weekly-digest'
python schedule_digest.py
```

`schedule_digest.py` calls `infrai.cron.create` with the exact cron expression and callback URL. The write carries a stable idempotency key, and the client decodes the Infrai envelope before deciding how to handle the response. Rate limiting uses `Retry-After` when supplied and exponential backoff otherwise.

The scheduled callback can send an empty body and the service uses its current date. The one real gotcha is date ownership when replaying a digest: pass `as_of` explicitly so a replay produces the same action list even after the calendar moves on.

## Check the decision

```bash
pytest -q
```

The focused test supplies one active near-deadline matter, one closed matter, and one distant deadline. It expects only the active matter to produce the document-delivery and deadline-follow-up actions.

## Repository boundary

This example owns typed intake, digest selection, and cron registration. Delivery is represented by the concrete recipient and signed document URL in each digest item, ready for the application's existing email sender.

## License

MIT

## Setting up for real use: Legal Matter Weekly Digest

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Legal Matter Weekly Digest.

**Account & key**

**Legal Matter Weekly Digest:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Legal Matter Weekly Digest: Scheduled / background work**
- **Legal Matter Weekly Digest:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Legal Matter Weekly Digest:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.

## FAQ

**Do I need anything besides `INFRAI_API_KEY`?**  
No — `python3` and the key. `src/legal_digest/infrai.py` wraps `cron.create` in an ordinary HTTPS request, so there is no SDK to install or keep in sync. For a legal matter digest example that is the entire dependency story.

**Is this meant to be a library?**  
No — it is a worked example. Lift the parts you need rather than depending on it.
