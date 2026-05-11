# OCP 4.20 EgressIP Diagnostic Toolkit

Claude-driven diagnostic runbooks for troubleshooting OpenShift Container Platform 4.20 EgressIP issues with OVN-Kubernetes.

## Quick Start

1. Open a Claude Code session in this directory
2. Tell Claude which scenario applies:
   - **"I need to set up EgressIP"** → Claude follows Runbook 1
   - **"EgressIP is broken, traffic stopped"** → Claude follows Runbook 2
3. Claude will ask for the cluster API URL, log in, and drive the diagnostics interactively

## Folder Structure

```
OCP_4.20_egressIP_check/
│
├── CLAUDE.md                    # Instructions for Claude — safety rules, how to use runbooks
├── README.md                    # This file
│
├── runbooks/
│   ├── 01-pre-requisite-check.md   # Before enabling EgressIP — validates cluster readiness
│   └── 02-diagnostic.md            # When EgressIP is broken — finds root cause + fix
│
├── knowledge-base/              # Offline reference docs (for air-gapped clusters)
│   ├── official-docs/           # Red Hat product docs (OCP 4.16–4.20, ROSA, OKD)
│   ├── troubleshooting/         # Red Hat KB articles + comprehensive bug matrix
│   ├── upstream/                # OVN-Kubernetes design docs (GitHub)
│   └── community/               # Hands-on blog posts with debugging commands
│
├── diagrams/                    # Generated Mermaid network topology diagrams
├── collected-data/              # Cluster diagnostic outputs (gitignored, never committed)
│
└── docs/
    ├── superpowers/specs/       # Design specifications
    ├── superpowers/plans/       # Implementation plans
    └── test-report-2026-05-12.md  # Validation test results
```

## Runbooks

### Runbook 1: Pre-requisite Check (`runbooks/01-pre-requisite-check.md`)

**Use when:** Before enabling EgressIP on a cluster.

**What it does:**
- Validates RBAC permissions
- Detects platform (AWS/bare metal), CNI (must be OVN-Kubernetes), OCP version
- **Checks OCP version against known bug matrix** — flags unpatched EgressIP bugs with upgrade recommendations
- Inventories nodes, checks ENI capacity (AWS), egress-assignable labels
- Validates node reachability probes (TCP port 9), firewall rules
- Checks for IP conflicts, namespace label matching, EgressFirewall conflicts
- Inspects OVN database for stale SNAT entries from previous configurations
- Generates before/after Mermaid network topology diagrams
- Produces a pass/fail readiness report with ready-to-apply `oc` commands

**Steps:** 0 (RBAC) → 1 (Environment) → 1b (Version Bug Assessment) → 2 (Nodes) → 3 (Network Topology) → 4 (Reachability Probes) → 5 (Platform Checks) → 6 (IP Validation) → 7 (Diagrams) → 8 (Report) → 9 (Checkpoint)

### Runbook 2: Diagnostic Troubleshooting (`runbooks/02-diagnostic.md`)

**Use when:** EgressIP is enabled but external egress is broken.

**Symptom:** Pods lose external egress when EgressIP is enabled. Internal pod-to-pod traffic still works.

**What it does:**
- Quick Triage (< 2 min): checks 3 most common causes first
- Full OVN inspection: logical router policies, NAT entries, OVS flow table
- **The smoking gun:** OVS priority 103 drop rule without priority 105 SNAT = silent traffic drop
- Stale SNAT / conntrack validation with cross-node duplicate detection
- EgressFirewall conflict detection
- Platform checks (AWS ENI, bare metal ARP/GARP)
- Version-specific bug correlation
- Connectivity comparison testing
- Root cause identification with exact remediation commands

**Steps:** 0 (RBAC) → 1 (Environment) → 2 (Quick Triage) → 3 (EgressIP CR) → 4 (Node Validation) → 5 (Controller Logs) → 6 (OVN Internals + Stale SNAT) → 7 (EgressFirewall) → 8 (Platform Checks) → 9 (Connectivity) → 10 (Diagnosis) → 11 (Checkpoint)

## Knowledge Base

Pre-fetched documentation for offline/air-gapped use:

| Directory | Contents | Files |
|-----------|----------|-------|
| `official-docs/` | Red Hat product docs for OCP 4.16–4.20, ROSA, OKD, API reference | 7 files |
| `troubleshooting/` | Red Hat KB articles (7005481, 6247851, 7058538) + **comprehensive bug matrix with 20+ known bugs mapped to fix versions** | 4 files |
| `upstream/` | OVN-Kubernetes EgressIP design doc, DeepWiki source walkthrough | 2 files |
| `community/` | Rcarrata end-to-end blogs (OVN-K and SDN) | 2 files |

### Key Knowledge Base File: `egressip-known-bugs.md`

The bug matrix maps every known EgressIP bug to:
- Affected OCP versions
- Fix version (which z-stream)
- Whether a specific customer version (e.g., 4.20.5) is affected
- Diagnostic commands to detect each bug
- Remediation steps

## Collected Data

All diagnostic outputs are saved to `collected-data/` during runbook execution:
- YAML files for structured data (cluster info, node inventory, OVN internals)
- TXT files for raw logs (ovnkube-controller logs)
- MD files for human-readable reports and diagrams

**Security:** This directory is gitignored. All files include a sensitivity header. No authentication tokens, passwords, or kubeconfig contents are ever saved.

## Supported Platforms

| Platform | Runbook 1 | Runbook 2 |
|----------|-----------|-----------|
| AWS | Full support | Full support |
| Bare metal | Full support (via `oc debug node/`) | Full support + GARP bug detection |
| vSphere | Basic support (similar to bare metal) | Basic support |

## OCP Version Support

Tested on OCP 4.20.21. Compatible with OCP 4.12+ (OVN-Kubernetes required).

The bug matrix covers versions 4.10 through 4.20.21 with specific z-stream fix mappings.

## Validated

Both runbooks were tested against a live OCP 4.20.21 cluster on AWS with:
- External EC2 test node for source IP verification
- Two break/fix scenarios (label removal, EgressFirewall deny)
- OVN internals inspection verified against actual cluster state
- Container names, bridge names, and command syntax corrected from testing

See `docs/test-report-2026-05-12.md` for full test results.
