# OCP 4.20 EgressIP Diagnostic Runbooks — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build two Claude-driven diagnostic runbooks for OCP 4.20 EgressIP (OVN-Kubernetes), backed by a locally stored knowledge base fetched from official and community documentation.

**Architecture:** A flat documentation project — no application code. Markdown runbooks reference a local knowledge base of fetched docs. CLAUDE.md at the project root instructs Claude how to use the runbooks and knowledge base during live cluster sessions. All outputs go to `collected-data/` with sanitization rules enforced.

**Tech Stack:** Markdown, Mermaid diagrams, YAML (for collected data schemas), `oc` CLI commands (documented, not executed at build time)

**Spec:** `docs/superpowers/specs/2026-05-12-egressip-diagnostic-runbooks-design.md`

---

## Task 1: Initialize Project Structure and Git Repo

**Files:**
- Create: `knowledge-base/official-docs/.gitkeep`
- Create: `knowledge-base/troubleshooting/.gitkeep`
- Create: `knowledge-base/upstream/.gitkeep`
- Create: `knowledge-base/community/.gitkeep`
- Create: `runbooks/.gitkeep`
- Create: `diagrams/.gitkeep`
- Create: `collected-data/.gitkeep`
- Create: `.gitignore`

- [ ] **Step 1: Create all directories**

```bash
cd "/Users/tommycheung/Dev_local/Red Hat/OCP_4.20_egressIP_check"
mkdir -p knowledge-base/official-docs knowledge-base/troubleshooting knowledge-base/upstream knowledge-base/community runbooks diagrams collected-data
touch knowledge-base/official-docs/.gitkeep knowledge-base/troubleshooting/.gitkeep knowledge-base/upstream/.gitkeep knowledge-base/community/.gitkeep runbooks/.gitkeep diagrams/.gitkeep collected-data/.gitkeep
```

- [ ] **Step 2: Create .gitignore**

Write `.gitignore`:

```
# Never commit collected customer data
collected-data/*
!collected-data/.gitkeep

# OS files
.DS_Store
```

- [ ] **Step 3: Initialize git repo and commit**

```bash
cd "/Users/tommycheung/Dev_local/Red Hat/OCP_4.20_egressIP_check"
git init
git add .
git commit -m "chore: initialize project structure for EgressIP diagnostic runbooks"
```

---

## Task 2: Fetch Knowledge Base — Official Red Hat Docs

Fetch publicly accessible Red Hat documentation pages and save as Markdown. Each file gets a metadata header with source URL, fetch date, and OCP version.

**Files:**
- Create: `knowledge-base/official-docs/ocp-4.20-egressip.md`
- Create: `knowledge-base/official-docs/ocp-4.19-egressip.md`
- Create: `knowledge-base/official-docs/ocp-4.18-egressip.md`
- Create: `knowledge-base/official-docs/ocp-4.16-networking.md`
- Create: `knowledge-base/official-docs/rosa-egressip.md`
- Create: `knowledge-base/official-docs/okd-4.16-egressip.md`
- Create: `knowledge-base/official-docs/egressip-api-reference.md`

- [ ] **Step 1: Fetch OCP 4.20 EgressIP config guide**

Fetch: `https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/ovn-kubernetes_network_plugin/configuring-egress-ips-ovn`

Save to `knowledge-base/official-docs/ocp-4.20-egressip.md` with header:

```markdown
---
source: https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/ovn-kubernetes_network_plugin/configuring-egress-ips-ovn
fetch_date: 2026-05-12
ocp_versions: ["4.20"]
category: official-docs
---

# OCP 4.20 — Configuring an Egress IP Address (OVN-Kubernetes)

[fetched content converted to clean markdown]
```

Extract the key sections: prerequisites, procedure for assigning egress IPs, EgressIP CR YAML examples, node labeling, `reachabilityTotalTimeoutSeconds` config, platform-specific notes. Strip navigation chrome, sidebars, and HTML boilerplate.

- [ ] **Step 2: Fetch OCP 4.19 EgressIP config guide**

Fetch: `https://docs.redhat.com/en/documentation/openshift_container_platform/4.19/html/ovn-kubernetes_network_plugin/configuring-egress-ips-ovn`

Save to `knowledge-base/official-docs/ocp-4.19-egressip.md` with the same header format (change `ocp_versions: ["4.19"]`).

- [ ] **Step 3: Fetch OCP 4.18 EgressIP config guide**

Fetch: `https://docs.redhat.com/en/documentation/openshift_container_platform/4.18/html/ovn-kubernetes_network_plugin/configuring-egress-ips-ovn`

Save to `knowledge-base/official-docs/ocp-4.18-egressip.md`.

- [ ] **Step 4: Fetch OCP 4.16 full networking guide**

Fetch: `https://docs.redhat.com/en/documentation/openshift_container_platform/4.16/html/networking/ovn-kubernetes-network-plugin`

Save to `knowledge-base/official-docs/ocp-4.16-networking.md`. This is a larger document — extract the EgressIP-relevant sections plus the OVN-Kubernetes architecture overview.

- [ ] **Step 5: Fetch ROSA EgressIP guide**

Fetch: `https://docs.redhat.com/en/documentation/red_hat_openshift_service_on_aws_classic_architecture/4/html/ovn-kubernetes_network_plugin/configuring-egress-ips-ovn`

Save to `knowledge-base/official-docs/rosa-egressip.md`. Note ROSA-specific differences (e.g., `rosa edit machinepool` for node labeling).

- [ ] **Step 6: Fetch OKD 4.16 EgressIP guide**

Fetch: `https://docs.okd.io/4.16/networking/ovn_kubernetes_network_provider/configuring-egress-ips-ovn.html`

Save to `knowledge-base/official-docs/okd-4.16-egressip.md`.

- [ ] **Step 7: Fetch EgressIP CRD API reference**

Fetch: `https://docs.redhat.com/en/documentation/openshift_container_platform/4.16/html/network_apis/egressip-k8s-ovn-org-v1`

Save to `knowledge-base/official-docs/egressip-api-reference.md`. Extract: spec fields, status fields, NamespaceSelector, PodSelector, status.items schema.

- [ ] **Step 8: Commit official docs batch**

```bash
cd "/Users/tommycheung/Dev_local/Red Hat/OCP_4.20_egressIP_check"
git add knowledge-base/official-docs/
git commit -m "docs: fetch official Red Hat EgressIP documentation for knowledge base"
```

---

## Task 3: Fetch Knowledge Base — Troubleshooting KB Articles

These are Red Hat Customer Portal articles (subscription-gated). Attempt to fetch; if blocked by auth, create a placeholder file with the URL, article title, and a note for the user to paste the content manually.

**Files:**
- Create: `knowledge-base/troubleshooting/kb-7005481-validate-egressip.md`
- Create: `knowledge-base/troubleshooting/kb-6247851-connectivity-issues.md`
- Create: `knowledge-base/troubleshooting/kb-7058538-failover-timings.md`

- [ ] **Step 1: Fetch KB 7005481 — Validate EgressIP working**

Fetch: `https://access.redhat.com/solutions/7005481`

Save to `knowledge-base/troubleshooting/kb-7005481-validate-egressip.md` with header:

```markdown
---
source: https://access.redhat.com/solutions/7005481
fetch_date: 2026-05-12
title: "How to validate that Egress IP is working/assigned properly in OpenShift 4.x"
category: troubleshooting
subscription_required: true
---
```

If fetch returns a login page or 403, write this instead:

```markdown
---
source: https://access.redhat.com/solutions/7005481
fetch_date: 2026-05-12
title: "How to validate that Egress IP is working/assigned properly in OpenShift 4.x"
category: troubleshooting
subscription_required: true
status: MANUAL_PASTE_REQUIRED
---

# KB 7005481 — How to Validate EgressIP is Working

This article requires a Red Hat subscription to access.

**Action required:** Open the URL above in a browser with Red Hat SSO, copy the article content, and paste it below this line.

---

[Paste article content here]
```

- [ ] **Step 2: Fetch KB 6247851 — EgressIP connectivity issues**

Fetch: `https://access.redhat.com/solutions/6247851`

Save to `knowledge-base/troubleshooting/kb-6247851-connectivity-issues.md`. Same header format. Same fallback if auth-gated.

Key content to capture: the `ovsdb-client` dump command for detecting the dual-node assignment bug, and the connectivity issue symptoms.

- [ ] **Step 3: Fetch KB 7058538 — EgressIP failover timings**

Fetch: `https://access.redhat.com/articles/7058538`

Save to `knowledge-base/troubleshooting/kb-7058538-failover-timings.md`. Same approach.

Key content: failover behavior, reassignment timing, HA expectations for OVN-K on 4.12–4.15+.

- [ ] **Step 4: Commit troubleshooting batch**

```bash
cd "/Users/tommycheung/Dev_local/Red Hat/OCP_4.20_egressIP_check"
git add knowledge-base/troubleshooting/
git commit -m "docs: fetch Red Hat KB troubleshooting articles for knowledge base"
```

---

## Task 4: Fetch Knowledge Base — Upstream Docs

**Files:**
- Create: `knowledge-base/upstream/ovn-k-egressip-design.md`
- Create: `knowledge-base/upstream/deepwiki-egressip.md`

- [ ] **Step 1: Fetch OVN-Kubernetes EgressIP design doc from GitHub**

Fetch: `https://github.com/openshift/ovn-kubernetes/blob/master/docs/features/cluster-egress-controls/egress-ip.md`

Use the raw content URL: `https://raw.githubusercontent.com/openshift/ovn-kubernetes/master/docs/features/cluster-egress-controls/egress-ip.md`

Save to `knowledge-base/upstream/ovn-k-egressip-design.md` with header:

```markdown
---
source: https://github.com/openshift/ovn-kubernetes/blob/master/docs/features/cluster-egress-controls/egress-ip.md
fetch_date: 2026-05-12
category: upstream
description: "OVN-Kubernetes EgressIP design doc — logical router policies, SNAT, multi-NIC, UDN"
---
```

This is the most important knowledge base file — it documents the OVN logical router policies (priority 100/102), gateway router SNAT entries, multi-NIC implementation, and UDN differences.

- [ ] **Step 2: Fetch DeepWiki EgressIP walkthrough**

Fetch: `https://deepwiki.com/openshift/ovn-kubernetes/4.1-egressip`

Save to `knowledge-base/upstream/deepwiki-egressip.md` with header. Extract the EgressIPController reconciliation flow, address set logic, and source code pointers.

- [ ] **Step 3: Commit upstream batch**

```bash
cd "/Users/tommycheung/Dev_local/Red Hat/OCP_4.20_egressIP_check"
git add knowledge-base/upstream/
git commit -m "docs: fetch upstream OVN-Kubernetes EgressIP design docs for knowledge base"
```

---

## Task 5: Fetch Knowledge Base — Community Blogs

**Files:**
- Create: `knowledge-base/community/rcarrata-egressip-ovn.md`
- Create: `knowledge-base/community/rcarrata-egressip-sdn.md`

- [ ] **Step 1: Fetch Rcarrata OVN-K EgressIP blog**

Fetch: `https://rcarrata.com/openshift/egress-ip-ovn/`

Save to `knowledge-base/community/rcarrata-egressip-ovn.md` with header:

```markdown
---
source: https://rcarrata.com/openshift/egress-ip-ovn/
fetch_date: 2026-05-12
category: community
description: "End-to-end EgressIP walkthrough with OVN-K, includes ovn-nbctl debugging from ovnkube-master pod"
---
```

Key content: hands-on commands, `ovn-nbctl` NAT inspection, end-to-end flow.

- [ ] **Step 2: Fetch Rcarrata SDN EgressIP blog (for comparison)**

Fetch: `https://rcarrata.com/openshift/egress_ip/`

Save to `knowledge-base/community/rcarrata-egressip-sdn.md`. Useful for understanding the SDN-vs-OVN differences when a customer migrates or compares.

- [ ] **Step 3: Commit community batch**

```bash
cd "/Users/tommycheung/Dev_local/Red Hat/OCP_4.20_egressIP_check"
git add knowledge-base/community/
git commit -m "docs: fetch community blog posts for knowledge base"
```

---

## Task 6: Write CLAUDE.md

**Files:**
- Create: `CLAUDE.md`

- [ ] **Step 1: Write CLAUDE.md**

```markdown
# OCP 4.20 EgressIP Diagnostic Runbooks

## What This Project Is

Two Claude-driven diagnostic runbooks for OpenShift Container Platform 4.20 EgressIP issues, backed by a local knowledge base. Claude follows these runbooks interactively on live customer clusters.

## How to Use

### Before EgressIP is enabled (pre-requisite validation)
1. Read `runbooks/01-pre-requisite-check.md` from start to finish before running any commands
2. Read relevant knowledge base files in `knowledge-base/` for context on expected behavior
3. Follow the runbook step-by-step, saving all outputs to `collected-data/`

### When EgressIP is broken (diagnostic troubleshooting)
1. Read `runbooks/02-diagnostic.md` from start to finish before running any commands
2. Read relevant knowledge base files in `knowledge-base/` for context on failure modes
3. Follow the runbook step-by-step, starting with the Quick Triage fast path
4. Cross-reference findings against `knowledge-base/troubleshooting/` articles

### Resuming an interrupted session
1. Read `collected-data/checkpoint.yaml` to see which steps were completed
2. Skip completed steps and continue from where you left off
3. Re-authenticate with `oc login` if the session expired

## Hard Rules

### Security — NEVER VIOLATE THESE
- **NEVER** persist authentication tokens, bearer tokens, OAuth tokens, passwords, kubeconfig contents, or `Authorization:` headers to any file in this project
- **NEVER** copy or echo the contents of `~/.kube/config` into any project file
- All files saved to `collected-data/` MUST include this header as the first line:
  `# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted`
- Strip bearer tokens and secrets from all command output before saving

### Read-Only Diagnostics
- **NEVER** execute OVN/OVS write commands during diagnostics. Forbidden commands include:
  - `ovn-nbctl set`, `ovn-nbctl create`, `ovn-nbctl destroy`
  - `ovs-vsctl del-flows`, `ovs-vsctl add-flow`, `ovs-ofctl mod-flows`
  - Any command that modifies cluster networking state
- All diagnostic commands are strictly read-only inspection
- If a remediation step requires a write operation, present the command to the user and ask for explicit confirmation before executing

### Data Handling
- Write checkpoint state to `collected-data/checkpoint.yaml` after completing each runbook step
- Save all command outputs to `collected-data/` as YAML (structured data) or TXT (raw logs)
- Generate diagrams as Mermaid code blocks in Markdown files under `diagrams/`

## Knowledge Base

The `knowledge-base/` directory contains offline copies of EgressIP documentation:
- `official-docs/` — Red Hat product docs for OCP 4.16–4.20, ROSA, OKD
- `troubleshooting/` — Red Hat KB articles for common EgressIP issues
- `upstream/` — OVN-Kubernetes design docs and source code walkthroughs
- `community/` — Hands-on blog posts with debugging commands

Read the relevant knowledge base files BEFORE running diagnostic commands. The cluster may be air-gapped, so you cannot fetch documentation at runtime.

## Key OCP 4.20 Facts

- **CNI:** OVN-Kubernetes (default since 4.12+). Do NOT use SDN commands (`oc get hostsubnet`, etc.)
- **EgressIP health probes:** TCP port 9, configurable via `reachabilityTotalTimeoutSeconds` (0 disables)
- **UDN support:** EgressIP on primary user-defined networks uses different router naming (`GR_<network>_<node>`) and policy priority (95 vs 100)
- **Known bugs:** OCPBUGS-59531 (dual-assignment race), OCPBUGS-62273/65618 (stale GARP after reboot)
- **AWS:** Control plane EgressIP is unsupported. `aws` CLI is not available — generate hand-off commands for the customer
- **Node debug:** `oc debug node/` requires `system:node-debugger` role — fall back to manual hand-off if unavailable
```

- [ ] **Step 2: Commit CLAUDE.md**

```bash
cd "/Users/tommycheung/Dev_local/Red Hat/OCP_4.20_egressIP_check"
git add CLAUDE.md
git commit -m "docs: add CLAUDE.md with project instructions and safety rules"
```

---

## Task 7: Write Runbook 1 — Pre-requisite Check

**Files:**
- Create: `runbooks/01-pre-requisite-check.md`

This is the largest single file. Write it section by section following the spec exactly. Every `oc` command must be copy-pasteable. Every check must specify what "pass" and "fail" look like.

- [ ] **Step 1: Write the runbook header and Step 0 (RBAC Pre-check)**

Write `runbooks/01-pre-requisite-check.md`:

````markdown
# Runbook 1: EgressIP Pre-requisite Check

Validate an OCP 4.20 cluster (OVN-Kubernetes) is ready for EgressIP before enabling it. Captures cluster state, generates network topology diagrams, and produces a pass/fail readiness report.

**Target platforms:** AWS, bare metal
**CNI:** OVN-Kubernetes only
**Prerequisites:** `oc` CLI available, user provides cluster API URL and credentials

---

## Step 0: RBAC Pre-check

Before running any diagnostic commands, verify Claude has sufficient permissions.

Run each of the following. ALL must return `yes`:

```bash
oc auth can-i get nodes --all-namespaces
oc auth can-i get egressips --all-namespaces
oc auth can-i get network.config.openshift.io cluster
oc auth can-i get network.operator.openshift.io cluster
oc auth can-i create pods/exec -n openshift-ovn-kubernetes
```

**Also check node debug access** (needed for bare metal checks):

```bash
oc auth can-i debug nodes
```

### If any check returns `no`

**STOP.** Do not proceed. Provide the customer with the following RBAC YAML and ask them to apply it:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: egressip-diagnostics
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: User
  name: "<USERNAME>"
  apiGroup: rbac.authorization.k8s.io
```

If cluster-admin is too broad, the minimum required permissions are:
- `get`/`list` on: `nodes`, `egressips`, `egressfirewalls`, `namespaces`, `pods`, `machines`, `network.config.openshift.io`, `network.operator.openshift.io`, `infrastructure`, `userdefinednetworks`
- `create` on: `pods/exec` in `openshift-ovn-kubernetes` namespace
- `get` on: `pods/log` in `openshift-ovn-kubernetes` namespace
- `create` on: `debugnodes` (for `oc debug node/`)

Save the RBAC check results to `collected-data/rbac-check.yaml`:

```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
rbac_check:
  timestamp: "<ISO 8601>"
  results:
    get_nodes: <yes|no>
    get_egressips: <yes|no>
    get_network_config: <yes|no>
    get_network_operator: <yes|no>
    pods_exec_ovn: <yes|no>
    debug_nodes: <yes|no>
  passed: <true|false>
```
````

- [ ] **Step 2: Write Step 1 (Cluster Login & Environment Detection)**

Append to `runbooks/01-pre-requisite-check.md`:

````markdown
---

## Step 1: Cluster Login & Environment Detection

### Login

Ask the user for the cluster API URL and credentials, then login:

```bash
oc login <cluster-api-url>
```

The `oc login` command will write a token to `~/.kube/config`. **Do NOT copy or reference this file in any project output.**

### Detect cluster environment

Run all of the following and save to `collected-data/cluster-info.yaml`:

**OCP version:**
```bash
oc get clusterversion -o jsonpath='{.items[0].status.desired.version}'
```

**Network configuration (CNI, CIDRs):**
```bash
oc get network.config.openshift.io cluster -o yaml
```
Look for: `spec.networkType` must be `OVNKubernetes`. Extract `spec.clusterNetwork[].cidr` (pod CIDRs) and `spec.serviceNetwork[]` (service CIDRs).

**Network operator config (EgressIP settings):**
```bash
oc get network.operator.openshift.io cluster -o yaml
```
Look for: `spec.defaultNetwork.ovnKubernetesConfig.egressIPConfig.reachabilityTotalTimeoutSeconds`

**Platform detection:**
```bash
oc get infrastructure cluster -o jsonpath='{.status.platformStatus.type}'
```
Returns: `AWS`, `BareMetal`, `VSphere`, `None`, etc.

### STOP conditions

- If `spec.networkType` is NOT `OVNKubernetes`: **STOP.** This runbook is OVN-Kubernetes only. For OpenShift SDN, see `knowledge-base/community/rcarrata-egressip-sdn.md` for reference.
- If OCP version is below 4.12: **STOP.** EgressIP on OVN-K has significant behavioral differences pre-4.12.

### Flags

- If `reachabilityTotalTimeoutSeconds` is `0`: **WARNING** — EgressIP health probes are disabled. EgressIP failover will not function. Recommend setting to default value (1 second).
- If `reachabilityTotalTimeoutSeconds` is absent: Normal — the default value (1 second) applies.

### Save output

```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
cluster_info:
  timestamp: "<ISO 8601>"
  ocp_version: "<version>"
  network_type: "OVNKubernetes"
  platform: "<AWS|BareMetal|VSphere|None>"
  pod_cidrs: ["<cidr1>", "<cidr2>"]
  service_cidrs: ["<cidr1>"]
  reachability_timeout_seconds: <value or "default (1)">
  cluster_api_url: "<url>"
```
````

- [ ] **Step 3: Write Step 2 (Node Inventory)**

Append to `runbooks/01-pre-requisite-check.md`:

````markdown
---

## Step 2: Node Inventory

### List all nodes

```bash
oc get nodes -o wide
```

Record: node name, role (master/worker), status (Ready/NotReady), internal IP, OS image.

### Check egress-assignable nodes

```bash
oc get nodes -l k8s.ovn.org/egress-assignable
```

- **Pass:** At least one worker node is labeled.
- **Fail:** Zero nodes labeled → EgressIP cannot be assigned. Recommend labeling with:
  ```bash
  oc label node <worker-node-name> k8s.ovn.org/egress-assignable=""
  ```

### Per-node details

For each worker node:

**Node subnets (OVN-K annotation):**
```bash
oc get node <node> -o jsonpath='{.metadata.annotations.k8s\.ovn\.org/node-subnets}'
```

**AWS only — ENI and EgressIP capacity:**
```bash
oc get node <node> -o jsonpath='{.metadata.annotations.cloud\.network\.openshift\.io/egress-ipconfig}'
```

Example output:
```json
[{"interface":"eni-0abc123","ifaddr":{"ipv4":"10.0.1.5/24"},"capacity":{"ipv4":14,"ipv6":15}}]
```

Parse `capacity.ipv4` — this is the maximum number of secondary IPs the ENI can hold (instance-type dependent). Subtract any already-assigned EgressIPs on this node to get remaining capacity.

### AWS guard

Check if any control plane node has the egress-assignable label:

```bash
oc get nodes -l node-role.kubernetes.io/master,k8s.ovn.org/egress-assignable
```

- **Pass:** No results (empty).
- **Fail:** One or more control plane nodes are labeled → **UNSUPPORTED on AWS.** Recommend removing:
  ```bash
  oc label node <master-node> k8s.ovn.org/egress-assignable-
  ```

### Save output

```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
node_inventory:
  timestamp: "<ISO 8601>"
  total_nodes: <N>
  worker_nodes:
    - name: "<node>"
      status: "<Ready|NotReady>"
      internal_ip: "<ip>"
      egress_assignable: <true|false>
      node_subnet: "<cidr>"
      # AWS only:
      eni_id: "<eni-xxx>"
      eni_subnet: "<cidr>"
      egress_ip_capacity: <N>
      egress_ips_assigned: <N>
      egress_ip_remaining: <N>
  control_plane_egress_guard:
    passed: <true|false>
    flagged_nodes: ["<node>"]
```
````

- [ ] **Step 4: Write Steps 3–4 (Network Topology Capture & Reachability Probe Check)**

Append to `runbooks/01-pre-requisite-check.md`:

````markdown
---

## Step 3: Network Topology Capture

### Cluster network configuration

```bash
oc get network.config.openshift.io cluster -o yaml
```

Already captured in Step 1. Confirm pod CIDRs, service CIDRs, and network type.

### Per-node subnets

```bash
oc get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.metadata.annotations.k8s\.ovn\.org/node-subnets}{"\n"}{end}'
```

> **NOTE:** Do NOT use `oc get hostsubnet` — that is an OpenShift SDN resource and does not exist on OVN-Kubernetes clusters.

### Existing EgressIP objects

```bash
oc get egressip -A -o yaml
```

- If any exist, record their IPs, namespace selectors, and node assignments.
- Check for conflicts with the planned EgressIP.

### Existing EgressFirewall objects

```bash
oc get egressfirewall -A -o yaml
```

- If any exist in the target namespace, check for `deny` rules that could block traffic after EgressIP SNAT is applied.
- EgressFirewall ACLs fire **after** EgressIP SNAT — a deny rule will drop traffic even with a valid EgressIP.

### User-Defined Networks (OCP 4.20)

```bash
oc get userdefinednetwork -A 2>/dev/null
```

- If UDN objects exist, note them. EgressIP on UDN uses different OVN router naming (`GR_<network>_<node>`) and policy priority (95 vs 100).
- If no UDN resources are found, this is a standard cluster network setup.

### Save output

Save to `collected-data/network-topology.yaml` using the sensitivity header.

---

## Step 4: Node Reachability Probe Check

OVN-Kubernetes determines whether an egress-assignable node is "reachable" by sending TCP probes to port 9 (DISCARD protocol) on each labeled node. It expects an ICMP "port unreachable" response. If a firewall silently drops the TCP probe, the node is considered unreachable and EgressIP will never be assigned to it.

### Check the reachability timeout setting

Already captured in Step 1. The relevant field is:

```
spec.defaultNetwork.ovnKubernetesConfig.egressIPConfig.reachabilityTotalTimeoutSeconds
```

| Value | Meaning |
|-------|---------|
| Absent | Default (1 second) — normal |
| 1–60 | Custom timeout — normal |
| 0 | **Health probes disabled** — EgressIP will never fail over. Flag as WARNING. |

### Bare metal — check host firewall

For each egress-assignable node, verify that TCP port 9 and ICMP are not blocked:

```bash
oc debug node/<node> -- chroot /host firewall-cmd --list-all
```

```bash
oc debug node/<node> -- chroot /host iptables -L INPUT -n -v | grep -iE "port 9|icmp|discard"
```

- **Pass:** No rules blocking TCP port 9 or ICMP on the node's management interfaces.
- **Fail:** Firewall rules drop TCP port 9 or ICMP unreachable → EgressIP node will be marked unreachable.

> If `oc debug node/` is unavailable (missing `system:node-debugger` role), provide these commands as a manual hand-off for the customer to run via SSH.

### AWS — security group check

The node's security group must allow ICMP unreachable responses back to other nodes. Generate a hand-off command:

```bash
# Customer runs this — replace <sg-id> with the node's security group
aws ec2 describe-security-groups --group-ids <sg-id> --query 'SecurityGroups[].IpPermissions[?IpProtocol==`icmp`]'
```

The security group ID can be found via:
```bash
oc get machines -n openshift-machine-api -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.providerSpec.value.securityGroups[*].filters[0].values[0]}{"\n"}{end}'
```

### Save output

Save to `collected-data/reachability-check.yaml` using the sensitivity header.
````

- [ ] **Step 5: Write Steps 5–6 (Platform-Specific Checks & IP Validation)**

Append to `runbooks/01-pre-requisite-check.md`:

````markdown
---

## Step 5: Platform-Specific Checks

### AWS Path

#### Parse ENI capacity (from Step 2)

The `cloud.network.openshift.io/egress-ipconfig` annotation on each node contains:
- `interface` — the ENI ID
- `ifaddr.ipv4` — the node's primary IP and subnet CIDR
- `capacity.ipv4` — max secondary IPs this ENI supports

Verify the planned EgressIP falls within the node's subnet CIDR. For example, if the annotation shows `ifaddr: {"ipv4": "10.0.1.5/24"}`, the EgressIP must be in `10.0.1.0/24`.

#### Check subnet IP availability

```bash
oc get machines -n openshift-machine-api -o yaml
```

Look for `spec.providerSpec.value.subnet` to identify the AWS subnet. The planned EgressIP must be an available IP within this subnet.

#### Generate AWS hand-off commands

Since `aws` CLI is not available in Claude's execution context, generate these commands for the customer:

```bash
# Verify ENI details and current secondary IPs
aws ec2 describe-network-interfaces --network-interface-ids <eni-id> \
  --query 'NetworkInterfaces[].{ENI:NetworkInterfaceId,PrivateIPs:PrivateIpAddresses[].PrivateIpAddress,SubnetId:SubnetId,SecurityGroups:Groups[].GroupId}'

# Verify security group allows outbound traffic
aws ec2 describe-security-groups --group-ids <sg-id> \
  --query 'SecurityGroups[].{GroupId:GroupId,Egress:IpPermissionsEgress}'

# Verify route table for the subnet
aws ec2 describe-route-tables \
  --filters Name=association.subnet-id,Values=<subnet-id> \
  --query 'RouteTables[].Routes[].{Destination:DestinationCidrBlock,Target:GatewayId||NatGatewayId}'
```

Ask the customer to run these and paste the output back. Verify:
1. The ENI has capacity for additional secondary IPs
2. Security group allows outbound to the target external destinations
3. Route table has a route to the internet (via IGW or NAT gateway)

### Bare Metal Path

#### NIC configuration

```bash
oc debug node/<node> -- chroot /host ip addr show
```

Verify the planned EgressIP is on the same subnet/L2 segment as one of the node's interfaces.

#### Routing table

```bash
oc debug node/<node> -- chroot /host ip route show
```

Verify there is a route for the planned EgressIP's subnet.

#### Check IP not already in use

```bash
oc debug node/<node> -- chroot /host arping -c 3 -D <planned-egressip>
```

- **Pass:** No response (IP is free).
- **Fail:** Got a response → IP is already in use on the network segment. Choose a different IP.

> If `oc debug node/` is unavailable, provide these as manual hand-off commands.

### Save output

Save to `collected-data/platform-checks.yaml` using the sensitivity header.

---

## Step 6: IP Address & Namespace Validation

### Check EgressIP not already claimed

```bash
oc get egressip -A -o json | jq -r '.items[].spec.egressIPs[]'
```

Verify the planned EgressIP does not appear in this list.

### Validate namespace labels

Get the labels on the target namespace:

```bash
oc get namespace <target-namespace> --show-labels
```

Verify the namespace has the labels that the planned `EgressIP` object's `namespaceSelector` will match. For example, if the EgressIP will use `matchLabels: {env: production}`, the namespace must have `env=production`.

- **Pass:** Namespace labels match the planned selector.
- **Fail:** Missing label → EgressIP will be configured but apply to zero pods. Add the label:
  ```bash
  oc label namespace <target-namespace> env=production
  ```

### Validate pod selector (if applicable)

If the EgressIP will use a `podSelector`, verify matching pods exist:

```bash
oc get pods -n <target-namespace> -l <label-key>=<label-value>
```

- **Pass:** At least one running pod matches.
- **Fail:** No pods match → EgressIP will have no effect.

### Save output

Save to `collected-data/ip-validation.yaml` using the sensitivity header.
````

- [ ] **Step 6: Write Steps 7–9 (Diagrams, Summary Report, Checkpoint)**

Append to `runbooks/01-pre-requisite-check.md`:

````markdown
---

## Step 7: Generate Network Topology Diagrams

Generate two Mermaid diagrams based on the data collected in previous steps.

### Diagram 1: Current State (`diagrams/current-state.md`)

Create a Mermaid flowchart showing:
- Each worker node (name, IP, subnet)
- Pod CIDRs per node
- The default egress path: `Pod → OVN Logical Switch → OVN Gateway Router (GR_<node>) → SNAT to Node IP → External`
- Any existing EgressFirewall rules in the target namespace

Template (adapt to actual cluster data):

```markdown
# Current Network Topology — Before EgressIP

> Render with VS Code Mermaid extension or paste into [mermaid.live](https://mermaid.live)

​```mermaid
flowchart TD
    subgraph Cluster["OCP 4.20 Cluster"]
        subgraph Node1["worker-1 (10.0.1.10)"]
            Pod1["Pod A\n10.128.0.5"]
            LS1["OVN Logical Switch\novn-worker-1"]
            GR1["Gateway Router\nGR_worker-1"]
        end
        subgraph Node2["worker-2 (10.0.1.11)"]
            Pod2["Pod B\n10.128.1.8"]
            LS2["OVN Logical Switch\novn-worker-2"]
            GR2["Gateway Router\nGR_worker-2"]
        end
    end
    External["External Service\n203.0.113.50"]

    Pod1 --> LS1 --> GR1 -->|"SNAT → 10.0.1.10\n(node IP)"| External
    Pod2 --> LS2 --> GR2 -->|"SNAT → 10.0.1.11\n(node IP)"| External
​```
```

### Diagram 2: EgressIP Enabled (`diagrams/egressip-enabled.md`)

Create a Mermaid flowchart showing:
- The same topology with EgressIP assignment highlighted
- Modified egress path: `Pod → OVN Logical Switch → Reroute Policy (priority 100) → Designated Egress Node → SNAT to EgressIP → External`
- East-west exemption (priority 102) for internal traffic
- AWS: secondary IP on ENI annotation
- Bare metal: GARP/ARP advertisement

Template (adapt to actual cluster data):

```markdown
# Projected Network Topology — EgressIP Enabled

> Render with VS Code Mermaid extension or paste into [mermaid.live](https://mermaid.live)

​```mermaid
flowchart TD
    subgraph Cluster["OCP 4.20 Cluster"]
        subgraph Node1["worker-1 (10.0.1.10)\n⭐ Egress Node"]
            Pod1["Pod A\n10.128.0.5"]
            LS1["OVN Logical Switch"]
            GR1["Gateway Router\nGR_worker-1"]
            SNAT1["SNAT → 10.0.1.100\n(EgressIP)"]
        end
        subgraph Node2["worker-2 (10.0.1.11)"]
            Pod2["Pod B\n10.128.1.8\n(selected by EgressIP)"]
            LS2["OVN Logical Switch"]
        end
        CR["Cluster Router\novn_cluster_router"]
        P102["Priority 102:\nEast-West Exemption\n(internal traffic unaffected)"]
        P100["Priority 100:\nReroute to worker-1\n(egress traffic)"]
    end
    External["External Service\n203.0.113.50"]

    Pod2 --> LS2 --> CR
    CR -->|"Pod-to-Pod traffic"| P102 -->|"normal routing"| Pod1
    CR -->|"External traffic"| P100 -->|"redirect to\nworker-1"| GR1 --> SNAT1 --> External
​```
```

Adapt both diagrams with actual node names, IPs, CIDRs, and EgressIP addresses from the collected data.

---

## Step 8: Summary Report

Generate `collected-data/pre-requisite-report.md`:

```markdown
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted

# EgressIP Pre-requisite Check Report

**Cluster:** <cluster API URL>
**OCP Version:** <version>
**Platform:** <AWS|BareMetal>
**Date:** <ISO 8601>
**Runbook:** 01-pre-requisite-check

---

## Results

| # | Check | Status | Detail |
|---|-------|--------|--------|
| 0 | RBAC permissions | PASS/FAIL | <detail> |
| 1 | OVN-Kubernetes CNI | PASS/FAIL | <detail> |
| 2 | Egress-assignable nodes | PASS/FAIL | <N> nodes labeled |
| 3 | AWS: no control plane egress | PASS/FAIL/N/A | <detail> |
| 4 | AWS: ENI capacity | PASS/FAIL/N/A | <detail> |
| 5 | Node reachability probes | PASS/WARN/FAIL | reachabilityTotalTimeoutSeconds=<value> |
| 6 | Host firewall (TCP 9/ICMP) | PASS/FAIL/SKIPPED | <detail> |
| 7 | EgressIP subnet match | PASS/FAIL | <detail> |
| 8 | No IP conflict | PASS/FAIL | <detail> |
| 9 | Namespace labels match | PASS/FAIL | <detail> |
| 10 | No EgressFirewall conflicts | PASS/WARN/FAIL | <detail> |
| 11 | UDN check | INFO/N/A | <detail> |

## Blockers

<list any FAIL items that must be resolved before enabling EgressIP>

## Warnings

<list any WARN items>

## Ready-to-Apply Commands

If all checks pass, apply EgressIP with these commands:

### Label worker nodes as egress-assignable

​```bash
oc label node <node1> k8s.ovn.org/egress-assignable=""
oc label node <node2> k8s.ovn.org/egress-assignable=""
​```

### Create the EgressIP object

​```yaml
apiVersion: k8s.ovn.org/v1
kind: EgressIP
metadata:
  name: <name>
spec:
  egressIPs:
    - "<planned-egressip>"
  namespaceSelector:
    matchLabels:
      <key>: <value>
  # podSelector:  # optional
  #   matchLabels:
  #     <key>: <value>
​```

​```bash
oc apply -f egressip.yaml
​```

## Diagrams

- Current state: `diagrams/current-state.md`
- EgressIP enabled: `diagrams/egressip-enabled.md`
```

---

## Step 9: Checkpoint

Write `collected-data/checkpoint.yaml`:

```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
runbook: 01-pre-requisite-check
completed_steps: [0, 1, 2, 3, 4, 5, 6, 7, 8]
status: complete
timestamp: "<ISO 8601>"
cluster_url: "<api url>"
platform: "<AWS|BareMetal>"
findings_summary: "<one-line summary of pass/fail/warn counts>"
```
````

- [ ] **Step 7: Review the complete runbook for internal consistency**

Read back `runbooks/01-pre-requisite-check.md` end-to-end. Verify:
- All `oc` commands are syntactically correct
- Step numbering is sequential (0–9)
- Cross-references between steps are accurate (e.g., "captured in Step 1")
- YAML schema in save-output sections is consistent
- No placeholders or TODOs remain

- [ ] **Step 8: Commit Runbook 1**

```bash
cd "/Users/tommycheung/Dev_local/Red Hat/OCP_4.20_egressIP_check"
git add runbooks/01-pre-requisite-check.md
git commit -m "docs: add Runbook 1 — EgressIP pre-requisite check"
```

---

## Task 8: Write Runbook 2 — Diagnostic Troubleshooting

**Files:**
- Create: `runbooks/02-diagnostic.md`

- [ ] **Step 1: Write the runbook header, Step 0 (RBAC), and Step 1 (Login)**

Write `runbooks/02-diagnostic.md`:

````markdown
# Runbook 2: EgressIP Diagnostic Troubleshooting

Diagnose why EgressIP causes external egress failure on OCP 4.20 (OVN-Kubernetes). Identifies root cause and recommends remediation.

**Symptom:** Pods lose external egress when EgressIP is enabled. Internal pod-to-pod and pod-to-service traffic is unaffected.
**Target platforms:** AWS, bare metal
**CNI:** OVN-Kubernetes only
**Prerequisites:** `oc` CLI available, user provides cluster API URL and credentials

---

## Step 0: RBAC Pre-check

Run each of the following. ALL must return `yes`:

```bash
oc auth can-i get nodes --all-namespaces
oc auth can-i get egressips --all-namespaces
oc auth can-i get network.config.openshift.io cluster
oc auth can-i get network.operator.openshift.io cluster
oc auth can-i create pods/exec -n openshift-ovn-kubernetes
oc auth can-i get pods -n openshift-ovn-kubernetes
oc auth can-i get pods/log -n openshift-ovn-kubernetes
```

### If any check returns `no`

**STOP.** Provide the customer with the required RBAC YAML (same as Runbook 1 Step 0). The diagnostic runbook additionally requires `pods/log` and `pods/exec` in `openshift-ovn-kubernetes` for OVN inspection.

Save results to `collected-data/rbac-check.yaml` with the sensitivity header.

---

## Step 1: Cluster Login & Environment Detection

Ask the user for the cluster API URL and credentials:

```bash
oc login <cluster-api-url>
```

**Do NOT save credentials to any project file.**

Detect environment and save to `collected-data/cluster-info.yaml`:

```bash
# OCP version
oc get clusterversion -o jsonpath='{.items[0].status.desired.version}'

# Network config (CNI, CIDRs)
oc get network.config.openshift.io cluster -o yaml

# Network operator (EgressIP config)
oc get network.operator.openshift.io cluster -o yaml

# Platform
oc get infrastructure cluster -o jsonpath='{.status.platformStatus.type}'
```

**STOP conditions:**
- CNI is not OVNKubernetes → this runbook does not apply
- OCP version below 4.12 → significantly different EgressIP behavior

**Flags:**
- `reachabilityTotalTimeoutSeconds` = 0 → WARNING: health probes disabled, failover will not work
````

- [ ] **Step 2: Write Step 2 (Quick Triage Fast Path)**

Append to `runbooks/02-diagnostic.md`:

````markdown
---

## Step 2: Quick Triage (Fast Path)

Check the 3 most common failure causes. If any hit, skip directly to Step 10 (Diagnosis & Remediation). Expected time: under 2 minutes.

### Check A — Missing node label

```bash
oc get nodes -l k8s.ovn.org/egress-assignable
```

- **Pass:** At least one node is listed.
- **FAIL → ROOT CAUSE:** Zero nodes labeled. The EgressIP has nowhere to be assigned.
  - **Remediation:** `oc label node <worker-node> k8s.ovn.org/egress-assignable=""`
  - Skip to Step 10.

### Check B — EgressIP unassigned or on bad node

```bash
oc get egressip -o json | jq '.items[] | {name: .metadata.name, ips: .spec.egressIPs, assignments: .status.items}'
```

Check the output:

- If `assignments` (i.e., `status.items`) is `null` or empty → the EgressIP is not assigned to any node.
  - **FAIL → ROOT CAUSE:** EgressIP unassigned. Possible causes: all egress-assignable nodes are unreachable, or no nodes are labeled.
  - Skip to Step 10.

- If `assignments` shows a node, check that node's status:
  ```bash
  oc get node <assigned-node>
  ```
  - If node shows `NotReady` or `SchedulingDisabled` → **FAIL → ROOT CAUSE:** EgressIP assigned to unhealthy node.
  - Skip to Step 10.

### Check C — AWS: ENI capacity exceeded

*(Skip this check if platform is not AWS)*

```bash
oc get node <assigned-node> -o jsonpath='{.metadata.annotations.cloud\.network\.openshift\.io/egress-ipconfig}'
```

Parse `capacity.ipv4`. Count how many EgressIPs are assigned to this node (from Check B output). If assigned count >= capacity → **FAIL → ROOT CAUSE:** ENI capacity exhausted.

Generate a hand-off command for the customer to confirm:
```bash
aws ec2 describe-network-interfaces --network-interface-ids <eni-id> \
  --query 'NetworkInterfaces[].PrivateIpAddresses[].PrivateIpAddress'
```

Skip to Step 10.

### If no check hits

All three checks passed. Continue to Step 3 for full inspection.
````

- [ ] **Step 3: Write Steps 3–4 (EgressIP CR Inspection & Node Validation)**

Append to `runbooks/02-diagnostic.md`:

````markdown
---

## Step 3: EgressIP CR Inspection

### Dump full EgressIP state

```bash
oc get egressip -A -o yaml
```

### Validate spec fields

For each EgressIP object, check:

**EgressIPs:**
- Are the IPs valid IPv4/IPv6 addresses?
- Are they in the correct subnet for the assigned node? (Cross-reference with node's `egress-ipconfig` annotation on AWS, or node subnet on bare metal)

**NamespaceSelector:**
```bash
oc get namespace <target-ns> --show-labels
```
- Do the namespace labels match the `namespaceSelector` in the EgressIP spec?
- **If no match:** The EgressIP is configured but applies to zero pods.

**PodSelector (if set):**
```bash
oc get pods -n <target-ns> -l <selector-labels> --no-headers
```
- Do matching pods exist?
- **If no match:** The EgressIP applies to the namespace but zero pods.

### Dual-assignment detection

This checks for a known bug (OCPBUGS-59531) where the startup syncer assigns the same EgressIP to two nodes during upgrade:

```bash
oc get egressip -A -o json | jq '[.items[].status.items[] | {egressIP, node}] | group_by(.egressIP) | map(select(length > 1))'
```

- **Pass:** Empty array `[]` — no duplicates.
- **FAIL → ROOT CAUSE:** Non-empty array → the same EgressIP is assigned to multiple nodes. Delete and recreate the EgressIP CR:
  ```bash
  oc delete egressip <name>
  # Wait 30 seconds
  oc apply -f <egressip-yaml>
  ```
  Skip to Step 10.

### Save output

Save to `collected-data/egressip-cr.yaml` with the sensitivity header.

---

## Step 4: Node Assignment & Reachability Validation

### Full node state

```bash
oc get node <assigned-node> -o yaml
```

### Checklist

| Check | Command | Pass | Fail |
|-------|---------|------|------|
| Has egress-assignable label | Look for `k8s.ovn.org/egress-assignable` in labels | Label present | Label missing → EgressIP may have been assigned before label was removed |
| Node is Ready | Check `status.conditions` for `type: Ready, status: True` | Ready | NotReady → investigate node health |
| Node is not cordoned | Check for `spec.unschedulable: true` | Not cordoned | Cordoned → EgressIP assigned to drained node |
| Reachability timeout | From Step 1: `reachabilityTotalTimeoutSeconds` | 1–60 or absent | 0 → WARNING: failover disabled |

### Save output

Save to `collected-data/node-assignment.yaml` with the sensitivity header.
````

- [ ] **Step 4: Write Steps 5–6 (Controller Logs & OVN Internals)**

Append to `runbooks/02-diagnostic.md`:

````markdown
---

## Step 5: OVN-Kubernetes Controller Logs

This is the **highest-signal step** for the "assigned but not working" case. Check this before inspecting OVN internals.

```bash
oc logs -n openshift-ovn-kubernetes -l app=ovnkube-node -c ovnkube-controller --since=1h 2>&1 | grep -iE "egressip|error|reconcil|fail"
```

### What to look for

| Log pattern | Meaning |
|-------------|---------|
| `EgressIP ... reconciliation failed` | Controller sees the CR but cannot write OVN NB database entries |
| `failed to allocate egress IP` | IP allocation failure — subnet mismatch or capacity issue |
| `node ... not reachable` | Health probe failure — node firewall or network issue |
| `error syncing egressIP` | General sync error — check the full error message |
| No EgressIP-related errors | OVN layer may be fine — problem is likely at the platform/cloud layer |

### If no logs match

If `grep` returns nothing, broaden the search:

```bash
oc logs -n openshift-ovn-kubernetes -l app=ovnkube-node -c ovnkube-controller --since=1h 2>&1 | grep -iE "egress" | tail -50
```

### Save output

Save to `collected-data/ovnkube-controller-logs.txt` with the sensitivity header.

---

## Step 6: OVN Internals Inspection

### Identify the correct ovnkube-node pod on the assigned node

```bash
oc get pods -n openshift-ovn-kubernetes -l app=ovnkube-node -o wide | grep <assigned-node>
```

Record the pod name. All subsequent `oc exec` commands target this pod.

> **RAFT note:** On OCP 4.20, `ovn-nbctl` may require `--no-leader-only` if the pod is not the RAFT leader. If commands return empty output, retry with `--no-leader-only`. All commands below include this flag.

### 6a: Logical Router Policies

```bash
oc exec -n openshift-ovn-kubernetes <pod> -c ovnkube-controller -- ovn-nbctl --no-leader-only lr-policy-list ovn_cluster_router
```

Look for these two critical policy priorities:

**Priority 102 — East-West Exemption:**
A reroute policy that exempts internal cluster traffic (pod-to-pod, pod-to-service) from being redirected to the egress node. Must exist.

- **Pass:** Priority 102 entry exists matching cluster CIDRs.
- **Fail:** Missing → internal traffic will also be redirected to the egress node and SNATed. This is a severe misconfiguration.

**Priority 100 — Egress Redirect:**
A reroute policy for the matched pod CIDR, pointing to the assigned egress node's transit switch IP.

- **Pass:** Priority 100 entry exists with the correct pod CIDR and egress node IP.
- **Fail:** Missing → OVN is not redirecting egress traffic at all. Check controller logs (Step 5) for reconciliation errors.

### 6b: NAT Entries on Gateway Router

```bash
oc exec -n openshift-ovn-kubernetes <pod> -c ovnkube-controller -- ovn-nbctl --no-leader-only lr-nat-list GR_<assigned-node>
```

Look for a `snat` entry where:
- `logical_ip` matches the pod CIDR or specific pod IP
- `external_ip` matches the EgressIP

- **Pass:** SNAT entry exists with correct IPs.
- **FAIL → ROOT CAUSE:** Missing SNAT entry. This is the most common cause of egress failure at the OVN layer. The gateway router is not rewriting the source IP.
  - **Remediation:** Restart the ovnkube-node pod on the assigned node to force reconciliation:
    ```bash
    oc delete pod <ovnkube-node-pod> -n openshift-ovn-kubernetes
    ```
    The DaemonSet will recreate it. Wait 60 seconds, then re-check.

### 6c: UDN Branch

If the affected namespace uses a user-defined network:

```bash
oc get userdefinednetwork -A 2>/dev/null
```

If UDN objects exist for the affected namespace, the NAT and policies live on a **different router**:
- Router name: `GR_<networkname>_<nodename>` (not `GR_<nodename>`)
- Policy priority: **95** (not 100)

Repeat 6a and 6b with the UDN router name:

```bash
oc exec -n openshift-ovn-kubernetes <pod> -c ovnkube-controller -- ovn-nbctl --no-leader-only lr-nat-list GR_<networkname>_<assigned-node>
```

### 6d: Southbound Flow Verification

```bash
oc exec -n openshift-ovn-kubernetes <pod> -c ovnkube-controller -- ovn-sbctl --no-leader-only lflow-list 2>&1 | grep -i "<egressIP>"
```

> **NOTE:** `lflow-list` without filtering is extremely verbose. Always pipe through grep with the specific EgressIP address.

- **Pass:** Flows referencing the EgressIP exist.
- **Fail:** No matching flows → NB entries are not being committed to SB database.

### 6e: OVS Flow Table

```bash
oc exec -n openshift-ovn-kubernetes <pod> -c ovnkube-node -- ovs-ofctl dump-flows breth0 2>&1 | grep -E "priority=(103|105)"
```

Two critical flow priorities:

**Priority 105 — SNAT rule:**
Matches traffic with `pkt_mark=0x3f0` and applies the EgressIP SNAT.

**Priority 103 — Drop rule:**
Drops traffic that should have been SNATed but wasn't.

- **If priority 105 exists AND priority 103 exists:** Normal — SNAT is applied, drop is a fallback.
- **If priority 103 exists BUT priority 105 is missing: FAIL → ROOT CAUSE.** The drop rule exists but the SNAT rule does not. Traffic is silently dropped. **This is the exact mechanism that produces the described symptom** (egress stops, internal traffic fine).
  - **Remediation:** Same as 6b — restart ovnkube-node pod to force OVN reconciliation.

### Save output

Save to `collected-data/ovn-internals.yaml` with the sensitivity header.
````

- [ ] **Step 5: Write Steps 7–9 (EgressFirewall, Platform Checks, Connectivity)**

Append to `runbooks/02-diagnostic.md`:

````markdown
---

## Step 7: EgressFirewall Conflict Check

```bash
oc get egressfirewall -n <affected-namespace> -o yaml
```

EgressFirewall ACLs are evaluated **after** EgressIP SNAT in the OVN logical switch egress pipeline. A `deny` rule matching the external destination will silently drop traffic even though EgressIP SNAT was applied correctly.

### What to look for

- Any rule with `type: Deny` where the `to.cidrSelector` includes the external destination the customer is trying to reach
- Any default-deny rule (`0.0.0.0/0` with `type: Deny`) without an explicit `Allow` for the target

### Example conflict

```yaml
spec:
  egress:
    - type: Allow
      to:
        cidrSelector: 10.0.0.0/8    # internal only
    - type: Deny
      to:
        cidrSelector: 0.0.0.0/0     # blocks ALL external traffic
```

This EgressFirewall allows only `10.0.0.0/8` and denies everything else — including any external destination the EgressIP is supposed to reach.

- **Pass:** No EgressFirewall in the namespace, or rules allow the target destination.
- **FAIL → ROOT CAUSE:** EgressFirewall deny rule blocks the target destination after SNAT.
  - **Remediation:** Modify the EgressFirewall to allow the target CIDR, or remove the deny rule.

### Save output

Save to `collected-data/egressfirewall.yaml` with the sensitivity header.

---

## Step 8: Platform-Specific Checks

### AWS Path

#### Verify EgressIP is on the ENI

Parse the node's `egress-ipconfig` annotation (from Step 2 quick triage):

```bash
oc get node <assigned-node> -o jsonpath='{.metadata.annotations.cloud\.network\.openshift\.io/egress-ipconfig}'
```

Generate a hand-off command for the customer to verify the EgressIP is actually registered as a secondary IP on the ENI:

```bash
aws ec2 describe-network-interfaces --network-interface-ids <eni-id> \
  --query 'NetworkInterfaces[].PrivateIpAddresses[].{IP:PrivateIpAddress,Primary:Primary}'
```

- **Pass:** The EgressIP appears as a secondary IP (`Primary: false`).
- **FAIL:** The EgressIP is not listed → AWS has not assigned it to the ENI. This can happen if the cloud controller failed or if the instance type's IP limit was reached.

#### Check security group outbound rules

```bash
aws ec2 describe-security-groups --group-ids <sg-id> \
  --query 'SecurityGroups[].IpPermissionsEgress'
```

- **Pass:** Outbound rules allow traffic to the target destination on the required port.
- **Fail:** Security group blocks outbound traffic.

#### Check route table

```bash
aws ec2 describe-route-tables \
  --filters Name=association.subnet-id,Values=<subnet-id> \
  --query 'RouteTables[].Routes'
```

- **Pass:** Route to `0.0.0.0/0` via IGW or NAT Gateway exists.
- **Fail:** No default route → traffic cannot leave the VPC.

### Bare Metal Path

#### Check ARP table on assigned node

```bash
oc debug node/<node> -- chroot /host ip neigh show | grep <egressIP>
```

- **Pass:** ARP entry exists for the EgressIP.
- **Fail:** No ARP entry → upstream network doesn't know where to route return traffic.

#### Check for stale GARP bug (OCPBUGS-62273 / OCPBUGS-65618)

After a node reboot, `ovnkube-controller` may sync before the gateway object is populated. Result: no GARP (Gratuitous ARP) is sent for the EgressIP. The EgressIP shows as assigned in the CR, OVN NAT entries exist, but the upstream switch/router has no ARP entry mapping the EgressIP to the node's MAC address.

**Detection:** The EgressIP is assigned (Step 2), OVN NAT entries exist (Step 6b), but ARP is missing (above check).

**Remediation:** Restart the ovnkube-node pod on the assigned node to force GARP re-send:
```bash
oc delete pod <ovnkube-node-pod> -n openshift-ovn-kubernetes
```

Ask the customer to also verify the ARP entry on their upstream router/switch.

#### If `oc debug node/` is unavailable

Provide these commands as manual hand-off for the customer to run via SSH:
```bash
ip neigh show | grep <egressIP>
arping -c 1 <egressIP>
```

### Save output

Save to `collected-data/platform-checks.yaml` with the sensitivity header.

---

## Step 9: Connectivity Testing

### Select a test pod

Choose a pod that is matched by the EgressIP's namespace/pod selector:

```bash
oc get pods -n <affected-namespace> -l <selector-labels> -o wide
```

### Test external connectivity

Try each command in order until one works (pods may not have all tools):

**Option 1 — curl:**
```bash
oc exec -n <ns> <pod> -- curl -v --max-time 5 http://ifconfig.me 2>&1
```

**Option 2 — wget:**
```bash
oc exec -n <ns> <pod> -- wget -qO- --timeout=5 http://ifconfig.me 2>&1
```

**Option 3 — bash /dev/tcp (no tools needed):**
```bash
oc exec -n <ns> <pod> -- bash -c 'echo -e "GET / HTTP/1.1\r\nHost: ifconfig.me\r\n\r\n" > /dev/tcp/ifconfig.me/80'
```

**Option 4 — oc debug node (uses node tooling):**
```bash
oc debug node/<egress-node> -- chroot /host curl -v --max-time 5 http://ifconfig.me
```

**Air-gapped fallback:** If the cluster cannot reach external endpoints by design, ask the customer for a reachable target outside the cluster (corporate proxy, bastion host, on-prem service). Use that IP/port instead.

### Comparison test

Run the same connectivity test from a pod that is NOT matched by the EgressIP selector:

```bash
oc exec -n <different-namespace> <different-pod> -- curl -v --max-time 5 http://ifconfig.me 2>&1
```

| EgressIP pod | Non-EgressIP pod | Conclusion |
|-------------|-----------------|------------|
| Succeeds (shows EgressIP) | Succeeds (shows node IP) | EgressIP is working correctly |
| Fails | Succeeds | EgressIP is the cause — problem in OVN/platform layer |
| Fails | Fails | Problem is NOT EgressIP-specific — broader networking issue |
| Succeeds (shows node IP, not EgressIP) | Succeeds (shows node IP) | EgressIP SNAT is not being applied — check OVN NAT entries |

### DNS test

```bash
oc exec -n <ns> <pod> -- nslookup ifconfig.me
```

- **Pass:** DNS resolves.
- **Fail:** DNS failure suggests a broader network issue, not EgressIP-specific.

### Save output

Save to `collected-data/connectivity-test.yaml` with the sensitivity header.
````

- [ ] **Step 6: Write Steps 10–11 (Diagnosis & Remediation, Checkpoint)**

Append to `runbooks/02-diagnostic.md`:

````markdown
---

## Step 10: Diagnosis & Remediation

Based on all findings from Steps 2–9, synthesize the diagnosis.

### 1. Summarize findings

List each step's result: what was checked, what was normal, what was abnormal.

### 2. Identify root cause

Use the following decision tree:

```
Quick Triage hit?
├── Check A: No egress-assignable nodes → Label nodes
├── Check B: EgressIP unassigned → Check node reachability, firewall
├── Check B: Assigned to NotReady node → Fix node health
└── Check C: ENI capacity exceeded → Redistribute EgressIPs

Quick Triage passed, full inspection:
├── Controller logs show errors?
│   ├── Reconciliation failure → Restart ovnkube-node pod
│   └── Node unreachable → Check firewall (Step 4 probe check)
├── OVN NB policies missing? (Step 6a)
│   └── Priority 100/102 absent → Restart ovnkube-node pod
├── OVN NAT entry missing? (Step 6b)
│   └── SNAT absent on GR → Restart ovnkube-node pod
├── OVS priority 103 drop without 105 SNAT? (Step 6e)
│   └── Silent drop → Restart ovnkube-node pod
├── Dual-assignment? (Step 3)
│   └── Same IP on two nodes → Delete and recreate EgressIP CR
├── EgressFirewall deny? (Step 7)
│   └── Deny rule blocks target → Modify EgressFirewall
├── AWS: EgressIP not on ENI? (Step 8)
│   └── Cloud controller failure → Check cloud-controller-manager logs
├── Bare metal: ARP missing? (Step 8)
│   └── Stale GARP bug → Restart ovnkube-node pod
├── UDN mismatch? (Step 6c)
│   └── Wrong router inspected → Use GR_<network>_<node>
└── Connectivity test: both pods fail? (Step 9)
    └── Not EgressIP-specific → Check broader networking
```

### 3. Assign confidence level

| Confidence | Criteria |
|------------|----------|
| **High** | Single clear failure point identified (e.g., missing SNAT, EgressIP unassigned) |
| **Medium** | Multiple potential causes, one is most likely |
| **Low** | No clear failure point found — may need deeper investigation or must-gather |

### 4. Recommend remediation

Provide the exact `oc` commands to execute. Common remediations:

| Root Cause | Remediation |
|------------|-------------|
| No nodes labeled `egress-assignable` | `oc label node <node> k8s.ovn.org/egress-assignable=""` |
| Node NotReady or cordoned | Investigate node health; `oc adm uncordon <node>` if appropriate |
| ENI capacity exhausted (AWS) | Use a larger instance type or distribute EgressIPs across more nodes |
| Missing SNAT / OVN NAT not programmed | `oc delete pod <ovnkube-node-pod> -n openshift-ovn-kubernetes` (DaemonSet recreates) |
| Priority 103 drop without SNAT | Same — restart ovnkube-node pod |
| Dual-assignment bug (OCPBUGS-59531) | `oc delete egressip <name>` then `oc apply -f <egressip.yaml>` |
| Stale GARP after reboot (OCPBUGS-62273) | Restart ovnkube-node pod on assigned node |
| EgressFirewall deny rule | `oc edit egressfirewall -n <ns>` — add Allow rule for target CIDR |
| Security group blocks outbound (AWS) | Customer modifies SG: `aws ec2 authorize-security-group-egress ...` |
| `reachabilityTotalTimeoutSeconds` = 0 | `oc edit network.operator.openshift.io cluster` — set to 1 |
| UDN router mismatch | Re-run Step 6 with `GR_<network>_<node>` router name |

### 5. Cross-reference knowledge base

Link to the relevant knowledge base file:
- Missing SNAT / OVN issues → `knowledge-base/upstream/ovn-k-egressip-design.md`
- Dual-assignment bug → `knowledge-base/troubleshooting/kb-6247851-connectivity-issues.md`
- Failover/reachability → `knowledge-base/troubleshooting/kb-7058538-failover-timings.md`
- General validation → `knowledge-base/troubleshooting/kb-7005481-validate-egressip.md`
- OVN debugging commands → `knowledge-base/community/rcarrata-egressip-ovn.md`

### Save output

Save structured diagnosis to `collected-data/diagnosis.yaml`:

```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
diagnosis:
  timestamp: "<ISO 8601>"
  symptom: "External egress fails when EgressIP is enabled"
  root_cause: "<identified cause>"
  confidence: "<high|medium|low>"
  evidence:
    - step: <N>
      finding: "<what was found>"
  remediation:
    commands:
      - "<oc command 1>"
      - "<oc command 2>"
    knowledge_base_ref: "<path to relevant KB file>"
  applied: false
```

Save human-readable summary to `collected-data/diagnosis-summary.md`:

```markdown
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted

# EgressIP Diagnostic Summary

**Cluster:** <url>
**Date:** <timestamp>
**Symptom:** External egress fails when EgressIP is enabled

## Root Cause

<description> (Confidence: <high|medium|low>)

## Evidence

<numbered list of findings from each step>

## Recommended Remediation

<exact commands to execute>

## Knowledge Base References

<links to relevant docs>
```

---

## Step 11: Checkpoint

Write `collected-data/checkpoint.yaml`:

```yaml
# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted
runbook: 02-diagnostic
completed_steps: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
status: complete
timestamp: "<ISO 8601>"
cluster_url: "<api url>"
platform: "<AWS|BareMetal>"
root_cause: "<identified cause>"
confidence: "<high|medium|low>"
remediation_applied: <true|false>
```
````

- [ ] **Step 7: Review the complete runbook for internal consistency**

Read back `runbooks/02-diagnostic.md` end-to-end. Verify:
- All `oc` commands are syntactically correct
- Step numbering is sequential (0–11)
- Cross-references between steps are accurate
- The Quick Triage fast path (Step 2) correctly points to Step 10
- OVN commands use `--no-leader-only` consistently
- Remediation table matches the decision tree
- No placeholders or TODOs remain

- [ ] **Step 8: Commit Runbook 2**

```bash
cd "/Users/tommycheung/Dev_local/Red Hat/OCP_4.20_egressIP_check"
git add runbooks/02-diagnostic.md
git commit -m "docs: add Runbook 2 — EgressIP diagnostic troubleshooting"
```

---

## Task 9: Final Commit and Validation

- [ ] **Step 1: Verify all files exist**

```bash
cd "/Users/tommycheung/Dev_local/Red Hat/OCP_4.20_egressIP_check"
find . -type f | grep -v '.git/' | sort
```

Expected files (knowledge base files depend on fetch success):
```
./.gitignore
./CLAUDE.md
./collected-data/.gitkeep
./diagrams/.gitkeep
./docs/superpowers/plans/2026-05-12-egressip-runbooks-plan.md
./docs/superpowers/specs/2026-05-12-egressip-diagnostic-runbooks-design.md
./knowledge-base/community/rcarrata-egressip-ovn.md
./knowledge-base/community/rcarrata-egressip-sdn.md
./knowledge-base/official-docs/egressip-api-reference.md
./knowledge-base/official-docs/ocp-4.16-networking.md
./knowledge-base/official-docs/ocp-4.18-egressip.md
./knowledge-base/official-docs/ocp-4.19-egressip.md
./knowledge-base/official-docs/ocp-4.20-egressip.md
./knowledge-base/official-docs/okd-4.16-egressip.md
./knowledge-base/official-docs/rosa-egressip.md
./knowledge-base/troubleshooting/kb-6247851-connectivity-issues.md
./knowledge-base/troubleshooting/kb-7005481-validate-egressip.md
./knowledge-base/troubleshooting/kb-7058538-failover-timings.md
./knowledge-base/upstream/deepwiki-egressip.md
./knowledge-base/upstream/ovn-k-egressip-design.md
./runbooks/01-pre-requisite-check.md
./runbooks/02-diagnostic.md
```

- [ ] **Step 2: Verify git status is clean**

```bash
git status
```

All files should be committed. If any are untracked, add and commit:

```bash
git add -A
git commit -m "chore: add implementation plan and any remaining files"
```

- [ ] **Step 3: Verify cross-references**

Spot-check that:
- `CLAUDE.md` references `runbooks/01-pre-requisite-check.md` and `runbooks/02-diagnostic.md` ✓
- Both runbooks reference `collected-data/` file paths consistently ✓
- Both runbooks reference `knowledge-base/` paths that exist ✓
- Runbook 2 Step 10 remediation table matches the decision tree ✓
