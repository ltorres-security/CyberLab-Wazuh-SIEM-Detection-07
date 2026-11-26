# CyberLab 07 — Wazuh SIEM: Centralizing and Tuning SSH Brute-Force Detection

## Objective
Extend CyberLab 06 (a local Bash detection script) into a centralized SIEM: install Wazuh, connect the existing Ubuntu victim as a monitored agent, repeat the Hydra brute-force attack, and verify the alert pipeline from raw logs to the dashboard. When Wazuh's built-in correlation rule did not fire at this lab's attack volume, a custom detection rule was built and verified, reproducing the threshold logic of the CyberLab 06 script.

**MITRE ATT&CK:** T1110 (Brute Force) / T1110.001 (Password Guessing)

**Lab date:** November 26, 2026
**VM local time:** America/New_York (EST, UTC−05:00)

## Environment

| Role | VM | OS | IP (host-only) | RAM | vCPUs |
|---|---|---|---|---|---|
| Victim / monitored agent | CyberLab-Ubuntu | Ubuntu 26.04.1 LTS (64-bit) | 192.168.56.101 | 6144 MB | 4 |
| Attacker | Kali | Kali Linux 2026.3 (VirtualBox amd64) | 192.168.56.102 | 4096 MB | 2 |
| SIEM | Wazuh v4.14.11 OVA | Wazuh all-in-one appliance | 192.168.56.103 | 8192 MB | 4 |

**Network:** same design as CyberLab 06: Adapter 1 in NAT (internet access) and Adapter 2 on a VirtualBox Host-Only network (192.168.56.0/24) that isolates all attack traffic from the real network.

**Tools:** VirtualBox, Wazuh (manager + indexer + dashboard, all-in-one OVA), Wazuh agent (DEB package), Hydra, `journalctl`, SSH.

**Note on the OS version:** CyberLab 06 originally listed the victim as "Ubuntu 25.04" based on VirtualBox's configured OS-type label. Wazuh's agent registration reports the real installed system, Ubuntu 26.04.1 LTS (screenshot 02), and that is the value used here.

## Part 1 — Standing up the Wazuh manager

Imported the official Wazuh v4.14.11 OVA into VirtualBox. It bundles the manager, indexer and dashboard in a single appliance. It was given the same two-adapter layout as the other VMs, and the Host-Only adapter assigned it `192.168.56.103`.

![Wazuh manager console showing it joined the host-only network at 192.168.56.103](screenshots/01_wazuh_server_console_login.png)

The web dashboard was then reachable at `https://192.168.56.103` from the host network, initially with 0 agents registered.

## Part 2 — Connecting the victim as a monitored agent

### 2.1 Installing the agent
The dashboard's "Deploy new agent" wizard generated the install command, run on the Ubuntu victim:
cat > README.md << 'READMEEOF'
# CyberLab 07 — Wazuh SIEM: Centralizing and Tuning SSH Brute-Force Detection

## Objective
Extend CyberLab 06 (a local Bash detection script) into a centralized SIEM: install Wazuh, connect the existing Ubuntu victim as a monitored agent, repeat the Hydra brute-force attack, and verify the alert pipeline from raw logs to the dashboard. When Wazuh's built-in correlation rule did not fire at this lab's attack volume, a custom detection rule was built and verified, reproducing the threshold logic of the CyberLab 06 script.

**MITRE ATT&CK:** T1110 (Brute Force) / T1110.001 (Password Guessing)

**Lab date:** November 26, 2026
**VM local time:** America/New_York (EST, UTC−05:00)

## Environment

| Role | VM | OS | IP (host-only) | RAM | vCPUs |
|---|---|---|---|---|---|
| Victim / monitored agent | CyberLab-Ubuntu | Ubuntu 26.04.1 LTS (64-bit) | 192.168.56.101 | 6144 MB | 4 |
| Attacker | Kali | Kali Linux 2026.3 (VirtualBox amd64) | 192.168.56.102 | 4096 MB | 2 |
| SIEM | Wazuh v4.14.11 OVA | Wazuh all-in-one appliance | 192.168.56.103 | 8192 MB | 4 |

**Network:** same design as CyberLab 06: Adapter 1 in NAT (internet access) and Adapter 2 on a VirtualBox Host-Only network (192.168.56.0/24) that isolates all attack traffic from the real network.

**Tools:** VirtualBox, Wazuh (manager + indexer + dashboard, all-in-one OVA), Wazuh agent (DEB package), Hydra, `journalctl`, SSH.

**Note on the OS version:** CyberLab 06 originally listed the victim as "Ubuntu 25.04" based on VirtualBox's configured OS-type label. Wazuh's agent registration reports the real installed system, Ubuntu 26.04.1 LTS (screenshot 02), and that is the value used here.

## Part 1 — Standing up the Wazuh manager

Imported the official Wazuh v4.14.11 OVA into VirtualBox. It bundles the manager, indexer and dashboard in a single appliance. It was given the same two-adapter layout as the other VMs, and the Host-Only adapter assigned it `192.168.56.103`.

![Wazuh manager console showing it joined the host-only network at 192.168.56.103](screenshots/01_wazuh_server_console_login.png)

The web dashboard was then reachable at `https://192.168.56.103` from the host network, initially with 0 agents registered.

## Part 2 — Connecting the victim as a monitored agent

### 2.1 Installing the agent
The dashboard's "Deploy new agent" wizard generated the install command, run on the Ubuntu victim:

wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.14.11-1_amd64.deb && sudo WAZUH_MANAGER='192.168.56.103' WAZUH_AGENT_NAME='ubuntu-victim' dpkg -i ./wazuh-agent_4.14.11-1_amd64.deb
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent


`systemctl status wazuh-agent` confirmed `active (running)` with all agent processes up (execd, agentd, syscheckd, logcollector, modulesd).

### 2.2 Registration in the dashboard
The agent appeared immediately as **active** and was correctly fingerprinted as Ubuntu 26.04.1 LTS:

![Endpoints view: agent ubuntu-victim registered and active, OS detected as Ubuntu 26.04.1 LTS](screenshots/02_wazuh_agent_registered_active.png)

### 2.3 Log source
The agent's `ossec.conf` already reads authentication events directly from the systemd journal:

sudo grep -n -B1 -A3 "journald|auth.log" /var/ossec/etc/ossec.conf

189- <localfile>
190: <log_format>journald</log_format>
191: <location>journald</location>
192- </localfile>


This is the same evidence source that `journalctl -u ssh` reads in CyberLab 06. Wazuh does not collect anything new; it centralizes and correlates the same logs.

## Part 3 — Repeating the attack and observing Wazuh

### 3.1 Attack
The exact attack from CyberLab 06 was repeated from Kali:

hydra -L usuarios.txt -P contrasenas.txt ssh://192.168.56.101

[22][ssh] host: 192.168.56.101 login: labtest password: 123456
1 of 1 target successfully completed, 1 valid password found


![Hydra re-running the attack to generate fresh events for Wazuh](screenshots/03_kali_hydra_attack_result.png)

### 3.2 First look at the dashboard
In **Threat Hunting → Dashboard** the attack was visible right away: 106 events in the window, 18 authentication failures, 5 authentication successes, and MITRE ATT&CK techniques (Password Guessing, SSH, Valid Accounts) assigned automatically.

![Threat Hunting dashboard after the attack: 106 events, 18 authentication failures, MITRE ATT&CK breakdown](screenshots/04_wazuh_threat_hunting_dashboard.png)

In the **Events** tab, each failed login from Hydra was already tagged with Wazuh's rule `5760` ("sshd: authentication failed"). This confirmed the full pipeline (agent, manager, indexer, dashboard) was working end to end.

## Part 4 — Finding: the default brute-force alert did not fire

Wazuh includes a correlation rule meant to escalate repeated SSH failures into one high-severity brute-force alert. Searching for high-severity alerts on the victim:

rule.level >= 10 and agent.name: ubuntu-victim


![Search for alerts with level 10 or higher: no results](screenshots/05_wazuh_default_rule_no_results.png)

Nothing was returned. The individual `5760` failures were logged, but no escalated alert existed.

### Diagnosis
The stock rule set shipped with the manager does not alter `local_rules.xml`, which holds only an example rule (`100001`):

![Default local_rules.xml before any custom rule](screenshots/06_wazuh_default_local_rules_baseline.png)

Wazuh's default brute-force correlation (rule `5763`) requires **8 failures within 120 seconds from the same source IP**. This lab's wordlist produces only **6 failed attempts** before the valid password is reached. Filtering `rule.id: 5760` for the attack window returned exactly 6 hits, two short of the threshold.

This is not a malfunction. A SIEM's default rules are tuned for a generic environment, and an attack below their threshold is silently missed. The same 6 attempts would trip the 5-failure threshold of the CyberLab 06 script.

## Part 5 — Custom rule matching the CyberLab 06 logic

Instead of padding the wordlist to force the stock rule to fire, a local rule was written to reproduce the detection philosophy of `ssh_bruteforce_check.sh` (`THRESHOLD=5`). It was added to `/var/ossec/etc/rules/local_rules.xml` on the Wazuh VM:

```xml
<!-- CyberLab 07: custom SSH brute-force rule.
     Lowers the default threshold (8 failures in 120s) to match
     the ssh_bruteforce_check.sh script from CyberLab 06 (THRESHOLD=5). -->
<rule id="100002" level="10" frequency="5" timeframe="60">
  <if_matched_sid>5760</if_matched_sid>
  <same_source_ip />
  <description>CyberLab: SSH brute force detected - 5+ failed logins from the same IP within 60 seconds.</description>
  <mitre>
    <id>T1110.001</id>
  </mitre>
  <group>authentication_failures,cyberlab_custom,</group>
</rule>
```

- `if_matched_sid` + `frequency` + `timeframe`: fires when 5 events of rule `5760` occur within 60 seconds.
- `same_source_ip`: correlates per attacker IP, like the per-IP grouping in the Bash script.
- `mitre`: tags the alert as T1110.001 so it appears in the MITRE ATT&CK views.

The manager was restarted and the log checked for errors:

sudo systemctl restart wazuh-manager
sudo grep -i "rule|analysisd" /var/ossec/logs/ossec.log | tail -n 20

wazuh-analysisd: INFO: Total rules enabled: '8460'
wazuh-analysisd: INFO: Started (pid: 5087).


The rules loaded with no parsing errors.

## Part 6 — Verification

The same Hydra attack was run a third time (17:32:55–17:32:58 EST), then the new rule was searched:

rule.id: 100002


![Custom rule 100002 firing on agent ubuntu-victim, level 10](screenshots/07_wazuh_custom_rule_100002_triggered.png)

**1 hit**, at 17:32:57 on agent `ubuntu-victim`, `rule.level: 10`, `rule.id: 100002`, with the expected description. The custom rule detected the attack that the default configuration had missed, without changing anything about the attack itself.

## Conclusion
Moving the CyberLab 06 detection logic into Wazuh validated the whole SIEM pipeline: log collection on the agent, correlation on the manager, indexing, and dashboard visualization. It also exposed a real tuning problem: default rules assume a generic attack volume and silently miss attacks below their threshold. Diagnosing why an expected alert did not appear, and then encoding the organization's own detection logic as a custom rule, is a core SOC analyst task.

## Mitigation
- The host-level mitigations from CyberLab 06 still apply: fail2ban, `PasswordAuthentication no`, `PermitRootLogin no`, and restricting SSH to a management network.
- Review the `frequency` and `timeframe` of every default correlation rule against the real environment (password policy, lockout behavior, normal login volume) instead of trusting the defaults.
- Route alerts from rule `100002` to email or chat through Wazuh integrations, so detection does not depend on someone watching the dashboard.

## Limitations / next steps
- The 60-second window fits this lab's fast attack; a slower attacker needs a longer `timeframe`, tuned the same way.
- Only one agent is monitored. A real deployment would correlate attempts across many hosts.
- Next step: add a Wazuh active response (for example `firewall-drop`) to block the source IP automatically when rule `100002` fires, closing the loop from detection to containment.
