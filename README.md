# KVStore-raft-consensus

A distributed key-value store implementation using the **Raft consensus algorithm** to ensure strong consistency and fault tolerance across a cluster of nodes.

## Overview

This project implements a production-ready distributed KV store where:

- **Strong Consistency**: All writes go through the Raft consensus protocol
- **Fault Tolerance**: Cluster survives up to (N-1)/2 node failures
- **Dynamic Membership**: Add/remove nodes from the cluster without downtime
- **Durability**: State persisted to disk (JSON or SQLite)
- **Snapshots**: Log compaction and quick recovery via snapshots

## Architecture

```draft
  ┌───────────────────────────────────────────┐
  │             Client Applications           │
  └───────────────────────────────────────────┘
                        │
        ┌───────────────┼───────────────┐
        │               │               │
    ┌───▼───┐       ┌───▼───┐       ┌───▼───┐
    │ Node1 │       │ Node2 │       │ Node3 │
    │       │       │       │       │       │
    │┌─────┐│       │┌─────┐│       │┌─────┐│
    ││ RPC ││◄──────┤│ RPC │├──────►││ RPC ││
    │└─────┘│       │└─────┘│       │└─────┘│
    │┌─────┐│       │┌─────┐│       │┌─────┐│
    ││ HTTP││       ││ HTTP││       ││ HTTP││
    │└─────┘│       │└─────┘│       │└─────┘│
    │┌─────┐│       │┌─────┐│       │┌─────┐│
    ││Raft ││       ││Raft ││       ││Raft ││
    │└─────┘│       │└─────┘│       │└─────┘│
    │┌─────┐│       │┌─────┐│       │┌─────┐│
    ││ KV  ││       ││ KV  ││       ││ KV  ││
    │└─────┘│       │└─────┘│       │└─────┘│
    └───────┘       └───────┘       └───────┘
```

### Components

- **Consensus Module** (`consensus/`): Raft protocol implementation
- **Storage** (`storage/`): Persistent state management (JSON/SQLite)
- **RPC** (`rpc/`): Inter-node communication
- **HTTP API** (`api/`): Client and manager interfaces
- **Handlers** (`handlers/`): Command processing
- **CLI** (`cli/`): Command-line interface

## Features

### Implemented

- **Core Raft**
  - Leader election with randomized timeouts
  - Log replication with term tracking
  - Commit index management
  - State machine snapshots for log compaction

- **Cluster Management**
  - Joint consensus for safe cluster membership changes
  - Add/remove nodes dynamically
  - Configuration propagation

- **Storage**
  - JSON-based persistence (default)
  - SQLite backend for production deployments
  - State restoration on startup

- **Client API**
  - HTTP endpoints for KV operations
  - Health checks
  - Cluster status monitoring

### In Progress / Planned

- **Security**
  - Authentication and authorization
  - Rate limiting

- **Monitoring**
  - Prometheus metrics
  - Detailed replication lag tracking
  - Cluster health visualization

- **Operational Tools**
  - Force snapshot trigger
  - Leadership transfer
  - Node rebuild operations

## Installation

### Prerequisites

- Go 1.25+
- SQLite3 (optional, for production)

### Setup

```bash
# Clone the repository
git clone https://github.com/mokhatiri/KVStore-raft-consensus.git
cd KVStore-raft-consensus

# Install dependencies
go mod download

# Build
go build -o kvstore ./app

# Or use the CLI directly
go run ./app node -id 1 -config cluster.json
```

## Usage

### Starting a Cluster

#### 1. Create cluster configuration

Create `cluster.json`:

```json
{
  "nodes": [
    {"id": 1, "rpcAddr": "127.0.0.1:8001", "httpAddr": "127.0.0.1:9001", "pprofAddr": "127.0.0.1:6061"},
    {"id": 2, "rpcAddr": "127.0.0.1:8002", "httpAddr": "127.0.0.1:9002", "pprofAddr": "127.0.0.1:6062"},
    {"id": 3, "rpcAddr": "127.0.0.1:8003", "httpAddr": "127.0.0.1:9003", "pprofAddr": "127.0.0.1:6063"}
  ],
  "manager": {"httpAddr": "127.0.0.1:8080", "pprofAddr": "127.0.0.1:6060"}
}
```

RPC (node to node) uses ports 800x, the client HTTP API uses 900x.

#### 2. Start nodes

```bash
# Terminal 1 - Start Node 1
go run ./app node -id 1 -config cluster.json

# Terminal 2 - Start Node 2
go run ./app node -id 2 -config cluster.json

# Terminal 3 - Start Node 3
go run ./app node -id 3 -config cluster.json

# Optional - cluster manager (status API on :8080)
go run ./app manager -config cluster.json
```

Add `-db` to a node to persist with SQLite instead of JSON files.
The cluster elects a leader within about 1-3 seconds of start-up.

### Client Operations

#### Set a key-value pair

```bash
curl -X POST http://localhost:9001/kv/mykey \
  -H "Content-Type: application/json" \
  -d '{"value": "myvalue"}'
```

#### Get a key

```bash
curl http://localhost:9001/kv/mykey
```

#### Delete a key

```bash
curl -X DELETE http://localhost:9001/kv/mykey
```

#### Check node health

```bash
curl http://localhost:9001/health
```

### Admin Operations (Manager API)

Get cluster status:

```bash
curl http://localhost:8080/cluster/status
```

Response:

```json
{
  "leader": 1,
  "currentTerm": 5,
  "liveNodes": 3,
  "totalNodes": 3,
  "electedAt": "2026-02-28T10:30:00Z",
  "replicationProgress": {
    "2": {
      "matchIndex": 42,
      "nextIndex": 43
    },
    "3": {
      "matchIndex": 42,
      "nextIndex": 43
    }
  }
}
```

Get cluster nodes:

```bash
curl http://localhost:8080/cluster/nodes
```

### Using the CLI

```bash
# Start a node with CLI
go run ./app node -id 1 -config cluster.json

# Inside CLI, available commands:
set <key> <value>     # Set a key-value pair
get <key>             # Get a value by key
delete <key>          # Delete a key
clean                 # Clear all entries
add-server <id> <rpc> <http>  # Add a node to cluster
remove-server <id>    # Remove a node from cluster
status                # Show cluster status
help                  # Show available commands
```

## TLS Configuration

TLS for both RPC and HTTP is supported through the `security` section in the cluster config file.

Example:

```json
{
  "security": {
    "rpcTLS": {
      "enabled": true,
      "certFile": "certs/server.crt",
      "keyFile": "certs/server.key",
      "caFile": "certs/ca.crt",
      "insecureSkipVerify": false
    },
    "httpTLS": {
      "enabled": true,
      "certFile": "certs/server.crt",
      "keyFile": "certs/server.key",
      "caFile": "certs/ca.crt",
      "insecureSkipVerify": false
    }
  }
}
```

Notes:

- Keep `enabled: false` for local development if you do not have certs yet.
- When HTTP TLS is enabled, manager-to-node health checks use HTTPS automatically.
- For production, use `insecureSkipVerify: false` with a valid CA and certificates.

## API Reference

### Node API (Client Operations)

| Method | Endpoint    | Description              |
|--------|-------------|--------------------------|
| GET    | `/kv/{key}` | Retrieve value for a key |
| POST   | `/kv/{key}` | Set value for a key      |
| DELETE | `/kv/{key}` | Delete a key             |
| GET    | `/health`   | Health check endpoint    |

### Manager API (Cluster Operations)

| Method | Endpoint          | Description                                 |
|--------|-------------------|---------------------------------------------|
| GET    | `/cluster/status` | Get cluster status and replication progress |
| GET    | `/cluster/nodes`  | List all nodes with their status            |

### Request/Response Examples

**Set Key:**

```terminal
POST /kv/username
Content-Type: application/json

{"value": "john_doe"}

Response: 200 OK
✓ Proposed SET username = john_doe (index: 42, term: 5) - waiting for commitment...
```

**Get Key:**

```terminal
GET /kv/username

Response: 200 OK
john_doe
```

**Delete Key:**

```terminal
DELETE /kv/username

Response: 200 OK
✓ Key deleted
```

## Storage Backends

### JSON (Default)

Simple file-based storage. Good for development and testing.

```files
state/
  node_1
  store_1
  node_2
  store_2
  ...
```

### SQLite (Production)

Use SQLite for better durability and query capabilities:

```go
persister, err := storage.NewDatabasePersister(nodeID, "./data")
```

Database structure:

- `raft_state`: Current term, voted for, log entries
- `log_entries`: Raft log with index, term, type, data

## Consensus Algorithm Details

### Leader Election

1. Follower timeout triggers → becomes Candidate
2. Candidate requests votes from all peers
3. If majority votes received → becomes Leader
4. Heartbeats reset follower timeouts

### Log Replication

1. Client sends command to Leader
2. Leader appends to its log → sends to Followers
3. Followers append and acknowledge
4. Leader commits when majority acknowledged
5. All nodes apply committed entries to state machine

### Snapshots

- Triggered when log size exceeds threshold
- Contains state machine data + last included index/term
- Followers can install snapshots instead of replaying entire log

### Membership Changes

Uses joint consensus for safe cluster transitions:

1. Leader proposes new config (old + new members)
2. Both configs must have majority to commit entry
3. New config entry committed
4. Transition complete

## Testing

Run the test suite:

```bash
go test ./...

# With verbose output
go test -v ./...

# Test specific package
go test -v ./consensus
go test -v ./storage
go test -v ./api/node_api
```

Test coverage:

```bash
go test -cover ./...
```

### Cluster check (fault injection + latency)

`scripts/cluster_check.py` starts a real 3-node cluster from a built binary,
writes through the leader, kills the leader repeatedly and measures how long
the survivors take to elect a new one. Nodes run in a temporary folder, so the
repository stays clean.

```bash
go build -o kvstore ./app            # kvstore.exe on Windows
python scripts/cluster_check.py ./kvstore --trials 10
```

Measured on a laptop (Windows 11, 3 nodes on localhost, JSON persistence,
election timeout 150-300 ms, heartbeat 50 ms), 25 Nov 2026:

| What | Result |
|------|--------|
| New leader after the leader is killed | median 208 ms, range 106-241 ms (10 kills) |
| Write visible on all 3 nodes (50 sequential writes) | p50 77 ms, p99 123 ms |
| Sequential writes, one client | 150 writes/s |
| Burst of 30 back-to-back writes | 30/30 on every node |
| Acknowledged writes present on every node after 10 kills and restarts | 541/541 |

Numbers move between runs (other runs: re-election median 174-217 ms,
write visible on all nodes p50 50-77 ms); they are a laptop measurement,
not a benchmark.

### Replication fixes (Nov 2026)

A burst of back-to-back writes used to stall replication for good: followers
froze at the entries of the first burst, and the leader counted entries as
committed that no majority held. Four Raft rules were tightened:

1. The leader records a follower's `matchIndex` as what it actually sent
   (`prevLogIndex + len(entries)`), not its own log length at reply time, and
   never moves it backwards when replies arrive out of order.
2. A follower's rejection (log mismatch, stale term) is returned as
   `Success=false` instead of an RPC error, so the leader backs off
   `nextIndex` and resends the missing entries.
3. Followers truncate their log only on a real conflict (same index,
   different term); a delayed, shorter AppendEntries no longer erases
   acknowledged entries.
4. Followers advance `commitIndex` to at most the last entry the current RPC
   vouched for (`min(leaderCommit, prevLogIndex + len(entries))`).

The leader also replicates as soon as a write arrives instead of waiting for
the next heartbeat (write visible on all nodes: p50 108 ms before, 50-77 ms
after). Regression tests:
`consensus/replication_test.go`.

## Performance Considerations

### Current Limitations

- **Write acknowledgement**: `POST /kv/{key}` answers once the leader has
  appended the entry, before it is committed. If the leader fails in that
  window, an acknowledged write can still be lost. Waiting for commit before
  answering would make writes linearizable.
- **Persistence cost**: the JSON persister rewrites the whole log on every
  write; use `-db` (SQLite) for long runs.
- **No PreVote**: a node that rejoins can start an election the cluster did
  not need (seen as extra term increments in the cluster check).
- **HTTP Polling**: Manager API uses HTTP polling (1-2s latency)
- **Single Leader**: All writes serialized through leader
- **Network Timeouts**: 150ms election timeout (configurable)

### Optimization Tips

- Increase batch sizes for high-throughput scenarios
- Use SQLite backend instead of JSON for large logs
- Adjust election timeout based on network latency in /consensus/config.go
- Enable snapshots for faster recovery

## Troubleshooting

### Cluster won't elect a leader

- Check all nodes are running
- Verify network connectivity between nodes
- Check logs for election errors
- Ensure node IDs match configuration

### Writes timeout

- Not connected to leader - try another node
- Leader crashed - wait for re-election (~1.5s)
- Check network latency between nodes

### High replication lag

- Indicates slow follower or network issues
- Check CPU/memory on slow node
- Monitor `/cluster/status` endpoint

## Configuration

Key configurable parameters in `consensus/config.go`:

```go
// Election timeout range
ElectionTimeoutMin: 150ms
ElectionTimeoutMax: 300ms

// Heartbeat interval
HeartbeatInterval: 50ms

// Snapshot settings
SnapshotThreshold: 1000 entries
```

## Development

### Adding a new command

1. Add handler in `handlers/handlers.go`:

    ```go
    func MyCommandHandler(consensus types.ConsensusModule, args... string) (string, error) {
        command := fmt.Sprintf("MYCOMMAND:%s", args)
        index, term, _ := consensus.Propose(command)
        return fmt.Sprintf("✓ Proposed...", index, term), nil
    }
    ```

2. Register in CLI `cli/nodecli/node_handling.go`

3. Handle in state machine `app/state/`

4. Add tests in `*_test.go` files

### Running in Debug Mode

Enable debug logging:

```go
logBuffer.AddLog("DEBUG", "detailed message")
```

View logs:

```bash
tail -f logbuffer.log
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Add tests for new functionality
4. Ensure all tests pass
5. Submit a pull request

## Authors

- @mokhatiri

## Support

For issues, questions, or suggestions, open a GitHub issue or contact the maintainers.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**Status**: Alpha. Suitable for learning and small-scale deployments. Production use requires TLS, monitoring, and operational tooling .
