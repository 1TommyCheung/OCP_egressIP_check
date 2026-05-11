# OCP 4.20 EgressIP Diagnostic Runbooks — Design Spec

## Overview

Two Claude-driven diagnostic runbooks for OpenShift Container Platform 4.20 EgressIP (OVN-Kubernetes), backed by a local knowledge base fetched from official and community documentation.

- **Runbook 1: Pre-requisite Check** — Validate a cluster is ready for EgressIP before enabling it. Capture cluster state, generate network topology diagrams.
- **Runbook 2: Diagnostic Troubleshooting** — Diagnose why EgressIP causes external egress failure. Identify root cause and recommend remediation.

Both runbooks are designed for Claude to drive interactively on a live (potentially air-gapped) customer cluster. The local knowledge base provides offline reference so Claude does not need internet access during diagnostics.

**Target CNI:** OVN-Kubernetes (default since OCP 4.12+)
**Target platforms:** AWS and bare metal (branching where they diverge)
**Core symptom (Runbook 2):** Pods lose external egress when EgressIP is enabled; internal pod-to-pod and pod-to-service traffic is unaffected.

---

## Project Structure

```
OCP_4.20_egressIP_check/
├── knowledge-base/
│   ├── official-docs/          # Red Hat product docs (OCP 4.20, 4.19, 4.18, ROSA, OKD)
│   ├── troubleshooting/        # Red Hat KB articles (7005481, 6247851, 7058538)
│   ├── upstream/               # OVN-K design docs (GitHub), DeepWiki walkthrough
│   └── community/              # Rcarrata blogs, hands-on guides
├── runbooks/
│   ├── 01-pre-requisite-check.md
│   └── 02-diagnostic.md
├── diagrams/                   # Generated Mermaid network topology diagrams (.md files)
├── collected-data/             # Cluster state, command outputs, diagnostic logs (sanitized)
│   └── checkpoint.yaml         # Resume state if session is interrupted
├── CLAUDE.md                   # Instructions for Claude on how to use this project
└── docs/superpowers/specs/     # This spec and future design docs
```

---

## Security & Data Handling

### Hard constraints

1. **Never persist authentication data to `collected-data/`.** `oc login` writes a token to `~/.kube/config` — that is unavoidable. The constraint is: never copy, echo, or reference kubeconfig contents, bearer tokens, OAuth tokens, or `Authorization:` headers into any file in this project.
2. **Sanitize all saved outputs.** Before writing any command output to `collected-data/`, strip:
   - Bearer tokens, OAuth tokens, session cookies
   - `Authorization:` headers
   - Passwords, secrets, service account tokens
3. **Customer sensitivity beyond auth.** Node hostnames, internal IPs, namespace names, and pod CIDRs may be sensitive in regulated environments. All files in `collected-data/` include a header: `# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted`.
4. **Read-only diagnostics only.** Claude must never execute OVN/OVS write commands (`ovn-nbctl set`, `ovs-vsctl del-flows`, etc.) during diagnostics. All commands are strictly read-only inspection.

---

## CLAUDE.md Behavior

The `CLAUDE.md` at project root instructs Claude to:

1. When helping with EgressIP, read the relevant runbook first.
2. Read knowledge base files for context before running diagnostic commands.
3. Never persist auth tokens or credentials to any project file.
4. Never execute OVN/OVS write operations during diagnostics.
5. Write all command outputs to `collected-data/` with the sensitivity header.
6. Write checkpoint state after each completed step to `collected-data/checkpoint.yaml`.

---

## Knowledge Base

### Sources to fetch and store

| Category | Source | File |
|----------|--------|------|
| Official docs | OCP 4.20 EgressIP config guide | `official-docs/ocp-4.20-egressip.md` |
| Official docs | OCP 4.19 EgressIP config guide | `official-docs/ocp-4.19-egressip.md` |
| Official docs | OCP 4.18 EgressIP config guide | `official-docs/ocp-4.18-egressip.md` |
| Official docs | OCP 4.16 full networking guide | `official-docs/ocp-4.16-networking.md` |
| Official docs | ROSA EgressIP guide | `official-docs/rosa-egressip.md` |
| Official docs | OKD 4.16 EgressIP guide | `official-docs/okd-4.16-egressip.md` |
| Official docs | EgressIP CRD API reference | `official-docs/egressip-api-reference.md` |
| Troubleshooting | KB 7005481 — Validate EgressIP working | `troubleshooting/kb-7005481-validate-egressip.md` |
| Troubleshooting | KB 6247851 — EgressIP connectivity issues | `troubleshooting/kb-6247851-connectivity-issues.md` |
| Troubleshooting | KB 7058538 — EgressIP failover timings | `troubleshooting/kb-7058538-failover-timings.md` |
| Upstream | OVN-K EgressIP design doc (GitHub) | `upstream/ovn-k-egressip-design.md` |
| Upstream | DeepWiki EgressIP walkthrough | `upstream/deepwiki-egressip.md` |
| Community | Rcarrata — EgressIP with OVN-K | `community/rcarrata-egressip-ovn.md` |
| Community | Rcarrata — EgressIP with SDN (for comparison) | `community/rcarrata-egressip-sdn.md` |

Each file includes a header with source URL, fetch date, and OCP version applicability.

---

## Runbook 1: Pre-requisite Check

### Purpose

Before EgressIP is enabled, validate the cluster is ready and document the current state. Generate before/after network topology diagrams so the user can visualize the change.

### Prerequisites

- `oc` CLI available in Claude's environment
- User provides cluster API URL and credentials (interactive `oc login`)
- Cluster-admin or equivalent RBAC (checked at step 1)

### Steps

#### Step 0: RBAC Pre-check

Run `oc auth can-i` checks before proceeding:
```
oc auth can-i get nodes --all-namespaces
oc auth can-i get egressips --all-namespaces
oc auth can-i get network.config.openshift.io cluster
oc auth can-i get network.operator.openshift.io cluster
oc auth can-i create pods/exec -n openshift-ovn-kubernetes
```
If any fail, halt immediately and output the exact `ClusterRole`/`ClusterRoleBinding` YAML the customer needs to grant.

**STOP condition:** If RBAC is insufficient, do not proceed. Report what's missing.

#### Step 1: Cluster Login & Environment Detection

- `oc login <url>` (interactive — credentials never saved to project files)
- Detect and save to `collected-data/cluster-info.yaml`:
  - `oc get clusterversion` — OCP version
  - `oc get network.config.openshift.io cluster -o yaml` — CNI plugin, pod/service CIDRs
  - `oc get network.operator.openshift.io cluster -o yaml` — network operator config, including `egressIPConfig.reachabilityTotalTimeoutSeconds`
  - `oc get infrastructure cluster -o jsonpath='{.status.platformStatus.type}'` — platform (AWS/BareMetal/VSphere/None)

**STOP condition:** If CNI is not OVN-Kubernetes, halt — this runbook is OVN-K only.

**Flag:** If `reachabilityTotalTimeoutSeconds` is 0, warn that health checks are disabled and EgressIP failover will not work.

#### Step 2: Node Inventory

- `oc get nodes -o wide` — all nodes with roles, IPs, status
- `oc get nodes -l k8s.ovn.org/egress-assignable` — which nodes are already labeled
- For each worker node:
  - `oc get node <node> -o jsonpath='{.metadata.annotations.k8s\.ovn\.org/node-subnets}'` — node subnet
  - (AWS only) `oc get node <node> -o jsonpath='{.metadata.annotations.cloud\.network\.openshift\.io/egress-ipconfig}'` — ENI ID, interface address, IPv4 capacity

**AWS guard:** If any control plane node has the `egress-assignable` label, flag as UNSUPPORTED and recommend removing it.

**AWS capacity check:** Parse the `egress-ipconfig` annotation's `capacity.ipv4` field. Cross-reference with currently assigned EgressIPs on that node. If capacity is exhausted, flag.

Save to `collected-data/node-inventory.yaml`.

#### Step 3: Network Topology Capture

- `oc get network.config.openshift.io cluster -o yaml` — pod CIDRs, service CIDRs, network type
- `oc get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.metadata.annotations.k8s\.ovn\.org/node-subnets}{"\n"}{end}'` — per-node subnets (NOT `oc get hostsubnet` which is SDN-only)
- `oc get egressip -A -o yaml` — any existing EgressIP objects (check for conflicts)
- `oc get egressfirewall -A -o yaml` — existing EgressFirewall objects (check for deny rules that would block traffic after SNAT)
- `oc get userdefinednetwork -A 2>/dev/null` — check for UDN objects (changes EgressIP router naming and policy priorities on OCP 4.20)

Save to `collected-data/network-topology.yaml`.

#### Step 4: Node Reachability Probe Check

OVN-Kubernetes probes `egress-assignable` nodes via TCP port 9 (DISCARD protocol), expecting ICMP unreachable in response. If a firewall silently drops this probe, the node is marked unreachable and EgressIP is never assigned.

- Check `reachabilityTotalTimeoutSeconds` value (captured in Step 1)
- (Bare metal) Check host firewall on egress-assignable nodes:
  ```
  oc debug node/<node> -- chroot /host firewall-cmd --list-all
  oc debug node/<node> -- chroot /host iptables -L -n | grep -i "port 9\|icmp"
  ```
  Verify TCP port 9 and ICMP unreachable are not blocked on the `ovn-k8s-mp0` interface.
- (AWS) Verify the node's security group allows ICMP unreachable responses back to the management network.

Save findings to `collected-data/reachability-check.yaml`.

#### Step 5: Platform-Specific Checks

**AWS path:**
- Parse `egress-ipconfig` annotation from Step 2 for ENI ID, subnet CIDR, capacity
- Verify the planned EgressIP falls within the node's subnet CIDR (from the annotation)
- Check if the subnet has available IPs: `oc get machines -n openshift-machine-api -o yaml` for subnet metadata
- **Hand-off commands:** Generate pre-formatted `aws` CLI commands for the customer to run (since `aws` CLI is not available in Claude's context):
  ```
  aws ec2 describe-network-interfaces --network-interface-ids <eni-id>
  aws ec2 describe-security-groups --group-ids <sg-id>
  aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=<subnet-id>
  ```
  Ask customer to paste results back.

**Bare metal path:**
- `oc debug node/<node> -- chroot /host ip addr show` — NIC configuration
- `oc debug node/<node> -- chroot /host ip route show` — routing table
- `oc debug node/<node> -- chroot /host arping -c 1 <planned-egressip>` — check IP is not already in use on L2 segment
- Verify planned EgressIP is on the same L2 segment as the node's primary interface

Note: `oc debug node/` requires `system:node-debugger` role. If unavailable, document as manual hand-off.

Save to `collected-data/platform-checks.yaml`.

#### Step 6: IP Address & Namespace Validation

- Confirm planned EgressIP is not already in use (`arping` or annotation check)
- Confirm no existing `EgressIP` object uses the same IP: `oc get egressip -A -o json | jq '.items[].spec.egressIPs[]'`
- Validate target namespace has labels matching the planned `namespaceSelector`: `oc get namespace <ns> --show-labels`
- If podSelector is planned, validate target pods exist and match

Save to `collected-data/ip-validation.yaml`.

#### Step 7: Generate Diagrams

Generate two Mermaid diagrams as `.md` files in `diagrams/`:

1. **`diagrams/current-state.md`** — Current network topology:
   - Worker nodes with IPs and subnets
   - Pod CIDRs per node
   - Default egress path: Pod → OVN logical switch → OVN gateway router → SNAT to node IP → external
   - Any existing EgressFirewall rules

2. **`diagrams/egressip-enabled.md`** — Projected EgressIP state:
   - Same topology with EgressIP assignment shown
   - Modified egress path: Pod → OVN logical switch → reroute policy (priority 100) → designated egress node → SNAT to EgressIP → external
   - East-west exemption (priority 102) shown for internal traffic
   - AWS: secondary IP on ENI indicated
   - Bare metal: GARP/ARP path indicated

Diagrams are Mermaid code blocks in Markdown. Rendering note included: "Open in VS Code with Mermaid extension, or paste into mermaid.live to render."

#### Step 8: Summary Report

Generate `collected-data/pre-requisite-report.md`:
- Pass/fail checklist for every check
- Warnings and recommendations
- Blockers that must be resolved before enabling EgressIP
- The exact `oc` commands to apply labels and create the `EgressIP` CR (ready to copy-paste)

#### Step 9: Checkpoint

Write `collected-data/checkpoint.yaml`:
```yaml
runbook: 01-pre-requisite-check
completed_steps: [0, 1, 2, 3, 4, 5, 6, 7, 8]
status: complete
timestamp: <ISO 8601>
cluster_url: <api url>
platform: <AWS|BareMetal>
findings_summary: <one-line>
```

---

## Runbook 2: Diagnostic Troubleshooting

### Purpose

When EgressIP is enabled but external egress is broken, diagnose the root cause and recommend remediation.

### Prerequisites

Same as Runbook 1 (oc CLI, cluster-admin, interactive login).

### Steps

#### Step 0: RBAC Pre-check

Same as Runbook 1 Step 0, plus:
```
oc auth can-i get pods -n openshift-ovn-kubernetes
oc auth can-i get pods/log -n openshift-ovn-kubernetes
oc auth can-i create pods/exec -n openshift-ovn-kubernetes
```

**STOP condition:** If insufficient permissions, output required RBAC YAML.

#### Step 1: Cluster Login & Environment Detection

Same as Runbook 1 Step 1. Save to `collected-data/cluster-info.yaml`.

#### Step 2: Quick Triage (Fast Path)

Check the 3 most common failure causes first. If any hit, skip to Step 10 (Remediation).

**Check A — Missing node label:**
```
oc get nodes -l k8s.ovn.org/egress-assignable
```
If zero nodes are labeled, the EgressIP has nowhere to be assigned. → Immediate root cause.

**Check B — EgressIP unassigned or assigned to NotReady/cordoned node:**
```
oc get egressip -o json | jq '.items[] | {name: .metadata.name, ips: .spec.egressIPs, assignments: .status.items}'
```
If `status.items` is empty or the assigned node is NotReady/cordoned (`oc get node <node>` shows `SchedulingDisabled` or `NotReady`), → Immediate root cause.

**Check C — (AWS) Secondary IP not on ENI:**
```
oc get node <assigned-node> -o jsonpath='{.metadata.annotations.cloud\.network\.openshift\.io/egress-ipconfig}'
```
Parse capacity. If assigned EgressIP count exceeds capacity → Immediate root cause. Generate hand-off `aws ec2 describe-network-interfaces` command for customer to confirm.

**If any check hits:** Skip to Step 10 with the finding. Expected time: under 2 minutes.
**If no check hits:** Continue to full inspection.

#### Step 3: EgressIP CR Inspection

- `oc get egressip -A -o yaml` — full CR state
- Check:
  - `spec.egressIPs` — are the IPs valid and in the correct subnet?
  - `spec.namespaceSelector` — does it match the target namespace? (`oc get namespace <ns> --show-labels`)
  - `spec.podSelector` (if set) — does it match target pods? (`oc get pods -n <ns> --show-labels`)
  - `status.items` — node assignments and their state

**Dual-assignment detection:**
```
oc get egressip -A -o json | jq '[.items[].status.items[] | {egressIP, node}] | group_by(.egressIP) | map(select(length > 1))'
```
If any EgressIP appears on two nodes simultaneously → Known bug (OCPBUGS-59531 startup syncer race). Immediate root cause.

Save to `collected-data/egressip-cr.yaml`.

#### Step 4: Node Assignment & Reachability Validation

- `oc get node <assigned-node> -o yaml` — full node state
- Verify node has `k8s.ovn.org/egress-assignable` label
- Verify node is Ready and not cordoned
- Check `reachabilityTotalTimeoutSeconds` (from cluster-info)
- If value is 0, warn: health probes are disabled, failover will not work

Save to `collected-data/node-assignment.yaml`.

#### Step 5: OVN-Kubernetes Controller Logs

This is the highest-signal step for "assigned but not working." Check before inspecting OVN internals.

```
oc logs -n openshift-ovn-kubernetes -l app=ovnkube-node -c ovnkube-controller --since=1h | grep -iE "egressip|error|reconcil|fail"
```

Look for:
- Reconciliation errors (controller sees the CR but fails to write NB database entries)
- IP allocation failures
- Node reachability failures
- Any error mentioning the specific EgressIP address

Save to `collected-data/ovnkube-controller-logs.txt`.

#### Step 6: OVN Internals Inspection

Exec into the ovnkube-node pod on the **assigned egress node**. Target container: `ovnkube-controller` for `ovn-nbctl`/`ovn-sbctl`.

**Identify the correct pod:**
```
oc get pods -n openshift-ovn-kubernetes -l app=ovnkube-node -o wide | grep <assigned-node>
```

**Note on RAFT:** On OCP 4.20, `ovn-nbctl` may require `--no-leader-only` or execution from the RAFT leader pod. If commands return empty, try with the flag.

**Logical router policies:**
```
oc exec -n openshift-ovn-kubernetes <pod> -c ovnkube-controller -- ovn-nbctl --no-leader-only lr-policy-list ovn_cluster_router
```
Verify:
- Priority **102** reroute policy exists (east-west exemption) — prevents internal traffic from being redirected to egress node. If missing, internal traffic breaks too.
- Priority **100** reroute policy exists for the matched pod CIDR, pointing to the assigned egress node's transit switch IP.

**NAT entries on gateway router:**
```
oc exec -n openshift-ovn-kubernetes <pod> -c ovnkube-controller -- ovn-nbctl --no-leader-only lr-nat-list GR_<assigned-node>
```
Verify a `snat` entry exists with `logical_ip=<pod-cidr>` and `external_ip=<egressIP>`. A missing or mismatched NAT entry is the most common cause of egress failure at the OVN layer.

**UDN branch:** If the affected namespace uses a user-defined network (check: `oc get userdefinednetwork -A`), the NAT and policies live on `GR_<networkname>_<nodename>` instead of `GR_<nodename>`, and the policy priority is **95** instead of 100. Adjust commands accordingly.

**Southbound flow verification (targeted):**
```
oc exec -n openshift-ovn-kubernetes <pod> -c ovnkube-controller -- ovn-sbctl --no-leader-only lflow-list | grep -i "<egressIP>\|egress"
```
Note: `lflow-list` without filtering is extremely verbose. Always pipe through grep with the specific EgressIP address or "egress" keyword.

**OVS flow table on the egress node:**

> **Bridge name:** On OCP 4.20 AWS the external bridge is `br-ex` (not `breth0` from upstream docs). On bare metal it may be `breth0`. Discover with `ovs-vsctl list-br`.
> **Container name:** OVS commands use the `ovn-controller` container (not `ovnkube-node` which does not exist on OCP 4.20).

```
oc exec -n openshift-ovn-kubernetes <pod> -c ovn-controller -- ovs-ofctl dump-flows br-ex | grep -E "priority=(103|104|105)"
```
- **Priority 105:** Mark/SNAT rule (`pkt_mark=0x3f0`) — applies the EgressIP SNAT
- **Priority 104:** Allow rule for local pod subnet — lets local-node pod traffic exit without SNAT
- **Priority 103:** Drop rule — if the SNAT is absent but the drop rule exists, egress traffic is silently dropped. **This is the exact mechanism that produces the described symptom.**

Save to `collected-data/ovn-internals.yaml`.

#### Step 7: EgressFirewall Conflict Check

```
oc get egressfirewall -n <affected-namespace> -o yaml
```
EgressFirewall ACLs fire **after** EgressIP SNAT in the OVN logical switch egress pipeline. A `deny` rule matching the external destination will silently drop traffic even though EgressIP SNAT was applied correctly.

Cross-reference any deny rules against the external endpoint the customer is trying to reach.

Save to `collected-data/egressfirewall.yaml`.

#### Step 8: Platform-Specific Checks

**AWS path:**
- Parse `egress-ipconfig` annotation for ENI details and capacity
- Generate hand-off commands for customer:
  ```
  aws ec2 describe-network-interfaces --network-interface-ids <eni-id>
  aws ec2 describe-security-groups --group-ids <sg-id>
  aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=<subnet-id>
  ```
- Ask customer to paste results; verify EgressIP appears as secondary private IP on the ENI

**Bare metal path:**
- Check ARP table on assigned node: `oc debug node/<node> -- chroot /host ip neigh show | grep <egressIP>`
- Check upstream gateway ARP: ask customer to verify the EgressIP's MAC binding on upstream router/switch
- **Stale GARP bug (OCPBUGS-62273 / OCPBUGS-65618):** After node reboot, ovnkube-controller may sync before the gateway object is populated, leaving no GARP sent. The EgressIP shows assigned in the CR, OVN NAT entries exist, but upstream has no ARP entry. Remediation: restart ovnkube-node pod on the assigned node to force GARP re-send.

Save to `collected-data/platform-checks.yaml`.

#### Step 9: Connectivity Testing

Test from an affected pod. Fallback chain for tools:
1. `curl -v --max-time 5 http://ifconfig.me` (if available)
2. `wget -qO- --timeout=5 http://ifconfig.me` (if curl absent)
3. `cat < /dev/tcp/ifconfig.me/80` (bash built-in, zero dependencies)
4. `oc debug node/<egress-node> -- chroot /host curl http://ifconfig.me` (uses node tooling)

**Air-gapped fallback:** If external endpoints are unreachable by design, test against a known reachable external endpoint the customer specifies (e.g., their corporate proxy, a bastion host, or an on-prem service outside the cluster). Ask the customer for a target IP/port.

**Comparison test:**
- Run from a pod matched by the EgressIP selector → should show the EgressIP as source
- Run from a pod NOT matched → should show the node IP as source
- If both fail → problem is not EgressIP-specific (broader networking issue)
- If only the EgressIP pod fails → confirms EgressIP is the cause

**DNS test:**
```
oc exec -n <ns> <pod> -- nslookup ifconfig.me
```

Save to `collected-data/connectivity-test.yaml`.

#### Step 10: Diagnosis & Remediation

Based on all findings, Claude:

1. **Summarizes findings** — what was checked, what was normal, what was abnormal
2. **Identifies root cause** — with confidence level (high/medium/low)
3. **Recommends specific fix** — with the exact `oc` commands to execute
4. **Cross-references knowledge base** — links to relevant KB articles or upstream docs for the identified issue

Common root cause → remediation mapping:

| Root Cause | Remediation |
|------------|-------------|
| No nodes labeled `egress-assignable` | `oc label node <node> k8s.ovn.org/egress-assignable=""` |
| Node NotReady or cordoned | Investigate node health; uncordon if appropriate |
| ENI capacity exhausted (AWS) | Use a larger instance type or distribute EgressIPs across more nodes |
| Missing SNAT on gateway router | Check ovnkube-controller logs; restart ovnkube-node pod on assigned node |
| Priority 103 drop without SNAT | Same as above — OVN NAT not programmed |
| Dual-assignment bug | Delete and recreate the EgressIP CR; check for OCPBUGS-59531 fix |
| Stale GARP after reboot | Restart ovnkube-node pod on assigned node to force GARP |
| EgressFirewall deny rule | Modify EgressFirewall to allow the target destination |
| Security group blocks outbound (AWS) | Customer modifies security group rules |
| `reachabilityTotalTimeoutSeconds` is 0 | Set to default (1) or appropriate value |
| UDN router mismatch | Use correct `GR_<network>_<node>` router in inspection |

Save full diagnosis to `collected-data/diagnosis.yaml` (structured) and `collected-data/diagnosis-summary.md` (human-readable).

#### Step 11: Checkpoint

Write `collected-data/checkpoint.yaml`:
```yaml
runbook: 02-diagnostic
completed_steps: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
status: complete
timestamp: <ISO 8601>
cluster_url: <api url>
platform: <AWS|BareMetal>
root_cause: <identified cause>
confidence: <high|medium|low>
remediation_applied: <true|false>
```

---

## Error Handling

### Session interruption / token expiry

If Claude loses cluster access mid-diagnostic:
1. The checkpoint file records which steps completed and key findings
2. On resume, Claude reads `checkpoint.yaml` and skips completed steps
3. Re-authentication via `oc login` (interactive)

### Insufficient permissions at any step

- Log which command failed and what permission is needed
- Continue with remaining steps that don't require the missing permission
- Include the permission gap in the final report

### `oc debug node/` unavailable

If `system:node-debugger` role is not granted:
- Skip node-level checks (firewall, ARP, host networking)
- Document as manual hand-off with pre-formatted commands
- Note the gap in the final report

---

## Output Format

| File | Format | Purpose |
|------|--------|---------|
| `cluster-info.yaml` | YAML | Machine-parseable cluster metadata |
| `node-inventory.yaml` | YAML | Node details, labels, annotations |
| `network-topology.yaml` | YAML | CIDRs, network config, existing EgressIP/Firewall objects |
| `ovn-internals.yaml` | YAML | OVN policies, NAT entries, OVS flows |
| `diagnosis.yaml` | YAML | Structured findings for potential automation |
| `diagnosis-summary.md` | Markdown | Human-readable summary with recommendations |
| `pre-requisite-report.md` | Markdown | Pass/fail checklist (Runbook 1 only) |
| `checkpoint.yaml` | YAML | Resume state |
| `diagrams/*.md` | Mermaid in Markdown | Network topology diagrams |
| `*-logs.txt` | Plain text | Raw log excerpts |

All files include the sensitivity header:
```
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
```

---

## Known OCP 4.20 Considerations

1. **`reachabilityTotalTimeoutSeconds`** (OCP 4.12+) — configurable health probe timeout. Value of 0 disables probes entirely.
2. **User-Defined Networks (UDN)** — EgressIP supported on primary UDN in OCP 4.20. Different OVN router naming (`GR_<network>_<node>`) and policy priority (95 vs 100).
3. **Stale GARP bug** — OCPBUGS-62273 (fixed in OCPBUGS-65618 backport). After node reboot, GARP may not be sent for EgressIP.
4. **Dual-assignment race** — OCPBUGS-59531. During upgrade, startup syncer can assign the same EgressIP to two nodes.
5. **Control plane EgressIP on AWS** — Unsupported. Must be detected and flagged.
