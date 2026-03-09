# Event Bus Design

The event bus is the central nervous system of Clawd HQ. It provides structured publish/subscribe communication between all 7 agents using SQLite as the storage layer and Mem0 as a cross-device broadcast layer.

## Schema

```sql
-- Core events table
CREATE TABLE events (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp TEXT NOT NULL DEFAULT (datetime('now')),
    agent TEXT NOT NULL,          -- Publishing agent (hal, trader, recruiter, etc.)
    category TEXT NOT NULL,       -- decision | alert | state_change | discovery
    severity TEXT NOT NULL DEFAULT 'info',  -- info | warn | critical
    title TEXT NOT NULL,          -- Short summary for filtering
    body TEXT,                    -- Full details (JSON or plain text)
    metadata TEXT                 -- Optional JSON blob for structured data
);

-- Read tracking for per-agent consumption
CREATE TABLE event_reads (
    event_id INTEGER NOT NULL,
    viewer TEXT NOT NULL,          -- Agent that read the event
    read_at TEXT NOT NULL DEFAULT (datetime('now')),
    PRIMARY KEY (event_id, viewer),
    FOREIGN KEY (event_id) REFERENCES events(id)
);

-- Performance indexes
CREATE INDEX idx_events_timestamp ON events(timestamp);
CREATE INDEX idx_events_agent ON events(agent);
CREATE INDEX idx_events_category ON events(category);
```

## Event Categories

### `decision`
Agent made a choice that affects other agents. Used for priority changes, strategy shifts, resource allocation.

Examples:
- HAL: "Pausing Trader until drawdown investigation complete"
- CEO: "Killing venture X -- no traction after 7 days"
- HAL: "Reprioritizing: interview prep takes precedence over cert study this week"

### `alert`
Something is wrong or needs attention. Severity determines notification behavior.

Examples:
- Sentinel: "betting-droplet disk at 85%" (warn)
- Trader: "Drawdown exceeds $20 daily limit" (critical)
- Recruiter: "LinkedIn selectors changed, apply pipeline broken" (warn)

### `state_change`
Status update. The most common category -- used for standups, progress reports, and operational updates.

Examples:
- Trader: "Daily P&L: +$12.50 (3W/1L), balance: $45.20"
- Professor: "AWS SAA certification passed, score 820"
- Recruiter: "5 applications sent, 1 interview scheduled"

### `discovery`
Agent found something useful that others should know about.

Examples:
- Recruiter: "Skill gap: AWS SAA required by 80% of target job postings"
- Sentinel: "Optimization: log rotation saved 400MB on betting-droplet"
- CEO: "Market opportunity: AI-powered compliance monitoring for HVAC"

## Viewer Protocol

The viewer protocol enables exactly-once processing of events by each agent.

### Feed (Unseen Events)
```bash
# Get events this agent hasn't processed yet
eventbus feed --viewer banker --hours 24
```

This query joins `events` with `event_reads` using a LEFT JOIN, returning only events where no matching read record exists for the viewer. The `hours` parameter limits the lookback window.

### Mark Seen
```bash
# After processing events, mark them as read
eventbus mark-seen --viewer banker --ids 1,2,3
```

Inserts `(event_id, viewer)` pairs into `event_reads` with `INSERT OR IGNORE` to handle idempotency.

### Recent Events (Global View)
```bash
# View all recent events (used by HAL and Sentinel for global awareness)
eventbus recent --hours 24 --category alert --limit 50
```

No viewer filtering -- returns all events matching the criteria. Used by orchestrator and monitoring agents that need full system visibility.

## Severity Escalation

| Severity | Notification | Use When |
|----------|-------------|----------|
| `info` | None (bus only) | Routine updates, standups, positive news |
| `warn` | Telegram message | Needs attention within 24h |
| `critical` | Telegram + repeat every 5 min | Needs attention NOW |

## Mem0 Broadcast Layer

Events with `warn` or `critical` severity are also written to a Mem0 shared namespace (`user_id: clawd-hq`). This serves two purposes:

1. **Cross-device discovery**: Agents running on different machines (VPS vs. Mac Mini) can find critical events via semantic search even if they cannot access the SQLite bus directly.
2. **Semantic retrieval**: An agent can search "what went wrong with the market maker last week" and find relevant alerts without knowing exact event IDs or timestamps.

The Mem0 layer is non-critical -- if it fails, the SQLite bus continues operating normally. It is a secondary enrichment layer, not a primary transport.

## Concurrency Model

- SQLite WAL mode enables concurrent reads from multiple agents
- `PRAGMA busy_timeout=5000` handles write contention (agents rarely write simultaneously)
- Connection timeout of 10 seconds prevents indefinite blocking
- Each agent gets its own connection (no connection pooling needed at this scale)

The system processes ~50-100 events/day. SQLite handles this trivially -- the design choice prioritizes zero-ops overhead over theoretical scalability.

## Naming Conventions

Event titles use prefixes for efficient filtering:

| Prefix | Agent | Example |
|--------|-------|---------|
| `Daily standup: <agent>` | All | "Daily standup: trader" |
| `Daily P&L: <amount>` | Trader | "Daily P&L: +$8.30" |
| `Skill gap: <skill>` | Recruiter | "Skill gap: AWS SAA" |
| `Cert passed: <cert>` | Professor | "Cert passed: CySA+" |
| `Venture: <name> <action>` | CEO | "Venture: CronWatch launched" |
| `Infra: <machine> <issue>` | Sentinel | "Infra: betting-droplet disk 85%" |

## Cleanup

Sentinel prunes events older than 7 days during the nightly cleanup at 22:00 CST. Critical events are preserved for 30 days. This keeps the database small and queries fast.
