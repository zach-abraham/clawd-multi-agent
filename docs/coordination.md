# Coordination Protocol

This document describes how the 7 agents in Clawd HQ coordinate their work: the daily standup protocol, escalation paths, and cross-agent data flows.

## Daily Standup Protocol

### Agent Standup Event

Every agent publishes a daily status event by **9:00 AM CST** with a structured JSON body:

```json
{
    "date": "2026-03-09",
    "goal_progress": "Goal 1 — AI Job",
    "done_yesterday": "Sent 5 applications, 1 interview scheduled at Company X",
    "doing_today": "Interview prep for Company X + 3 more applications",
    "blockers": "",
    "metrics": "Total apps: 42, Response rate: 12%, Interviews: 2"
}
```

Published as:
```
category: state_change
title: "Daily standup: recruiter"
severity: info
```

### Sentinel Aggregation (9:15 AM CST)

Sentinel queries the event bus for all standup events from the last 24 hours, then produces a unified briefing grouped by mission goal:

```
DAILY BRIEFING -- March 9, 2026

GOAL 1 (AI JOB):
  Recruiter: 5 apps sent, 1 interview scheduled (Company X, Mar 15)
  Professor: CySA+ study — 2 chapters completed

GOAL 2 (BOT INCOME):
  Trader: +$8.30 (2W/0L), balance $53.50, 3 positions open
  CEO: CronWatch — 2 signups this week, 0 paid yet

GOAL 3 (GRADUATE):
  Professor: WGU — 8 courses remaining, on track for Aug

GOAL 4 (CERTS):
  Professor: CySA+ exam scheduled April 5

GOAL 5 (AUTONOMY):
  Sentinel: All services green. 0 incidents. API spend: $2.40/day

MISSING STANDUPS: None

ALERTS: betting-droplet disk at 72% (trending up)

SYSTEM HEALTH:
  Disk: 33% used
  automaton: running [OK]
  betting-droplet/scanner: active [OK]
  betting-droplet/streamer: active [OK]
  job-legion/webapp: active [OK]
```

**Missing standup detection:** Sentinel maintains a list of expected agents. Any agent that did not publish a standup in the last 24 hours is flagged -- this often indicates the agent's cron failed or its infrastructure is down.

**System health:** The briefing includes disk usage, service status (checked via launchctl locally and SSH + systemctl on remote VPS machines), and daily API cost.

## Cross-Agent Data Flows

### Flow 1: Recruiter <-> Professor (Skill Gap Loop)

The tightest feedback loop in the system. Recruiter discovers which skills employers want; Professor prioritizes learning those skills; completion triggers resume updates and re-scanning.

```
Recruiter analyzes 50 job postings
  -> publishes: discovery "Skill gap: AWS SAA required by 80% of target postings"

Professor sees event, reprioritizes study plan
  -> publishes: state_change "Added AWS SAA to cert roadmap, target: April 2026"

Professor passes exam
  -> publishes: state_change "Cert passed: AWS SAA"

Recruiter sees event, updates resume, re-scans
  -> publishes: state_change "Resume updated, 12 new matching roles found"
```

### Flow 2: Trader -> Banker (P&L Tracking)

Trader publishes daily P&L as a structured event. Banker consumes it for financial tracking and monthly close.

```
Trader: state_change "Daily P&L: +$12.50"
  body: {"wins": 3, "losses": 1, "balance": 45.20, "positions_open": 4}

Banker: records in financial DB, compares to projections
```

### Flow 3: CEO -> Banker (Venture Revenue)

Same pattern as Trader P&L, but for SaaS venture revenue.

```
CEO: state_change "Venture: CronWatch first payment $9/mo"
Banker: records as new income stream
```

### Flow 4: Sentinel -> All (Infrastructure Alerts)

Sentinel is the immune system. Its alerts flow to all agents, but each agent only acts on alerts relevant to their domain.

```
Sentinel: alert "Infra: betting-droplet disk at 85%" (warn)

Trader sees alert, runs log cleanup
  -> publishes: state_change "Cleaned 400MB of stale logs on betting-droplet"

Sentinel confirms:
  -> publishes: state_change "Infra: betting-droplet disk back to 45%"
```

### Flow 5: Professor -> Recruiter (Interview Prep)

When an interview is scheduled, Professor prepares domain-specific study materials.

```
Recruiter: state_change "Interview scheduled: Company X, ML Engineer, March 15"

Professor: discovery "Interview prep materials ready for Company X ML Engineer role"
  body: key topics, practice questions, company research
```

## Escalation Matrix

### Level 1: Self-Heal (No Human)
- **Trigger:** Transient error, service restart, rate limit hit
- **Action:** Agent retries with exponential backoff, logs the issue, publishes alert (severity: info)
- **Example:** API returns 429 -> wait 60s -> retry
- **Resolution:** Automatic

### Level 2: Cross-Agent Assist (No Human)
- **Trigger:** Agent is blocked by something another agent can fix
- **Action:** Publish alert (severity: warn). Target agent picks up on next heartbeat.
- **Example:** Recruiter finds LinkedIn selectors changed -> publishes alert -> Sentinel investigates
- **Resolution:** Within 24 hours

### Level 3: Sentinel Intervenes (No Human)
- **Trigger:** Service down >5 min, agent unresponsive, disk >80%, cost spike >2x normal
- **Action:** Auto-restart with exponential backoff (max 3 attempts), Telegram warn
- **Example:** Scanner crashes -> Sentinel restarts via SSH + systemctl -> publishes resolution
- **Resolution:** Within 15 minutes

### Level 4: Human Required
- **Trigger:** 3+ auto-heal failures, security incident, financial decision >$50, external action needed
- **Action:** Telegram critical, repeats every 5 minutes until acknowledged
- **Example:** API key expired -> needs manual rotation in credential vault
- **Resolution:** Depends on human availability

### Escalation Decision Table

| Situation | First Responder | Escalation | Human? |
|-----------|----------------|------------|--------|
| Service crash | Sentinel (auto-restart) | HAL if repeated | Only if 3+ failures |
| Model drift | Trader (pause trading) | HAL (investigate) | If loss >$20/day |
| Apply pipeline broken | Recruiter (retry) | Sentinel (check infra) | If down >24h |
| Disk full | Sentinel (cleanup) | HAL (root cause) | Only if cleanup fails |
| API key expired | Sentinel (detect) | Human | Yes -- credential vault |
| Cost spike | Banker (flag) | HAL (investigate) | If >$20/day |
| Security anomaly | Sentinel (lockdown) | Human | Yes -- always |

## Conflict Resolution

When two agents have competing needs (e.g., Professor wants study time but Recruiter has an interview to prep for), HAL resolves the conflict using the mission priority order:

1. Get a job (Goal 1) -- highest priority
2. Bot income (Goal 2)
3. Graduate (Goal 3)
4. Certifications (Goal 4)
5. Full autonomy (Goal 5) -- lowest priority

HAL publishes a `decision` event explaining the resolution, so all agents can see the reasoning.

## Weekly Review Protocol

Every Sunday at 10:00 AM CST, HAL produces a Weekly Mission Review covering:

1. **Goal 1 (Job):** Apps sent, response rate, interviews, offers
2. **Goal 2 (Income):** Trader weekly P&L, CEO venture MRR, total bot income
3. **Goal 3 (Graduate):** WGU courses completed, remaining, on-track status
4. **Goal 4 (Certs):** Study hours, exam dates, certs earned
5. **Goal 5 (Autonomy):** Uptime %, incidents, auto-healed vs human-required, API cost trend
6. **Blockers:** Anything stalled across any goal
7. **Priority adjustment:** Recommendations for reordering (requires human approval)

Published as a `decision` event and sent to Telegram.
