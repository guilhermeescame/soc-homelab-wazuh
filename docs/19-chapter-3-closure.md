# Chapter 3 Closure: Response and Automation

This document closes Chapter 3. It reviews the success criteria, maps the response work to MITRE ATT&CK, consolidates the versions and configuration the chapter added, records what it cannot do, and captures what the work taught. It is the deliverable of milestone C3-07.

The chapter's goals are in the [Scope](./14-chapter-3-scope.md); per-milestone status is in the [Roadmap](../ROADMAP.md). This closes the chapter as a whole rather than repeating the individual documents.

## What the chapter delivered

Chapter 2 ended with a detection that fired and then waited. The alert reached the dashboard and stopped there, treating a stranger and a domain workstation the same way. Chapter 3 built the half that acts on it.

Enrichment came first, since everything after it depends on knowing who is behind an event. A CDB list of known lab hosts and rule 100110 ([C3-02](./15-cdb-enrichment.md)) raise an authentication failure to level 12 when the source is not on the list, while a domain host's mistyped password stays at level 5. That elevated alert became the trigger for a `netsh` Active Response on the domain controller ([C3-03](./16-active-response.md)): one address, inbound, cleared by a 180-second timeout. It blocked the attacker, refused a second attempt while the block held, and lifted itself with nobody watching. Getting high-severity alerts out to a Discord channel came next ([C3-04](./17-discord-notifications.md)), through a custom integration that took two rounds of debugging before it sent anything. The risks of running all this automatically were written down ([C3-05](./18-response-safeguards.md)) before [UC-04](../investigations/UC-04/report.md) ran the UC-02 brute force into the finished pipeline.

## Success criteria review

Each acceptance criterion from the scope, and where it was met:

| Criterion | Met by |
|---|---|
| A CDB list exists and a child rule raises unknown-source failures; both behaviours tested | List deployed, rule 100110 tested from an unlisted and a listed source ([C3-02](./15-cdb-enrichment.md)) |
| The Active Response triggers on the elevated rule, blocks on the DC, and the timeout reverses it | Block and automatic reversal observed on SOC-AD ([C3-03](./16-active-response.md)) |
| Level 12+ alerts reach Discord, for both the auth rule and rule 100100 | Notifications received for 100110 and 100100 ([C3-04](./17-discord-notifications.md)) |
| Safeguards and operational risks documented before UC-04 | Written and committed ahead of the run ([C3-05](./18-response-safeguards.md)) |
| UC-04 has reviewed evidence for every step, and a STAR report | Report with eight pieces of evidence across the cycle ([UC-04](../investigations/UC-04/report.md)) |
| The rule, the sanitized list, and the integration script are committed with reasoning | [`detection/`](../detection/) and [`integrations/`](../integrations/), with inline comments |
| Versions and configuration dependencies documented | Consolidated below |
| Known limitations and gaps documented | Consolidated below |
| Published evidence contains no credentials, tokens, or webhook URLs | Sanitization review below |

Every item holds. Chapter 3 is complete.

## MITRE ATT&CK

The chapter added one detection of its own and a response built on top of it.

| Technique | Covered? | How |
|---|---|---|
| [T1110 — Brute Force](https://attack.mitre.org/techniques/T1110/) | Detected and responded to | Rule 100110 raises unknown-source authentication failures; the Active Response blocks the source on the domain controller |

Chapter 2's coverage of [T1059.001](https://attack.mitre.org/techniques/T1059/001/) and [T1105](https://attack.mitre.org/techniques/T1105/) carries forward unchanged, and rule 100100 now also reaches a notification — detection without response, since the cradle alert carries no structured source address to act on.

Three things fall outside what the response reaches. It reads the source address of an authentication failure and nothing else, so lateral movement, persistence, exfiltration and the rest give it nothing to work with. An attacker operating from an address already on the known-hosts list never raises the elevated alert, so no block follows. And reaction latency leaves the opening burst of an attack untouched, since the block arrives after those attempts have finished.

The lab detects a good deal more than it can act on. Chapter 3 narrowed that distance by one technique on one host.

## Software versions and configuration dependencies

What the chapter added, on top of the Chapter 1 and 2 baselines:

| Component | Version / setting |
|---|---|
| CDB list | `/var/ossec/etc/lists/known-hosts`, 7 entries, registered in the `<ruleset>` block |
| Enrichment rule | Rule 100110 in `local_rules.xml`, chained to built-in 60122 |
| Active Response command | `netsh` / `netsh.exe`, `timeout_allowed` enabled |
| Active Response binding | Rule 100110, `location local`, `timeout` 180 seconds |
| Notification integration | `custom-discord` and `custom-discord.py` in `/var/ossec/integrations/`, owned `root:wazuh`, mode 750 |
| Notification filter | `<level>12</level>`, `alert_format json` |
| CA bundle | `/etc/ssl/certs/ca-certificates.crt`, referenced explicitly by the integration script |

Several of these are load-bearing:

- The response fires on rule 100110 alone. Point it at rule 60122 and every mistyped password in the domain becomes a firewall block.
- The CDB list must stay in step with the lab. Its entries are what keep legitimate hosts, including the management workstation at 192.168.16.65, out of the response's reach.
- The `MGMT-to-SOC` path must remain free of NAT, or the management workstation would reach the DC with a translated address that no list entry matches.
- The integration script needs the explicit CA bundle path. Wazuh's bundled Python does not trust the system store, and without it every send fails TLS verification.
- The webhook URL lives in `ossec.conf` and nowhere else. The integration is useless without it and compromised if it leaks.

## Known limitations and gaps

The response covers one rule, one technique, and one responding agent. Only the domain controller acts on an alert; the Windows endpoint and the Debian machine still just report. Chapter 2's cradle rule reaches a notification and stops there.

Containment happens in the domain controller's own firewall, which keeps the attacker off that machine while the FortiGate goes on routing the traffic normally. An edge block would cover more ground, and it was left out on purpose — it needs custom scripting against the FortiGate API, a token to store, and a way around the three-policy license cap.

The reactive design carries its latency with it. The loop from event to firewall rule runs slower than a burst of login attempts, so UC-04 saw containment land on the second attack instead of the first.

Notifications send one message per alert, with nothing like the response's deduplication. A single brute force filled the channel with a stack of them. That is tolerable at this volume and would not be anywhere busier.

Trust in the known-hosts list is maintained by hand, so a stale or mistaken entry quietly exempts an address from the response. Generating the list from an inventory would fix that and was not attempted here.

Notifications also depend on the manager reaching `discord.com`, the one external dependency in the chain. Detection and response need nothing outside the network, so losing egress costs the message alone.

## Lessons learned

The hardest lesson came from a failure that produced no error at all. The Discord integration ran, exited, and sent nothing, while `curl` from the same host reached Discord without trouble — the script caught its own exception and left quietly. Two separate problems were hiding in that silence: Wazuh's bundled Python does not trust the system CA store, and Discord's Cloudflare front rejects the default urllib user agent. Each took about a line to fix once it was visible, and finding them took far longer than fixing them. The script now writes its failures to stderr.

An assumption in the chapter's own scope also turned out to be wrong. The plan expected the stock `netsh` response to come up empty on the source address, since the Windows event stores it as `win.eventdata.ipAddress` rather than `srcip`, and set aside effort for a decoder bridge or a custom script. The response found the address on its own. The workaround was never needed, and testing the assumption took a single run.

Writing the safeguards before UC-04 changed what the test was for. The risks and their guardrails were already on paper, so the run had specific claims to check instead of a general impression to form. It also surfaced a claim that could not be checked at all — the management path was never at risk during an attack aimed somewhere else, so its safeguard rests on the block staying narrow rather than on evidence.

What stands out at the end is how small a working response really is. The lab now handles a brute force from an unknown address on one host, automatically and reversibly, and everything else it detects still waits for a person to act. Four milestones went into that one behaviour, and a second technique would take much of the same work again.

## Evidence sanitization

Every screenshot was reviewed before commit. The lab's private addressing is already published in the IP plan, so internal IPs are not sensitive. No credentials appear in any published evidence: the brute force uses a disposable `svc-test` account against wordlist entries that are visible by design, and no password in the captures belongs to a real account. The Discord webhook URL is a write credential to the channel and appears nowhere in the repository — the one screenshot showing the `ossec.conf` integration block has it redacted, and the committed integration script receives it as an argument rather than storing it. The webhook used during development was rotated after the milestone.

## Outcome and what comes next

Chapter 3 delivered what it promised. An authentication failure from an address the lab does not recognise raises a high-severity alert, blocks its source on the domain controller, refuses the follow-up attempt, clears itself after three minutes, and reaches a person through a notification. The risks of running that automatically were written down first and checked afterwards.

Scale is where it runs out. The response handles one technique on one host, its trust comes from a list someone types, and its containment reaches no further than the domain controller's firewall. Several improvements are visible from here — edge blocking through the FortiGate, a second responding agent, a list generated from inventory, notification aggregation that survives a burst. Whether the next chapter takes one of those or moves to a different part of the SOC is a decision for the next chapter.
