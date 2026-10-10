> A production pfSense monitoring stack, and the pfSense knowledge base that grew around
> it. Everything here was written from a real, running deployment: pfSense with Suricata,
> pfBlockerNG and Telegraf feeding OpenSearch, Logstash and Grafana.

This wiki is generated from the Markdown files in the
[pfsense-siem-stack](https://github.com/ChiefGyk3D/pfsense-siem-stack) repository, so it
is always in step with the code. To fix or extend a page, edit the source file named at
the bottom of it and open a pull request. See [Contributing](Contributing).

## Pick your path

| You are... | Start with |
|------------|------------|
| **New to pfSense**, or new to running an IDS at home | [New to pfSense? Start Here](New-to-pfSense-Start-Here), then the [Glossary](Glossary) and [FAQ](FAQ) |
| Running pfSense and want **Suricata, pfBlockerNG or Telegraf to work well** (no SIEM needed) | [Suricata Optimization Guide](Suricata-Optimization-Guide) · [pfBlockerNG Optimization](pfBlockerNG-Optimization) · [Telegraf on pfSense](Telegraf-on-pfSense) |
| About to **upgrade pfSense** (2.8.1 → 2.9.0) | [Upgrading pfSense](Upgrading-pfSense) |
| Ready to **ship Suricata events to a SIEM** and get the Grafana dashboards | [Quick Start](Quick-Start) → [New User Checklist](New-User-Checklist) |
| Running the stack and **something broke** | [Troubleshooting](Troubleshooting) · [Dashboard shows "No Data"](Dashboard-Shows-No-Data) |
| Looking for **what a field, script or setting means** | [Field Reference](Field-Reference) · [Configuration Reference](Configuration-Reference) · [Scripts Reference](Scripts-Reference) |

## The two halves of this project

**pfSense knowledge base.** Guides that apply to any pfSense CE 2.7+/2.8/2.9 box, whether
or not you ever forward a log anywhere: rule selection and SID tuning for Suricata,
blocklist strategy for pfBlockerNG, where Telegraf's configuration really lives,
east-west monitoring on VLANs, traffic shaping, the filterlog rotation bug, and what
breaks when you upgrade pfSense.

**SIEM stack.** A log forwarder that runs on pfSense, tails every Suricata `eve.json`,
survives log rotation, adds GeoIP, and ships JSON to Logstash over UDP. Plus index
templates, retention, and eight Grafana dashboards. `setup.sh` wires pfSense into any
OpenSearch + Grafana you already run; `install.sh` builds a single bare-metal server if
you have none.

![Architecture](images/docs-reference-architecture.png)

## pfSense knowledge base

### Suricata (IDS/IPS)

- [Suricata Optimization Guide](Suricata-Optimization-Guide) ⭐ — install, rule sources, IDS vs IPS, performance, log management, validation. Read this first.
- [Suricata Configuration and Design](Suricata-Configuration-and-Design) — why Suricata over Snort, interface strategy, the SID tuning philosophy, common failure modes.
- [Suricata SID Management](Suricata-SID-Management) — disable vs drop vs suppress, the maintainer's lists, how to build your own, how to apply them so they survive upgrades.
- [LAN and East-West Monitoring](LAN-and-East-West-Monitoring) — IDS on internal VLANs to catch lateral movement.

### pfBlockerNG (blocklists and DNSBL)

- [pfBlockerNG Optimization](pfBlockerNG-Optimization) — strategy: which feeds matter, actions, update cadence, how it divides work with Suricata.
- [pfBlockerNG Feed Reference](pfBlockerNG-Feed-Reference) — the full feed catalog, whitelisting guide, privacy notes.

### Telegraf and metrics

- [Telegraf on pfSense](Telegraf-on-pfSense) — install, the Additional Configuration box, why it runs as root, restarting it correctly, the 2.9.0 breakage.
- [Telegraf Plugins](Telegraf-Plugins) — gateway status, temperature, Unbound and ARP vendor collectors shipped here.
- [MAC Vendor Lookup](MAC-Vendor-Lookup) — manufacturer names for every device in the ARP table.
- [Telegraf pfBlockerNG Pipeline](Telegraf-pfBlockerNG-Pipeline) — pfBlockerNG block and DNSBL logs into OpenSearch.

### Platform

- [Upgrading pfSense](Upgrading-pfSense) ⭐ — general checklist, the 2.9.0 specifics, what survives and what does not.
- [Filterlog Stops After Rotation](Filterlog-Stops-After-Rotation) — firewall and pfBlockerNG logging silently stopping, and the Cron job that fixes it.
- [Traffic Shaping Guide](Traffic-Shaping-Guide) — limiters, CoDel and weighted queues for streaming, gaming and VoIP.
- [Shaping Optimization Notes](Shaping-Optimization-Notes) — measured lessons from a 1 Gbit/s cable line: what actually moved throughput and latency.
- [October 2026 Tuning Results](October-2026-Tuning-Results) — before/after numbers across shaping, Suricata CPU, DNSBL, forwarder and feed health.
- [Hardware Requirements](Hardware-Requirements) — sizing pfSense for IDS/IPS, and why SD cards will ruin your day.
- [CrowdSec (exploratory)](CrowdSec-Exploratory-Notes) — design notes, not part of the stack yet.

## SIEM stack

### Deploy

1. [Hardware Requirements](Hardware-Requirements)
2. [Quick Start](Quick-Start) and the [New User Checklist](New-User-Checklist)
3. [SIEM Server Installation](SIEM-Server-Installation) — only if you have no OpenSearch + Grafana yet
4. [Forwarder Installation](Forwarder-Installation) — what `setup.sh` puts on pfSense
5. [GeoIP Setup](GeoIP-Setup) — the attack map
6. [Dashboard Installation](Dashboard-Installation) and the [dashboard inventory](Dashboards)

### Operate

- [Management Console](Management-Console) — the `pfsense-siem` menu
- [Forwarder Operations and Watchdog](Forwarder-Operations-and-Watchdog) — how the forwarder runs, day-2 commands, what survives reboot and upgrade
- [Multi-Interface and Retention](Multi-Interface-and-Retention)
- [Scripts Reference](Scripts-Reference)

### Fix

- [Troubleshooting](Troubleshooting) — the master runbook
- [Dashboard Shows "No Data"](Dashboard-Shows-No-Data) 🔥
- [Data Stops at Midnight UTC](Data-Stops-at-Midnight-UTC)
- [Forwarder and Log Rotation](Forwarder-and-Log-Rotation)

### Understand

- [Field Reference](Field-Reference) — what is stored, and why fields are flat
- [Configuration Reference](Configuration-Reference) — every `config.env` variable and tuning knob
- [Configuration Files](Configuration-Files) — the Logstash pipeline and index templates
- [SIEM Backend Comparison](SIEM-Backend-Comparison) · [Wazuh Integration](Wazuh-Integration) · [Graylog](Graylog)

## Project

[Project Overview](Project-Overview) · [Repository Layout](Repository-Layout) · [Roadmap](Roadmap) · [Changelog](Changelog) · [Contributing](Contributing) · [Archived Material](Archived-Material)

Questions and discussion: [GitHub Discussions](https://github.com/ChiefGyk3D/pfsense-siem-stack/discussions).
Bugs: [GitHub Issues](https://github.com/ChiefGyk3D/pfsense-siem-stack/issues).

---

<sub>Source: [`wiki/Home.md`](https://github.com/ChiefGyk3D/pfsense-siem-stack/blob/main/wiki/Home.md). This wiki is generated from the repository on every push to `main`; edit the source file and open a pull request rather than editing the wiki page.</sub>
