# Deployment and limitations

## Where it runs

SourceWatch runs **inside the Wazuh dashboard** (OpenSearch Dashboards server side). There is no extra service, agent or VM.

| Component | What SourceWatch needs |
|---|---|
| Wazuh dashboard | The plugin installed. The build must match the exact dashboard version. |
| Wazuh indexer | The `sourcewatch_service` role mapped to `kibanaserver`. Read on the source and alerts indices, write on `sourcewatch-*`. |
| Wazuh manager | The rule pack (100700-100706) on the master node. |
| Wazuh server API | A user with `event:ingest` and `agent:read`, only for native alerts and contracts. |

Without the Wazuh API, SourceWatch still discovers sources, tracks states and shows coverage in its own UI. You lose native alerts and contracts.

## Load and sizing

Per cycle (every 15 minutes by default), the engine runs:

- one paged composite aggregation on `sourceIndex` over a 15-minute window,
- one read of `sourcewatch-inventory`,
- one bulk write of the updated sources and state changes,
- at most 50 coverage aggregations (only for sources that changed to Silent, Delayed or Missing).

The work is small compared with normal dashboard use. Storage is one inventory document per source plus one document per state change.

## Multi-node dashboards and clusters

- **Several dashboard nodes:** a lock in `sourcewatch-config` lets only one node run a cycle at a time. No extra configuration is needed.
- **Wazuh manager cluster:** install the rule pack on the master node. The API URL can point to the master or to a load balancer in front of the API.

## Retention

`sourcewatch-state-*` is one index per month and is not deleted automatically. Add an ISM policy if you want to limit history, for example:

```json
PUT _plugins/_ism/policies/sourcewatch-state-180d
{
  "policy": {
    "description": "Delete SourceWatch state history after 180 days",
    "default_state": "hot",
    "states": [
      { "name": "hot", "actions": [], "transitions": [ { "state_name": "delete", "conditions": { "min_index_age": "180d" } } ] },
      { "name": "delete", "actions": [ { "delete": {} } ], "transitions": [] }
    ],
    "ism_template": { "index_patterns": ["sourcewatch-state-*"], "priority": 100 }
  }
}
```

## Limitations

These are known and documented on purpose:

1. **Only sources that generate alerts are visible.** With `sourceIndex: wazuh-alerts-*`, events must match a rule at or above the manager's alert level (3 by default). A source whose events never alert is invisible, and a source whose alerting rules are disabled looks silent. Pointing `sourceIndex` at `wazuh-archives-*` would see every event, but archives must be enabled and indexed, and this is not yet validated.
2. **Detection is time-based, not content-based.** SourceWatch tells you a source stopped or slowed down. It does not detect a source that keeps sending but sends the wrong events, or events that are tampered with.
3. **Delay before detection.** A silent source is flagged after `max(4 × interval, 3 × normal gap)`, which is at least 60 minutes with the default 15-minute interval. Lower `intervalSeconds` for faster detection at the cost of more queries.
4. **Warm-up.** New sources need 24 hours (default) and at least 5 gaps before they can alert.
5. **Rare sources need history.** A source that reports weekly needs weeks of history, or a gap override, to be judged correctly.
6. **Volume drop applies to continuous sources only** (normal gap shorter than the interval).
7. **Inventory size.** The inventory is read in one query of up to 10,000 documents. Fleets with more than 10,000 sources are not supported yet.
8. **Coverage reflects the past.** Coverage lists the rules that fired in the last 30 days. Rules that could fire but never did are not listed.
9. **Contracts check active agents only.** Disconnected agents are not reported as Missing; Wazuh's own agent-disconnected alerts cover them.
10. **Version tied.** Each plugin build matches one Wazuh dashboard version and must be rebuilt for upgrades. Wazuh 5.0 is not supported yet.

## Tested scope

| Area | Status |
|---|---|
| Wazuh 4.14.9, Linux agents (journald, log files, rootcheck) | Tested |
| Silent, Delayed, recovery, Missing, contracts, coverage, native alerts | Tested |
| Windows event channels (Security, Sysmon, PowerShell) | Supported by design, not yet tested |
| `wazuh-archives-*` as source index | Not yet tested |
| Remote syslog sources | Not yet tested |
| More than 10,000 sources | Not supported |
| Wazuh 5.0 | Not supported |
