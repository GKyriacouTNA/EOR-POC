# Demo walkthroughs

Presentation-ready walkthroughs for the PoC. Each file shows the JSON input, the focused table output, and the explanation. No running scripts required.

## Order

1. [Sensitivity end: rules, manual override, expiry](01-sensitivity-end-and-expiry.md) - automatic end calculation, manual override, then the expiry Lambda.
2. [Sensitivity lifecycle](02-lifecycle.md) - review states and derived exposure.
3. [Batching and multi-id changes](03-batching.md) - batch wrapper and `entity_keys` expansion.

## Setup commands

Build infrastructure once:

```bash
./scripts/demo-initial-state.sh
```

Each demo normally starts from a clean seed:

```bash
./scripts/reset-demo-data.sh
```

JSON in these walkthroughs matches the event contract accepted by the Lambda. Commands shown are the same commands used by the demo scripts.

## Conventions

- `…0014` means `10000000-0000-4000-8000-a00000000014`.
- `B…0001` means `20000000-0000-4000-8000-a00000000001`.
- `t0`, `t1`, ... are real database timestamps from a run. They differ each time; only their order matters.
- `Gbatch`, `Gmulti`, and `E14` are stand-ins for generated UUIDs.
- Table output is shown with shortened IDs for readability. The stored values are full UUIDs.
