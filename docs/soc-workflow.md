# SOC workflow

How an analyst uses SourceWatch day to day, and what to do when it raises an alert.

## Daily routine (5 minutes)

1. Open **SourceWatch** from the dashboard menu.
2. Look at the state cards. Silent, Missing and Volume drop should be zero on a normal day.
3. Click any non-zero card to filter the table, and work through the sources as below.
4. Check the **Contracts** tab after onboarding new agents or changing groups.

SourceWatch alerts also appear in Threat Hunting and Discover. Search for `rule.groups:sourcewatch`, or route them to your existing notifications (email, Slack, Teams, integrations) by rule ID or level, like any other Wazuh alert.

## Alert priorities

| Rule | State | Suggested priority | Why |
|---|---|---|---|
| 100701 | Silent | High | Detection rules fed by this source are blind right now |
| 100705 | Missing | High (on new agents: medium) | A required source was never collected |
| 100703 | Volume drop | Medium | Partial logging; a policy or filter may have changed |
| 100702 | Delayed | Low | Early warning; often recovers by itself |
| 100704 / 100706 | Recovered / now reporting | Info | Close the ticket |

Use `data.sourcewatch.lost_rule_count` and `data.sourcewatch.lost_mitre` to raise priority. A silent source that fed 40 rules, including credential-access techniques, matters more than one that fed a single informational rule.

## Triage: a source went Silent or Delayed

Work from the agent outwards:

1. **Is the agent connected?**
   Check the agent's status in **Agents management**. If it is disconnected, this is an agent or network problem, not a source problem. Restore the agent first.
2. **Is the source still producing logs on the endpoint?**
   - Windows: is the service running (for example Sysmon), and is the channel enabled in Event Viewer?
   - Linux: does the file still exist and is it still written to (`ls -l`, `tail`)? Was it rotated to a new name?
   - Syslog devices: is the device still forwarding to the manager?
3. **Is the agent still collecting it?**
   Check `ossec.log` on the agent for `localfile` or `eventchannel` errors, and check whether the agent's configuration (local or group `agent.conf`) recently changed.
4. **Are the events still generating alerts?**
   A rule or decoder change, a new `<rule level="0">` override, or a raised alert level can stop alerts while logs still arrive. Test a sample line with `wazuh-logtest`.
5. **Was it intentional?**
   Server decommissioned, maintenance window, logging reduced on purpose? If so, record it and either let it be forgotten after `forgetAfterDays`, adjust the contract, or set a gap override.

**Security angle:** stopping a log source is a known defense-evasion technique (MITRE T1562, Impair Defenses, for example T1562.002 Disable Windows Event Logging). If nothing operational explains the silence, check the endpoint for related activity: services stopped, audit policy changed, event logs cleared (Windows event 1102), or a new admin logon shortly before the silence.

## Triage: Missing (contract)

1. Confirm the agent really belongs to the contract's group (an agent placed in the wrong group is a common cause).
2. Confirm the required source is configured for that group (`agent.conf`) and installed on the endpoint (for example, Sysmon is actually installed).
3. If the source exists on the endpoint but never appears, follow steps 3 and 4 above.

## Triage: Volume drop

1. Compare `last_count` with `ewma_count` in the source panel.
2. Look for a changed audit policy, a changed Sysmon config, or a new filter in the agent configuration.
3. If the lower volume is the new intended normal, no action is needed: SourceWatch re-baselines after `rebaselineAfterCycles` cycles (3 hours by default).

## Closing the loop

- When the source returns, rule 100704 (or 100706) fires. Use it to close the ticket automatically if your ticketing integration supports it.
- Each source panel shows its **state history**, which gives you outage duration and how often it happens. A source that goes silent every night is a candidate for a gap override, not a recurring ticket.
