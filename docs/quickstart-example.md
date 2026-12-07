# Minimal working example

This example shows SourceWatch detecting a silent log source end to end in about 15 minutes, on a lab with one Wazuh manager, one dashboard and one Linux agent.

> **Lab only.** The settings below shorten the timers so you can watch it happen. Restore the defaults afterwards.

## 1. Prerequisites

Complete steps 1-6 of the [installation](../README.md#installation) first (plugin, indexer roles, rule pack, API user, API settings).

## 2. Shorten the timers (dashboard)

Add to `/etc/wazuh-dashboard/opensearch_dashboards.yml`:

```yaml
sourcewatch.intervalSeconds: 60
sourcewatch.ingestLagSeconds: 30
sourcewatch.warmupSeconds: 300
sourcewatch.minGapSamples: 3
```

Restart the dashboard:

```bash
sudo systemctl restart wazuh-dashboard
```

## 3. Create a demo log source (agent)

On the Linux agent, add a log file to `/var/ossec/etc/ossec.conf`:

```xml
<ossec_config>
  <localfile>
    <log_format>syslog</log_format>
    <location>/var/log/sourcewatch-demo.log</location>
  </localfile>
</ossec_config>
```

```bash
sudo touch /var/log/sourcewatch-demo.log
sudo systemctl restart wazuh-agent
```

## 4. Make the demo events generate alerts (manager)

SourceWatch sees sources through `wazuh-alerts-*`, so the demo lines need a rule with level 3 or more. Add to `/var/ossec/etc/rules/local_rules.xml`:

```xml
<group name="sourcewatch_demo,">
  <rule id="100790" level="3">
    <match>sourcewatch-demo heartbeat</match>
    <description>SourceWatch demo heartbeat</description>
  </rule>
</group>
```

```bash
sudo /var/ossec/bin/wazuh-analysisd -t && sudo systemctl restart wazuh-manager
```

## 5. Start the heartbeat (agent)

Write one line every 20 seconds:

```bash
while true; do
  echo "$(date '+%b %d %H:%M:%S') $(hostname) demo: sourcewatch-demo heartbeat" | sudo tee -a /var/log/sourcewatch-demo.log >/dev/null
  sleep 20
done
```

Leave it running.

## 6. Watch it become Healthy (about 6 minutes)

In **SourceWatch → Sources**, search for `sourcewatch-demo`. The source appears as **Learning**, then becomes **Healthy** once it is older than 5 minutes and has 3 gap samples.

You can also watch the cycles in the dashboard log:

```bash
sudo journalctl -u wazuh-dashboard -f | grep -i sourcewatch
```

## 7. Stop the source and watch it go Silent (about 5 minutes)

Stop the loop with `Ctrl+C`. With a 60-second interval and a 20-second normal gap:

- **Delayed** after `max(2 × 60, 1.5 × 20)` = 120 seconds without events,
- **Silent** after `max(4 × 60, 3 × 20)` = 240 seconds without events.

(Add up to one cycle plus the 30-second ingest lag before the state changes on screen.)

## 8. Check the alerts

In Threat Hunting or Discover, search:

```
rule.groups:sourcewatch
```

You should see rule **100702** (delayed) and then **100701** (silent) for `/var/log/sourcewatch-demo.log`, with `data.sourcewatch.lost_rule_count: 1` (rule 100790).

## 9. Recovery

Start the loop again. Within a cycle or two the source returns to **Healthy** and rule **100704** (recovered) fires.

## 10. Clean up

- Remove the four lab settings from `opensearch_dashboards.yml` and restart the dashboard.
- Remove the demo `localfile` block from the agent and rule 100790 from `local_rules.xml`, and restart both.
- The demo source is forgotten automatically after `forgetAfterDays` (30 days), or delete its document from `sourcewatch-inventory`.
