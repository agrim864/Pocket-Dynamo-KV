````md
# Pocket Dynamo KV

A Dynamo-style distributed key–value store written in Go. The project is meant to demonstrate core distributed systems ideas—consistent hashing, replication, quorum reads/writes, durability, and recovery—using clean, testable code.

## Architecture overview (Mermaid)

flowchart LR
  Client[Client] -->|HTTP| Node[Node Process]
  Node -->|PUT/GET/DELETE| Handler[HTTP Handlers]
  Handler -->|Append| WAL[Write-Ahead Log]
  Handler -->|Read/Write| Store[Storage Interface]
  Store -->|Badger| Badger[(BadgerDB)]
  Store -->|Memory| Mem[(MemoryStore)]
  Node -->|Debug| Ring[Consistent Hash Ring]


## Current state

Working local, single-node behavior with:

- HTTP endpoints for `PUT / GET / DELETE`
- Consistent-hash ring with virtual nodes (vnodes)
- BadgerDB persistence integration
- Write-ahead log (WAL) + replay on startup
- Internal peer endpoints for replication and handoff
- Quorum coordinator for read/write fan-out using the ring
- Hinted handoff queue + retry worker
- Anti-entropy sync (periodic best-effort reconciliation)
- Best-effort read repair coordination
- Prometheus metrics endpoint
- Grafana dashboard provisioning (overview)
- Docker Compose stack for nodes + Prometheus + Grafana
- Tests for config, ring, storage, WAL, handlers, and versioning

## Repository structure

- `cmd/node` — main entrypoint for a node process
- `internal/config` — environment config loading and validation
- `internal/ring` — consistent hashing with virtual nodes
- `internal/replication` — node-to-node HTTP client
- `internal/coordinator` — quorum read/write coordinator
- `internal/handoff` — hinted handoff queue and retry loop
- `internal/antientropy` — background reconciliation with peers
- `internal/metrics` — Prometheus metrics
- `internal/storage` — storage interface + BadgerDB and memory backends
- `internal/wal` — write-ahead log with replay
- `internal/version` — LWW version comparison
- `pkg/api` — shared API request/response types
- `deploy/prometheus` — Prometheus config
- `deploy/grafana` — Grafana provisioning + dashboards
- `deploy/docker-compose.yml` — local multi-node stack
- `docs/` — additional specs and future docs

## Request flow (PUT)

```text
Client
  |
  |  PUT /v1/kv/{key}
  v
HTTP handler
  |  validate key/value + build payload
  |  append to WAL
  v
Storage (Badger)
  |
  +--> 201/200 response
````

## Recovery flow (WAL replay)

```text
Node start
  |
  |  open Badger + WAL
  v
WAL replay
  |
  |  read records sequentially
  v
Apply to storage
  |
  +--> ready to serve requests
```

## Running locally

The node loads configuration from environment variables. The main process is `cmd/node`.

```bash
go run ./cmd/node
```

By default it listens on `:8080`. Override the bind address:

```bash
LISTEN_ADDR=:8080 go run ./cmd/node
```

## Docker Compose (local cluster)

Start a 3-node cluster with Prometheus + Grafana:

```bash
docker compose -f deploy/docker-compose.yml up -d --build
```

Node URLs:

* node1: `http://localhost:8081`
* node2: `http://localhost:8082`
* node3: `http://localhost:8083`

Grafana:

* `http://localhost:3000` (admin/admin)

Prometheus:

* `http://localhost:9090`

## API surface

### Client endpoints

* `PUT /v1/kv/{key}` — store a value (WAL first, then storage)
* `GET /v1/kv/{key}` — return a value or `404`
* `DELETE /v1/kv/{key}` — write a tombstone for a key

### System endpoints

* `GET /healthz` — returns `200` if the server is up
* `GET /debug/ring` — returns node list and vnode count
* `GET /metrics` — Prometheus metrics

### Internal endpoints (for replication features)

* `POST /internal/replicate` — apply a write with version metadata
* `POST /internal/handoff` — apply a batch of writes
* `GET /internal/keys` — list keys (used by anti-entropy)
* `GET /internal/sync` — trigger a one-time sync with a peer

Full request/response shapes live in `docs/api.md`.

## Consistent hashing (ring)

The ring uses consistent hashing with virtual nodes (vnodes).

How it works:

* Each physical node is assigned `N` vnode tokens.
* A key is hashed to a point on the ring.
* The primary node is the first token encountered clockwise from the key’s hash.
* Replicas are the next distinct nodes when walking clockwise.

Current usage:

* The ring is constructed from `PEERS` and `VNODE_COUNT`.
* `/debug/ring` returns ring-derived nodes and vnode count.
* The coordinator uses the ring to pick replica sets for read/write quorums.

## Storage layer

Storage is abstracted behind `internal/storage.Store`:

* `Get(key)`
* `Put(key, payload)`
* `Delete(key, payload)`
* `Keys()`
* `Close()`

Implementations:

* `MemoryStore` — in-memory map (used in tests)
* `BadgerStore` — persistent storage using BadgerDB

Stored values are `api.ValuePayload`, containing:

* `Value`
* `Version` (timestamp + node id)
* `TTLExpiryMS` (optional)
* `Tombstone` (true for deletes)

## WAL (write-ahead log)

All writes are appended to a WAL before applying to storage:

* `AppendPut` for `PUT`
* `AppendDelete` for `DELETE`

On startup:

* WAL is replayed into storage to recover state.

Fsync modes:

* `WAL_FSYNC_MODE=always` — sync on every entry
* `WAL_FSYNC_MODE=periodic` — sync every 1s in a background loop

WAL file location:

* `${DATA_DIR}/wal.log`

## Hinted handoff

When a replica is unreachable during a write, the coordinator queues the write for later delivery. A background worker retries delivery using `/internal/handoff`.

Current behavior:

* In-memory queue per target peer
* Retry interval controlled by `HANDOFF_RETRY_MS`
* Best-effort delivery; no persistence yet

## Anti-entropy (MVP)

Nodes periodically reconcile data with peers:

* Fetch peer keys via `/internal/keys`
* Compare versions with local store (LWW)
* Apply newer values locally or push local values to the peer

This is intentionally simple and does not use Merkle trees yet.

## Metrics

Prometheus metrics are exposed at `/metrics`, including:

* `requests_total{op,method}`
* `errors_total{op,method,status}`
* `request_duration_seconds{op,method}`

## Grafana

Provisioning files live under `deploy/grafana`:

* Datasource: `deploy/grafana/provisioning/datasources/datasource.yml`
* Dashboard provider: `deploy/grafana/provisioning/dashboards/dashboard.yml`
* Dashboard JSON: `deploy/grafana/dashboards/mini-dynamo.json`

Prometheus scrape config:

* `deploy/prometheus/prometheus.yml`

## Versioning and conflicts

Uses LWW (Last-Write-Wins):

* Compare `(timestamp_ms, node_id)` lexicographically.
* The newer version overwrites the older.

Current behavior:

* `/internal/replicate` rejects older versions with HTTP `409`.

## Configuration reference

Environment variables (all optional unless noted):

* `NODE_ID` — node identity (defaults to hostname or generated id)
* `PEERS` — comma-separated list of nodes (defaults to `NODE_ID`)
* `SELF_PEER` — address of this node; must appear in `PEERS`
* `RF` — replication factor (default `3`)
* `R` — read quorum (default `2`)
* `W` — write quorum (default `2`)
* `VNODE_COUNT` — vnodes per node (default `128`)
* `TIMEOUT_MS` — replica timeout (default `250`)
* `WAL_FSYNC_MODE` — `always` or `periodic` (default `periodic`)
* `HANDOFF_RETRY_MS` — retry interval (default `1000`)
* `ANTI_ENTROPY_INTERVAL` — interval in ms (default `30000`)
* `API_TOKEN` — optional shared secret
* `MAX_KEY_BYTES` — max key size (default `1024`)
* `MAX_VALUE_BYTES` — max value size (default `1048576`)
* `DATA_DIR` — Badger/WAL directory (default `data`)

Validation rules:

* `RF >= R` and `RF >= W`
* sizes/timeouts must be positive
* `DATA_DIR` must be non-empty
* `SELF_PEER` must exist in `PEERS`
* `PEERS` entries may be `host:port` or full URLs (the client adds `http://` if missing)

Example config: `.env.example`

## Tests

Run all tests:

```bash
go test ./...
```

Covered areas:

* Config validation (`internal/config`)
* Consistent hashing (`internal/ring`)
* WAL append/replay (`internal/wal`)
* Storage backends (`internal/storage`)
* API handlers and internal endpoints (`cmd/node`)
* Coordinator + handoff (`internal/coordinator`, `internal/handoff`)
* Anti-entropy manager (`internal/antientropy`)
* Version comparison (`internal/version`)

## Known limitations

* Single process per node (client + internal share one HTTP port)
* Hinted handoff queue is in-memory only
* Anti-entropy is key-list based (no Merkle trees yet)

## Roadmap

* Durable hinted handoff queue
* Optional Merkle-tree anti-entropy
* Alerting + runbooks polish

## Changelog (manual)

Recent milestones:

* Added Badger storage backend behind a storage interface
* Added WAL with replay on startup
* Added consistent hashing ring with vnodes
* Implemented client and internal HTTP handlers
* Added quorum coordinator and replication HTTP client
* Added hinted handoff queue and retry worker
* Added anti-entropy sync manager and key listing endpoints
* Added Prometheus metrics endpoint
* Added Grafana dashboard + Prometheus scrape config
* Added Docker Compose stack and Dockerfile
* Added tests for config, ring, WAL, storage, versioning, and handlers

```
::contentReference[oaicite:0]{index=0}
```
