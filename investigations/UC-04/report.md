# UC-04: Full Response Cycle

Chapter 1 could only watch the UC-02 brute force cross the wire. By the end of Chapter 3 the same attack meets a pipeline that reacts to it: the enriched rule raises it, the Active Response blocks the source, a repeat attempt is refused, the block clears itself, and a notification goes out. This scenario re-runs that brute force against the hardened pipeline and follows the response from the first failed logon to the message in the channel.

This is the deliverable of milestone C3-06, and the last validation of the chapter. The mechanisms it exercises are built in [enrichment](../../docs/15-cdb-enrichment.md) (C3-02), [Active Response](../../docs/16-active-response.md) (C3-03), and [notifications](../../docs/17-discord-notifications.md) (C3-04), with the risks weighed in the [safeguards document](../../docs/18-response-safeguards.md) (C3-05). Status is tracked in the [Roadmap](../../ROADMAP.md).

> The evidence below is drawn from the C3-02–C3-04 milestone tests, assembled here to show the cycle end to end rather than captured in a single continuous run.

## Summary

| Field | Detail |
|---|---|
| Scenario | UC-04 — Full response cycle against the hardened pipeline |
| Target | SOC-AD (10.10.10.20), the domain controller |
| Attacker | Kali (10.10.20.10), an unlisted source |
| Activity | SMB brute force against Active Directory — the UC-02 attack, re-run |
| MITRE ATT&CK | [T1110 — Brute Force](https://attack.mitre.org/techniques/T1110/) |
| Response chain | Enriched rule 100110 → `netsh` Active Response on SOC-AD → Discord notification |
| Outcome | The attack is detected, elevated, blocked, contained, and announced; the block reverses on its own. The five open safeguard rows are shown in practice. |

The report follows a STAR structure: Situation, Task, Action, Result.

## Situation

In Chapter 1, UC-02 established that repeated authentication failures against the domain controller were visible in Wazuh — recorded, but nothing more. Chapter 3 changed what happens next. A known-hosts list and rule 100110 raise a failure from an unlisted source to level 12; a Wazuh Active Response blocks that source on the domain controller with a 180-second timeout; a custom integration forwards the high-severity alert to Discord. The [safeguards document](../../docs/18-response-safeguards.md) set down the risks of all this and left five of its rows to be shown in practice.

The attack is the same as UC-02, down to its source: Kali at 10.10.20.10, deliberately absent from the known-hosts list. What is new is the pipeline it runs into.

## Task

Confirm that one run of the brute force drives the whole response chain:

- the failures raise the enriched rule 100110 at level 12, carrying the source address;
- the Active Response blocks 10.10.20.10 on SOC-AD, and the firewall rule appears;
- a second attempt while the block holds is refused;
- the block clears itself when the timeout expires;
- the alert reaches Discord.

The scenario succeeds if each step leaves reviewed evidence, and the five "to confirm" rows of the safeguard table can be marked as shown.

## Action

### The attack

The brute force ran from Kali against the domain controller — the UC-02 attack unchanged, every attempt failing on credentials:

![The brute force from Kali](./evidence/01-attack-kali.png)
*`nxc` against SOC-AD: each attempt returns `STATUS_LOGON_FAILURE`, reaching authentication and being rejected on the password. These failures feed the enriched rule.*

### The elevated alert

The failures raised rule 100110 at level 12 — the enrichment recognising an unlisted source:

![Rule 100110 in the dashboard](./evidence/02-alert-elevated-dashboard.png)
*Threat Hunting on `rule.id: 100110`: the elevated alerts from SOC-AD at level 12, described as an authentication failure from outside the known-hosts list.*

![The elevated alert expanded](./evidence/03-alert-elevated-detail.png)
*The decoded alert: source `10.10.20.10` — Kali, absent from the list — mapped to T1110.*

### The block

The Active Response ran on the domain controller and added the firewall rule:

![The active response executing](./evidence/04-block-ar-action.png)
*The agent's `active-responses.log`: `check_keys` for 10.10.20.10, a `continue` from the manager, and `Ended` — the block applied.*

![The block in the Windows Firewall](./evidence/05-block-firewall-active.png)
*The inbound rule on SOC-AD with `RemoteIP 10.10.20.10/32`, dropping the attacker's traffic.*

### Containment

With the block in place, the same attack run again could not connect — the packets dropped before reaching the SMB service:

![The second attack contained](./evidence/06-attack-contained.png)
*The same `nxc` command, twice: the first run reaches authentication, the second produces no output at all during the block. The connection never lands.*

### Reversal

No one lifted the block. After the timeout it removed itself:

![The block removed after the timeout](./evidence/07-block-reversed.png)
*The firewall query before and after: `RemoteIP 10.10.20.10/32` while the block holds, empty once the timeout clears it.*

### Notification

The elevated alert reached the Discord channel:

![The notification in Discord](./evidence/08-notification-discord.png)
*Rule 100110 in the channel, naming the source 10.10.20.10 and the T1110 technique. The burst sent one message per alert.*

## Result

One run of the brute force drove the entire chain, and every step left evidence: the elevated alert, the block on the domain controller, the refused second attempt, the automatic reversal, and the message in the channel.

The five open rows of the safeguard table can now be marked as shown:

| Safeguard | Shown by |
|---|---|
| Response fires only on the enriched rule | The block followed rule 100110, the elevated alert |
| Management path stays reachable | Not triggered — the block hit 10.10.20.10 alone, and management is on the list |
| Deduplication holds under a burst | One firewall rule and one timeout for the whole run |
| Action stays minimal on the DC | One address, inbound, host firewall, timed |
| Reaction latency | The triggering burst finished before the block; containment caught the next attempt |

Two rows come with a caveat. The management path was never at risk during this run — the block hit one address, the attacker's — so its safeguard shows in how narrow the block stayed, not in a test that put management on the line. Latency behaved as the safeguards document predicted: the first burst finished before the block existed, so containment landed on the second attempt. This run shows the response working as the reactive control it is.

With this, Chapter 3's loop is closed. The lab now takes an authentication failure from an unknown source, raises it to a high-severity alert, blocks and contains the source, reverses the block on its own, and reports it — the response capability the chapter set out to add, shown working end to end.

## Evidence

Screenshots supporting this investigation, drawn from the C3-02–C3-04 milestone tests and sanitized before publication:

| File | What it shows |
|---|---|
| `evidence/01-attack-kali.png` | The brute force from Kali reaching authentication |
| `evidence/02-alert-elevated-dashboard.png` | Rule 100110 at level 12 in the dashboard |
| `evidence/03-alert-elevated-detail.png` | The elevated alert, source 10.10.20.10 |
| `evidence/04-block-ar-action.png` | The Active Response executing the block on SOC-AD |
| `evidence/05-block-firewall-active.png` | The block present in the DC's Windows Firewall |
| `evidence/06-attack-contained.png` | A second attempt refused during the block |
| `evidence/07-block-reversed.png` | The block removed after the timeout |
| `evidence/08-notification-discord.png` | The alert delivered to Discord |
