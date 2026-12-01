# Sensitivity lifecycle: internal review outcomes

This walkthrough shows one FOIA sensitivity that is **close to expiry but not yet expired**. It enters internal review, then follows one of two outcomes:

- **Lifted**: the review outcome is recorded, the expiry date arrives, and the checker marks the row `expired`.
- **Upheld**: the review outcome is recorded, the expiry date arrives, and the row becomes a long-running AUR sensitivity with no end date.

Two places to watch:

- `archive.sensitivity` is the stored, authoritative row.
- `archive.current_version_display` is a view. `sensitivity_exposure` exists **only in the view**, not in `archive.sensitivity`.

## Rules needed for this demo

| Concept | Rule |
| --- | --- |
| Target | A sensitivity targets exactly one of version, version title, version description, or version path. |
| Sensitivity types | `FOIA`, `AUR`, `Retained`, `not crown copyright`, `commercial`, `do not publish` |
| Sensitivity type codes | Free text paired with the type, for example `40(2)` for FOIA |
| Restricting statuses | `active`, `internal_review`, `advisory_council_review` |
| Non-restricting statuses | `cancelled`, `expired`, `superceeded` |
| Review fields | `review_date` and `review_outcome` stay `null` while under review. The outcome is written on the next status (`active` or `cancelled`). |
| Review outcomes | `upheld` or `lifted` |
| `do not publish` | Restricting whenever its status is one of the restricting statuses. |
| End date | Stored in `sensitivity_end`. The Lambda computes it on write from `sensitivity_start`, `sensitivity_period`, and `sensitivity_rule`; `MANUAL` requires an explicit end. |
| Exposure view | `archive.current_version_display.sensitivity_exposure` is derived from existing version targets. It is never written by an event. |

Exposure is calculated over these version targets: the version row itself plus its title, description, and path rows.

| Exposure | Meaning |
| --- | --- |
| `OPEN` | No restricting sensitivity on any target in the version. |
| `PARTIALLY_OPEN` | At least one restricted target and at least one unrestricted target. |
| `CLOSED` | Every existing target is restricted. |

## Setup - active row ending soon

Start from the seeded FOIA sensitivity and reshape it into an active row that ends soon. The demo date is `2026-12-01`; the row ends on `2026-12-15`, so it is close to expiry but still active.

```json
[
  {
    "entity_type": "sensitivity",
    "entity_key": {
      "sensitivity_id": "10000000-0000-4000-8000-a00000000014"
    },
    "change_type": "U",
    "changes": {
      "sensitivity_status": "active",
      "sensitivity_start": "2023-12-15",
      "sensitivity_period": "P3Y",
      "sensitivity_rule": "EXACT_PERIOD",
      "review_date": null,
      "review_outcome": null
    },
    "changed_by": {
      "id": "sensitivity.officer",
      "name": "Closure Officer"
    },
    "reason": "Set up a near-expiry FOIA sensitivity",
    "source": "lifecycle-demo"
  }
]
```

Stored row:

| sensitivity_id | target | type | status | start | period | rule | end | review_date | review_outcome |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `…0014` | title `…0013` (redacted) | FOIA/40(2) | `active` | 2023-12-15 | P3Y | `EXACT_PERIOD` | 2026-12-15 | null | null |

The view sees five targets on version `…0006`:

| Target | ID | Restricted? | By |
| --- | --- | --- | --- |
| version | `…0006` | no | - |
| title, original | `…0005` | no | - |
| title, redacted | `…0013` | **yes** | `…0014` (`active`) |
| description | `…0007` | no | - |
| path | `…0008` | no | - |

```sql
SELECT record_reference, version_code, default_title, sensitivity_exposure
FROM archive.current_version_display
WHERE version_id = '10000000-0000-4000-8000-a00000000006';
```

| record_reference | version_code | default_title | sensitivity_exposure |
| --- | --- | --- | --- |
| REC-001 | en_1 | Demonstration record | **`PARTIALLY_OPEN`** |

One restricted target out of five. The redacted title is restricted, but the original title, description, path, and version row remain unrestricted.

## Stage 1 - Enter internal review

JSON:

```json
[
  {
    "entity_type": "sensitivity",
    "entity_key": {
      "sensitivity_id": "10000000-0000-4000-8000-a00000000014"
    },
    "change_type": "U",
    "changes": {
      "sensitivity_status": "internal_review",
      "review_date": null,
      "review_outcome": null
    },
    "changed_by": {
      "id": "sensitivity.officer",
      "name": "Closure Officer"
    },
    "reason": "Enter internal review; outcome pending",
    "source": "lifecycle-demo"
  }
]
```

Result in `archive.sensitivity`:

| sensitivity_id | sensitivity_status | review_date | review_outcome | sensitivity_end | updated_at |
| --- | --- | --- | --- | --- | --- |
| `…0014` | **`internal_review`** | null | null | 2026-12-15 | t1 |

View result:

| sensitivity_exposure |
| --- |
| `PARTIALLY_OPEN` |

Why: `internal_review` is restricting, so the redacted title stays closed while the review is pending. The review fields stay `null` until an outcome is recorded.

At this point there are two alternative endings. Both start from the same stored row: `internal_review`, end `2026-12-15`, review outcome pending.

## Branch A - Review lifted, then expires

Assume the clock has reached `2026-12-16`, the day after the stored end date.

First record the lifted outcome:

```json
[
  {
    "entity_type": "sensitivity",
    "entity_key": {
      "sensitivity_id": "10000000-0000-4000-8000-a00000000014"
    },
    "change_type": "U",
    "changes": {
      "sensitivity_status": "active",
      "review_date": "2026-12-15",
      "review_outcome": "lifted"
    },
    "changed_by": {
      "id": "sensitivity.officer",
      "name": "Closure Officer"
    },
    "reason": "Internal review outcome: sensitivity lifted",
    "source": "lifecycle-demo"
  }
]
```

| sensitivity_status | review_date | review_outcome | sensitivity_end |
| --- | --- | --- | --- |
| `active` | 2026-12-15 | `lifted` | 2026-12-15 |

The outcome is now recorded. The row is still `active`, and the end date has passed, so the next checker run will expire it.

```bash
./scripts/check-sensitivity-expiry.sh
```

```json
{
  "event_group_id": "<run uuid>",
  "candidates": 1,
  "applied": 1,
  "duplicates": 0,
  "failed": 0
}
```

Final row:

| sensitivity_id | sensitivity_status | review_date | review_outcome | sensitivity_end |
| --- | --- | --- | --- | --- |
| `…0014` | **`expired`** | 2026-12-15 | `lifted` | 2026-12-15 |

View result:

| record_reference | version_code | default_title | sensitivity_exposure |
| --- | --- | --- | --- |
| REC-001 | en_1 | Demonstration record | **`OPEN`** |

Branch A history after setup, with the seeded row omitted:

```sql
SELECT sensitivity_status, review_date, review_outcome,
       sensitivity_end, valid_from, valid_to, is_current
FROM history.sensitivity
WHERE sensitivity_id = '10000000-0000-4000-8000-a00000000014'
  AND change_reason <> 'Seed initial sensitivity'
ORDER BY valid_from;
```

| sensitivity_status | review_date | review_outcome | sensitivity_end | valid_from | valid_to | is_current |
| --- | --- | --- | --- | --- | --- | --- |
| `active` | null | null | 2026-12-15 | t0 | t1 | false |
| `internal_review` | null | null | 2026-12-15 | t1 | t2 | false |
| `active` | 2026-12-15 | `lifted` | 2026-12-15 | t2 | t3 | false |
| `expired` | 2026-12-15 | `lifted` | 2026-12-15 | t3 | null | true |

Why `OPEN`: `expired` is non-restricting. No target on the version has a restricting sensitivity any more.

## Branch B - Review upheld, converts to AUR

Start again from the same `internal_review` row. Assume the clock has reached `2026-12-16`.

Instead of expiring, the row becomes a long-running AUR sensitivity:

```json
[
  {
    "entity_type": "sensitivity",
    "entity_key": {
      "sensitivity_id": "10000000-0000-4000-8000-a00000000014"
    },
    "change_type": "U",
    "changes": {
      "sensitivity_type": "AUR",
      "sensitivity_type_code": "AUR-001",
      "sensitivity_status": "active",
      "sensitivity_period": null,
      "sensitivity_rule": "MANUAL",
      "sensitivity_end": null,
      "review_date": "2026-12-15",
      "review_outcome": "upheld"
    },
    "changed_by": {
      "id": "sensitivity.officer",
      "name": "Closure Officer"
    },
    "reason": "Internal review upheld; convert to ongoing AUR",
    "source": "lifecycle-demo"
  }
]
```

Final row:

| sensitivity_id | type | status | rule | sensitivity_end | review_date | review_outcome |
| --- | --- | --- | --- | --- | --- | --- |
| `…0014` | AUR | **`active`** | `MANUAL` | null | 2026-12-15 | `upheld` |

View result:

| record_reference | version_code | default_title | sensitivity_exposure |
| --- | --- | --- | --- |
| REC-001 | en_1 | Demonstration record | **`PARTIALLY_OPEN`** |

Why: the AUR row is `active`, so it is restricting. The redacted title stays restricted and the other four targets stay unrestricted.

Why the expiry checker ignores it: the row is `active`, but `sensitivity_end` is `null` (`MANUAL` with no end), and the checker only selects active rows whose end date is in the past. It will stay active until a later manual change.

Branch B history after setup, with the seeded row omitted:

| sensitivity_status | review_date | review_outcome | sensitivity_type | sensitivity_rule | sensitivity_end | valid_from | valid_to | is_current |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `active` | null | null | FOIA | `EXACT_PERIOD` | 2026-12-15 | t0 | t1 | false |
| `internal_review` | null | null | FOIA | `EXACT_PERIOD` | 2026-12-15 | t1 | t2 | false |
| `active` | 2026-12-15 | `upheld` | AUR | `MANUAL` | null | t2 | null | true |

## Branch comparison

| Outcome | Review fields | End | Status after expiry day | Exposure |
| --- | --- | --- | --- | --- |
| Lifted | `2026-12-15`, `lifted` | stays `2026-12-15` | `expired` | `OPEN` |
| Upheld | `2026-12-15`, `upheld` | changed to `null` by `MANUAL` | `active` AUR | `PARTIALLY_OPEN` |
