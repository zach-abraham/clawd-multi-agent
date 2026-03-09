# Clawd HQ: Multi-Agent AI Coordination System

A production multi-agent system where 7 specialized AI agents coordinate autonomously via an event-driven architecture. Each agent owns a distinct domain, communicates through a shared SQLite event bus, and self-improves through a continuous discover-improve-validate-deploy-evolve loop.

This is not a framework or a demo. It runs 24/7 on real infrastructure, managing real workflows across job hunting, market prediction, education tracking, financial oversight, venture management, and infrastructure monitoring.

## Architecture

```mermaid
graph TB
    subgraph "Clawd HQ — Multi-Agent System"

        %% Orchestrator
        HAL["HAL<br/>(Orchestrator)<br/>Priority routing, conflict resolution,<br/>weekly mission reviews"]

        %% Domain Agents
        TRADER["Trader<br/>Market prediction, position management,<br/>scanner/executor pipeline"]
        RECRUITER["Recruiter<br/>Job scraping, auto-apply,<br/>application pipeline tracking"]
        PROFESSOR["Professor<br/>Education tracking, cert roadmap,<br/>study planning"]
        BANKER["Banker<br/>P&L tracking, budget alerts,<br/>cross-goal ROI analysis"]
        CEO["CEO<br/>Venture spawner, traction eval,<br/>kill/scale decisions"]
        SENTINEL["Sentinel<br/>Infrastructure monitoring, auto-heal,<br/>self-improvement automaton"]

        %% Core Infrastructure
        EVENTBUS[("Event Bus<br/>(SQLite + Mem0)<br/>decision | alert | state_change | discovery")]
        BOOTSTRAP["Agent Bootstrap<br/>Identity + Memory + Events<br/>+ Learnings loader"]
        TELEGRAM["Telegram<br/>Daily briefings, alerts,<br/>human escalation"]
        CRON["Cron Scheduler<br/>launchd (Mac) + systemd (VPS)<br/>Coordinated schedule 06:00-22:00 CST"]

        %% Connections
        HAL --> EVENTBUS
        TRADER --> EVENTBUS
        RECRUITER --> EVENTBUS
        PROFESSOR --> EVENTBUS
        BANKER --> EVENTBUS
        CEO --> EVENTBUS
        SENTINEL --> EVENTBUS

        EVENTBUS --> HAL
        EVENTBUS --> SENTINEL

        BOOTSTRAP --> HAL
        BOOTSTRAP --> TRADER
        BOOTSTRAP --> RECRUITER
        BOOTSTRAP --> PROFESSOR
        BOOTSTRAP --> BANKER
        BOOTSTRAP --> CEO
        BOOTSTRAP --> SENTINEL

        SENTINEL --> TELEGRAM
        CRON --> HAL
        CRON --> TRADER
        CRON --> RECRUITER
        CRON --> PROFESSOR
        CRON --> CEO
        CRON --> SENTINEL
    end

    subgraph "Infrastructure"
        MAC["Mac Mini<br/>Always-on gateway,<br/>agent host, Ollama"]
        VPS1["VPS 1<br/>Market scanner, executor,<br/>streamer, market maker"]
        VPS2["VPS 2<br/>Job application pipeline,<br/>browser automation"]
        TAILSCALE["Tailscale Mesh<br/>Encrypted overlay network"]
    end

    MAC --- TAILSCALE
    VPS1 --- TAILSCALE
    VPS2 --- TAILSCALE
    SENTINEL -.->|SSH health checks| VPS1
    SENTINEL -.->|SSH health checks| VPS2
```

## Agent Roles

| Agent | Domain | Primary Responsibilities |
|-------|--------|------------------------|
| **HAL** | Orchestration | Routes requests, resolves inter-agent conflicts, produces weekly mission reviews, maintains priority order across all goals |
| **Trader** | Market Prediction | Runs prediction models (LightGBM/XGBoost ensembles) every 15 min, executes edges on Kalshi, manages positions with Kelly sizing and market blending |
| **Recruiter** | Job Automation | Scrapes job boards daily, auto-applies via LinkedIn Easy Apply and Indeed, tracks application pipeline, identifies skill gaps for Professor |
| **Professor** | Education | Tracks WGU degree progress, manages cert study roadmap (CySA+, AWS SAA), adapts study plan based on Recruiter's skill gap discoveries |
| **Banker** | Finance | Tracks P&L across Trader and CEO ventures, monitors expenses, produces monthly ROI analysis per goal, alerts on budget overruns |
| **CEO** | Ventures | Runs venture spawner pipeline (mine pain points, score, launch, evaluate), kills ventures with no traction after 7 days |
| **Sentinel** | Infrastructure | Monitors all machines and services, auto-restarts with backoff, aggregates daily standups, runs the self-improving automaton loop |

## Cross-Agent Communication Protocol

### Event Bus

The event bus is a SQLite database with WAL mode for concurrent reads. Agents publish structured events and consume them through a viewer-based feed system with read tracking.

**Event categories:**
- `decision` -- Agent made a choice affecting others (priority change, strategy shift, venture kill)
- `alert` -- Something needs attention (service down, budget breach, model drift)
- `state_change` -- Status update (position opened, cert passed, app sent, daily standup)
- `discovery` -- Agent found something useful (skill gap, market opportunity, optimization)

**Severity escalation:**
- `info` -- Routine updates. No notification.
- `warn` -- Needs attention within 24h. Telegram notification.
- `critical` -- Needs attention NOW. Telegram + repeat until acknowledged.

**Viewer protocol:**
```
# Agent checks for unseen events on session start
feed --viewer <agent> --hours 24

# Agent marks events as processed
mark-seen --viewer <agent> --ids 1,2,3

# Agent publishes an event
publish --agent <agent> --category <cat> --title "..." --body "..." --severity <sev>
```

Each event is stored with timestamp, agent, category, severity, title, body, and optional metadata. A separate `event_reads` table tracks which agents have seen which events, enabling reliable exactly-once processing.

### Mem0 Broadcast Layer

Critical events (warn/critical severity) are also broadcast to a Mem0 shared namespace for cross-device semantic discovery. This provides a secondary channel: even if an agent cannot reach the SQLite bus directly (e.g., running on a different machine), it can search Mem0 for recent alerts.

### Daily Standup Protocol

Every agent publishes a structured standup event by 9:00 AM CST:

```json
{
  "date": "2026-03-09",
  "goal_progress": "Goal 1 — AI Job",
  "done_yesterday": "Sent 5 applications, 1 interview scheduled",
  "doing_today": "Interview prep + 3 more applications",
  "blockers": "",
  "metrics": "Total apps: 42, Response rate: 12%"
}
```

At 9:15 AM, Sentinel aggregates all standups into a single Telegram briefing grouped by goal, flags missing standups, and appends system health.

## Self-Improving Loop (Automaton)

Sentinel runs a persistent daemon called the Automaton that continuously improves the entire system. It follows a 5-phase cycle inspired by [Conway's Research Automaton](https://arxiv.org/abs/2312.03678):

```mermaid
graph LR
    D[Discover<br/>Every 2 hours] --> I[Improve<br/>Every 30 min]
    I --> V[Validate<br/>Test before deploy]
    V --> DEP[Deploy<br/>Sync to production]
    DEP --> E[Evolve<br/>Update SOUL.md<br/>Track stats]
    E --> D

    style D fill:#4a9eff,color:#fff
    style I fill:#ff9f43,color:#fff
    style V fill:#ee5a24,color:#fff
    style DEP fill:#7bed9f,color:#000
    style E fill:#a29bfe,color:#fff
```

### Phase Details

**Discover** (every 2 hours):
- Checks betting lab performance for model drift or degraded accuracy
- Analyzes cross-agent events for actionable patterns
- Inspects infrastructure for staleness (stale data files, outdated configs)
- Checks impact of recently deployed improvements (feedback loop)
- Generates prioritized improvement tasks and adds them to the queue

**Improve** (every 30 minutes):
- Picks the highest-priority pending task from the SQLite improvement queue
- Circuit breaker: skips if 5+ consecutive failures (resets next cycle)
- Recovers tasks stuck in `in_progress` for >1 hour
- Delegates implementation to Claude Code CLI as a subprocess with a 10-minute timeout
- Captures implementation output for validation

**Validate**:
- Runs task-specific validation (smoke tests, unit tests, data checks)
- Checks for regressions in dependent systems
- Rejects improvements that break existing functionality

**Deploy**:
- For infrastructure changes: applies locally and syncs to remote VPS via rsync/SSH
- For model changes: syncs pickle files and config to the betting droplet
- For local changes: applies directly with no remote sync needed

**Evolve**:
- Updates SOUL.md with deployment stats (total deployed, success rate, estimated value)
- Tracks per-category performance (config changes vs. model updates vs. infra fixes)
- Self-monitors: alerts if success rate drops below 30% or total value is low after 20+ deployments

### Improvement Queue Schema

```sql
CREATE TABLE improvements (
    id INTEGER PRIMARY KEY,
    created_at TEXT,
    source TEXT NOT NULL,        -- 'discovery', 'manual', 'agent_event'
    title TEXT NOT NULL,
    description TEXT,
    priority REAL DEFAULT 0.5,   -- 0.0 to 1.0
    status TEXT DEFAULT 'pending', -- pending | in_progress | deployed | failed
    category TEXT,               -- 'model', 'config', 'infra', 'feature'
    estimated_impact TEXT,       -- 'high', 'medium', 'low'
    implementation_notes TEXT,
    result TEXT,
    validation_output TEXT,
    deployment_output TEXT,
    started_at TEXT,
    completed_at TEXT
);
```

## Agent Bootstrap

Every agent session begins with a universal bootstrap that loads:

1. **Identity** -- The agent's SOUL.md (mission, rules, personality)
2. **Memories** -- Relevant Mem0 memories (personal + shared cross-agent knowledge)
3. **Events** -- Unseen event bus messages from the last 24 hours
4. **Learnings** -- Most recent session notes and auto-saved bug fixes/workarounds
5. **Roadmap** -- Pending tasks from the previous session

```
python3 agent-bootstrap/bootstrap.py <agent_name>
```

This ensures every agent wakes up with full context, even though each Claude session starts with no memory. The bootstrap is the bridge between ephemeral LLM sessions and persistent system state.

### Auto-Learner

When an agent discovers a bug fix, platform change, or optimization, it saves the learning through a dual-write system:

- **Personal memory** (Mem0, agent-specific) -- recalled on that agent's next session
- **Shared knowledge** (Mem0, cross-agent) -- discoverable by all agents
- **Event bus** (for important learnings) -- triggers immediate awareness
- **Local log** (JSONL) -- deduplication and audit trail

Categories that auto-share: `bug_fix`, `platform_change`, `optimization`, `workaround`.
Categories that stay personal: `mistake`, `success`, `note`.

## Coordination Schedule

All times CST. Agent-specific tasks run on coordinated cron schedules to avoid resource contention.

| Time | Agent | Action |
|------|-------|--------|
| 06:00 | Sentinel | Infrastructure health check (all machines, all services) |
| 07:00 | CEO | Venture spawner: mine pain points, report |
| 07:30 | Professor | Publish daily study plan to Telegram |
| 08:00 | Recruiter | Morning job scan + publish new matches |
| 08:30 | Trader | Morning market scan + pre-market prep |
| 09:00 | ALL | Daily standup events due |
| 09:15 | Sentinel | Aggregate standups into Telegram briefing |
| 12:00 | Sentinel | Midday health check |
| 18:00 | Sentinel | Evening health check + cost tally |
| 21:00 | CEO | Venture evaluations (kill/scale decisions) |
| 21:30 | Banker | Daily financial close |
| 22:00 | Sentinel | Nightly cleanup: log rotation, disk check, stale event pruning |

## Escalation Paths

| Level | Trigger | Action | Human Required? |
|-------|---------|--------|----------------|
| **L1: Self-Heal** | Transient error, rate limit | Agent retries with backoff, publishes info alert | No |
| **L2: Cross-Agent** | Blocked by another domain | Publishes warn alert, target agent picks up on next heartbeat | No |
| **L3: Sentinel** | Service down >5 min, disk >80% | Auto-restart with backoff, Telegram warn | No |
| **L4: Human** | 3+ auto-heal failures, security incident, financial decision >$50 | Telegram critical, repeats every 5 min until acknowledged | Yes |

## Infrastructure

```
Mac Mini (always-on)
├── HAL, Sentinel, Professor, Banker, CEO agents
├── Ollama (local LLM inference)
├── OpenClaw gateway (port 18789)
├── Event bus (SQLite)
└── Dashboard (port 8080)

VPS 1 — Market Operations
├── Prediction scanner (cron, every 15 min)
├── Order executor
├── WebSocket streamer
├── Market maker (two-sided quotes)
└── Live game monitor (ESPN polling)

VPS 2 — Job Automation
├── LinkedIn Easy Apply bot
├── Indeed auto-apply
├── Application tracking dashboard (port 8484)
└── Camoufox browser (anti-detection)

Tailscale Mesh
└── Encrypted overlay connecting all machines
    (SSH health checks, rsync deployments, cross-machine coordination)
```

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Agent Runtime | Claude Code CLI (Claude Opus/Sonnet via Anthropic API) |
| Event Bus | SQLite with WAL mode + Mem0 broadcast layer |
| Memory | Mem0 Cloud (personal + shared namespaces) |
| Notifications | Telegram Bot API (forum topics per agent) |
| Scheduling | launchd (macOS) + systemd (Linux VPS) |
| Networking | Tailscale mesh VPN |
| ML Models | LightGBM, XGBoost, isotonic calibration |
| Browser Automation | Camoufox (Cloudflare bypass), Playwright |
| Credentials | 1Password CLI (service account, no prompts) |
| Monitoring | Custom health checks via SSH + HTTP probes |
| Language | Python 3.12 |

## Design Decisions

**Why SQLite for the event bus instead of Redis/Kafka?**
Single-writer workload on one machine. WAL mode handles concurrent reads from multiple agents. No infrastructure to maintain. The bus processes ~50-100 events/day -- SQLite handles this trivially. Mem0 provides the cross-device layer when needed.

**Why Claude Code CLI instead of the API directly?**
The CLI handles tool use, file I/O, and code execution natively. Agents can read files, run tests, deploy code, and interact with the full system. The API would require reimplementing all of this.

**Why Mem0 for memory instead of just files?**
Semantic search across memories. An agent can search "how did we fix the Kalshi rate limit issue" and find the relevant learning without knowing which file it is in. Local JSONL logs provide the dedup/audit layer; Mem0 provides the intelligence layer.

**Why 7 agents instead of 1 monolithic agent?**
Context window management. Each agent loads only its domain-specific context (SOUL.md, relevant memories, domain events). A single agent trying to hold trading models, job application state, education progress, financial tracking, venture evaluation, AND infrastructure monitoring would exceed any context window and produce worse results in each domain.

## Sanitized Config Templates

See the [docs/](docs/) folder for:
- [Event Bus Design](docs/event-bus.md) -- schema, categories, viewer protocol
- [Self-Improvement Pipeline](docs/self-improvement.md) -- automaton phases, queue management, validation
- [Coordination Protocol](docs/coordination.md) -- standup format, escalation matrix, cross-agent data flows

## License

MIT
