# OCP 4.20 EgressIP Diagnostic Runbooks — Final Design Spec

## Overview

Two Claude-driven diagnostic runbooks for OpenShift Container Platform 4.20 EgressIP (OVN-Kubernetes), backed by a local knowledge base of 15+ fetched documents and a comprehensive bug matrix of 20+ known issues.

- **Runbook 1: Pre-requisite Check + EgressIP Setup** — Validate cluster readiness, assess version-specific risks, set up external test infrastructure, interactively guide EgressIP enablement, and validate the result.
- **Runbook 2: Diagnostic Troubleshooting** — Diagnose why EgressIP causes external egress failure. Quick triage fast path (< 2 min), deep OVN inspection, stale SNAT/conntrack analysis, version-specific bug correlation, root cause identification with exact remediation commands.

Both runbooks are designed for Claude to drive interactively on a live (potentially air-gapped) customer cluster. All network topology is discovered dynamically — no hardcoded IPs. The local knowledge base provides offline reference.

**Target CNI:** OVN-Kubernetes (default since OCP 4.12+)
**Target platforms:** AWS and bare metal (branching where they diverge)
**Core symptom (Runbook 2):** Pods lose external egress when EgressIP is enabled; internal pod-to-pod and pod-to-service traffic is unaffected.

---

## Project Structure

```
OCP_4.20_egressIP_check/
├── CLAUDE.md                    # Instructions for Claude — safety rules, how to use runbooks
├── README.md                    # Project overview, folder structure, step-by-step descriptions
├── knowledge-base/
│   ├── official-docs/           # Red Hat product docs (OCP 4.16–4.20, ROSA, OKD, API ref) — 7 files
│   ├── troubleshooting/         # KB articles (3) + comprehensive bug matrix (1) — 4 files
│   ├── upstream/                # OVN-K design doc (GitHub) + DeepWiki walkthrough — 2 files
│   └── community/               # Rcarrata OVN-K + SDN blogs — 2 files
├── runbooks/
│   ├── 01-pre-requisite-check.md   # 1,510 lines — pre-req + setup + validation
│   └── 02-diagnostic.md            # 1,699 lines — diagnostic + remediation
├── diagrams/                    # Generated Mermaid network topology diagrams
├── collected-data/              # Cluster diagnostic outputs (gitignored, never committed)
└── docs/
    ├── superpowers/specs/       # This spec and other design docs
    ├── superpowers/plans/       # Implementation plans
    └── test-report-2026-05-12.md  # Validation test results
```

---

## Safety & Data Handling

### Hard constraints

1. **Never persist authentication data.** `oc login` writes to `~/.kube/config` — that's unavoidable. Never copy kubeconfig contents, bearer tokens, OAuth tokens, or `Authorization:` headers into any project file.
2. **Sanitize all saved outputs.** Strip tokens, secrets, service account tokens before writing to `collected-data/`.
3. **Customer sensitivity header.** All `collected-data/` files start with: `# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted`
4. **Read-only diagnostics.** Never execute OVN/OVS write commands during diagnostics.

### Modification safety (Runbook 1)

Every action that modifies the cluster or infrastructure is marked with:

> **⛔ CLUSTER MODIFICATION** or **⛔ INFRASTRUCTURE MODIFICATION**

Each warning includes:
- What changes (exact description of impact)
- Whether it's reversible (with undo command)
- Instruction to get explicit user approval before executing

**Rules:** Never bypass permission prompts. Never assume approval. Always state what you're doing before doing it. Respect "no" or "skip."

### Dynamic IP discovery

Both runbooks discover all values dynamically from the live cluster. No hardcoded IPs. Example IPs in documentation are clearly marked as illustrative with `<PLACEHOLDER>` format.

---

## Knowledge Base

### Sources (15 files)

| Category | Files | Key Content |
|----------|-------|-------------|
| Official docs (7) | OCP 4.20/4.19/4.18/4.16, ROSA, OKD, API reference | Prerequisites, procedures, YAML examples, platform notes |
| Troubleshooting (4) | KB 7005481, 6247851 (fetched), 7058538 + **bug matrix** | Validation commands, dual-assignment detection, failover timings, **20+ bugs mapped to fix versions** |
| Upstream (2) | OVN-K EgressIP design doc, DeepWiki walkthrough | Logical router policies (priority 100/102), SNAT, multi-NIC, UDN, conntrack zone 64000 |
| Community (2) | Rcarrata OVN-K + SDN blogs | `ovn-nbctl` debugging, end-to-end walkthroughs |

### Bug matrix (`egressip-known-bugs.md`)

Comprehensive version matrix with:
- 10 bugs NOT fixed in 4.20.5 (require 4.20.8+)
- 12 bugs fixed before 4.20.5
- Conntrack/SNAT database diagnostic commands adapted for OCP 4.20
- Upgrade recommendations by z-stream range
- KB article cross-references

---

## Runbook 1: Pre-requisite Check + EgressIP Setup

### Steps

| Step | Name | What It Does |
|------|------|-------------|
| 0 | RBAC Pre-check | Verifies permissions. Halts if insufficient. Provides required RBAC YAML. |
| 1 | Environment Detection | Logs in, detects OCP version, CNI (must be OVN-K), platform (AWS/bare metal), reachability timeout |
| 1b | Version Bug Assessment | Cross-references OCP z-stream against 20+ known bugs. Flags HIGH/MEDIUM/LOW/SAFE risk. Checks for stale SNAT on all GRs. |
| 2 | Node Inventory | Lists nodes, egress-assignable labels, ENI capacity (AWS), control plane guard |
| 3 | Network Topology | Captures CIDRs, existing EgressIP/EgressFirewall/UDN objects |
| 4 | Reachability Probes | Checks TCP port 9 probes, host firewall (bare metal), security groups (AWS) |
| 5 | Platform Checks | AWS: ENI subnet match, capacity, hand-off commands. Bare metal: NIC/route/arping |
| 6 | IP & Namespace Validation | Confirms EgressIP available, namespace labels match, no conflicts |
| 7 | Generate Diagrams | Mermaid diagrams: current state and projected EgressIP topology |
| 7b | External Test Node Setup | AWS EC2 (scripted), existing VM (Python server), or public service (with NAT warning) |
| 8 | Summary Report | Pass/fail checklist, blockers, warnings |
| 8b | Interactive EgressIP Setup | 4 questions → generates `oc` commands → applies with approval → validates OVN + connectivity |
| 9 | Checkpoint | Saves progress to `collected-data/checkpoint.yaml` |

### Key features

- **Version-specific bug assessment** — Tells the user which EgressIP bugs affect their exact z-stream and recommends upgrade before enabling
- **External test node guide** — Three options (AWS EC2, existing VM, public service) with full scripted setup for AWS
- **Interactive setup** — Asks 4 questions (namespace, IP, nodes, podSelector), shows available subnets, suggests IPs, generates and validates
- **Bold safety warnings** — Every mutating action marked with ⛔, reversibility info, requires explicit approval

---

## Runbook 2: Diagnostic Troubleshooting

### Steps

| Step | Name | What It Does |
|------|------|-------------|
| 0 | RBAC Pre-check | Includes pods/exec and pods/log in openshift-ovn-kubernetes |
| 1 | Environment Detection | Same as Runbook 1 |
| 2 | Quick Triage (< 2 min) | 3 checks: missing label, unassigned EgressIP, ENI capacity. Skips to fix if hit. |
| 3 | EgressIP CR Inspection | Validates selectors, detects dual-assignment bug (OCPBUGS-59531) |
| 4 | Node Validation | Checks assigned node: Ready, not cordoned, labeled, reachability |
| 5 | Controller Logs | Searches ovnkube-controller for reconciliation errors, allocation failures |
| 6-quick | `ovn-nbctl show` | Quick NAT overview adapted from community blog |
| 6a | Logical Router Policies | Priority 102 (east-west) and 100 (egress redirect) |
| 6b | NAT on Gateway Router | SNAT entry check — missing SNAT is #1 cause of failure |
| 6c | UDN Branch | Alternate router `GR_<network>_<node>`, priority 95 |
| 6d | Southbound Flows | NB→SB commit verification |
| 6e | OVS Flow Table | **The smoking gun**: priority 103 drop / 105 SNAT on `br-ex` |
| 6f | Stale SNAT / Conntrack | Cross-node SNAT duplicates, dead pod entries, conntrack zone 64000, version-bug correlation |
| 7 | EgressFirewall Check | Deny rules that silently block after SNAT |
| 8 | Platform Checks | AWS: ENI secondary IP. Bare metal: ARP, stale GARP bug (OCPBUGS-62273/65618) |
| 9 | Connectivity Testing | External test node with fallback chain. Comparison test table. |
| 10 | Diagnosis & Remediation | Decision tree, 11 root causes, exact `oc` fix commands, KB cross-references |
| 11 | Checkpoint | Saves root cause, confidence, remediation status |

### Key features

- **Quick triage fast path** — Resolves the 3 most common causes in under 2 minutes
- **OCP 4.20 pod architecture** — Documents that `ovnkube-master` doesn't exist (replaced by `ovnkube-control-plane` + `ovnkube-node`)
- **Correct container names** — `ovnkube-controller` for OVN commands, `ovn-controller` for OVS commands
- **Correct bridge name** — `br-ex` on AWS (not `breth0` from upstream docs)
- **Stale SNAT/conntrack diagnostics** — Cross-node duplicate detection, dead pod cleanup, conntrack flush, OVN reconciliation
- **Version-specific bug correlation** — Maps symptom + OCP version to specific OCPBUGS with fix versions
- **`ovn-nbctl show`** — Quick first-look command adapted from Rcarrata blog for OCP 4.20

---

## OCP 4.20 Technical Findings (Validated on Live Cluster)

Discovered and verified during testing on OCP 4.20.21 AWS:

| Finding | Detail |
|---------|--------|
| OVS external bridge | `br-ex` (not `breth0` from upstream docs) |
| OVS container | `ovn-controller` (not `ovnkube-node` — doesn't exist) |
| OVN container | `ovnkube-controller` (for `ovn-nbctl`, `ovn-sbctl`) |
| Pod types | `ovnkube-node` (DaemonSet) + `ovnkube-control-plane` (Deployment). No `ovnkube-master`. |
| OVS SNAT flow | `priority=105,pkt_mark=0x3f0` on `br-ex` with `ct(commit,zone=64000,nat(src=<IP>))` |
| OVS local allow | `priority=104` for local pod subnet |
| OVS drop rule | `priority=103` drops unmatched pod egress traffic (the "smoking gun") |
| Conntrack zone | Zone 64000 for EgressIP SNAT connections |
| LR policy priorities | 102 (east-west exemption), 100 (egress redirect), 1004 (pod→node-IP reroute) |
| ENI capacity | Instance-type dependent; available via `cloud.network.openshift.io/egress-ipconfig` annotation |
| Label removal behavior | Traffic falls back to default SNAT (node IP) — does NOT stop |
| EgressFirewall + EgressIP | Firewall ACLs fire AFTER SNAT — deny rules block silently |

---

## Tested Scenarios

Validated on OCP 4.20.21 AWS (us-east-2) with external EC2 test node:

| Test | Method | Result |
|------|--------|--------|
| Single EgressIP on one node | Standard setup | PASS |
| Multiple EgressIPs on different nodes | 3 NS × 2 workers | PASS |
| Multiple EgressIPs on same node | 2 EgressIPs on worker-1 | PASS |
| Namespace isolation | Break one NS, others unaffected | PASS |
| Label removal → Quick Triage | Runbook 2 Step 2 Check A | PASS — detected in < 2 min |
| EgressFirewall deny → full diagnostic | Runbook 2 Steps 2-7 | PASS — root cause at Step 7 |
| OVN SNAT verification | `ovn-nbctl show` + `lr-nat-list` | PASS |
| OVS flow inspection | `ovs-ofctl dump-flows br-ex` | PASS |
| Cross-node rerouting | Pod on worker-1, egress via worker-2 | PASS |
| Recovery after fix | Re-label / remove firewall | PASS — < 5 sec recovery |
