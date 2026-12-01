# Sensitivity end: rules, manual override, expiry

This walkthrough answers three questions:

1. Can an event omit `sensitivity_end` and still produce a stored end date?
2. How does changing `sensitivity_rule` change that date?
3. What happens when a manual end date is already in the past?

The last step uses the `sensitivity-expiry-checker` Lambda. The PoC invokes it by hand. In a real deployment the same Lambda can be put on a cron schedule, for example EventBridge `rate(1 day)`, with no payload change.

## Rules used here

`archive.sensitivity` stores `sensitivity_start`, `sensitivity_period`, `sensitivity_rule`, and `sensitivity_end`. The Lambda computes `sensitivity_end` on write for automatic rules.

| Rule | Meaning |
| --- | --- |
| `EXACT_PERIOD` | `sensitivity_end = sensitivity_start + sensitivity_period` |
| `JAN_AFTER_PERIOD` | Take `start + period`, then use `01-01` of the following year |
| `MANUAL` | Event must supply `sensitivity_end` explicitly; it overrides any computed date |

Payload restrictions:

- Automatic rules must **not** include `sensitivity_end`.
- `MANUAL` must include `sensitivity_end`, even if the value is `null`.
- Changing an existing row to `MANUAL` also requires an explicit `sensitivity_end`.

For this walkthrough, use sensitivity `…0018` on seeded description `…0007`. The ID is illustrative; use any unused sensitivity UUID.

## Stage 1 - Insert with no `sensitivity_end`

JSON sent to `metadata-change-processor`:

```json
[
  {
    "entity_type": "sensitivity",
    "entity_key": {
      "sensitivity_id": "10000000-0000-4000-8000-a00000000018"
    },
    "change_type": "I",
    "changes": {
      "version_id": null,
      "version_title_id": null,
      "version_description_id": "10000000-0000-4000-8000-a00000000007",
      "version_path_id": null,
      "sensitivity_type": "FOIA",
      "sensitivity_type_code": "40(2)",
      "sensitivity_status": "active",
      "sensitivity_start": "2026-02-01",
      "sensitivity_period": "P2Y5M",
      "sensitivity_rule": "EXACT_PERIOD",
      "review_date": null,
      "review_outcome": null,
      "schedule_reference": null,
      "archivist_note": "End-rule walkthrough"
    },
    "changed_by": {
      "id": "demo",
      "name": "Presenter"
    },
    "reason": "Show automatic end calculation",
    "source": "end-rules-demo"
  }
]
```

No `sensitivity_end` field is supplied. Result:

```sql
SELECT sensitivity_id, sensitivity_start, sensitivity_period,
       sensitivity_rule, sensitivity_end, sensitivity_status
FROM archive.sensitivity
WHERE sensitivity_id = '10000000-0000-4000-8000-a00000000018';
```

| sensitivity_id | sensitivity_start | sensitivity_period | sensitivity_rule | sensitivity_end | sensitivity_status |
| --- | --- | --- | --- | --- | --- |
| `…0018` | 2026-02-01 | P2Y5M | `EXACT_PERIOD` | **2028-07-01** | `active` |

Why: `2026-02-01 + P2Y5M = 2028-07-01`. The Lambda stored that date in `sensitivity_end`.

## Stage 2 - Change only the rule

JSON:

```json
[
  {
    "entity_type": "sensitivity",
    "entity_key": {
      "sensitivity_id": "10000000-0000-4000-8000-a00000000018"
    },
    "change_type": "U",
    "changes": {
      "sensitivity_rule": "JAN_AFTER_PERIOD"
    },
    "changed_by": {
      "id": "demo",
      "name": "Presenter"
    },
    "reason": "Change automatic end rule",
    "source": "end-rules-demo"
  }
]
```

The event does not repeat start or period. The Lambda reads both from the stored row. Result:

| sensitivity_id | sensitivity_start | sensitivity_period | sensitivity_rule | sensitivity_end |
| --- | --- | --- | --- | --- |
| `…0018` | 2026-02-01 | P2Y5M | `JAN_AFTER_PERIOD` | **2029-01-01** |

Why: start plus period is `2028-07-01`; `JAN_AFTER_PERIOD` moves the end to `2029-01-01`.

## Stage 3 - Manual override with a past date

JSON:

```json
[
  {
    "entity_type": "sensitivity",
    "entity_key": {
      "sensitivity_id": "10000000-0000-4000-8000-a00000000018"
    },
    "change_type": "U",
    "changes": {
      "sensitivity_rule": "MANUAL",
      "sensitivity_end": "2025-01-01"
    },
    "changed_by": {
      "id": "demo",
      "name": "Presenter"
    },
    "reason": "Override computed end with a manual past date",
    "source": "end-rules-demo"
  }
]
```

Result:

| sensitivity_id | sensitivity_rule | sensitivity_end | sensitivity_status |
| --- | --- | --- | --- |
| `…0018` | `MANUAL` | **2025-01-01** | `active` |

This is the override: the manual value is stored even though it is earlier than both automatic results. While the rule is `MANUAL`, the Lambda does not recompute the end from start and period.

The SCD2 history now shows each end calculation as its own row:

```sql
SELECT sensitivity_status, sensitivity_rule, sensitivity_end,
       valid_from, valid_to, is_current
FROM history.sensitivity
WHERE sensitivity_id = '10000000-0000-4000-8000-a00000000018'
ORDER BY valid_from;
```

| sensitivity_status | sensitivity_rule | sensitivity_end | valid_from | valid_to | is_current |
| --- | --- | --- | --- | --- | --- |
| `active` | `EXACT_PERIOD` | 2028-07-01 | t0 | t1 | false |
| `active` | `JAN_AFTER_PERIOD` | 2029-01-01 | t1 | t2 | false |
| `active` | `MANUAL` | 2025-01-01 | t2 | null | true |

## Stage 4 - Run the expiry checker

Command:

```bash
./scripts/check-sensitivity-expiry.sh
```

This invokes the `sensitivity-expiry-checker` Lambda with `{}`. The checker finds `active` rows with `sensitivity_end < current_date` and emits one deterministic `U` event per row, setting `sensitivity_status = 'expired'`.

Representative output:

```json
{
  "event_group_id": "<run uuid>",
  "candidates": 1,
  "applied": 1,
  "duplicates": 0,
  "failed": 0,
  "results": [
    {
      "outcome": "updated",
      "entity_type": "sensitivity",
      "entity_id": "10000000-0000-4000-8000-a00000000018",
      "event_group_id": "<run uuid>",
      "source_event_id": "<deterministic uuid>"
    }
  ]
}
```

Result in `archive.sensitivity`:

| sensitivity_id | sensitivity_status | sensitivity_end | updated_at |
| --- | --- | --- | --- |
| `…0018` | **`expired`** | 2025-01-01 | t3 |

Audit rows for `…0018`:

| event_group_id | source_event_id | change_type | outcome | processing_status | source_system | changes (summary) |
| --- | --- | --- | --- | --- | --- | --- |
| `G1` | `E1` | I | inserted | processed | `end-rules-demo` | `EXACT_PERIOD`, no end supplied |
| `G2` | `E2` | U | updated | processed | `end-rules-demo` | `sensitivity_rule=JAN_AFTER_PERIOD` |
| `G3` | `E3` | U | updated | processed | `end-rules-demo` | `MANUAL`, end `2025-01-01` |
| `G4` | `E4` | U | updated | processed | `expiry-checker` | `sensitivity_status=expired` |

Final history row:

| sensitivity_status | sensitivity_rule | sensitivity_end | valid_from | valid_to | is_current |
| --- | --- | --- | --- | --- | --- |
| `expired` | `MANUAL` | 2025-01-01 | t3 | null | true |

## Stage 5 - Run it again

```bash
./scripts/check-sensitivity-expiry.sh
```

```json
{
  "event_group_id": "<new run uuid>",
  "candidates": 0,
  "applied": 0,
  "duplicates": 0,
  "failed": 0,
  "results": []
}
```

The row is no longer `active`, so there is nothing to expire. No new audit or history row is written. This is why the checker is safe to schedule: a cron invocation is just another run, and reruns do not duplicate the expiry event.

## Guardrails

These are rejected by the Lambda, not silent corrections:

| Attempt | Result |
| --- | --- |
| `sensitivity_rule: "EXACT_PERIOD"` plus `sensitivity_end` | `sensitivity_end may only be supplied when sensitivity_rule is MANUAL` |
| `sensitivity_rule: "MANUAL"` with no `sensitivity_end` | `sensitivity_end must be explicitly provided when sensitivity_rule is MANUAL` |
| Automatic rule with missing `sensitivity_start` | `sensitivity_start required for automatic sensitivity_end` |
