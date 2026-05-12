# Runbook 02: EgressIP Diagnostic Troubleshooting

> ## DISCLAIMER
>
> THIS RUNBOOK IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS, CONTRIBUTORS, OR RED HAT, INC. BE LIABLE FOR ANY CLAIM, DAMAGES, OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT, OR OTHERWISE, ARISING FROM, OUT OF, OR IN CONNECTION WITH THIS RUNBOOK OR THE USE OR OTHER DEALINGS IN THIS RUNBOOK.
>
> This document is an **unofficial community reference** and is **not endorsed, supported, or maintained by Red Hat, Inc.** It is not a substitute for official Red Hat documentation, support channels, or professional services engagements. The information, commands, and recommendations contained herein are based on publicly available documentation, upstream open-source project sources, and field observations at a specific point in time. They may be inaccurate, incomplete, or outdated.
>
> **Use at your own risk.** Before executing any command on a production cluster, the user is solely responsible for:
> - Understanding what each command does and its potential impact
> - Validating commands against the official Red Hat documentation for their specific OCP version
> - Ensuring appropriate change management approvals are in place
> - Having a tested rollback plan
> - Taking backups of critical configurations
>
> The authors and contributors expressly disclaim all liability for any damage, data loss, service disruption, or other harm resulting from the use of this runbook. By using this runbook, you acknowledge and accept these terms.

**Scope:** Diagnose why EgressIP causes external egress failure on OCP 4.20 (OVN-Kubernetes). Identify root cause and recommend remediation.
**Symptom:** Pods lose external egress when EgressIP is enabled. Internal pod-to-pod and pod-to-service traffic is unaffected.
**Target platforms:** AWS, bare metal
**CNI:** OVN-Kubernetes only
**Execution model:** Claude drives interactively on a live customer cluster.

---

## Collected-Data File Convention

**Naming:** All output files MUST be prefixed with the date and a short cluster identifier:
`<YYYY-MM-DD>-<cluster-id>-<filename>.<ext>`

Example: `2026-05-12-ocp-prod-diagnosis-summary.html`

Determine the cluster ID at the start of the session — ask the user for a short name, or derive from the API hostname. Use this prefix consistently for ALL files in `collected-data/` and `diagrams/` throughout the session.

> In the steps below, filenames are shown without the prefix for readability. Always prepend `<DATE>-<CLUSTER>-` when writing the actual files.

**Sensitivity:** Every file written under `collected-data/` MUST begin with:

```
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
```

---

## IMPORTANT: Do Not Assume Network Topology

> **Every cluster is different.** Node IPs, pod CIDRs, service CIDRs, subnets, ENI configurations, and EgressIP addresses vary between deployments. This runbook discovers all values dynamically from the live cluster in Step 1. **Never hardcode or assume IP addresses.**
>
> Any IP addresses shown in examples (e.g., `10.128.0.0/14`, `192.168.1.100`) are illustrative only. Always use the actual values discovered from the cluster.
>
> **External test node:** Step 9 (Connectivity Testing) requires an endpoint outside the OCP cluster to verify the source IP. See Runbook 1 Step 7b for setup instructions. If no external node is available, ask the user to provide a reachable external IP/port, or use `ifconfig.me` (with the NAT gateway limitation on AWS).

---

## Step 0: RBAC Pre-check

### Purpose

Confirm the logged-in identity has sufficient permissions to execute every command in this runbook. This runbook requires deeper access than Runbook 01 — it needs pod exec into the `openshift-ovn-kubernetes` namespace and pod log access.

### Commands

Run each of the following `oc auth can-i` checks. Every one must return `yes`.

```bash
oc auth can-i get nodes
```

```bash
oc auth can-i get egressips.k8s.ovn.org
```

```bash
oc auth can-i get network.config.openshift.io
```

```bash
oc auth can-i get network.operator.openshift.io
```

```bash
oc auth can-i create pods/exec -n openshift-ovn-kubernetes
```

```bash
oc auth can-i get pods -n openshift-ovn-kubernetes
```

```bash
oc auth can-i get pods/log -n openshift-ovn-kubernetes
```

### Pass / Fail Criteria

| Condition | Result |
|-----------|--------|
| All seven commands return `yes` | **PASS** |
| Any command returns `no` | **FAIL** — STOP the runbook |

### On Failure — Remediation

**Option A: Bind cluster-admin (quick, broad)**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: egressip-diag-admin
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: User
  name: "<REPLACE_WITH_USERNAME>"
  apiGroup: rbac.authorization.k8s.io
```

Apply with:

```bash
oc apply -f egressip-diag-admin-crb.yaml
```

**Option B: Minimum required permissions (least-privilege)**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: egressip-diagnostic
rules:
- apiGroups: [""]
  resources: ["nodes", "namespaces", "pods"]
  verbs: ["get", "list"]
- apiGroups: ["k8s.ovn.org"]
  resources: ["egressips", "egressfirewalls", "userdefinednetworks"]
  verbs: ["get", "list"]
- apiGroups: ["config.openshift.io"]
  resources: ["networks", "infrastructures", "clusterversions"]
  verbs: ["get"]
- apiGroups: ["operator.openshift.io"]
  resources: ["networks"]
  verbs: ["get"]
- apiGroups: [""]
  resources: ["pods/exec"]
  verbs: ["create"]
  # Needed in namespace: openshift-ovn-kubernetes
- apiGroups: [""]
  resources: ["pods/log"]
  verbs: ["get"]
  # Needed in namespace: openshift-ovn-kubernetes
- apiGroups: [""]
  resources: ["nodes/proxy"]
  verbs: ["create"]
  # Needed for oc debug node/
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: egressip-diagnostic-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: egressip-diagnostic
subjects:
- kind: User
  name: "<REPLACE_WITH_USERNAME>"
  apiGroup: rbac.authorization.k8s.io
```

### Output File Schema

Save results to `collected-data/rbac-check.yaml`:

```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
rbac_check:
  timestamp: "<ISO-8601>"
  runbook: "02-diagnostic"
  identity: "<whoami output>"
  checks:
    - permission: "get nodes"
      result: "yes|no"
    - permission: "get egressips.k8s.ovn.org"
      result: "yes|no"
    - permission: "get network.config.openshift.io"
      result: "yes|no"
    - permission: "get network.operator.openshift.io"
      result: "yes|no"
    - permission: "create pods/exec in openshift-ovn-kubernetes"
      result: "yes|no"
    - permission: "get pods in openshift-ovn-kubernetes"
      result: "yes|no"
    - permission: "get pods/log in openshift-ovn-kubernetes"
      result: "yes|no"
  overall: "PASS|FAIL"
  missing_permissions: []
```

---

## Step 1: Cluster Login & Environment Detection

### Purpose

Establish a session to the target cluster, verify it runs OCP 4.12+ with OVN-Kubernetes, capture baseline cluster metadata, and detect configuration that affects EgressIP behavior. Stop immediately if the CNI or version is incompatible.

### Commands

**1a. Cluster login (interactive)**

```bash
oc login <CLUSTER_API_URL>
```

> **NEVER** save credentials to disk, environment variables, or collected-data files. Prompt the user interactively and let `oc login` handle the session token.

**1b. Cluster version**

```bash
oc get clusterversion
```

**1c. Network configuration (CNI detection)**

```bash
oc get network.config.openshift.io cluster -o yaml
```

Look for `spec.networkType: OVNKubernetes` in the output.

**1d. Network operator (reachability timeout and egressIP config)**

```bash
oc get network.operator.openshift.io cluster -o yaml
```

Look for `spec.defaultNetwork.ovnKubernetesConfig.egressIPConfig.reachabilityTotalTimeoutSeconds`.

**1e. Platform detection**

```bash
oc get infrastructure cluster -o jsonpath='{.status.platformStatus.type}'
```

### Pass / Fail Criteria

| Condition | Result |
|-----------|--------|
| `networkType` is `OVNKubernetes` | **PASS** |
| `networkType` is anything else (e.g., `OpenShiftSDN`) | **FAIL** — STOP. This runbook is OVN-Kubernetes only. |
| OCP version is 4.12 or later | **PASS** |
| OCP version is below 4.12 | **FAIL** — STOP. EgressIP on OVN-Kubernetes requires OCP >= 4.12 for full support. |
| `reachabilityTotalTimeoutSeconds` is absent or 1-60 | **PASS** (absent defaults to 1 second) |
| `reachabilityTotalTimeoutSeconds` is `0` | **WARNING** — OVN reachability probes are disabled. EgressIP will still be assigned but failover on node loss will not function. Node health is not monitored, meaning a failed node retains EgressIP assignment indefinitely. |

### Output File Schema

Save to `collected-data/cluster-info.yaml`:

```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
cluster_info:
  timestamp: "<ISO-8601>"
  runbook: "02-diagnostic"
  cluster_url: "<API URL>"
  cluster_version: "<e.g., 4.20.3>"
  channel: "<e.g., stable-4.20>"
  network_type: "OVNKubernetes"
  cluster_network_cidr: "<e.g., 10.128.0.0/14>"
  service_network_cidr: "<e.g., 172.30.0.0/16>"
  platform: "<AWS|BareMetal|None|...>"
  reachability_total_timeout_seconds: <integer or "absent">
  reachability_status: "PASS|WARNING"
  overall: "PASS|FAIL"
  stop_reason: "<if FAIL, explain why>"
```

---

## Step 2: Quick Triage (Fast Path)

### Purpose

Check the three most common EgressIP failure modes. If ANY check fails, skip directly to **Step 10** with the identified root cause. This step should complete in under 2 minutes.

> **CRITICAL:** This is the fast path. Most EgressIP failures are caused by one of these three issues. Do not spend time on deep OVN inspection if the answer is here.

---

### Check A — Missing Node Label

No worker nodes are labeled `k8s.ovn.org/egress-assignable`. Without this label, OVN-Kubernetes has nowhere to assign the EgressIP.

```bash
oc get nodes -l k8s.ovn.org/egress-assignable
```

| Condition | Result |
|-----------|--------|
| One or more nodes returned | **PASS** — Continue to Check B |
| `No resources found` | **FAIL** — ROOT CAUSE IDENTIFIED |

**If FAIL:** Skip to Step 10. Remediation:

```bash
oc label node <WORKER_NODE_NAME> k8s.ovn.org/egress-assignable=""
```

---

### Check B — EgressIP Unassigned or Assigned to Bad Node

The EgressIP CR exists but `status.items` is null/empty (IP not assigned to any node), or the assigned node is NotReady or cordoned.

```bash
oc get egressip -o json | jq '.items[] | {name: .metadata.name, ips: .spec.egressIPs, assignments: .status.items}'
```

**Sub-check B1 — Unassigned:**

| Condition | Result |
|-----------|--------|
| `.status.items` has entries with `node` and `egressIP` | **PASS** — Continue to B2 |
| `.status.items` is `null` or `[]` | **FAIL** — ROOT CAUSE: EgressIP is unassigned |

**Sub-check B2 — Assigned node health:**

For each assigned node in the status:

```bash
oc get node <ASSIGNED_NODE> -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}'
```

```bash
oc get node <ASSIGNED_NODE> -o jsonpath='{.spec.unschedulable}'
```

| Condition | Result |
|-----------|--------|
| Node is `Ready` and not `unschedulable` | **PASS** — Continue to Check C |
| Node Ready status is `False` or `Unknown` | **FAIL** — ROOT CAUSE: EgressIP assigned to NotReady node |
| Node `spec.unschedulable` is `true` | **FAIL** — ROOT CAUSE: EgressIP assigned to cordoned node |

**If FAIL (B1):** Skip to Step 10. The IP was never assigned. Most common causes: no egress-assignable nodes (Check A should have caught this), IP not in node subnet (AWS), or node failed reachability probes.

**If FAIL (B2):** Skip to Step 10. Remediation: investigate node health, uncordon if appropriate:

```bash
oc uncordon <NODE_NAME>
```

---

### Check C — AWS: ENI Capacity Exceeded

On AWS, each ENI has a finite number of secondary private IPs it can hold. If the limit is reached, new EgressIPs cannot be assigned.

> **This check applies to AWS only.** Skip on bare metal.

For each node that has an EgressIP assigned:

```bash
oc get node <ASSIGNED_NODE> -o jsonpath='{.metadata.annotations.cloud\.network\.openshift\.io/egress-ipconfig}'
```

Parse the JSON output to extract `capacity.ipv4`.

Then count how many EgressIPs are assigned to this node:

```bash
oc get egressip -A -o json | jq -r '[.items[] | select(.status.items != null) | .status.items[] | select(.node == "<ASSIGNED_NODE>")] | length'
```

| Condition | Result |
|-----------|--------|
| Assigned count < `capacity.ipv4` | **PASS** — Continue to Step 3 |
| Assigned count >= `capacity.ipv4` | **FAIL** — ROOT CAUSE: ENI capacity exhausted |

**If FAIL:** Skip to Step 10. Generate hand-off commands for the customer's AWS admin:

```bash
# Verify ENI state in AWS
aws ec2 describe-network-interfaces --network-interface-ids <ENI_ID> \
  --query 'NetworkInterfaces[].{ENI:NetworkInterfaceId,SubnetId:SubnetId,PrivateIps:PrivateIpAddresses[].PrivateIpAddress}'
```

Remediation options:
1. Use a larger EC2 instance type with higher ENI IP limits
2. Redistribute EgressIPs across more egress-assignable nodes
3. Label additional worker nodes as egress-assignable

---

### Quick Triage Summary

If no check failed: continue to Step 3 for deep inspection.

---

## Step 3: EgressIP CR Inspection

### Purpose

Perform a thorough examination of all EgressIP custom resource objects. Validate IP addresses, selectors, and detect the dual-assignment race condition (OCPBUGS-59531).

### Commands

**3a. Full EgressIP CR state**

```bash
oc get egressip -A -o yaml
```

**3b. Validate spec.egressIPs**

For each EgressIP object, confirm:
- The IP address is syntactically valid (IPv4 or IPv6)
- The IP address is in the correct subnet for the assigned node (AWS: within the ENI's `ifaddr.ipv4` CIDR; bare metal: within the node's L2 broadcast domain)
- The IP address is not a network address, broadcast address, or gateway

**3c. Validate spec.namespaceSelector**

```bash
oc get namespaces --show-labels
```

Cross-reference `spec.namespaceSelector.matchLabels` (or `matchExpressions`) against actual namespace labels. If no namespace matches, the EgressIP applies to nothing.

**3d. Validate spec.podSelector (if present)**

If the EgressIP has a `spec.podSelector`:

```bash
oc get pods -n <MATCHING_NAMESPACE> -l <LABEL_KEY>=<LABEL_VALUE>
```

If no pods match, the EgressIP applies to nothing within the matched namespace.

**3e. Dual-assignment detection (OCPBUGS-59531)**

A race condition in OVN-Kubernetes can cause the same EgressIP to be assigned to two different nodes simultaneously. When this happens, both nodes perform SNAT for the same IP, producing intermittent and unpredictable egress behavior.

```bash
oc get egressip -A -o json | jq '[.items[].status.items[] | {egressIP, node}] | group_by(.egressIP) | map(select(length > 1))'
```

| Condition | Result |
|-----------|--------|
| Output is `[]` (empty array) | **PASS** — No dual-assignment |
| Output is non-empty | **FAIL** — DUAL-ASSIGNMENT DETECTED (OCPBUGS-59531) |

If dual-assignment is detected, note the affected IP and both nodes. This is a known bug — remediation requires deleting and recreating the EgressIP CR.

### Pass / Fail Criteria

| Condition | Result |
|-----------|--------|
| All EgressIP addresses are valid and in correct subnet | **PASS** |
| An EgressIP address is outside all node subnets | **FAIL** |
| namespaceSelector matches at least one namespace | **PASS** |
| namespaceSelector matches no namespaces | **FAIL** |
| podSelector matches pods (or no podSelector set) | **PASS** |
| podSelector matches no pods | **WARNING** |
| No dual-assignment detected | **PASS** |
| Dual-assignment detected | **FAIL** — OCPBUGS-59531 |
| No selector overlap between EgressIP objects | **PASS** |
| Selector overlap detected | **WARNING** — non-deterministic EgressIP behavior |

**3f. Selector overlap check**

Multiple EgressIP objects with overlapping selectors can cause non-deterministic source IP behavior:

```bash
oc get egressip -o json | jq '.items[] | {name: .metadata.name, namespaceSelector: .spec.namespaceSelector, podSelector: .spec.podSelector, egressIPs: .spec.egressIPs}'
```

Check for: same namespace matching multiple EgressIP CRs, same pod labels matching multiple podSelectors. If overlap exists, warn the user that source IP selection may be unpredictable.

### Output File Schema

Save to `collected-data/egressip-cr.yaml`:

```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
egressip_cr:
  timestamp: "<ISO-8601>"
  objects:
    - name: "<EgressIP object name>"
      egress_ips:
        - ip: "<IP>"
          valid: true
          in_correct_subnet: true
      namespace_selector:
        match_labels: {}
        matched_namespaces:
          - "<namespace>"
      pod_selector:
        match_labels: {}
        matched_pod_count: <int>
      status_items:
        - node: "<node name>"
          egress_ip: "<IP>"
  dual_assignment_check:
    status: "PASS|FAIL"
    duplicates:
      - egress_ip: "<IP>"
        nodes:
          - "<node1>"
          - "<node2>"
  overall: "PASS|FAIL|WARNING"
  failures: []
  warnings: []
```

---

## Step 4: Node Assignment & Reachability Validation

### Purpose

Confirm the node to which the EgressIP is assigned is healthy, correctly labeled, and passes OVN reachability probes. Validate the `reachabilityTotalTimeoutSeconds` setting.

### Commands

**4a. Full node YAML for assigned node**

```bash
oc get node <ASSIGNED_NODE> -o yaml
```

**4b. Confirm egress-assignable label**

```bash
oc get node <ASSIGNED_NODE> -o jsonpath='{.metadata.labels.k8s\.ovn\.org/egress-assignable}'
```

The label must exist (value can be empty string). If the label is missing, the node should not have been assigned an EgressIP — this indicates an inconsistent state.

**4c. Node readiness**

```bash
oc get node <ASSIGNED_NODE> -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}'
```

Must return `True`.

**4d. Node scheduling**

```bash
oc get node <ASSIGNED_NODE> -o jsonpath='{.spec.unschedulable}'
```

Must return empty or `false`. If `true`, the node is cordoned.

**4e. Reachability timeout value**

Review the value from Step 1. If `reachabilityTotalTimeoutSeconds` is `0`, OVN does not probe nodes — a failed node will retain its EgressIP assignment indefinitely, and traffic will black-hole.

### Pass / Fail Criteria

| Condition | Result |
|-----------|--------|
| Node has `k8s.ovn.org/egress-assignable` label | **PASS** |
| Node is missing the label but has EgressIP assigned | **FAIL** — Inconsistent state |
| Node Ready = True | **PASS** |
| Node Ready = False or Unknown | **FAIL** |
| Node is not cordoned | **PASS** |
| Node is cordoned (`spec.unschedulable: true`) | **FAIL** |
| `reachabilityTotalTimeoutSeconds` absent or 1-60 | **PASS** |
| `reachabilityTotalTimeoutSeconds` is 0 | **WARNING** — Failover disabled |

### Output File Schema

Save to `collected-data/node-assignment.yaml`:

```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
node_assignment:
  timestamp: "<ISO-8601>"
  assigned_node: "<node name>"
  egress_assignable_label: true
  ready: true
  cordoned: false
  reachability_total_timeout_seconds: <integer or "absent">
  reachability_status: "PASS|WARNING"
  node_roles:
    - "worker"
  node_internal_ip: "<IP>"
  node_subnets: "<e.g., 10.128.2.0/23>"
  overall: "PASS|FAIL|WARNING"
  failures: []
  warnings: []
```

---

## Step 5: OVN-Kubernetes Controller Logs

### Purpose

This is the **highest signal step** in the runbook. The ovnkube-controller container logs EgressIP lifecycle events including allocation, assignment, reconciliation, and failure. Most non-obvious root causes leave traces here.

### Commands

**5a. Primary log search**

```bash
oc logs -n openshift-ovn-kubernetes -l app=ovnkube-node -c ovnkube-controller --since=1h 2>&1 | grep -iE "egressip|error|reconcil|fail"
```

**5b. Broadened search (if 5a returns nothing)**

If the primary search returns no output, the issue may predate the 1-hour window or the log messages use different terminology:

```bash
oc logs -n openshift-ovn-kubernetes -l app=ovnkube-node -c ovnkube-controller --since=1h 2>&1 | grep -iE "egress" | tail -50
```

**5c. Extended time window (if 5b returns nothing)**

```bash
oc logs -n openshift-ovn-kubernetes -l app=ovnkube-node -c ovnkube-controller --since=24h 2>&1 | grep -iE "egressip|egress" | tail -100
```

### Log Pattern Reference

| Log Pattern | Meaning | Severity |
|-------------|---------|----------|
| `EgressIP reconciliation failed` | Controller could not reconcile desired vs. actual state | HIGH — Usually transient, but persistent means a bug |
| `failed to allocate egress IP` | IP allocation rejected — wrong subnet, capacity full, or conflict | HIGH — Check node subnet and ENI capacity |
| `node reachability check failed for` | OVN probe to egress node timed out | HIGH — Firewall blocking TCP:9 or ICMP unreachable |
| `EgressIP .* was removed from node` | IP was unassigned — node went NotReady or lost label | MEDIUM — Check node health timeline |
| `EgressIP .* assigned to node` | Normal assignment event | INFO — Confirms when assignment happened |
| `error syncing EgressIP` | General sync failure | HIGH — Look at surrounding context |
| `duplicate EgressIP .* found` | Same IP on multiple CRs or nodes | HIGH — OCPBUGS-59531 or user error |
| `failed to create logical router policy` | OVN northbound write failed | HIGH — OVN database issue |
| `failed to create nat` | SNAT rule creation failed on gateway router | HIGH — Direct cause of egress failure |
| `context deadline exceeded` | OVN RAFT leader election timeout | MEDIUM — Cluster under load or split-brain |

### Pass / Fail Criteria

| Condition | Result |
|-----------|--------|
| No error-level log entries related to EgressIP | **PASS** |
| Error entries found — transient, with subsequent success | **WARNING** — Note the pattern |
| Error entries found — persistent, no recovery | **FAIL** — Log pattern indicates root cause |
| No egress-related logs at all in 24h | **WARNING** — EgressIP may not be configured, or controller never attempted reconciliation |

### Output File Schema

Save to `collected-data/ovnkube-controller-logs.txt`:

```
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
# Source: oc logs -n openshift-ovn-kubernetes -l app=ovnkube-node -c ovnkube-controller
# Time range: last 1h (extended to 24h if needed)
# Filter: egressip|error|reconcil|fail
# Captured: <ISO-8601 timestamp>

<raw log output here>
```

---

## Step 6: OVN Internals Inspection

### Purpose

Inspect the OVN Northbound, Southbound, and OVS flow tables on the egress node to determine exactly where in the data path the failure occurs. This is the most detailed and technically demanding step.

### Three-Plane Diagnostics Model

EgressIP state spans three independent planes. **Never conclude health from a single plane.** See `knowledge-base/troubleshooting/egressip-known-bugs.md` for the full model.

| Plane | What to check | Steps below |
|-------|---------------|-------------|
| **OVN Desired State** | Intended routing/NAT as programmed by controller | 6-quick, 6a, 6b |
| **OVN Database State** | Actual persisted NB/SB entries | 6d, 6f |
| **Kernel Dataplane** | Active OVS flows, conntrack entries | 6e, 6f |

A cluster may show correct OVN desired state but have stale conntrack in the dataplane, or correct dataplane flows but missing NB entries. Check all three.

### Prerequisite — Find the ovnkube-node Pod

Identify the ovnkube-node pod running on the assigned egress node:

```bash
oc get pods -n openshift-ovn-kubernetes -l app=ovnkube-node -o wide | grep <ASSIGNED_NODE>
```

Save the pod name — it is used in all `oc exec` commands below.

> **RAFT Note:** OVN uses a RAFT consensus protocol. If an `ovn-nbctl` or `ovn-sbctl` command returns empty or errors with a leadership message, retry with the `--no-leader-only` flag. All commands below include this flag by default.

> **Pod architecture (OCP 4.20):** There is no `ovnkube-master` pod (that was the old convention in OCP < 4.14). On OCP 4.20, OVN components are split across:
> - `ovnkube-node` (DaemonSet) — runs on every node. Contains: `ovnkube-controller`, `ovn-controller`, `northd`, `nbdb`, `sbdb`
> - `ovnkube-control-plane` (Deployment) — runs on control plane nodes. Handles cluster-scoped OVN logic.
>
> For EgressIP diagnostics, target the `ovnkube-node` pod on the **assigned egress node**.

### 6-quick: Quick Overview with `ovn-nbctl show`

Before diving into detailed inspection, get a high-level view of NAT entries for the EgressIP:

```bash
oc exec -n openshift-ovn-kubernetes <OVNKUBE_POD> -c ovnkube-controller -- ovn-nbctl --no-leader-only show 2>&1 | grep -B1 -A3 "<EGRESS_IP>"
```

This shows all NAT entries referencing the EgressIP in a human-readable format. Example healthy output:

```
    nat 9d3a113d-...
        external ip: "<EGRESS_IP>"          # e.g., "10.0.12.200"
        external port(s): "32768-60999"
        logical ip: "<POD_IP>"              # e.g., "10.131.0.12"
        type: "snat"
```

- If you see `snat` entries with the correct external IP (EgressIP) and logical IP (pod), OVN NB programming is likely correct.
- If no NAT entries reference the EgressIP, proceed to 6a/6b for detailed investigation.

---

### 6a: Logical Router Policies

```bash
oc exec -n openshift-ovn-kubernetes <OVNKUBE_POD> -c ovnkube-controller -- ovn-nbctl --no-leader-only lr-policy-list ovn_cluster_router
```

Examine the output for two critical policy priorities:

**Priority 102 — East-west traffic exemption:**
This policy MUST exist. It prevents internal cluster traffic (pod-to-pod, pod-to-service) from being redirected through the egress node. Without it, all cluster-internal traffic would be incorrectly rerouted.

Example (what to look for):
```
102  ip4.src == <POD_CIDR> && ip4.dst == <POD_CIDR>  allow        # e.g., 10.128.0.0/14
102  ip4.src == <POD_CIDR> && ip4.dst == <SERVICE_CIDR>   allow    # e.g., 172.30.0.0/16
```

**Priority 100 — Egress redirect policy:**
This policy MUST exist for the affected namespace/pod CIDR. It reroutes matched pod traffic to the egress node's gateway router.

Example (what to look for):
```
100  ip4.src == <POD_IP>  reroute <TRANSIT_SWITCH_IP>     # e.g., 10.128.2.15 → 100.64.0.4
```

Where `<POD_IP>` is the matched pod's IP and `<TRANSIT_SWITCH_IP>` is the transit switch IP of the assigned egress node. These values come from the live cluster — discover them, don't assume.

| Condition | Result |
|-----------|--------|
| Priority 102 entries exist for cluster CIDR and service CIDR | **PASS** |
| Priority 102 entries missing | **FAIL** — East-west exemption missing; internal traffic may break |
| Priority 100 entry exists for affected pod/namespace | **PASS** |
| Priority 100 entry missing for affected pod/namespace | **FAIL** — Reroute policy not created; traffic uses default node SNAT |

---

### 6b: NAT Entries on Gateway Router

```bash
oc exec -n openshift-ovn-kubernetes <OVNKUBE_POD> -c ovnkube-controller -- ovn-nbctl --no-leader-only lr-nat-list GR_<ASSIGNED_NODE>
```

Look for an SNAT entry where:
- `type` = `snat`
- `external_ip` = the EgressIP address
- `logical_ip` = the pod CIDR or specific pod IP

Example (what to look for):
```
TYPE    EXTERNAL_IP      LOGICAL_IP       EXTERNAL_MAC  LOGICAL_PORT
snat    <EGRESS_IP>    <POD_IP>       # e.g., snat 192.168.1.100 10.128.2.15
```

| Condition | Result |
|-----------|--------|
| SNAT entry exists with correct external_ip (EgressIP) and logical_ip (pod) | **PASS** |
| SNAT entry is missing entirely | **FAIL** — **MOST COMMON cause of egress failure at OVN layer** |
| SNAT entry exists but external_ip is wrong (shows node IP instead of EgressIP) | **FAIL** — SNAT not updated to EgressIP |

**If FAIL (missing SNAT):** Remediation is to restart the ovnkube-node pod on the assigned node, which forces re-reconciliation:

```bash
oc delete pod <OVNKUBE_POD> -n openshift-ovn-kubernetes
```

> **WARNING:** This is a write operation. Present to user and ask for explicit confirmation before executing. The pod will be recreated by the DaemonSet. Brief network disruption on the node is expected.

---

### 6c: UDN Branch (User-Defined Networks)

Check if the affected namespace uses a User-Defined Network:

```bash
oc get userdefinednetwork -A 2>/dev/null
```

**If UDN exists for the affected namespace:**

The OVN router names and policy priorities are different for UDN:

| Property | Default Network | User-Defined Network |
|----------|----------------|---------------------|
| Gateway Router name | `GR_<nodename>` | `GR_<networkname>_<nodename>` |
| Reroute policy priority | 100 | 95 |

Repeat steps 6a and 6b using the correct UDN router name:

```bash
oc exec -n openshift-ovn-kubernetes <OVNKUBE_POD> -c ovnkube-controller -- ovn-nbctl --no-leader-only lr-policy-list ovn_cluster_router | grep "priority=95"
```

```bash
oc exec -n openshift-ovn-kubernetes <OVNKUBE_POD> -c ovnkube-controller -- ovn-nbctl --no-leader-only lr-nat-list GR_<NETWORK_NAME>_<ASSIGNED_NODE>
```

| Condition | Result |
|-----------|--------|
| UDN not in use for affected namespace | **PASS** — Skip this sub-step |
| UDN in use, and NAT/policies exist on correct GR | **PASS** |
| UDN in use, but NAT/policies checked on wrong GR (default) | **FAIL** — Re-check with correct router name |

---

### 6d: Southbound Flow Verification

```bash
oc exec -n openshift-ovn-kubernetes <OVNKUBE_POD> -c ovnkube-controller -- ovn-sbctl --no-leader-only lflow-list 2>&1 | grep -i "<EGRESS_IP>"
```

> **NOTE:** `lflow-list` output is extremely verbose (tens of thousands of lines). ALWAYS filter with `grep`. Never dump unfiltered.

Look for logical flows that reference the EgressIP address. Their presence confirms the Northbound entries have been translated into Southbound flows.

| Condition | Result |
|-----------|--------|
| Southbound flows referencing the EgressIP exist | **PASS** |
| No Southbound flows reference the EgressIP | **FAIL** — Northbound-to-Southbound translation failed |

---

### 6e: OVS Flow Table — THE SMOKING GUN

This is the final data-plane check. OVS flow rules on the external bridge are where SNAT actually happens at the packet level.

> **Bridge name:** On OCP 4.20 AWS, the external bridge is `br-ex` (not `breth0` which appears in some upstream docs). Verify with: `ovs-vsctl list-br`. On bare metal it may be `breth0` — check before running.

> **Container name:** The OVS commands run in the `ovn-controller` container (not `ovnkube-node` which does not exist on OCP 4.20).

```bash
oc exec -n openshift-ovn-kubernetes <OVNKUBE_POD> -c ovn-controller -- ovs-ofctl dump-flows br-ex 2>&1 | grep -E "priority=(103|104|105)"
```

> If unsure of the bridge name, discover it first:
> ```bash
> oc exec -n openshift-ovn-kubernetes <OVNKUBE_POD> -c ovn-controller -- ovs-vsctl list-br
> ```

Two critical flow priorities:

**Priority 105 — SNAT rule (`pkt_mark=0x3f0`):**
This flow applies the EgressIP SNAT to outgoing packets. It matches traffic marked for egress and rewrites the source IP to the EgressIP address.

**Priority 103 — Drop rule:**
This flow drops traffic that SHOULD have been SNATed but was not. It acts as a safety net to prevent pods from leaking their internal IP externally.

| Condition | Result |
|-----------|--------|
| Priority 105 (SNAT) exists AND priority 103 (drop) exists | **PASS** — Both rules present, SNAT is working |
| Priority 105 exists, priority 103 absent | **PASS** — SNAT is applied (drop rule may not be needed) |
| **Priority 103 (drop) exists BUT priority 105 (SNAT) is MISSING** | **FAIL** — **THIS IS THE EXACT MECHANISM producing the symptom.** Traffic is silently dropped because the drop rule catches it, but the SNAT rule that should have processed it first is missing. |
| Neither priority 103 nor 105 exists | **FAIL** — No EgressIP OVS flows at all; OVN did not program the data plane |

**If FAIL (103 without 105):** This is the smoking gun. The drop rule exists to prevent IP leakage, but the corresponding SNAT rule was never installed. All egress traffic from matched pods is silently dropped.

Remediation — restart the ovnkube-node pod:

```bash
oc delete pod <OVNKUBE_POD> -n openshift-ovn-kubernetes
```

> **WARNING:** This is a write operation. Present to user and ask for explicit confirmation before executing.

---

### Output File Schema

Save to `collected-data/ovn-internals.yaml`:

```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
ovn_internals:
  timestamp: "<ISO-8601>"
  assigned_node: "<node name>"
  ovnkube_pod: "<pod name>"
  logical_router_policies:
    priority_102_east_west_exemption:
      exists: true
      entries:
        - priority: 102
          match: "ip4.src == 10.128.0.0/14 && ip4.dst == 10.128.0.0/14"
          action: "allow"
    priority_100_egress_redirect:
      exists: true
      entries:
        - priority: 100
          match: "ip4.src == <POD_IP>"
          action: "reroute <TRANSIT_IP>"
  nat_entries:
    gateway_router: "GR_<node>"
    snat_for_egressip:
      exists: true
      external_ip: "<EgressIP>"
      logical_ip: "<Pod CIDR or IP>"
  udn:
    in_use: false
    network_name: "<if applicable>"
    gateway_router: "GR_<network>_<node>"
    policy_priority: 95
  southbound_flows:
    egressip_referenced: true
  ovs_flows:
    priority_105_snat:
      exists: true
      flow: "<raw flow text>"
    priority_103_drop:
      exists: true
      flow: "<raw flow text>"
    smoking_gun: false
    # smoking_gun is true when priority 103 exists but 105 is missing
  overall: "PASS|FAIL"
  failures: []
  root_cause_from_ovn: "<description if found>"
```

---

## Step 6f: Stale SNAT / Conntrack Validation

If Steps 6a–6e show OVN entries exist but traffic still fails, check for stale database state and conntrack issues. Read `knowledge-base/troubleshooting/egressip-known-bugs.md` for the full list of bugs that cause these conditions.

### Check for stale SNAT on non-assigned nodes

The EgressIP SNAT should ONLY exist on the assigned egress node's Gateway Router. If it appears on other nodes, this is a stale entry (OCPBUGS-64855, OCPBUGS-49368).

```bash
# Check ALL egress-assignable nodes for SNAT entries with the EgressIP
for node in $(oc get nodes -l k8s.ovn.org/egress-assignable -o jsonpath='{.items[*].metadata.name}'); do
  OVN_POD=$(oc get pods -n openshift-ovn-kubernetes -l app=ovnkube-node -o wide --no-headers | grep "$node" | awk '{print $1}')
  RESULT=$(oc exec -n openshift-ovn-kubernetes $OVN_POD -c ovnkube-controller -- \
    ovn-nbctl --no-leader-only lr-nat-list GR_$node 2>&1 | grep "<EGRESS_IP>")
  if [ -n "$RESULT" ]; then
    echo "SNAT for <EGRESS_IP> found on GR_$node: $RESULT"
  fi
done
```

- **Pass:** SNAT only on the assigned node's GR.
- **FAIL → ROOT CAUSE:** SNAT on multiple GRs = stale duplicate assignment. This is a known bug pattern (OCPBUGS-49368 in versions < 4.20.14).

### Check for stale SNAT referencing old/dead pods

```bash
# Get all SNAT logical_ips on the assigned GR
oc exec -n openshift-ovn-kubernetes <OVNKUBE_POD> -c ovnkube-controller -- \
  ovn-nbctl --no-leader-only lr-nat-list GR_<ASSIGNED_NODE> 2>&1 | \
  grep "<EGRESS_IP>" | awk '{print $NF}'
```

Cross-reference each `logical_ip` against running pods:
```bash
oc get pods -A -o wide --no-headers | grep "<LOGICAL_IP>"
```

If a SNAT logical_ip doesn't match any running pod, it's stale.

### Inspect conntrack entries

```bash
# Conntrack entries in zone 64000 (EgressIP SNAT zone) on the assigned node
oc exec -n openshift-ovn-kubernetes <OVNKUBE_POD> -c ovn-controller -- \
  conntrack -L --zone 64000 -p tcp 2>&1 | grep "<EGRESS_IP>"
```

**Healthy conntrack entry:**
```
tcp 6 92 TIME_WAIT src=<EGRESS_IP> dst=<EXTERNAL_IP> sport=46580 dport=8080 src=<EXTERNAL_IP> dst=<EGRESS_IP> sport=8080 dport=46580 [ASSURED] mark=1 zone=64000
```

**Stale indicators:**
- Entries with `src=<OLD_EGRESS_IP>` after EgressIP address was changed
- Entries with `src=<NODE_IP>` when they should show `src=<EGRESS_IP>` (SNAT not applied)
- Abnormally high count (> 10000 entries) suggesting accumulation without cleanup

### Remediation for stale SNAT/conntrack

**Step 1: Flush conntrack (brief connection disruption)**
```bash
oc exec -n openshift-ovn-kubernetes <OVNKUBE_POD> -c ovn-controller -- \
  conntrack -F --zone 64000
```

**Step 2: Force OVN reconciliation**
```bash
oc delete pod <OVNKUBE_NODE_POD> -n openshift-ovn-kubernetes
```
Wait 60 seconds. The DaemonSet recreates the pod, triggering full re-sync of SNAT entries, router policies, and GARP.

**Step 3 (nuclear — if pod restart doesn't help): Restart all OVN pods**
```bash
oc delete pods -n openshift-ovn-kubernetes -l app=ovnkube-node
oc delete pods -n openshift-ovn-kubernetes -l app=ovnkube-control-plane
```
> **WARNING:** This causes brief cluster-wide networking disruption. Only use as a last resort. Present to user and get explicit confirmation.

### Version-specific guidance

Cross-reference the OCP version (from Step 1) against the bug matrix:

| If version is... | And symptom is... | Likely bug |
|------|------|------|
| < 4.20.8 | Broke after node reboot | OCPBUGS-62273 (stale GARP) |
| < 4.20.8 | Failover never completes | OCPBUGS-65618 (GARP sends 0.0.0.0) |
| < 4.20.8 | Wrong node after failover | OCPBUGS-64855 (stale SNAT/LRP) |
| < 4.20.14 | Same EIP on two nodes | OCPBUGS-61864 or OCPBUGS-49368 |
| < 4.20.11 | DNS fails after DNS pod restart | OCPBUGS-66049 (stale conntrack) |
| Any | Stale SNAT found | Restart ovnkube-node pod, recommend upgrade |

Save to `collected-data/stale-snat-check.yaml` with the sensitivity header.

---

## Step 7: EgressFirewall Conflict Check

### Purpose

EgressFirewall ACLs fire AFTER EgressIP SNAT. A deny rule matching the external destination will silently drop traffic even though the SNAT was applied correctly. This is a subtle failure mode because the EgressIP assignment, OVN NAT, and OVS flows all look correct.

### Commands

**7a. Retrieve EgressFirewall for affected namespace**

```bash
oc get egressfirewall -n <AFFECTED_NAMESPACE> -o yaml
```

**7b. If no EgressFirewall exists**

```bash
oc get egressfirewall -n <AFFECTED_NAMESPACE>
```

If `No resources found`: this step is a **PASS**. No firewall rules can block egress.

### Analysis

If an EgressFirewall exists, examine each rule. Rules are evaluated in order (first match wins).

**Conflict pattern 1 — Explicit deny matching the destination:**

```yaml
# EXAMPLE: This EgressFirewall blocks traffic to 203.0.113.0/24
apiVersion: k8s.ovn.org/v1
kind: EgressFirewall
metadata:
  name: default
  namespace: my-app
spec:
  egress:
    - type: Allow
      to:
        cidrSelector: 10.0.0.0/8
    - type: Deny
      to:
        cidrSelector: 203.0.113.0/24   # <-- If EgressIP target is in this range, traffic is DROPPED
    - type: Allow
      to:
        cidrSelector: 0.0.0.0/0
```

**Conflict pattern 2 — Default deny without explicit allow:**

```yaml
# EXAMPLE: Default deny blocks everything not explicitly allowed
apiVersion: k8s.ovn.org/v1
kind: EgressFirewall
metadata:
  name: default
  namespace: my-app
spec:
  egress:
    - type: Allow
      to:
        cidrSelector: 10.0.0.0/8       # Only internal ranges allowed
    - type: Deny
      to:
        cidrSelector: 0.0.0.0/0        # <-- Everything else denied, including EgressIP targets
```

**Key fact:** The EgressFirewall evaluates the DESTINATION IP of the packet AFTER SNAT. The source IP has already been rewritten to the EgressIP. The destination is the external server the pod was trying to reach.

### Pass / Fail Criteria

| Condition | Result |
|-----------|--------|
| No EgressFirewall in the affected namespace | **PASS** |
| EgressFirewall exists, no deny rules match the target destination | **PASS** |
| EgressFirewall has a deny rule whose `cidrSelector` includes the target destination | **FAIL** — EgressFirewall is blocking the traffic |
| EgressFirewall has a default deny (`0.0.0.0/0 Deny`) without an explicit Allow for the target | **FAIL** — Default deny is blocking the traffic |

### Output File Schema

Save to `collected-data/egressfirewall.yaml`:

```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
egressfirewall:
  timestamp: "<ISO-8601>"
  namespace: "<affected namespace>"
  exists: true
  rules:
    - order: 0
      type: "Allow"
      to:
        cidr_selector: "10.0.0.0/8"
    - order: 1
      type: "Deny"
      to:
        cidr_selector: "0.0.0.0/0"
  target_destination: "<external IP or CIDR the pod is trying to reach>"
  conflict_detected: false
  conflict_detail: "<description of conflicting rule, if any>"
  overall: "PASS|FAIL"
```

---

## Step 8: Platform-Specific Checks

### Purpose

Run infrastructure-level checks that vary by platform. AWS and bare metal have fundamentally different EgressIP mechanisms at the network layer.

---

### AWS Path

On AWS, EgressIP works by assigning a secondary private IP to the node's ENI via the AWS API. Failures can occur if the secondary IP is not present on the ENI, security groups block traffic, or route tables do not have a path to the internet.

**8a. Parse egress-ipconfig annotation**

```bash
oc get node <ASSIGNED_NODE> -o jsonpath='{.metadata.annotations.cloud\.network\.openshift\.io/egress-ipconfig}' | jq .
```

Extract:
- `interface` — ENI ID
- `ifaddr.ipv4` — subnet CIDR
- `capacity.ipv4` — max secondary IPs

**8b. Generate hand-off commands**

Claude cannot run `aws` CLI directly. Generate these for the customer or AWS admin:

```bash
# Verify EgressIP appears as secondary private IP on the ENI
aws ec2 describe-network-interfaces --network-interface-ids <ENI_ID> \
  --query 'NetworkInterfaces[].PrivateIpAddresses[].{IP:PrivateIpAddress,Primary:Primary}'
```

The EgressIP MUST appear as a secondary IP (Primary=false). If it is missing, the AWS cloud controller failed to assign it.

```bash
# Check security groups for the ENI
aws ec2 describe-security-groups --group-ids <SG_IDS> \
  --query 'SecurityGroups[].{GroupId:GroupId,Egress:IpPermissionsEgress,Ingress:IpPermissions}'
```

Verify outbound rules allow traffic from the EgressIP to the destination.

```bash
# Check route tables for the node's subnet
aws ec2 describe-route-tables \
  --filters "Name=association.subnet-id,Values=<SUBNET_ID>" \
  --query 'RouteTables[].Routes[].{Dest:DestinationCidrBlock,GW:GatewayId,NAT:NatGatewayId}'
```

Verify there is a route to `0.0.0.0/0` via an Internet Gateway or NAT Gateway.

---

### Bare Metal Path

On bare metal, EgressIP uses a fundamentally different mechanism than AWS. There is no CPIC or cloud controller. The IP is assigned directly to the node's interface via `netlink.AddrAdd`, and L2 reachability depends on GARP announcements. See `knowledge-base/troubleshooting/egressip-known-bugs.md` for the full Bare Metal State Chain.

**State chain:** `EgressIP CR → OVN desired state → linkmanager AddAddress → GARP/NDP → upstream ARP → OVN SNAT → OVS flows → conntrack`

**8c. Verify IP is assigned to the host interface**

This is the bare metal equivalent of checking the AWS ENI secondary IP. The `linkmanager` component uses `netlink.AddrAdd()` to add the EgressIP to the node's interface.

```bash
oc debug node/<ASSIGNED_NODE> -- chroot /host ip addr show | grep <EGRESS_IP>
```

| Condition | Result |
|-----------|--------|
| EgressIP appears on an interface | **PASS** — IP assigned to host |
| EgressIP not found on any interface | **FAIL** — linkmanager failed to add the IP. Check ovnkube-controller logs. |

Also check which interface it's on and verify it matches expectations:
```bash
oc debug node/<ASSIGNED_NODE> -- chroot /host ip -d addr show | grep -B5 <EGRESS_IP>
```

**8d. ARP table check**

```bash
oc debug node/<ASSIGNED_NODE> -- chroot /host ip neigh show | grep <EGRESS_IP>
```

| Condition | Result |
|-----------|--------|
| ARP entry exists for the EgressIP | **PASS** (at least the local node knows about it) |
| No ARP entry for the EgressIP | **WARNING** — May be normal if no traffic has been sent yet |

**8d. Stale GARP Bug Detection (OCPBUGS-62273 / OCPBUGS-65618)**

After a node reboot, OVN-Kubernetes may fail to send a Gratuitous ARP for the EgressIP. The result:
- The EgressIP CR shows the IP is assigned to the node (status looks correct)
- The OVN NAT entry exists (Step 6b looks correct)
- OVS flows exist (Step 6e looks correct)
- **BUT** the upstream switch/router has no ARP entry for the EgressIP, so return traffic never reaches the node

**Detection criteria — ALL THREE must be true:**
1. EgressIP is assigned in the CR status (Step 2, Check B passed)
2. SNAT NAT entry exists on the gateway router (Step 6b passed)
3. Upstream has no ARP entry for the EgressIP

```bash
oc debug node/<ASSIGNED_NODE> -- chroot /host ip neigh show | grep <EGRESS_IP>
```

If this returns no entry AND the node was recently rebooted (check `uptime`):

```bash
oc debug node/<ASSIGNED_NODE> -- chroot /host uptime
```

| Condition | Result |
|-----------|--------|
| EgressIP assigned + NAT exists + ARP present | **PASS** |
| EgressIP assigned + NAT exists + ARP missing + recent reboot | **FAIL** — Stale GARP bug (OCPBUGS-62273/65618) |

**Remediation:** Restart the ovnkube-node pod on the affected node to force a new GARP:

```bash
oc delete pod <OVNKUBE_POD> -n openshift-ovn-kubernetes
```

> **WARNING:** This is a write operation. Present to user and ask for explicit confirmation.

**8f. IP conflict detection (bare metal only)**

Check if the EgressIP is already in use by another device on the L2 segment:

```bash
oc debug node/<ASSIGNED_NODE> -- chroot /host arping -D -c 3 -I <PRIMARY_INTERFACE> <EGRESS_IP>
```

| Condition | Result |
|-----------|--------|
| Exit code 0, no responses | **PASS** — IP is not duplicated |
| Exit code 1, responses received | **FAIL** — Another device uses this IP. Intermittent connectivity expected. |

**8g. L2 reachability check (bare metal only)**

GARP is L2-only — it cannot cross router boundaries. Verify the EgressIP is on the same L2 segment:

```bash
# Check if the EgressIP is routable through the primary interface
oc debug node/<ASSIGNED_NODE> -- chroot /host ip route get <EGRESS_IP>
```

If the route goes through a different interface or gateway, the GARP won't reach the upstream switch.

**8h. Multi-NIC checks (if EgressIP is on a secondary interface)**

```bash
# Check iptables SNAT chain (replaces OVN NAT on secondary NIC)
oc debug node/<ASSIGNED_NODE> -- chroot /host iptables-save -t nat | grep "EGRESS-IP-Multi-NIC"

# Check mangle table for CONNMARK (mark 0x3f0 / 1008)
oc debug node/<ASSIGNED_NODE> -- chroot /host iptables-save -t mangle | grep -i "connmark\|0x3f0"

# Check IP rules (EgressIP uses priority 6000)
oc debug node/<ASSIGNED_NODE> -- chroot /host ip rule show | grep -E "6000|5999"

# Check EgressIP routing table (numbered from interface name, e.g., 1111)
oc debug node/<ASSIGNED_NODE> -- chroot /host ip route show table 1111 2>/dev/null
```

**8i. MetalLB BGP alternative check (OCP 4.20+)**

If MetalLB is configured with BGP, EgressIPs can be announced via BGP instead of GARP, avoiding all GARP-related bugs:

```bash
oc get bgppeer -n metallb-system 2>/dev/null
oc get ipaddresspool -n metallb-system 2>/dev/null
```

If BGP peers exist, GARP issues are not applicable — BGP handles route advertisement.

**8j. If oc debug is unavailable**

Provide manual hand-off commands for the customer to run directly on the node:

```bash
# Run on the node directly (SSH or console):
ip neigh show | grep <EGRESS_IP>
ip addr show | grep <EGRESS_IP>
arping -D -c 3 -I <PRIMARY_INTERFACE> <EGRESS_IP>  # Check for IP conflicts
arping -c 1 -A -I <PRIMARY_INTERFACE> <EGRESS_IP>   # Manually send GARP
ip route get <EGRESS_IP>                              # Check L2 reachability
ip rule show                                          # Check multi-NIC rules
uptime
```

### Output File Schema

Save to `collected-data/platform-checks.yaml`:

```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
platform_checks:
  timestamp: "<ISO-8601>"
  platform: "AWS|BareMetal"
  # AWS fields:
  aws:
    assigned_node: "<node name>"
    eni_id: "<eni-xxxx>"
    eni_subnet_cidr: "<CIDR>"
    eni_capacity_ipv4: <int>
    assigned_count: <int>
    handoff_commands:
      describe_eni: "aws ec2 describe-network-interfaces ..."
      describe_sg: "aws ec2 describe-security-groups ..."
      describe_routes: "aws ec2 describe-route-tables ..."
    egressip_on_eni: "unknown-needs-customer-verification"
    security_group_allows_egress: "unknown-needs-customer-verification"
    route_to_internet: "unknown-needs-customer-verification"
  # Bare metal fields:
  bare_metal:
    assigned_node: "<node name>"
    arp_entry_exists: true
    node_recently_rebooted: false
    node_uptime: "<uptime string>"
    stale_garp_detected: false
    oc_debug_available: true
  overall: "PASS|FAIL|UNKNOWN_PENDING_CUSTOMER"
  failures: []
  notes: []
```

---

## Step 9: Connectivity Testing

### Purpose

Perform end-to-end connectivity tests to confirm whether EgressIP-affected pods can reach external destinations, and compare against non-EgressIP pods to isolate the failure.

### External Test Node

To verify the source IP change, you need an endpoint **outside the OCP cluster** that reports the caller's source IP. Options:

1. **Dedicated test node** (best) — See Runbook 1 Step 7b for setup. An EC2 instance (AWS) or VM (bare metal) running a simple HTTP server that returns `{"your_ip": "<caller_ip>"}`.
2. **Customer-provided endpoint** — Ask: "Do you have a machine outside the cluster we can curl to verify the source IP?" Any HTTP server that logs or returns the client IP works.
3. **Public service** (last resort) — `ifconfig.me` or `icanhazip.com`. **Limitation on AWS:** NAT gateway masks the source IP, so you'll see the NAT IP, not the EgressIP.

Ask the user which option is available. If no external node exists and the user wants to set one up, follow the instructions in Runbook 1 Step 7b.

### Tool Fallback Chain

Not all pod images have the same tools. Try in this order:
1. `curl` — preferred, shows HTTP response and source IP
2. `wget` — fallback if curl is not in the pod image
3. `/dev/tcp` — bash built-in, works in minimal images
4. `oc debug node/` — last resort, tests from node context

**Air-gapped fallback:** If the cluster cannot reach public IP-check services, ask the customer for a reachable external target (corporate proxy, bastion host, on-prem service).

### Commands

**9a. Test from EgressIP-affected pod**

```bash
oc exec -n <AFFECTED_NAMESPACE> <AFFECTED_POD> -- curl -s --connect-timeout 10 https://ifconfig.me
```

If curl is not available:

```bash
oc exec -n <AFFECTED_NAMESPACE> <AFFECTED_POD> -- wget -qO- --timeout=10 https://ifconfig.me
```

If neither curl nor wget:

```bash
oc exec -n <AFFECTED_NAMESPACE> <AFFECTED_POD> -- bash -c 'exec 3<>/dev/tcp/ifconfig.me/80; echo -e "GET / HTTP/1.1\r\nHost: ifconfig.me\r\nConnection: close\r\n\r\n" >&3; cat <&3'
```

**9b. Test from a non-EgressIP pod (control test)**

Find a pod in a namespace that does NOT match the EgressIP namespaceSelector:

```bash
oc exec -n <CONTROL_NAMESPACE> <CONTROL_POD> -- curl -s --connect-timeout 10 https://ifconfig.me
```

**9c. DNS resolution test**

```bash
oc exec -n <AFFECTED_NAMESPACE> <AFFECTED_POD> -- nslookup ifconfig.me
```

If DNS fails, the issue may be broader than EgressIP (e.g., CoreDNS or upstream DNS problem).

### Comparison Test Table

| EgressIP Pod Result | Non-EgressIP Pod Result | Conclusion |
|---|---|---|
| Succeeds — returns EgressIP address | Succeeds — returns node IP | **Working correctly.** EgressIP SNAT is applied. |
| Fails — timeout or connection refused | Succeeds — returns node IP | **EgressIP is the cause.** Default SNAT works but EgressIP path is broken. |
| Fails — timeout or connection refused | Fails — timeout or connection refused | **NOT EgressIP-specific.** Broader network issue (firewall, routing, DNS). |
| Succeeds — returns node IP (NOT EgressIP) | Succeeds — returns node IP | **SNAT not applied.** EgressIP CR exists but SNAT rule is missing or not matching the pod. |

### Node-Level Test (if pod exec fails)

```bash
oc debug node/<ASSIGNED_NODE> -- chroot /host curl -s --connect-timeout 10 https://ifconfig.me
```

This tests from the node context and bypasses pod networking. If this succeeds but pod tests fail, the issue is in the pod-to-node egress path (OVN layer).

### Pass / Fail Criteria

| Condition | Result |
|-----------|--------|
| EgressIP pod returns EgressIP address, control pod returns node IP | **PASS** — EgressIP is working |
| EgressIP pod fails, control pod succeeds | **FAIL** — EgressIP is the cause of failure |
| Both pods fail | **FAIL** — Not EgressIP-specific; broader issue |
| EgressIP pod returns node IP instead of EgressIP | **FAIL** — SNAT not applied |
| DNS resolution fails | **FAIL** — DNS issue (may or may not be EgressIP-related) |

### Output File Schema

Save to `collected-data/connectivity-test.yaml`:

```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
connectivity_test:
  timestamp: "<ISO-8601>"
  test_target: "ifconfig.me"
  egressip_pod:
    namespace: "<namespace>"
    pod: "<pod name>"
    tool_used: "curl|wget|/dev/tcp|oc-debug"
    result: "success|timeout|connection_refused|error"
    returned_ip: "<IP address or null>"
    expected_ip: "<EgressIP address>"
    ip_matches_egressip: true
  control_pod:
    namespace: "<namespace>"
    pod: "<pod name>"
    tool_used: "curl|wget|/dev/tcp|oc-debug"
    result: "success|timeout|connection_refused|error"
    returned_ip: "<IP address or null>"
  dns_test:
    target: "ifconfig.me"
    result: "success|failure"
    resolved_ip: "<IP or null>"
  node_level_test:
    performed: false
    result: "<if performed>"
  conclusion: "working|egressip_is_cause|broader_issue|snat_not_applied"
  overall: "PASS|FAIL"
```

---

## Step 10: Diagnosis & Remediation

### Purpose

Synthesize all findings from Steps 0-9 into a root cause diagnosis, assign a confidence level, and provide exact remediation commands.

---

### 10a. Findings Summary

Summarize the result of each step:

| Step | Check | Result | Finding |
|------|-------|--------|---------|
| 0 | RBAC | PASS/FAIL | |
| 1 | Cluster environment | PASS/FAIL/WARNING | |
| 2A | Node labels | PASS/FAIL | |
| 2B | EgressIP assignment | PASS/FAIL | |
| 2C | ENI capacity (AWS) | PASS/FAIL/N/A | |
| 3 | EgressIP CR validity | PASS/FAIL/WARNING | |
| 3 | Dual-assignment (OCPBUGS-59531) | PASS/FAIL | |
| 4 | Node health & reachability | PASS/FAIL/WARNING | |
| 5 | Controller logs | PASS/FAIL/WARNING | |
| 6a | Logical router policies | PASS/FAIL | |
| 6b | NAT entries (SNAT) | PASS/FAIL | |
| 6c | UDN check | PASS/FAIL/N/A | |
| 6d | Southbound flows | PASS/FAIL | |
| 6e | OVS flows (smoking gun) | PASS/FAIL | |
| 7 | EgressFirewall conflict | PASS/FAIL | |
| 8 | Platform checks | PASS/FAIL/UNKNOWN | |
| 9 | Connectivity test | PASS/FAIL | |

---

### 10b. Root Cause Decision Tree

Follow this tree from top to bottom. Stop at the first match.

```
START
  |
  +--> Step 2A: Are any nodes labeled egress-assignable?
  |      NO --> ROOT CAUSE: No egress-assignable nodes
  |      YES
  |       |
  +--> Step 2B: Is the EgressIP assigned (status.items populated)?
  |      NO --> ROOT CAUSE: EgressIP unassigned
  |      YES
  |       |
  +--> Step 2B: Is the assigned node Ready and not cordoned?
  |      NO --> ROOT CAUSE: Assigned node unhealthy
  |      YES
  |       |
  +--> Step 2C (AWS): Is ENI capacity exceeded?
  |      YES --> ROOT CAUSE: ENI capacity exhausted
  |      NO/N/A
  |       |
  +--> Step 3: Is the EgressIP dual-assigned (OCPBUGS-59531)?
  |      YES --> ROOT CAUSE: Dual-assignment race condition
  |      NO
  |       |
  +--> Step 3: Do namespace/pod selectors match actual resources?
  |      NO --> ROOT CAUSE: Selector mismatch
  |      YES
  |       |
  +--> Step 6a: Does priority 100 reroute policy exist?
  |      NO --> ROOT CAUSE: Reroute policy not created
  |      YES
  |       |
  +--> Step 6b: Does SNAT NAT entry exist on gateway router?
  |      NO --> ROOT CAUSE: Missing SNAT on gateway router
  |      YES
  |       |
  +--> Step 6e: Priority 103 (drop) exists but 105 (SNAT) missing?
  |      YES --> ROOT CAUSE: OVS SNAT flow missing (drop rule active)
  |      NO
  |       |
  +--> Step 7: Does EgressFirewall deny the target destination?
  |      YES --> ROOT CAUSE: EgressFirewall blocking traffic
  |      NO
  |       |
  +--> Step 8 (bare metal): Stale GARP detected (OCPBUGS-62273)?
  |      YES --> ROOT CAUSE: Stale GARP after node reboot
  |      NO
  |       |
  +--> Step 8 (AWS): Does security group block the traffic?
  |      YES --> ROOT CAUSE: AWS security group misconfiguration
  |      NO
  |       |
  +--> Step 6c: Is UDN in use and wrong router name checked?
  |      YES --> ROOT CAUSE: UDN router name mismatch
  |      NO
  |       |
  +--> Step 1: Is reachabilityTotalTimeoutSeconds set to 0?
  |      YES --> ROOT CAUSE: Reachability probes disabled
  |      NO
  |       |
  +--> No single root cause identified from this tree.
       Confidence: LOW. Escalate with all collected-data.
```

---

### 10c. Confidence Levels

| Level | Definition | Action |
|-------|-----------|--------|
| **HIGH** | Single, clear failure point identified. All other checks pass. Decision tree stopped at one root cause. | Proceed with remediation. |
| **MEDIUM** | Multiple potential causes identified, but one is most likely based on evidence weight. Or: root cause identified but environment has secondary issues. | Proceed with most-likely remediation. Re-test after fix. If issue persists, address secondary causes. |
| **LOW** | No clear failure in any step, or contradictory evidence. All checks appear to pass but the symptom persists. | Collect all data, escalate to Red Hat support with the full collected-data directory. |

---

### 10d. Remediation Table

| Root Cause | Remediation Command | Risk | KB Reference |
|-----------|---------------------|------|--------------|
| **No nodes labeled** | `oc label node <WORKER> k8s.ovn.org/egress-assignable=""` | Low — label only, no pod restart | [Red Hat KB: Configuring EgressIP](https://docs.openshift.com/container-platform/4.20/networking/ovn_kubernetes_network_provider/configuring-egress-ips-ovn.html) |
| **Node NotReady** | Investigate node health: `oc describe node <NODE>`. Uncordon if appropriate: `oc uncordon <NODE>` | Medium — depends on why node is unhealthy | [Red Hat KB: Node troubleshooting](https://access.redhat.com/solutions/5765631) |
| **ENI capacity exceeded (AWS)** | Use larger instance type OR redistribute EgressIPs: `oc label node <OTHER_WORKER> k8s.ovn.org/egress-assignable=""` | Medium — may require instance replacement | [Red Hat KB: AWS ENI limits](https://docs.openshift.com/container-platform/4.20/networking/ovn_kubernetes_network_provider/configuring-egress-ips-ovn.html#nw-egress-ips-public-cloud-platform-considerations_configuring-egress-ips-ovn) |
| **Missing SNAT on gateway router** | Restart ovnkube-node pod: `oc delete pod <OVNKUBE_POD> -n openshift-ovn-kubernetes` | Medium — brief network disruption on node while pod restarts | [OCPBUGS: EgressIP NAT reconciliation](https://issues.redhat.com/browse/OCPBUGS-59531) |
| **Priority 103 drop without 105 SNAT** | Restart ovnkube-node pod: `oc delete pod <OVNKUBE_POD> -n openshift-ovn-kubernetes` | Medium — same as above | [OVN-Kubernetes EgressIP design](https://github.com/ovn-org/ovn-kubernetes/blob/master/docs/egress-ip.md) |
| **Dual-assignment (OCPBUGS-59531)** | Delete and recreate the EgressIP CR: `oc delete egressip <NAME>` then `oc apply -f <egressip.yaml>` | Medium — brief EgressIP outage during recreation | [OCPBUGS-59531](https://issues.redhat.com/browse/OCPBUGS-59531) |
| **Stale GARP (OCPBUGS-62273/65618)** | Restart ovnkube-node pod: `oc delete pod <OVNKUBE_POD> -n openshift-ovn-kubernetes` | Medium — forces GARP resend on pod startup | [OCPBUGS-62273](https://issues.redhat.com/browse/OCPBUGS-62273), [OCPBUGS-65618](https://issues.redhat.com/browse/OCPBUGS-65618) |
| **EgressFirewall deny rule** | Modify EgressFirewall to allow the target: `oc edit egressfirewall -n <NS>` — add Allow rule for target CIDR before the Deny | Low — firewall rule change only | [Red Hat KB: EgressFirewall](https://docs.openshift.com/container-platform/4.20/networking/ovn_kubernetes_network_provider/configuring-egress-firewall-ovn.html) |
| **Security group blocking (AWS)** | Customer modifies SG: `aws ec2 authorize-security-group-egress --group-id <SG_ID> ...` | Low — SG change only, customer-managed | [AWS Security Groups docs](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html) |
| **reachabilityTotalTimeoutSeconds=0** | Set to 1: `oc patch network.operator.openshift.io cluster --type merge -p '{"spec":{"defaultNetwork":{"ovnKubernetesConfig":{"egressIPConfig":{"reachabilityTotalTimeoutSeconds":1}}}}}'` | Low — enables health probes, may trigger OVN controller restart | [Red Hat KB: Reachability probes](https://docs.openshift.com/container-platform/4.20/networking/ovn_kubernetes_network_provider/configuring-egress-ips-ovn.html) |
| **UDN router name mismatch** | Use correct GR name: `GR_<NETWORK_NAME>_<NODE_NAME>` instead of `GR_<NODE_NAME>`. Re-inspect NAT entries on the correct router. If NAT is missing, restart ovnkube-node pod. | Medium — diagnostic correction, then possibly pod restart | [Red Hat KB: UDN EgressIP](https://docs.openshift.com/container-platform/4.20/networking/ovn_kubernetes_network_provider/configuring-egress-ips-ovn.html) |
| **Selector mismatch** | Fix namespace labels: `oc label namespace <NS> <KEY>=<VALUE>` or fix the EgressIP CR selector | Low — label change only | [Red Hat KB: Configuring EgressIP](https://docs.openshift.com/container-platform/4.20/networking/ovn_kubernetes_network_provider/configuring-egress-ips-ovn.html) |
| **IP not on host interface (bare metal)** | Check linkmanager: `ip addr show \| grep <EIP>`. If missing, restart ovnkube-node: `oc delete pod <POD> -n openshift-ovn-kubernetes` | Medium — pod restart | Bare Metal State Chain Layer 3 |
| **IP conflict on L2 segment (bare metal)** | Find conflicting device: `arping -D -c 3 -I <IF> <EIP>`. Choose a different EgressIP or remove the conflicting device. | Low — IP change only | Field-observed |
| **GARP not crossing L2 boundary (bare metal)** | EgressIP must be on same L2 segment as node primary IP. Verify: `ip route get <EIP>`. If routed, change EgressIP to same subnet. | Medium — may require IP change | Upstream design doc |
| **Multi-NIC routing conflict (bare metal)** | Check `ip rule show` for priority 6000 conflicts. Check `iptables -t nat \| grep EGRESS-IP-Multi-NIC`. Restart ovnkube-node if rules missing. | Medium | Upstream design doc |
| **ARP cache timeout (bare metal)** | Upstream switch lost ARP entry. Manual GARP: `arping -c 3 -A -I <IF> <EIP>`. Or restart ovnkube-node for persistent fix. | Low | Field-observed |
| **Selector overlap (multiple EgressIPs)** | Check `oc get egressip -o json` for overlapping selectors. Ensure namespaceSelector + podSelector are mutually exclusive. | Low — CR change | Official docs |

> **IMPORTANT:** All remediation commands that modify cluster state (pod deletes, label changes, CR modifications) must be presented to the user and require explicit confirmation before execution. This runbook is read-only by default.

---

### 10e. Output File Schemas

**Structured diagnosis — save to `collected-data/diagnosis.yaml`:**

```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
diagnosis:
  timestamp: "<ISO-8601>"
  cluster_url: "<API URL>"
  platform: "<AWS|BareMetal>"
  cluster_version: "<e.g., 4.20.3>"
  symptom: "Pods lose external egress when EgressIP is enabled"
  affected_namespace: "<namespace>"
  affected_egressip: "<EgressIP object name>"
  root_cause:
    identified: true
    description: "<concise description of root cause>"
    decision_tree_stop: "<step and check where the tree stopped>"
    bug_reference: "<OCPBUGS-XXXXX if applicable, or null>"
  confidence: "HIGH|MEDIUM|LOW"
  contributing_factors:
    - "<any secondary issues found>"
  remediation:
    primary:
      action: "<description>"
      command: "<exact oc command>"
      risk: "Low|Medium|High"
    secondary:
      - action: "<description>"
        command: "<exact oc command>"
  steps_summary:
    - step: 0
      name: "RBAC Pre-check"
      result: "PASS|FAIL"
    - step: 1
      name: "Cluster Login & Environment Detection"
      result: "PASS|FAIL|WARNING"
    - step: 2
      name: "Quick Triage"
      result: "PASS|FAIL"
      fast_path_hit: false
    - step: 3
      name: "EgressIP CR Inspection"
      result: "PASS|FAIL|WARNING"
    - step: 4
      name: "Node Assignment & Reachability"
      result: "PASS|FAIL|WARNING"
    - step: 5
      name: "OVN-Kubernetes Controller Logs"
      result: "PASS|FAIL|WARNING"
    - step: 6
      name: "OVN Internals Inspection"
      result: "PASS|FAIL"
    - step: 7
      name: "EgressFirewall Conflict Check"
      result: "PASS|FAIL"
    - step: 8
      name: "Platform-Specific Checks"
      result: "PASS|FAIL|UNKNOWN"
    - step: 9
      name: "Connectivity Testing"
      result: "PASS|FAIL"
  escalation_needed: false
  escalation_reason: "<if LOW confidence, explain why>"
```

**Human-readable summary — save as HTML (primary) and optionally Markdown (secondary):**

Generate `collected-data/diagnosis-summary.html` as a self-contained HTML file following the same dark-theme design language used in `diagrams/`. Include color-coded sections for root cause (red/amber/green by confidence), evidence table, remediation commands in styled code blocks, and KB reference links. Also save `collected-data/diagnosis-summary.md` as a plain-text secondary format.

Content structure:

```markdown
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted

# EgressIP Diagnostic Summary

**Cluster:** <CLUSTER_URL>
**Version:** <OCP_VERSION>
**Platform:** <AWS|BareMetal>
**Generated:** <ISO-8601 timestamp>
**Runbook:** 02-diagnostic

---

## Symptom

Pods in namespace `<NAMESPACE>` lose external egress connectivity when EgressIP `<EGRESSIP_NAME>` is enabled. Internal pod-to-pod and pod-to-service traffic is unaffected.

## Root Cause

**Confidence:** HIGH / MEDIUM / LOW

<Clear description of the root cause>

<If a known bug: reference OCPBUGS-XXXXX and link>

## Evidence

<Key evidence from each step that supports the diagnosis>

## Remediation

<Exact commands to execute, in order>

## Verification

After applying remediation, verify with:

1. Check EgressIP status: `oc get egressip <NAME> -o yaml`
2. Test connectivity: `oc exec -n <NS> <POD> -- curl -s https://ifconfig.me`
3. Confirm returned IP matches EgressIP address

## Next Steps

- If remediation resolves the issue: document in customer case
- If issue persists: escalate with full collected-data directory
```

---

## Step 11: Checkpoint

### Purpose

Write a checkpoint file so that subsequent runbooks, re-runs, or handoff to another engineer can resume from a known state.

### Output File Schema

Save to `collected-data/checkpoint.yaml`:

```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
checkpoint:
  runbook: "02-diagnostic"
  completed_steps:
    - step: 0
      name: "RBAC Pre-check"
      status: "PASS|FAIL"
      timestamp: "<ISO-8601>"
    - step: 1
      name: "Cluster Login & Environment Detection"
      status: "PASS|FAIL|WARNING"
      timestamp: "<ISO-8601>"
    - step: 2
      name: "Quick Triage (Fast Path)"
      status: "PASS|FAIL"
      fast_path_hit: false
      fast_path_root_cause: "<if hit, which check>"
      timestamp: "<ISO-8601>"
    - step: 3
      name: "EgressIP CR Inspection"
      status: "PASS|FAIL|WARNING"
      timestamp: "<ISO-8601>"
    - step: 4
      name: "Node Assignment & Reachability Validation"
      status: "PASS|FAIL|WARNING"
      timestamp: "<ISO-8601>"
    - step: 5
      name: "OVN-Kubernetes Controller Logs"
      status: "PASS|FAIL|WARNING"
      timestamp: "<ISO-8601>"
    - step: 6
      name: "OVN Internals Inspection"
      status: "PASS|FAIL"
      timestamp: "<ISO-8601>"
    - step: 7
      name: "EgressFirewall Conflict Check"
      status: "PASS|FAIL"
      timestamp: "<ISO-8601>"
    - step: 8
      name: "Platform-Specific Checks"
      status: "PASS|FAIL|UNKNOWN"
      timestamp: "<ISO-8601>"
    - step: 9
      name: "Connectivity Testing"
      status: "PASS|FAIL"
      timestamp: "<ISO-8601>"
    - step: 10
      name: "Diagnosis & Remediation"
      status: "COMPLETE"
      timestamp: "<ISO-8601>"
    - step: 11
      name: "Checkpoint"
      status: "COMPLETE"
      timestamp: "<ISO-8601>"
  cluster_url: "<CLUSTER_API_URL>"
  platform: "<AWS|BareMetal>"
  root_cause: "<identified root cause or 'unidentified'>"
  confidence: "HIGH|MEDIUM|LOW"
  remediation_applied: false
  remediation_command: "<command if applied, or null>"
  remediation_result: "<success|failure|not-applied>"
  last_updated: "<ISO-8601>"
```
