# Batching and multi-id changes

This walkthrough shows two different bulk shapes:

1. `{"events": [...]}` - many different events in one Lambda invocation.
2. `entity_keys: [...]` - one logical change applied to many sensitivity rows.

Both shapes produce one `event_group_id`. Each resulting event gets its own deterministic `source_event_id` and audit row.

## Setup

```bash
./scripts/reset-demo-data.sh
./scripts/send-events.sh events/lifecycle/05_add_aur_and_dnp.json lambda
```

The second command creates sensitivities `…0015` and `…0016`, so the three sensitivity IDs used below exist:

| ID | Type | Status |
| --- | --- | --- |
| `…0014` | FOIA/40(2) | `internal_review` |
| `…0015` | AUR/AUR-001 | `active` |
| `…0016` | do not publish | `active` |

## Stage 1 - Batch wrapper: different events, one invocation

JSON sent to `metadata-change-processor`:

```json
{
  "events": [
    {
      "entity_type": "department",
      "entity_key": {
        "department_id": "20000000-0000-4000-8000-a00000000001"
      },
      "change_type": "I",
      "changes": {
        "department_code": "BATCH",
        "name": "Batch Demo Department"
      },
      "changed_by": {
        "id": "seed",
        "name": "Seed"
      },
      "reason": "Batch wrapper demo",
      "source": "batch-demo"
    },
    {
      "entity_type": "series",
      "entity_key": {
        "series_id": "20000000-0000-4000-8000-a00000000002"
      },
      "change_type": "I",
      "changes": {
        "department_id": "20000000-0000-4000-8000-a00000000001",
        "series_code": "B1",
        "name": "Batch series"
      },
      "changed_by": {
        "id": "seed",
        "name": "Seed"
      },
      "reason": "Batch wrapper demo",
      "source": "batch-demo"
    },
    {
      "entity_type": "record",
      "entity_key": {
        "record_id": "20000000-0000-4000-8000-a00000000003"
      },
      "change_type": "I",
      "changes": {
        "series_id": "20000000-0000-4000-8000-a00000000002",
        "record_reference": "BATCH-001"
      },
      "changed_by": {
        "id": "seed",
        "name": "Seed"
      },
      "reason": "Batch wrapper demo",
      "source": "batch-demo"
    }
  ]
}
```

Result in `archive.department`:

| department_id | department_code | name | updated_at |
| --- | --- | --- | --- |
| `B…0001` | BATCH | Batch Demo Department | t1 |

Result in `archive.series`:

| series_id | department_id | series_code | name | updated_at |
| --- | --- | --- | --- | --- |
| `B…0002` | `B…0001` | B1 | Batch series | t2 |

Result in `archive.record`:

| record_id | series_id | record_reference | updated_at |
| --- | --- | --- | --- |
| `B…0003` | `B…0002` | BATCH-001 | t3 |

Audit rows in `archive.metadata_change_event`:

| event_group_id | source_event_id | entity_type | entity_id | change_type | outcome | processing_status |
| --- | --- | --- | --- | --- | --- | --- |
| `Gbatch` | `E1` | department | `B…0001` | I | inserted | processed |
| `Gbatch` | `E2` | series | `B…0002` | I | inserted | processed |
| `Gbatch` | `E3` | record | `B…0003` | I | inserted | processed |

Why this matters: one invocation creates three entities and three audit rows. The Lambda commits each event separately but keeps a single `event_group_id` for the whole batch.

## Stage 2 - `entity_keys`: one change, many targets

Before the update:

```sql
SELECT sensitivity_id, sensitivity_type, sensitivity_status, archivist_note
FROM archive.sensitivity
ORDER BY updated_at, sensitivity_id;
```

| sensitivity_id | sensitivity_type | sensitivity_status | archivist_note |
| --- | --- | --- | --- |
| `…0014` | FOIA | `internal_review` | Initial redacted-title sensitivity |
| `…0015` | AUR | `active` | Sensitive content identified in original title |
| `…0016` | do not publish | `active` | Open in principle; not published due to copyright |

JSON:

```json
{
  "entity_type": "sensitivity",
  "entity_keys": [
    {
      "sensitivity_id": "10000000-0000-4000-8000-a00000000014"
    },
    {
      "sensitivity_id": "10000000-0000-4000-8000-a00000000015"
    },
    {
      "sensitivity_id": "10000000-0000-4000-8000-a00000000016"
    }
  ],
  "change_type": "U",
  "changes": {
    "archivist_note": "Bulk note applied to multiple sensitivities"
  },
  "changed_by": {
    "id": "sensitivity.officer",
    "name": "Closure Officer"
  },
  "reason": "Demonstrate multi-entity same-change payload",
  "source": "bulk-demo"
}
```

After the update:

| sensitivity_id | sensitivity_type | sensitivity_status | archivist_note | updated_at |
| --- | --- | --- | --- | --- |
| `…0014` | FOIA | `internal_review` | Bulk note applied to multiple sensitivities | t4 |
| `…0015` | AUR | `active` | Bulk note applied to multiple sensitivities | t4 |
| `…0016` | do not publish | `active` | Bulk note applied to multiple sensitivities | t4 |

Audit rows:

| event_group_id | source_event_id | entity_type | entity_id | change_type | outcome | processing_status |
| --- | --- | --- | --- | --- | --- | --- |
| `Gmulti` | `E14` | sensitivity | `…0014` | U | updated | processed |
| `Gmulti` | `E15` | sensitivity | `…0015` | U | updated | processed |
| `Gmulti` | `E16` | sensitivity | `…0016` | U | updated | processed |

`history.sensitivity` rows created by the update:

| sensitivity_id | sensitivity_status | archivist_note | valid_from | valid_to | is_current | source_event_id |
| --- | --- | --- | --- | --- | --- | --- |
| `…0014` | `internal_review` | Bulk note applied to multiple sensitivities | t4 | null | true | `E14` |
| `…0015` | `active` | Bulk note applied to multiple sensitivities | t4 | null | true | `E15` |
| `…0016` | `active` | Bulk note applied to multiple sensitivities | t4 | null | true | `E16` |

Why this matters: the caller writes one logical change. The Lambda expands it into three events with:

- the same `event_group_id`: `Gmulti`
- different deterministic `source_event_id` values: `E14`, `E15`, `E16`
- one audit row and one SCD2 history row per target

The deterministic `source_event_id` values also make resending the same logical change safe: the second send is detected as a duplicate and does not write another audit or history row.
