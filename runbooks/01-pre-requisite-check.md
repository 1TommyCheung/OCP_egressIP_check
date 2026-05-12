# Runbook 01: EgressIP Pre-Requisite Check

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

**Scope:** Validate an OCP 4.20 cluster (OVN-Kubernetes) is ready for EgressIP before enabling it.
**Target platforms:** AWS, bare metal
**CNI:** OVN-Kubernetes only
**Execution model:** Claude drives interactively on a live customer cluster.

This runbook captures cluster state, generates network topology diagrams, and produces a pass/fail readiness report.

---

## SAFETY RULES — READ BEFORE EXECUTING

> **This runbook is primarily READ-ONLY.** The diagnostic steps only run `oc get`, `oc auth can-i`, `oc exec` (read commands), and `oc debug node/` (read-only inspection).
>
> **Any action that MODIFIES the cluster or infrastructure is clearly marked with:**
>
> **⛔ CLUSTER MODIFICATION** — means this action changes cluster state (e.g., labeling nodes, creating resources)
>
> **⛔ INFRASTRUCTURE MODIFICATION** — means this action changes AWS/cloud infrastructure (e.g., creating EC2 instances, modifying security groups)
>
> **Rules:**
> 1. **NEVER bypass permission prompts.** Every non-read action must be presented to the user with an exact description of what will change.
> 2. **NEVER assume approval.** Wait for explicit "yes" or "go ahead" from the user before executing any modification.
> 3. **ALWAYS state what you are about to do BEFORE doing it**, including the exact command, what resource it affects, and whether it is reversible.
> 4. If the user says "no" or "skip", move to the next step without executing the modification.

---

## Collected-Data File Convention

**Naming:** All output files MUST be prefixed with the date and a short cluster identifier:
`<YYYY-MM-DD>-<cluster-id>-<filename>.<ext>`

Example: `2026-05-12-ocp-prod-cluster-info.yaml`

Determine the cluster ID at the start of the session — ask the user for a short name, or derive from the API hostname (e.g., `api.ocp.stzmh.sandbox.opentlc.com` → `ocp-stzmh`). Use this prefix consistently for ALL files in `collected-data/` and `diagrams/` throughout the session.

> In the steps below, filenames are shown without the prefix for readability. Always prepend `<DATE>-<CLUSTER>-` when writing the actual files.

**Sensitivity:** Every file written under `collected-data/` MUST begin with:

```
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
```

---

## IMPORTANT: Do Not Assume Network Topology

> **Every cluster is different.** Node IPs, pod CIDRs, service CIDRs, subnets, ENI configurations, and EgressIP addresses vary between deployments. This runbook discovers all values dynamically from the live cluster. **Never hardcode or assume IP addresses.**
>
> Any IP addresses shown in examples (e.g., `10.128.0.0/14`, `192.168.1.100`) are illustrative only. Always use the actual values discovered from the cluster.

---

## Step 0: RBAC Pre-check

### Purpose

Confirm the logged-in identity has sufficient permissions to execute every command in this runbook. If any permission is missing, stop immediately and provide remediation.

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
oc auth can-i debug nodes
```

### Pass / Fail Criteria

| Condition | Result |
|-----------|--------|
| All six commands return `yes` | **PASS** |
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

> **⛔ CLUSTER MODIFICATION — Creating RBAC ClusterRoleBinding**
> This command creates a `ClusterRoleBinding` granting cluster-admin to the specified user.
> **What changes:** A new RBAC binding is added to the cluster. This grants full admin access.
> **Reversible:** Yes — `oc delete clusterrolebinding egressip-diag-admin`
> **Action:** Present this to the customer and get explicit approval before applying.

```bash
oc apply -f egressip-diag-admin-crb.yaml
```

**Option B: Minimum required permissions (least-privilege)**

The identity needs at minimum:

| Verb | Resources |
|------|-----------|
| `get`, `list` | `nodes`, `egressips.k8s.ovn.org`, `egressfirewalls.k8s.ovn.org`, `namespaces`, `pods`, `machines.machine.openshift.io` (in `openshift-machine-api`), `network.config.openshift.io`, `network.operator.openshift.io`, `infrastructure.config.openshift.io`, `userdefinednetworks.k8s.ovn.org` |
| `create` | `pods/exec` (in namespace `openshift-ovn-kubernetes`) |
| `get` | `pods/log` (in namespace `openshift-ovn-kubernetes`) |
| `create` | `debugnodes` (node debug sessions) |

### Output File Schema

Save results to `collected-data/rbac-check.yaml`:

```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
rbac_check:
  timestamp: "<ISO-8601>"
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
    - permission: "debug nodes"
      result: "yes|no"
  overall: "PASS|FAIL"
  missing_permissions: []
```

---

## Step 1: Cluster Login & Environment Detection

### Purpose

Establish a session to the target cluster, verify it runs OCP 4.12+ with OVN-Kubernetes, and capture baseline cluster metadata. Stop immediately if the CNI or version is incompatible.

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

**1d. Network operator (reachability timeout)**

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
| `reachabilityTotalTimeoutSeconds` is `0` | **WARNING** — OVN reachability probes are disabled. EgressIP will still be assigned but failover on node loss will not work until probes are re-enabled. |

### Output File Schema

Save to `collected-data/cluster-info.yaml`:

```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
cluster_info:
  timestamp: "<ISO-8601>"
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

## Step 1b: Version-Specific Bug Assessment

### Purpose

Cross-reference the detected OCP version against known EgressIP bugs. Flag any unpatched bugs that could cause EgressIP failures. Read `knowledge-base/troubleshooting/egressip-known-bugs.md` for the full bug matrix.

### Version Check

Compare the OCP version from Step 1 against these critical fix milestones:

| Version Range | Known Unpatched EgressIP Bugs | Risk Level |
|---------------|-------------------------------|------------|
| **4.20.0–4.20.7** | OCPBUGS-62273 (stale GARP after reboot), OCPBUGS-65618 (failover GARP sends 0.0.0.0), OCPBUGS-64855 (stale SNAT during failover), OCPBUGS-61864 (duplicate EIP), OCPBUGS-65688 (CPIC failure on AWS), OCPBUGS-66049 (stale conntrack) | **HIGH — upgrade strongly recommended before enabling EgressIP** |
| **4.20.8–4.20.10** | OCPBUGS-65688 (CPIC failure on AWS), OCPBUGS-66049 (stale conntrack), OCPBUGS-61864 (duplicate EIP) | **MEDIUM — EgressIP may work but failover edge cases remain** |
| **4.20.11–4.20.14** | OCPBUGS-61864 (duplicate EIP on route changes), OCPBUGS-49368 (duplicate EIP multi-node) | **LOW — safe for most use cases, upgrade for HA** |
| **4.20.15+** | All known EgressIP bugs fixed | **SAFE** |

### Action

- If version is below 4.20.8: **FLAG** — "Known EgressIP bugs affect this version. Recommend upgrading to 4.20.15+ before enabling EgressIP. See knowledge-base/troubleshooting/egressip-known-bugs.md for details."
- If version is 4.20.8–4.20.14: **WARNING** — "Some EgressIP edge-case bugs remain. Document the risk. See bug matrix for specifics."
- If version is 4.20.15+: **PASS** — "All known EgressIP bugs are fixed in this version."

### Conntrack / Stale SNAT Awareness

If the cluster has been running EgressIP before (check Step 3 for existing EgressIP objects), also inspect for stale OVN database entries that may persist from before an upgrade:

```bash
# Check all GRs for SNAT entries referencing the EgressIP
for node in $(oc get nodes -l k8s.ovn.org/egress-assignable -o jsonpath='{.items[*].metadata.name}'); do
  echo "=== GR_$node ==="
  OVN_POD=$(oc get pods -n openshift-ovn-kubernetes -l app=ovnkube-node -o wide --no-headers | grep "$node" | awk '{print $1}')
  oc exec -n openshift-ovn-kubernetes $OVN_POD -c ovnkube-controller -- \
    ovn-nbctl --no-leader-only lr-nat-list GR_$node 2>&1 | grep -v "TYPE"
done
```

Look for:
- Same EgressIP appearing in SNAT entries on **multiple** GRs (stale duplicate — OCPBUGS-49368)
- SNAT `external_ip` showing a **node IP** instead of the EgressIP (stale fallback — OCPBUGS-15140)
- SNAT `logical_ip` referencing a pod IP that no longer exists (stale entry — OCPBUGS-7317)

If any stale entries are found:

> **⛔ CLUSTER MODIFICATION — Restarting ovnkube-node pod**
> This deletes the ovnkube-node pod on the affected node to force OVN database reconciliation.
> **What changes:** The DaemonSet recreates the pod. During restart (~30-60s), the node experiences brief networking disruption. All OVN SNAT entries, router policies, and GARP are rebuilt.
> **Reversible:** Yes — the pod is recreated automatically by the DaemonSet.
> **Action:** Inform the user exactly which pod on which node will be restarted, and get explicit approval.

```bash
oc delete pod <OVNKUBE_NODE_POD> -n openshift-ovn-kubernetes
```

### Save output

Add version assessment to `collected-data/cluster-info.yaml`:

```yaml
  version_bug_assessment:
    ocp_version: "<version>"
    risk_level: "<HIGH|MEDIUM|LOW|SAFE>"
    unpatched_bugs: ["OCPBUGS-XXXXX", ...]
    recommendation: "<upgrade to X.Y.Z | safe to proceed>"
    stale_snat_check: "<clean | stale entries found on GR_xxx>"
```

---

## Step 2: Node Inventory

### Purpose

Enumerate all cluster nodes, identify which are labeled for egress, capture per-node subnet and AWS ENI metadata, and validate no control plane nodes are incorrectly labeled.

### Commands

**2a. All nodes**

```bash
oc get nodes -o wide
```

**2b. Egress-assignable nodes**

```bash
oc get nodes -l k8s.ovn.org/egress-assignable
```

If this returns zero nodes, the check is a **FAIL**. At least one worker node must carry the `k8s.ovn.org/egress-assignable` label.

**2c. Per-node subnet annotation (run for each worker node)**

```bash
oc get node <NODE_NAME> -o jsonpath='{.metadata.annotations.k8s\.ovn\.org/node-subnets}'
```

**2d. AWS only — ENI annotation (run for each egress-assignable node)**

```bash
oc get node <NODE_NAME> -o jsonpath='{.metadata.annotations.cloud\.network\.openshift\.io/egress-ipconfig}'
```

This returns JSON with `interface` (ENI ID), `ifaddr.ipv4` (subnet CIDR), and `capacity.ipv4` (max additional IPs).

**2e. AWS guard — no control plane nodes labeled for egress**

```bash
oc get nodes -l node-role.kubernetes.io/master,k8s.ovn.org/egress-assignable
```

This MUST return `No resources found`. If any control plane node is listed, it is a **FAIL** — EgressIP must not be assigned to control plane nodes on AWS (ENI secondary IP limits and cluster stability).

**2f. AWS capacity check**

Parse `capacity.ipv4` from the egress-ipconfig annotation for each egress-assignable node. Cross-reference with the number of EgressIPs currently assigned to that node:

```bash
oc get egressip -A -o json | jq -r '.items[] | select(.status.items != null) | .status.items[] | "\(.node) \(.egressIP)"'
```

Compare the count of assigned IPs per node against the `capacity.ipv4` value. If the count equals or exceeds capacity, the node cannot accept more EgressIPs.

### Pass / Fail Criteria

| Condition | Result |
|-----------|--------|
| At least one node has `k8s.ovn.org/egress-assignable` label | **PASS** |
| Zero nodes have the label | **FAIL** — No egress-assignable nodes. Label at least one worker node. |
| (AWS) No control plane nodes have `egress-assignable` label | **PASS** |
| (AWS) Control plane node has `egress-assignable` label | **FAIL** — Remove the label from control plane nodes. |
| (AWS) At least one egress-assignable node has remaining ENI capacity > 0 | **PASS** |
| (AWS) All egress-assignable nodes are at ENI capacity | **FAIL** — No room for additional EgressIPs. |

### Output File Schema

Save to `collected-data/node-inventory.yaml`:

```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
node_inventory:
  timestamp: "<ISO-8601>"
  total_nodes: <int>
  worker_nodes: <int>
  egress_assignable_nodes: <int>
  nodes:
    - name: "<node name>"
      roles: ["worker"]
      ready: true
      internal_ip: "<IP>"
      node_subnets: "<e.g., 10.128.2.0/23>"
      egress_assignable: true
      # AWS-only fields:
      eni_id: "<eni-xxxx>"
      eni_subnet_cidr: "<e.g., 10.0.1.0/24>"
      eni_capacity_ipv4: <int>
      assigned_egress_ips: <int>
      remaining_capacity: <int>
  aws_guard:
    control_plane_labeled: false
    control_plane_labeled_nodes: []
  overall: "PASS|FAIL"
  failures: []
```

---

## Step 3: Network Topology Capture

### Purpose

Capture the full network topology — CIDRs, per-node subnets, existing EgressIP objects, EgressFirewall rules, and User-Defined Networks — to inform diagram generation and conflict analysis.

### Commands

**3a. Cluster network configuration**

```bash
oc get network.config.openshift.io cluster -o yaml
```

Extract `clusterNetwork[].cidr`, `clusterNetwork[].hostPrefix`, `serviceNetwork[]`, and `externalIP` policy.

**3b. Per-node subnets (all nodes)**

```bash
oc get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.metadata.annotations.k8s\.ovn\.org/node-subnets}{"\n"}{end}'
```

> **Important:** Use the `k8s.ovn.org/node-subnets` annotation. Do NOT use `hostsubnet` — that is an OpenShift SDN concept and does not exist in OVN-Kubernetes clusters.

**3c. Existing EgressIP objects**

```bash
oc get egressip -A -o yaml
```

**3d. EgressFirewall rules**

```bash
oc get egressfirewall -A -o yaml
```

Check for `Deny` rules. EgressFirewall rules are evaluated AFTER SNAT, so a deny rule targeting the EgressIP's destination CIDR will block traffic even after EgressIP is working.

**3e. User-Defined Networks (UDN)**

```bash
oc get userdefinednetwork -A 2>/dev/null
```

If UDN objects exist, note that:
- The logical router name changes from `GR_<node>` to `GR_<network>_<node>`
- The reroute policy priority changes to 95 (instead of 100 for the default network)
- EgressIP and UDN interaction requires OCP 4.17+

### Pass / Fail Criteria

| Condition | Result |
|-----------|--------|
| Network topology captured successfully | **PASS** |
| EgressFirewall deny rules exist that may block planned EgressIP destinations | **WARNING** — Note in report for review |
| UDN objects exist | **WARNING** — Note UDN interaction effects in report |

### Output File Schema

Save to `collected-data/network-topology.yaml`:

```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
network_topology:
  timestamp: "<ISO-8601>"
  cluster_network:
    - cidr: "<e.g., 10.128.0.0/14>"
      host_prefix: 23
  service_network:
    - "<e.g., 172.30.0.0/16>"
  node_subnets:
    - node: "<node name>"
      subnet: "<e.g., 10.128.2.0/23>"
  existing_egress_ips:
    - name: "<EgressIP object name>"
      namespace_selector:
        match_labels: {}
      pod_selector:
        match_labels: {}
      egress_ips:
        - "<IP>"
      status:
        - node: "<assigned node>"
          egress_ip: "<IP>"
  egress_firewalls:
    - namespace: "<namespace>"
      rules:
        - type: "Allow|Deny"
          to:
            cidr_selector: "<CIDR>"
          # or:
          to:
            dns_name: "<domain>"
  user_defined_networks:
    - name: "<UDN name>"
      namespace: "<namespace>"
      topology: "<Layer2|Layer3>"
  warnings:
    - "<description of any EgressFirewall deny rules or UDN interactions>"
  overall: "PASS|WARNING"
```

---

## Step 4: Node Reachability Probe Check

### Purpose

OVN-Kubernetes probes egress-assignable nodes by sending a TCP SYN to port 9 and expecting an ICMP "port unreachable" (or TCP RST) response. If the node silently drops the probe (no response), OVN marks the node as unreachable and will NEVER assign an EgressIP to it. This is the single most common cause of EgressIP not working.

### Background

- The OVN master sends TCP SYN to port 9 on each egress-assignable node's primary IP.
- A well-behaved host kernel responds with ICMP destination unreachable (type 3, code 3) or TCP RST because nothing listens on port 9.
- If a firewall silently drops the packet, OVN gets no response within `reachabilityTotalTimeoutSeconds` and marks the node unreachable.
- Default timeout is 1 second (if the field is absent from the operator config).

### Commands

**4a. Check reachabilityTotalTimeoutSeconds (from Step 1 data)**

Review the value captured in Step 1:

| Value | Interpretation |
|-------|---------------|
| Absent | Default = 1 second. Normal. |
| 1-60 | Explicitly configured. Normal. |
| 0 | **WARNING** — Probes are disabled. EgressIP assignment works but failover on node failure will not function. |

**4b. Bare metal — check firewall rules**

> **⛔ CLUSTER MODIFICATION — `oc debug node/` creates a temporary privileged pod**
> Each `oc debug node/` command creates a short-lived privileged debug pod on the target node. The pod runs the specified command and is automatically deleted when done.
> **What changes:** A temporary pod is created and destroyed. No persistent changes to the node. However, this requires the `system:node-debugger` ClusterRole and creates a pod with host access.
> **Action:** Inform the user that debug pods will be created on the specified nodes, and get approval before running.

For each egress-assignable node:

```bash
oc debug node/<NODE_NAME> -- chroot /host firewall-cmd --list-all
```

```bash
oc debug node/<NODE_NAME> -- chroot /host iptables -L INPUT -n -v | grep -E 'port 9|icmp'
```

Look for:
- **PASS:** No rule blocking incoming TCP to port 9. No rule blocking outgoing ICMP unreachable.
- **FAIL:** A firewall rule drops TCP traffic to port 9 or blocks ICMP unreachable responses.

**4c. AWS — security group check**

On AWS, the node's security group must allow ICMP unreachable responses. Claude cannot run `aws` CLI directly — generate these as hand-off commands for the customer or their AWS admin:

```bash
# Get the security group IDs from the node's EC2 instance
# Replace <INSTANCE_ID> with the EC2 instance ID from the Machine object
aws ec2 describe-instances --instance-ids <INSTANCE_ID> \
  --query 'Reservations[].Instances[].SecurityGroups[].GroupId' --output text
```

```bash
# Check if ICMP unreachable is allowed in the security group
aws ec2 describe-security-groups --group-ids <SG_ID> \
  --query 'SecurityGroups[].IpPermissions[?IpProtocol==`icmp`]'
```

> **⛔ INFRASTRUCTURE MODIFICATION — Modifying AWS Security Group**
> The command below adds an ICMP ingress rule to the node's security group. This is an AWS infrastructure change.
> **What changes:** A new inbound rule allowing ICMP type 3 (unreachable) from the VPC CIDR is added to the specified security group. This enables OVN health probes to detect the node.
> **Reversible:** Yes — `aws ec2 revoke-security-group-ingress` with the same parameters.
> **Action:** This is a HAND-OFF command for the customer to run. Present it with full explanation and let the customer decide whether to execute it.

```bash
# If ICMP is not allowed, add the rule (CUSTOMER EXECUTES — not Claude):
aws ec2 authorize-security-group-ingress --group-id <SG_ID> \
  --ip-permissions IpProtocol=icmp,FromPort=3,ToPort=3,IpRanges='[{CidrIp=<VPC_CIDR>,Description="Allow ICMP unreachable for OVN EgressIP probes"}]'
```

**4d. If oc debug is unavailable**

If the identity lacks `debug nodes` permission (caught in Step 0) or if debug pods fail to schedule, provide these commands as a manual hand-off for the customer to run directly on each egress-assignable node:

```bash
# Run on the node directly (SSH or console):
firewall-cmd --list-all
iptables -L INPUT -n -v | grep -E 'port 9|icmp'
ss -tlnp | grep ':9 '
```

### Pass / Fail Criteria

| Condition | Result |
|-----------|--------|
| `reachabilityTotalTimeoutSeconds` absent or 1-60 | **PASS** |
| `reachabilityTotalTimeoutSeconds` is 0 | **WARNING** — Probes disabled |
| (Bare metal) No firewall rules blocking TCP:9 or ICMP unreachable | **PASS** |
| (Bare metal) Firewall silently drops TCP:9 | **FAIL** — EgressIP will never be assigned to this node |
| (AWS) Security group allows ICMP type 3 | **PASS** |
| (AWS) Security group blocks ICMP | **FAIL** — Provide remediation command |

### Output File Schema

Save to `collected-data/reachability-check.yaml`:

```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
reachability_check:
  timestamp: "<ISO-8601>"
  reachability_timeout_seconds: <int or "absent">
  reachability_timeout_status: "PASS|WARNING"
  nodes:
    - name: "<node name>"
      platform_check_method: "oc-debug|manual-handoff"
      tcp_port_9_open: "not-listening (correct)"
      firewall_drops_tcp9: false
      icmp_unreachable_allowed: true
      status: "PASS|FAIL"
      notes: "<any relevant detail>"
  # AWS-only:
  aws_security_group_handoff:
    - sg_id: "<sg-xxxx>"
      icmp_allowed: "true|false|unknown-needs-verification"
      remediation_command: "<aws CLI command if needed>"
  overall: "PASS|FAIL|WARNING"
  failures: []
```

---

## Step 5: Platform-Specific Checks

### Purpose

Run checks that are specific to the cluster's infrastructure platform. AWS and bare metal have fundamentally different EgressIP mechanisms.

---

### AWS Path

On AWS, EgressIP works by assigning a secondary private IP to the node's ENI via the AWS API. The IP must come from the same VPC subnet as the ENI.

**5a. Parse egress-ipconfig annotation**

For each egress-assignable node:

```bash
oc get node <NODE_NAME> -o jsonpath='{.metadata.annotations.cloud\.network\.openshift\.io/egress-ipconfig}' | jq .
```

Extract:
- `interface` — the ENI ID (e.g., `eni-0abc123def456`)
- `ifaddr.ipv4` — the subnet CIDR the ENI sits in (e.g., `10.0.1.0/24`)
- `capacity.ipv4` — max number of additional secondary IPs this ENI can hold

**5b. Verify planned EgressIP falls within the node's subnet CIDR**

If the customer has a planned EgressIP address, confirm it falls within the `ifaddr.ipv4` subnet of at least one egress-assignable node.

Example validation (conceptual):
- Planned EgressIP: `10.0.1.55`
- Node's ENI subnet: `10.0.1.0/24`
- Result: `10.0.1.55` is within `10.0.1.0/24` — **PASS**

If the planned EgressIP is NOT within any egress-assignable node's subnet, it will never be assigned. This is a **FAIL**.

**5c. Machine API subnet metadata**

```bash
oc get machines -n openshift-machine-api -o yaml
```

Cross-reference the subnet IDs from Machine objects with the ENI annotation to confirm consistency.

**5d. Generate hand-off AWS CLI commands**

Claude cannot run `aws` CLI. Generate these for the customer:

```bash
# Describe the ENI to verify subnet and available IPs
aws ec2 describe-network-interfaces --network-interface-ids <ENI_ID> \
  --query 'NetworkInterfaces[].{ENI:NetworkInterfaceId,SubnetId:SubnetId,PrivateIps:PrivateIpAddresses[].PrivateIpAddress,AvailableIps:AvailableIpAddressCount}'
```

```bash
# Describe security groups attached to the ENI
aws ec2 describe-network-interfaces --network-interface-ids <ENI_ID> \
  --query 'NetworkInterfaces[].Groups[].{GroupId:GroupId,GroupName:GroupName}'
```

```bash
# Check the route table for the node's subnet
aws ec2 describe-route-tables \
  --filters "Name=association.subnet-id,Values=<SUBNET_ID>" \
  --query 'RouteTables[].Routes[].{Destination:DestinationCidrBlock,Target:GatewayId,NAT:NatGatewayId}'
```

---

### Bare Metal Path

On bare metal, EgressIP works by configuring the IP directly on the node's network interface using gratuitous ARP (GARP) to announce it on the L2 segment. The IP must be routable on the node's local network.

**5e. NIC configuration**

For each egress-assignable node:

```bash
oc debug node/<NODE_NAME> -- chroot /host ip addr show
```

Identify the primary interface, its IP, and the subnet. The planned EgressIP must be in the same L2 broadcast domain.

**5f. Routing table**

```bash
oc debug node/<NODE_NAME> -- chroot /host ip route show
```

Confirm there is a route for the EgressIP's subnet via the expected interface.

**5g. ARP duplicate detection**

If the customer has a planned EgressIP address, verify it is not already in use on the network:

```bash
oc debug node/<NODE_NAME> -- chroot /host arping -c 3 -D <PLANNED_EGRESS_IP>
```

- **PASS:** `0 response(s)` — the IP is not in use.
- **FAIL:** `1 response(s)` or more — the IP is already claimed by another device.

**5h. If oc debug is unavailable — manual hand-off**

Provide these commands for the customer to run directly on each egress-assignable node:

```bash
# Run on the node directly:
ip addr show
ip route show
arping -c 3 -D <PLANNED_EGRESS_IP>
```

### Pass / Fail Criteria

| Condition | Result |
|-----------|--------|
| (AWS) Planned EgressIP is within at least one egress-assignable node's ENI subnet | **PASS** |
| (AWS) Planned EgressIP is outside all node ENI subnets | **FAIL** |
| (AWS) ENI capacity available for new EgressIP | **PASS** |
| (AWS) ENI at capacity | **FAIL** |
| (Bare metal) arping shows 0 responses (IP not in use) | **PASS** |
| (Bare metal) arping shows responses (IP conflict) | **FAIL** |
| (Bare metal) Primary interface and route confirmed | **PASS** |

### Output File Schema

Save to `collected-data/platform-checks.yaml`:

```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
platform_checks:
  timestamp: "<ISO-8601>"
  platform: "AWS|BareMetal"
  # AWS fields:
  aws:
    nodes:
      - name: "<node name>"
        eni_id: "<eni-xxxx>"
        eni_subnet_cidr: "<CIDR>"
        eni_capacity_ipv4: <int>
        assigned_egress_ips: <int>
        remaining_capacity: <int>
        planned_egressip_in_subnet: true
    machine_api_subnets:
      - machine: "<machine name>"
        subnet_id: "<subnet-xxxx>"
    handoff_commands_generated: true
  # Bare metal fields:
  bare_metal:
    nodes:
      - name: "<node name>"
        primary_interface: "<e.g., ens192>"
        primary_ip: "<IP>"
        primary_subnet: "<CIDR>"
        routes_ok: true
        arping_result: "no-conflict|conflict|not-tested"
        planned_egressip: "<IP or not-specified>"
    oc_debug_available: true
  overall: "PASS|FAIL"
  failures: []
```

---

## Step 6: IP Address & Namespace Validation

### Purpose

Confirm the planned EgressIP address is not already claimed by another EgressIP object, and that the target namespace (and optional pod selector) actually matches workloads.

### Commands

**6a. Check EgressIP not already claimed**

```bash
oc get egressip -A -o json | jq -r '.items[].spec.egressIPs[]'
```

Compare the planned EgressIP against this list. If the IP appears, it is a **FAIL** — the IP is already in use by another EgressIP object.

**6b. Validate namespace labels match planned namespaceSelector**

If the customer has a planned `namespaceSelector`, verify the target namespace carries the required labels:

```bash
oc get namespace <NAMESPACE_NAME> --show-labels
```

Example: If the planned namespaceSelector is `matchLabels: { env: production }`, the namespace must have the label `env=production`.

**6c. If podSelector is planned — verify matching pods exist**

If the planned EgressIP object includes a `podSelector`, verify pods matching that selector exist in the target namespace:

```bash
oc get pods -n <NAMESPACE_NAME> -l <LABEL_KEY>=<LABEL_VALUE>
```

If no pods match, the EgressIP will be created but will have no effect — this is a **WARNING**.

### Pass / Fail Criteria

| Condition | Result |
|-----------|--------|
| Planned EgressIP is not in the existing EgressIP list | **PASS** |
| Planned EgressIP is already claimed | **FAIL** — IP conflict with existing EgressIP object |
| Target namespace has labels matching the planned namespaceSelector | **PASS** |
| Target namespace is missing required labels | **FAIL** — Add labels before applying EgressIP |
| (If podSelector) Matching pods exist | **PASS** |
| (If podSelector) No matching pods | **WARNING** — EgressIP will have no effect |

### Output File Schema

Save to `collected-data/ip-validation.yaml`:

```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
ip_validation:
  timestamp: "<ISO-8601>"
  planned_egress_ip: "<IP or not-specified>"
  existing_egress_ips:
    - "<IP>"
  ip_conflict: false
  target_namespace: "<namespace>"
  namespace_labels:
    key: "value"
  planned_namespace_selector:
    match_labels:
      key: "value"
  namespace_selector_match: true
  planned_pod_selector:
    match_labels:
      key: "value"
  pod_selector_match: true
  matching_pod_count: <int>
  overall: "PASS|FAIL|WARNING"
  failures: []
  warnings: []
```

---

## Step 7: Generate Diagrams and Reports

### Purpose

Produce visual HTML diagrams and reports using actual collected cluster data. All outputs are self-contained HTML files that can be opened directly in any browser — no extensions or external tools required.

### Output Format

> **All diagrams and reports MUST be generated as HTML files** following the design language in `diagrams/current-state.html` (dark theme, monospace fonts, color-coded nodes/flows/badges). Mermaid `.md` files may also be generated as a secondary format, but HTML is the primary deliverable.
>
> **How to view:** Open the `.html` files directly in a web browser. No server, no extensions, no internet connection required — fully self-contained.

### Design Language

Follow the established HTML style from `diagrams/`:
- **Background:** `#0f1117` (dark)
- **Text:** `#e0e0e0` (light gray), `#fff` (headings)
- **Node cards:** Rounded corners, border-coded by role — `#b8860b` (control plane), `#2e7d32` (worker), `#1565c0` (egress node)
- **Flow diagrams:** Color-coded boxes — pod (indigo), OVN (gray), SNAT (green), NAT GW (amber), internet (red), reroute (purple), exempt (teal)
- **Tables:** Monospace font, dark rows, hover highlight
- **Badges:** Uppercase, small, color-coded (`CONTROL PLANE`, `WORKER`, `EGRESS-ASSIGNABLE`, `PASS`, `FAIL`)
- **Font:** `-apple-system, BlinkMacSystemFont, 'Segoe UI'` for text, `'SF Mono', 'Fira Code', monospace` for data

### Diagram 1: Current State

Save to `diagrams/current-state.html` (and optionally `diagrams/current-state.md`):

This diagram shows:
- All nodes (workers, control plane) with their pod CIDRs
- The default egress path: `Pod` -> `Logical Switch (LS)` -> `Gateway Router (GR_<node>)` -> `SNAT to node IP` -> `External`
- Any EgressFirewall rules that apply

Template structure (populate with actual data from collected-data files):

```markdown
# Current Network Topology — Before EgressIP

> Open in VS Code with Mermaid extension or paste into mermaid.live

\```mermaid
graph LR
    subgraph Cluster ["OCP Cluster — <CLUSTER_VERSION>"]
        subgraph Node1 ["<NODE1_NAME> (worker, egress-assignable)"]
            Pod1["Pods<br/><NODE1_SUBNET>"]
            LS1["Logical Switch"]
            GR1["GR_<NODE1_NAME>"]
        end
        subgraph Node2 ["<NODE2_NAME> (worker)"]
            Pod2["Pods<br/><NODE2_SUBNET>"]
            LS2["Logical Switch"]
            GR2["GR_<NODE2_NAME>"]
        end
    end

    Pod1 --> LS1 --> GR1 -->|"SNAT to <NODE1_IP>"| External["External Network"]
    Pod2 --> LS2 --> GR2 -->|"SNAT to <NODE2_IP>"| External

    subgraph EgressFirewall ["EgressFirewall Rules"]
        EF1["<NAMESPACE>: <RULE_SUMMARY>"]
    end

    style Node1 fill:#e8f5e9
    style Node2 fill:#fff3e0
\```
```

### Diagram 2: EgressIP Enabled

Save to `diagrams/egressip-enabled.html` (and optionally `diagrams/egressip-enabled.md`):

This diagram shows:
- Same topology as above, plus:
- The EgressIP assignment on the designated egress node
- The reroute policy (priority 100 on default network) that redirects matching pods to the egress node
- SNAT to the EgressIP address instead of the node IP
- East-west traffic exemption (priority 102) — pod-to-pod traffic within the cluster is NOT redirected
- AWS: secondary IP on ENI, or Bare metal: GARP announcement

Template structure (populate with actual data):

```markdown
# Network Topology — With EgressIP Enabled

> Open in VS Code with Mermaid extension or paste into mermaid.live

\```mermaid
graph LR
    subgraph Cluster ["OCP Cluster — <CLUSTER_VERSION>"]
        subgraph Node1 ["<NODE1_NAME> (egress node)"]
            Pod1["Pods<br/><NODE1_SUBNET>"]
            LS1["Logical Switch"]
            GR1["GR_<NODE1_NAME>"]
            EIP["EgressIP: <EGRESS_IP>"]
        end
        subgraph Node2 ["<NODE2_NAME> (source pods)"]
            Pod2["Matching Pods<br/>namespace: <NS>"]
            LS2["Logical Switch"]
            GR2["GR_<NODE2_NAME>"]
        end
    end

    Pod2 -->|"1. Pod egress traffic"| LS2
    LS2 -->|"2. Reroute policy<br/>priority 100"| GR1
    GR1 -->|"3. SNAT to <EGRESS_IP>"| External["External Network"]

    Pod1 -->|"East-west (priority 102)<br/>NOT redirected"| LS1 --> GR1_local["Normal routing"]

    %% Platform-specific
    EIP -.->|"<AWS: Secondary IP on ENI | BM: GARP>"| External

    style Node1 fill:#e3f2fd
    style Node2 fill:#fff3e0
    style EIP fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px

    %% If UDN exists:
    %% Note: Router is GR_<network>_<node>, reroute priority is 95
\```
```

---

## Step 7b: External Test Node Setup Guide

### Purpose

To verify EgressIP is working, you need an endpoint **outside the OCP cluster** that can report the source IP of incoming requests. This section guides the setup of an external test node.

### Why You Need This

Without an external test node, you cannot confirm:
- The source IP actually changes from the node IP to the EgressIP
- Traffic from different namespaces uses different EgressIPs
- EgressIP failover changes the source IP correctly

### Option A: AWS — Launch an EC2 instance in the same VPC (Recommended for AWS clusters)

> **⛔ INFRASTRUCTURE MODIFICATION — Creating AWS EC2 instance**
> This creates a new EC2 instance in the cluster's VPC. It incurs AWS charges (t3.micro ~$0.01/hr).
> **Reversible:** Yes — `aws ec2 terminate-instances --instance-ids <ID>`
> **Action:** Get explicit approval from the user before creating.

**Step 1: Discover the cluster's VPC and a public subnet**

These values come from the cluster — do not assume them:

```bash
# Get the VPC ID (from any cluster node's instance)
INSTANCE_ID=$(oc get machines -n openshift-machine-api -o jsonpath='{.items[0].status.providerStatus.instanceId}')
VPC_ID=$(aws ec2 describe-instances --instance-ids $INSTANCE_ID --query 'Reservations[].Instances[].VpcId' --output text)
echo "VPC: $VPC_ID"

# Get a public subnet in the same VPC
PUBLIC_SUBNET=$(aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" "Name=map-public-ip-on-launch,Values=true" --query 'Subnets[0].SubnetId' --output text)
echo "Public subnet: $PUBLIC_SUBNET"

# Get the VPC CIDR (for security group rules)
VPC_CIDR=$(aws ec2 describe-vpcs --vpc-ids $VPC_ID --query 'Vpcs[0].CidrBlock' --output text)
echo "VPC CIDR: $VPC_CIDR"
```

**Step 2: Create a security group and EC2 instance**

```bash
# Create security group
SG_ID=$(aws ec2 create-security-group --group-name egressip-test-node --description "EgressIP test external node" --vpc-id $VPC_ID --query 'GroupId' --output text)
aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 8080 --cidr $VPC_CIDR
aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 22 --cidr 0.0.0.0/0

# Find latest Amazon Linux AMI
AMI_ID=$(aws ec2 describe-images --owners amazon --filters "Name=name,Values=al2023-ami-2023*-x86_64" "Name=state,Values=available" --query 'Images | sort_by(@, &CreationDate) | [-1].ImageId' --output text)

# Create key pair
aws ec2 create-key-pair --key-name egressip-test-key --query 'KeyMaterial' --output text > /tmp/egressip-test-key.pem
chmod 600 /tmp/egressip-test-key.pem

# Launch instance with user-data that starts an HTTP server returning caller's IP
cat > /tmp/egressip-test-userdata.sh << 'USERDATA'
#!/bin/bash
yum install -y python3
cat > /home/ec2-user/server.py << 'PYEOF'
from http.server import HTTPServer, BaseHTTPRequestHandler
import json, datetime
class IPHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        response = json.dumps({"your_ip": self.client_address[0], "timestamp": datetime.datetime.utcnow().isoformat(), "message": "EgressIP test server"})
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.end_headers()
        self.wfile.write(response.encode())
    def log_message(self, format, *args):
        print(f"{self.client_address[0]} - {args[0]}")
HTTPServer(("0.0.0.0", 8080), IPHandler).serve_forever()
PYEOF
nohup python3 /home/ec2-user/server.py > /home/ec2-user/server.log 2>&1 &
USERDATA

INSTANCE_ID=$(aws ec2 run-instances --image-id $AMI_ID --instance-type t3.micro --key-name egressip-test-key --security-group-ids $SG_ID --subnet-id $PUBLIC_SUBNET --user-data file:///tmp/egressip-test-userdata.sh --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=egressip-test-node}]' --query 'Instances[0].InstanceId' --output text)
echo "Instance: $INSTANCE_ID"

# Wait for it to be ready
aws ec2 wait instance-status-ok --instance-ids $INSTANCE_ID

# Get its private IP
TEST_NODE_IP=$(aws ec2 describe-instances --instance-ids $INSTANCE_ID --query 'Reservations[].Instances[].PrivateIpAddress' --output text)
echo "External test node IP: $TEST_NODE_IP"
```

**Step 3: Test connectivity from a pod**

```bash
oc exec -n <NAMESPACE> <POD> -- curl -s --max-time 10 http://$TEST_NODE_IP:8080
```

The response `your_ip` field shows what source IP the external node sees.

### Option B: Bare metal / vSphere — Use an existing VM or machine outside the cluster

If you already have a VM or machine that:
- Is reachable from the cluster nodes (same network segment or routed)
- Can run a simple HTTP server

**Set up the test server on that machine:**

```bash
# Install Python 3 if not present
# Then run:
python3 -c '
from http.server import HTTPServer, BaseHTTPRequestHandler
import json, datetime
class H(BaseHTTPRequestHandler):
    def do_GET(self):
        r = json.dumps({"your_ip": self.client_address[0], "timestamp": datetime.datetime.utcnow().isoformat()})
        self.send_response(200)
        self.send_header("Content-Type","application/json")
        self.end_headers()
        self.wfile.write(r.encode())
HTTPServer(("0.0.0.0", 8080), H).serve_forever()
'
```

Then test from a pod:

```bash
oc exec -n <NAMESPACE> <POD> -- curl -s --max-time 10 http://<VM_IP>:8080
```

### Option C: No external node available — use a public service

If you cannot set up an external node, use a public IP echo service:

```bash
oc exec -n <NAMESPACE> <POD> -- curl -s --max-time 10 http://ifconfig.me
```

> **Limitation:** On AWS, traffic to the public internet goes through a NAT gateway, which masks the source IP. You will see the NAT gateway's IP, NOT the EgressIP. This option only works on bare metal or when the cluster has direct internet access without NAT.

### Cleanup (AWS)

```bash
aws ec2 terminate-instances --instance-ids $INSTANCE_ID
aws ec2 delete-security-group --group-id $SG_ID
aws ec2 delete-key-pair --key-name egressip-test-key
```

---

## Step 8: Summary Report

### Purpose

Generate a consolidated pass/fail readiness report with all findings, blockers, warnings, and ready-to-apply commands.

### Output File

Generate as **HTML** following the same dark-theme design language used in `diagrams/`.

Save to `collected-data/pre-requisite-report.html` (primary) and optionally `collected-data/pre-requisite-report.md` (secondary plain-text).

The HTML report should include:
- Header with cluster URL, OCP version, platform, timestamp
- Color-coded pass/fail/warning badges for each check
- Tables with monospace data columns
- Blockers section (red-highlighted)
- Warnings section (amber-highlighted)
- Ready-to-apply commands in styled code blocks
- Sensitivity banner at the top

The report should be a self-contained HTML file viewable in any browser.

The following is the content structure (adapt to HTML format):

```markdown
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted

# EgressIP Pre-Requisite Report

**Cluster:** <CLUSTER_URL>
**Version:** <OCP_VERSION>
**Platform:** <AWS|BareMetal>
**Generated:** <ISO-8601 timestamp>
**Runbook:** 01-pre-requisite-check

---

## Readiness Summary

| # | Check | Status | Notes |
|---|-------|--------|-------|
| 0 | RBAC permissions | PASS/FAIL | |
| 1 | CNI is OVN-Kubernetes | PASS/FAIL | |
| 1 | OCP version >= 4.12 | PASS/FAIL | |
| 2 | Egress-assignable nodes exist | PASS/FAIL | <count> nodes labeled |
| 2 | (AWS) No control plane nodes labeled | PASS/FAIL/N/A | |
| 2 | (AWS) ENI capacity available | PASS/FAIL/N/A | |
| 4 | Reachability probes | PASS/FAIL/WARNING | timeout=<value> |
| 4 | Firewall allows TCP:9 / ICMP unreachable | PASS/FAIL | |
| 5 | (AWS) EgressIP within ENI subnet | PASS/FAIL/N/A | |
| 5 | (BM) IP not in use (arping) | PASS/FAIL/N/A | |
| 6 | No IP conflict with existing EgressIP | PASS/FAIL | |
| 6 | Namespace labels match selector | PASS/FAIL | |
| 3 | EgressFirewall compatibility | PASS/WARNING | |
| 3 | UDN interaction | PASS/WARNING/N/A | |

---

## Blockers

<!-- List all FAIL items with details and remediation steps -->

1. **<Check name>** — <Description of failure>
   - **Remediation:** <Specific steps to fix>

---

## Warnings

<!-- List all WARNING items -->

1. **<Check name>** — <Description of warning>
   - **Impact:** <What happens if not addressed>

---

## Ready-to-Apply Commands

> **ALL commands in this section are CLUSTER MODIFICATIONS. Do NOT execute any of them without explicit user approval.**

### Label nodes for egress (if not already labeled)

> **⛔ CLUSTER MODIFICATION — Adding label to worker node**
> This adds the `k8s.ovn.org/egress-assignable` label to the specified worker node.
> **What changes:** The node becomes eligible for EgressIP assignment. OVN-Kubernetes will start sending health probes (TCP port 9) to this node. No traffic is affected until an EgressIP CR is also created.
> **Reversible:** Yes — `oc label node <NODE_NAME> k8s.ovn.org/egress-assignable-`
> **Action:** Tell the user exactly which node(s) will be labeled and get approval.

\```bash
oc label node <NODE_NAME> k8s.ovn.org/egress-assignable=""
\```

### Label target namespace (if not already labeled)

> **⛔ CLUSTER MODIFICATION — Adding label to namespace**
> This adds a label to the target namespace so the EgressIP namespaceSelector can match it.
> **What changes:** A metadata label is added. No traffic impact until an EgressIP CR is also created.
> **Reversible:** Yes — `oc label namespace <NAMESPACE> <LABEL_KEY>-`
> **Action:** Tell the user exactly which namespace and label, and get approval.

\```bash
oc label namespace <NAMESPACE> <LABEL_KEY>=<LABEL_VALUE>
\```

### EgressIP Custom Resource

\```yaml
apiVersion: k8s.ovn.org/v1
kind: EgressIP
metadata:
  name: <EGRESSIP_NAME>
spec:
  egressIPs:
    - "<EGRESS_IP_ADDRESS>"
  namespaceSelector:
    matchLabels:
      <LABEL_KEY>: "<LABEL_VALUE>"
  # Optional podSelector:
  # podSelector:
  #   matchLabels:
  #     <POD_LABEL_KEY>: "<POD_LABEL_VALUE>"
\```

> **⛔ CLUSTER MODIFICATION — Creating EgressIP Custom Resource**
> This creates the EgressIP object which **immediately changes cluster networking behavior**.
> **What changes:**
> - OVN-Kubernetes assigns the EgressIP to an egress-assignable node
> - On AWS: the IP is added as a secondary private IP to the node's ENI
> - All pods in the matching namespace will have their external traffic SNATed to the EgressIP instead of the node IP
> - **This affects production traffic immediately upon creation**
> **Reversible:** Yes — `oc delete egressip <EGRESSIP_NAME>` (traffic reverts to node IP SNAT)
> **Action:** Tell the user exactly:
> 1. Which IP address will be assigned as the EgressIP
> 2. Which node will host it
> 3. Which namespace(s) and pod(s) will be affected
> 4. That all external traffic from those pods will change source IP immediately
>
> **Get explicit approval before applying.**

\```bash
oc apply -f egressip.yaml
\```

---

## Next Steps

- If all checks PASS: proceed to enable EgressIP using the commands above (with user approval at each step)
- If any checks FAIL: address blockers above and re-run this runbook
- If only WARNINGs: proceed with caution, document accepted risks
```

---

## Step 8b: Interactive EgressIP Setup

### Purpose

If all pre-requisite checks pass and the user wants to enable EgressIP, guide them through setup interactively. Ask questions to understand their requirements, generate the exact `oc` commands, let the user execute them (or execute with approval), then validate each step.

### Question 1: Which namespace(s) need EgressIP?

Ask the user:
> "Which namespace(s) should use EgressIP? I'll check that they exist and have the right labels."

Validate each namespace exists:
```bash
oc get namespace <NAMESPACE> --show-labels
```

If the namespace doesn't have a suitable label for the namespaceSelector, suggest adding one:

> **⛔ CLUSTER MODIFICATION — Adding label to namespace `<NAMESPACE>`**
> ```bash
> oc label namespace <NAMESPACE> egress=enabled
> ```

### Question 2: What EgressIP address(es)?

Ask the user:
> "What IP address do you want to use as the EgressIP? It must be in the same subnet as one of the egress-assignable worker nodes."

Show them the available subnets from Step 2:
```bash
# Recap available worker subnets
for node in $(oc get nodes -l k8s.ovn.org/egress-assignable -o jsonpath='{.items[*].metadata.name}'); do
  SUBNET=$(oc get node $node -o jsonpath='{.metadata.annotations.cloud\.network\.openshift\.io/egress-ipconfig}' 2>/dev/null | jq -r '.[0].ifaddr.ipv4 // empty')
  NODE_IP=$(oc get node $node -o jsonpath='{.status.addresses[?(@.type=="InternalIP")].address}')
  echo "Node: $node | IP: $NODE_IP | Subnet: $SUBNET"
done
```

If the user doesn't have a specific IP, suggest one:
> "Based on the node subnet `<SUBNET>`, you could use an unused IP like `<SUGGESTED_IP>`. Want me to verify it's available?"

Verify the IP is not in use:
```bash
# Check no existing EgressIP uses it
oc get egressip -A -o json | jq -r '.items[].spec.egressIPs[]' | grep "<PROPOSED_IP>" && echo "CONFLICT" || echo "Available"
```

### Question 3: Which worker nodes should be egress-assignable?

Ask the user:
> "Which worker nodes should handle EgressIP traffic? I recommend at least 2 for high availability. Here are the available workers:"

```bash
oc get nodes -l node-role.kubernetes.io/worker -l '!node-role.kubernetes.io/master' -o wide --no-headers
```

If nodes are not already labeled:

> **⛔ CLUSTER MODIFICATION — Labeling node(s) as egress-assignable**
> This enables the node(s) to host EgressIP addresses. OVN will start health-probing these nodes.
> ```bash
> oc label node <NODE_1> k8s.ovn.org/egress-assignable=""
> oc label node <NODE_2> k8s.ovn.org/egress-assignable=""
> ```

### Question 4: Any podSelector needed?

Ask the user:
> "Should ALL pods in the namespace use the EgressIP, or only specific pods? If specific, what label identifies them?"

- **All pods:** No podSelector needed (default)
- **Specific pods:** Need a `podSelector.matchLabels` — verify matching pods exist:
  ```bash
  oc get pods -n <NAMESPACE> -l <LABEL_KEY>=<LABEL_VALUE> --no-headers
  ```

### Generate the EgressIP CR

Based on the answers above, generate the exact YAML:

```bash
cat << 'EOF'
apiVersion: k8s.ovn.org/v1
kind: EgressIP
metadata:
  name: <NAME>
spec:
  egressIPs:
    - "<EGRESS_IP>"
  namespaceSelector:
    matchLabels:
      <LABEL_KEY>: "<LABEL_VALUE>"
EOF
```

Present it to the user:
> "Here is the EgressIP configuration based on your answers. Review it carefully:"

Show the YAML and explain:
> - **egressIPs:** `<IP>` — this will be the source IP for all external traffic from the selected pods
> - **namespaceSelector:** matches namespace `<NS>` (label: `<KEY>=<VALUE>`)
> - **Expected assignment:** OVN will assign this to node `<NODE>` (subnet `<SUBNET>`)
> - **Impact:** All external traffic from matched pods will immediately change source IP

### Apply with approval

> **⛔ CLUSTER MODIFICATION — Creating EgressIP Custom Resource**
> **This changes production traffic immediately upon creation.**

```bash
oc apply -f - << 'EOF'
<generated YAML>
EOF
```

### Validate after applying

**Step V1: Check EgressIP assigned**
```bash
oc get egressip <NAME> -o json | jq '.status.items'
```
Expected: EgressIP appears with an assigned node. If `status.items` is empty, check:
- Node is labeled and reachable
- IP is in the correct subnet
- Check controller logs: `oc logs -n openshift-ovn-kubernetes -l app=ovnkube-node -c ovnkube-controller --since=2m | grep -i egress`

**Step V2: Check OVN SNAT programmed**
```bash
OVN_POD=$(oc get pods -n openshift-ovn-kubernetes -l app=ovnkube-node -o wide --no-headers | grep <ASSIGNED_NODE> | awk '{print $1}')
oc exec -n openshift-ovn-kubernetes $OVN_POD -c ovnkube-controller -- ovn-nbctl --no-leader-only show 2>&1 | grep -B1 -A3 "<EGRESS_IP>"
```
Expected: `snat` entry with the EgressIP as `external ip` and pod IP as `logical ip`.

**Step V3: Test with external node (if available)**

If an external test node was set up in Step 7b:
```bash
oc exec -n <NAMESPACE> <POD> -- curl -s --max-time 10 http://<EXTERNAL_NODE_IP>:8080
```
Expected: `your_ip` shows the EgressIP, not the node IP.

If no external node, test with comparison:
```bash
# From EgressIP namespace
oc exec -n <NAMESPACE> <POD> -- curl -s --max-time 10 http://ifconfig.me

# From a different namespace (no EgressIP)
oc exec -n default <OTHER_POD> -- curl -s --max-time 10 http://ifconfig.me
```
The IPs should be different (EgressIP vs node IP). On AWS with NAT gateway, both may show the NAT IP — use the external test node for definitive verification.

**Step V4: Save validation results**
```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
egressip_setup:
  timestamp: "<ISO-8601>"
  egressip_name: "<NAME>"
  egressip_address: "<IP>"
  assigned_node: "<NODE>"
  namespace: "<NAMESPACE>"
  validation:
    cr_assigned: <true|false>
    ovn_snat_present: <true|false>
    external_test: "<passed|failed|skipped>"
    source_ip_verified: "<EGRESS_IP|NODE_IP|NAT_IP>"
```

### If setup fails

If the EgressIP doesn't assign or traffic doesn't work after setup, switch to **Runbook 2 (Diagnostic Troubleshooting)** to diagnose the issue.

---

## Step 9: Checkpoint

### Purpose

Write a checkpoint file so that subsequent runbooks (or a re-run of this runbook) can resume from a known state.

### Output File Schema

Save to `collected-data/checkpoint.yaml`:

```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
checkpoint:
  runbook: "01-pre-requisite-check"
  completed_steps:
    - step: 0
      name: "RBAC Pre-check"
      status: "PASS|FAIL"
      timestamp: "<ISO-8601>"
    - step: 1
      name: "Cluster Login & Environment Detection"
      status: "PASS|FAIL"
      timestamp: "<ISO-8601>"
    - step: 2
      name: "Node Inventory"
      status: "PASS|FAIL"
      timestamp: "<ISO-8601>"
    - step: 3
      name: "Network Topology Capture"
      status: "PASS|WARNING"
      timestamp: "<ISO-8601>"
    - step: 4
      name: "Node Reachability Probe Check"
      status: "PASS|FAIL|WARNING"
      timestamp: "<ISO-8601>"
    - step: 5
      name: "Platform-Specific Checks"
      status: "PASS|FAIL"
      timestamp: "<ISO-8601>"
    - step: 6
      name: "IP Address & Namespace Validation"
      status: "PASS|FAIL|WARNING"
      timestamp: "<ISO-8601>"
    - step: 7
      name: "Generate Diagrams"
      status: "COMPLETE"
      timestamp: "<ISO-8601>"
    - step: 8
      name: "Summary Report"
      status: "COMPLETE"
      timestamp: "<ISO-8601>"
    - step: 9
      name: "Checkpoint"
      status: "COMPLETE"
      timestamp: "<ISO-8601>"
  cluster_url: "<CLUSTER_API_URL>"
  platform: "<AWS|BareMetal>"
  overall_status: "READY|NOT_READY|READY_WITH_WARNINGS"
  findings_summary:
    total_checks: <int>
    passed: <int>
    failed: <int>
    warnings: <int>
    blockers:
      - "<brief description of each blocker>"
    warnings_list:
      - "<brief description of each warning>"
  next_runbook: "02-egressip-enablement"
  last_updated: "<ISO-8601>"
```
