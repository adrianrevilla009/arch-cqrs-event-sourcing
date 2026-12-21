# arch-cqrs-event-sourcing

Six small, isolated examples of CQRS and event sourcing on a tiny Orders domain: a read/write split, a hand-rolled Postgres event store, an Axon aggregate, projection rebuilds, snapshots and event upcasting.

## What is inside

| Folder | What it shows | Run |
| --- | --- | --- |
| [`cqrs-read-write-split`](./cqrs-read-write-split) | A command side that validates and emits events, and a read model fed only by those events | `mvn -q test` |
| [`event-store-handrolled`](./event-store-handrolled) | Append-only Postgres event table with optimistic concurrency on `(stream_id, version)` | `mvn -q test` (needs Docker) |
| [`axon`](./axon) | Axon Framework 4 event-sourced aggregate, tested with the fixture and a real command bus | `mvn -q test` |
| [`projections-rebuild`](./projections-rebuild) | A projection with its own checkpoint that catches up incrementally and rebuilds from zero | `mvn -q test` |
| [`snapshots`](./snapshots) | Loading state from the latest snapshot and counting how many events are replayed | `mvn -q test` |
| [`upcasting`](./upcasting) | Old stored events lifted to the current schema on read, without rewriting storage | `mvn -q test` |

Each folder is its own Maven project; run the command from inside the folder.

## Repository layout

```
.
├── axon/                    # Axon Framework 4 aggregate
├── cqrs-read-write-split/   # command side + event-fed read model
├── event-store-handrolled/  # Postgres events table, optimistic concurrency
├── projections-rebuild/     # checkpointed projection, catch-up and rebuild
├── snapshots/               # snapshot every N events vs full replay
├── upcasting/               # v1 -> v2 event lifting on read
├── .gitignore
└── LICENSE
```

Every folder has the same shape: `pom.xml`, one class in `src/main/java/lab`, one JUnit 5 test class in `src/test/java/lab`, and a `README.md` with goal, what it proves, trade-offs and when not to use it.

## Prerequisites

- Java 21
- Maven 3.8 or newer
- Docker running (only for `event-store-handrolled`, which starts `postgres:16.4-alpine` through Testcontainers)

## Run everything

There is no parent POM, so loop over the folders:

```bash
for d in cqrs-read-write-split projections-rebuild snapshots upcasting axon event-store-handrolled; do
  (cd "$d" && mvn -q test) || break
done
```

`event-store-handrolled` is last because it is the only one that needs Docker. Expected test counts: 2 in each folder except `upcasting`, which has 3.

## Concepts by folder

| Concern | Where |
| --- | --- |
| Separate write and read models | `cqrs-read-write-split` |
| Durable append-only storage and concurrent writers | `event-store-handrolled` |
| Framework-managed aggregates | `axon` |
| Derived views that can resume or be rebuilt | `projections-rebuild` |
| Faster loading of long streams | `snapshots` |
| Changing event schemas without rewriting history | `upcasting` |

## How to read it

Start with `cqrs-read-write-split` for the basic idea, then `event-store-handrolled` to see what an event store is underneath. The remaining folders each isolate one concern and can be read in any order. Only the event store uses real infrastructure; the others are in memory, and Axon runs with its in-memory storage engine. No Spring Boot is used.

## License

MIT, see [`LICENSE`](./LICENSE).
