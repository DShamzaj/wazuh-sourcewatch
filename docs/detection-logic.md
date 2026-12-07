# Detection logic

This page explains exactly how SourceWatch decides whether a log source is healthy. Everything here matches the engine code in `sourcewatch/server/lib/engine.ts`.

## 1. What a "source" is

A source is one unique combination of:

| Field | Taken from | Example |
|---|---|---|
| Agent | `agent.id` (and `agent.name`) | `001` / `web-01` |
| Location | `location` | `/var/log/auth.log`, `journald`, `EventChannel` |
| Channel | `data.win.system.channel` (Windows only) | `Security`, `Microsoft-Windows-Sysmon/Operational` |

The source key is `agent_id|location|channel` (a `-` is used when a value is empty). Two Windows channels on the same agent are therefore two separate sources.

## 2. The check cycle

The engine runs every `intervalSeconds` (900 by default). In each cycle it:

1. **Picks a time window.** `to = now - ingestLagSeconds`, `from = to - intervalSeconds`. The lag (60 s by default) gives the indexer time to receive late events.
2. **Collects observations.** A composite aggregation on `sourceIndex` (`wazuh-alerts-*` by default) groups events in the window by agent, location and channel, and records the count plus the first and last timestamp for each source. SourceWatch's own alerts (`data.sourcewatch`) and the locations in `ignoreLocations` are excluded.
3. **Loads the inventory** (`sourcewatch-inventory`), contracts and gap overrides (`sourcewatch-config`).
4. **Evaluates every known or newly seen source** (section 3).
5. **Records state changes** in `sourcewatch-state-YYYY.MM` and, when the Wazuh API is enabled, sends them to the manager, where rules 100700-100706 turn them into alerts.

Only one dashboard node runs a cycle at a time. A lock document in `sourcewatch-config` (expires after 2 × interval) prevents duplicate work in multi-node dashboards.

## 3. How a source is evaluated

### 3.1 Learning the normal gap

Every time a source reports in a new cycle, SourceWatch measures the **gap**: the time between the last event it saw before and the first event in the new window. The last `gapHistory` gaps (50 by default) are kept.

The **normal gap** is the `gapPercentile` (95th by default) of those gaps. Using a high percentile means the normal gap reflects the longest quiet period the source usually has, not the average.

Two safeguards keep the baseline honest:

- **Outages are never learned.** If the source was Delayed, Silent, Volume drop or Missing in the previous cycle, the gap that ends that outage is not added to the history. Otherwise one long outage would become the new "normal".
- **Manual runs never teach the model.** A cycle started with "Run now" (`POST /api/sourcewatch/run`) evaluates states but does not update gaps or volume.

A **gap override** (set per source) raises the normal gap to at least the override value. Use it for sources that legitimately sleep, such as a weekly job.

### 3.2 Warm-up (Learning)

A source stays in **Learning** until both are true:

- it was first seen at least `warmupSeconds` ago (24 hours by default), and
- it has at least `minGapSamples` gaps (5 by default).

Learning sources never raise alerts. The 24-hour default makes sure daily jobs are seen at least once before judging them.

### 3.3 Silence and delay

With `gap` = time since the source's last event:

```
delayed_after = max(2 × intervalSeconds, 1.5 × normal_gap)
silent_after  = max(4 × intervalSeconds, 3   × normal_gap)
```

| Condition | State |
|---|---|
| `gap >= silent_after` | Silent |
| `gap >= delayed_after` | Delayed |
| otherwise | Healthy (unless volume drop applies) |

The `intervalSeconds` floor prevents busy sources, whose normal gap is seconds, from flapping because of normal indexing delays.

**Worked example (defaults, interval 900 s):**

| Source | Normal gap | Delayed after | Silent after |
|---|---|---|---|
| Busy Security channel | 5 s | 30 min | 60 min |
| Cron job every 2 h | 7,200 s | 3 h | 6 h |
| Daily backup log | 86,400 s | 36 h | 72 h |

### 3.4 Volume drop

A source that still reports, but far less than usual, is flagged as **Volume drop** when all of these are true:

- it is a *continuous* source (normal gap shorter than the interval),
- it reported in this window (`count > 0`),
- its normal volume (`ewma_count`) is at least 5 events per window,
- this window's count is below `volumeDropRatio` × normal (20% by default).

Normal volume is an exponentially weighted moving average (`ewmaAlpha` 0.3) of event counts in windows where the source reported.

If the lower volume lasts for `rebaselineAfterCycles` cycles in a row (12 by default, so 3 hours), SourceWatch accepts it as the new normal and returns the source to Healthy. This handles intentional changes such as reduced logging.

### 3.5 Missing (contracts)

A contract states that every **active** agent in a Wazuh group must send a list of sources. Each cycle, SourceWatch asks the Wazuh API for active agents and their groups, and builds the list of required sources.

- A required source that has never been seen on an agent becomes **Missing**.
- When it starts reporting, it moves to **Learning** and is then tracked normally (rule 100706 fires).
- If the Wazuh API cannot be reached, contract evaluation is skipped for that cycle. Existing states are kept, so an API outage does not create or clear Missing alerts.

### 3.6 Housekeeping

- Sources in `ignoreLocations` are never tracked (event-driven Wazuh internals with no steady rhythm).
- Sources not seen for `forgetAfterDays` (30 by default) are removed, unless a contract requires them.

## 4. Which changes raise an alert

A state change is recorded and forwarded only when the old **or** the new state is an alerting state (Delayed, Silent, Volume drop, Missing). Learning → Healthy is not alerted. Silent → Healthy is (rule 100704, recovered).

## 5. Detection coverage

When a source becomes Silent, Delayed or Missing, SourceWatch attaches what goes blind:

1. It searches `alertsIndex` for the last `coverageDays` (30 by default) for alerts from the **same agent, location and channel**, and lists the rule IDs, descriptions, levels, MITRE techniques and tactics.
2. If that agent has no history for the source (typical for Missing), it uses the **same source on other agents** instead (`coverage_basis: peers`).
3. If nothing is found, `coverage_basis` is `none`.

The alert carries `lost_rule_count` and up to 10 MITRE IDs in `lost_mitre`. Coverage is looked up for at most 50 state changes per cycle to keep cycles fast.

## 6. Important consequence: SourceWatch sees alerts, not raw logs

With the default `sourceIndex: wazuh-alerts-*`, a source is only visible if its events **generate alerts** (rule level at or above the manager's alert level, 3 by default). A source whose events are all decoded but never alerted on looks the same as a silent source. See [Deployment and limitations](deployment-and-limitations.md) for options.
