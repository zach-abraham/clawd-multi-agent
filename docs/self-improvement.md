# Self-Improvement Pipeline

The Sentinel agent runs a persistent daemon called the **Automaton** that continuously discovers, implements, validates, deploys, and learns from improvements to the entire Clawd HQ system.

## Design Philosophy

The automaton is inspired by [Conway's Research Automaton](https://arxiv.org/abs/2312.03678) -- a system that treats self-improvement as a first-class operation, not an afterthought. The key insight is that an autonomous system must not only perform its tasks but also improve how it performs them.

The automaton runs as a persistent daemon with all state persisted to disk. It survives crashes, reboots, and context death. Each phase has independent timers, and the main loop ticks every 30 seconds.

## The Five Phases

### 1. Discover (every 2 hours)

The discover phase analyzes system performance across multiple dimensions and generates prioritized improvement tasks.

**Discovery sources:**

| Source | What It Checks | Example Output |
|--------|---------------|----------------|
| Betting performance | Win rate, ROI, drawdown trends | "Model accuracy dropped 5% on NBA spreads this week" |
| Model drift | Feature importance shifts, calibration degradation | "NCAA calibrator showing 8% miscalibration on tails" |
| Data staleness | Age of training data, stat files, config files | "NBA stats file is 3 days old -- cron may have failed" |
| Cross-agent events | Actionable events from other agents | "Recruiter reports LinkedIn selectors changed" |
| Deployed impact | Performance of recently deployed improvements | "Config change from 2 days ago improved scanner throughput 15%" |

Discoveries are deduplicated against existing queue items by title similarity before being added.

### 2. Improve (every 30 minutes)

The improve phase picks the highest-priority pending task and delegates implementation.

**Task selection:**
```sql
SELECT * FROM improvements
WHERE status = 'pending'
ORDER BY priority DESC
LIMIT 1
```

**Circuit breaker:** If 5 consecutive implementations fail, the queue is skipped for one cycle and the counter resets. This prevents burning compute on a fundamentally broken pipeline.

**Stale task recovery:** Tasks stuck in `in_progress` for more than 1 hour are automatically reset to `pending` and an alert is published.

**Implementation:** The automaton delegates to Claude Code CLI as a subprocess with a 10-minute timeout. The workspace is chosen based on task category:
- `model` and `feature` tasks run in the betting lab workspace
- Everything else runs in the main Clawd workspace

### 3. Validate

After implementation, the task-specific validation runs:
- **Config changes:** Verify the config file parses correctly, check for syntax errors
- **Model changes:** Run a quick prediction on known inputs, compare output to expected range
- **Infrastructure changes:** Verify the service starts, check health endpoint
- **Code changes:** Run relevant test suite if one exists

Validation failure moves the task to `failed` status and increments the consecutive failure counter.

### 4. Deploy

Successful improvements are deployed to the appropriate target:
- **Local changes:** Applied directly on the Mac Mini
- **Betting droplet:** Synced via rsync/SSH to the VPS
- **Job legion:** Synced via rsync/SSH to the job VPS
- **Service restarts:** Triggered via SSH + systemctl on remote machines

The deployment output is captured and stored in the `deployment_output` column for audit.

### 5. Evolve

After each successful deployment, the automaton updates its own SOUL.md with:
- Total improvements deployed and failed
- Overall success rate
- Estimated total value generated
- Per-category performance (which types of improvements succeed most)
- The most recent improvement title and timestamp

This creates a visible record of the system's self-improvement trajectory.

**Self-monitoring triggers:**
- If success rate drops below 30% after 10+ deployments: Telegram warn
- If estimated value is below $50 after 20+ deployments: Telegram warn (low ROI)

## Improvement Queue

### Schema

```sql
CREATE TABLE improvements (
    id INTEGER PRIMARY KEY,
    created_at TEXT DEFAULT (datetime('now')),
    source TEXT NOT NULL,           -- 'discovery', 'manual', 'agent_event'
    title TEXT NOT NULL,
    description TEXT NOT NULL DEFAULT '',
    priority REAL DEFAULT 0.5,      -- 0.0 (lowest) to 1.0 (highest)
    status TEXT DEFAULT 'pending',  -- pending | in_progress | deployed | failed
    category TEXT,                  -- model | config | infra | feature
    estimated_impact TEXT,          -- high | medium | low
    implementation_notes TEXT,
    result TEXT,
    validation_output TEXT,
    deployment_output TEXT,
    started_at TEXT,
    completed_at TEXT
);
```

### Task Lifecycle

```
pending --> in_progress --> deployed
                |
                +--> failed
```

- **pending:** Queued, waiting for the next improve cycle
- **in_progress:** Currently being implemented (auto-recovered after 1 hour if stuck)
- **deployed:** Successfully validated and deployed to production
- **failed:** Validation failed or implementation errored

### Evolution Log

A separate table tracks the history of all automaton actions:

```sql
CREATE TABLE evolution_log (
    id INTEGER PRIMARY KEY,
    timestamp TEXT DEFAULT (datetime('now')),
    event_type TEXT NOT NULL,       -- 'improvement_deployed', 'improvement_failed', 'discovery'
    details TEXT NOT NULL,
    value_generated REAL            -- Estimated dollar value of the improvement
);
```

## State Persistence

The automaton maintains a JSON state file that tracks:

```json
{
    "last_heartbeat": 1709942400,
    "last_improve": 1709940600,
    "last_discover": 1709935200,
    "consecutive_failures": 0,
    "total_improvements_deployed": 6,
    "total_improvements_failed": 1,
    "total_discoveries": 2,
    "started_at": "2026-03-08T06:00:00+00:00",
    "last_error": null
}
```

This state is written atomically (write to `.tmp`, then rename) to survive crashes mid-write.

## Timing

| Phase | Interval | Timeout |
|-------|----------|---------|
| Heartbeat | 5 min | -- |
| Improve | 30 min | 10 min per task |
| Discover | 2 hours | -- |
| Main loop tick | 30 sec | -- |

## Integration with Event Bus

The automaton publishes events at key points:
- `state_change`: "Starting improvement #N: title"
- `state_change`: "Deployed improvement #N: title"
- `alert` (warn): "Improvement #N failed: title"
- `alert` (warn): "Recovered stale task #N: title"
- `discovery`: When new improvement ideas are found

## Example: End-to-End Improvement

1. **Discover**: Automaton checks betting performance, finds that the NCAA model's calibration has drifted 8% on tail probabilities.

2. **Queue**: Adds task "Recalibrate NCAA CDF calibrator with sigma=13" at priority 0.8.

3. **Improve**: On the next 30-min cycle, the task is picked up. Claude Code runs in the betting-lab workspace, regenerates the calibrator pickle file, and produces implementation output.

4. **Validate**: Automaton verifies the new calibrator file loads correctly and produces probabilities in the expected range for known test inputs.

5. **Deploy**: The new calibrator file is rsync'd to the betting droplet. The scanner service picks it up on its next 15-minute cycle.

6. **Evolve**: SOUL.md is updated with the new deployment count and success rate. The evolution log records the estimated value ($10 for a medium-impact calibration fix).
