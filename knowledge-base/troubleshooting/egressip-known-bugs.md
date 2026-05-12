---
source: compiled from GitHub PRs, Red Hat errata, Jira, KB articles, field observations
fetch_date: 2026-05-12
category: troubleshooting
description: "Comprehensive EgressIP bug matrix with confidence metadata, three-plane diagnostics model, AWS state chain, and upgrade residual-state guidance"
---

# Known EgressIP Bugs — Comprehensive Version Matrix

## Confidence Metadata

Each bug entry includes a validation source and confidence level:

| Confidence | Meaning | Use by agents |
|------------|---------|---------------|
| **high** | Publicly validated via Red Hat release notes or KB article | Safe to recommend remediation |
| **medium** | Strong upstream/engineering evidence (merged PRs, Jira) | Recommend with caveat |
| **provisional** | Field-observed or pending public confirmation | Flag as unconfirmed, verify before acting |

Validation sources: `release-notes`, `KB-confirmed`, `upstream-PR`, `field-observed`

---

## Bugs NOT fixed in 4.20.5 (require upgrade to 4.20.8+)

| Bug ID | Summary | Root Cause | Fixed In | Confidence | Validation |
|--------|---------|------------|----------|------------|------------|
| **OCPBUGS-62273** | Stale GARP after node reboot/pod restart | ovn-controller reads stale SB DB before ovnkube-controller syncs, sends incorrect GARPs for EgressIPs that may have moved | **4.20.8** | high | release-notes, upstream-PR |
| **OCPBUGS-65618** | EgressIP failover sends GARP with 0.0.0.0 | `net.ParseIP()` returns 16-byte IPv6-mapped format; code extracts wrong bytes | **4.20.8+** | high | upstream-PR, KB-confirmed |
| **OCPBUGS-63234** | IPv6 EgressIP failover fails permanently | DAD incorrectly disables EgressIPv6 when briefly on both nodes during failover | **4.20.9+** | medium | upstream-PR |
| **OCPBUGS-64855/63686** | Stale SNAT+LRP during failover + controller restart | Simultaneous node reboot + controller restart → stale informer cache → old SNAT/LRP persist | **4.20.8+** | high | upstream-PR, field-observed |
| **OCPBUGS-61864** | Duplicate EgressIP from route add/delete | Route change causes link to temporarily disappear; `isEgressIPOnLink` fails; sync drops from queue without cleanup | **4.20.13+** | medium | upstream-PR |
| **OCPBUGS-49368** | Duplicate EgressIP on multiple workers | Same EIP attached to multiple worker nodes simultaneously | **4.20.14+** | medium | upstream-PR |
| **OCPBUGS-65688/66235** | CPIC assignment fails on node removal | CloudPrivateIPConfig created but cloud assignment fails when node removed; later reconciliation fails with "already exists" | **4.20.11+** | medium | upstream-PR |
| **OCPBUGS-66049** | Stale conntrack UDP for deleted DNS pods | Conntrack cleanup uses endpoint port instead of service port | **4.20.11** | high | release-notes |
| **OCPBUGS-77357** | Stale conntrack UDP for NodePorts | EndpointSlice update doesn't flush entries for removed endpoints on different nodes | **4.20.15+** | medium | upstream-PR |
| **OCPBUGS-82115** | EgressIP secondary network bridge config | Skip bridge configuration for secondary network IPs (critical severity) | **Pending verification (projected late 4.20.z)** | provisional | upstream-PR, pending release-notes confirmation |

## Bugs FIXED in 4.20.5 or earlier

| Bug ID | Summary | Fixed In | Confidence |
|--------|---------|----------|------------|
| OCPBUGS-62336 | EgressIP controller deadlock | 4.20.0 GA | high |
| OCPBUGS-63631 | Pending pods in EgressIP status | 4.20.3 | high |
| OCPBUGS-59531 | Startup syncer regression (UDN refactor) | 4.18.22 → 4.20 | high |
| OCPBUGS-53028/56506 | Multi-NIC priority 100 conflict | 4.20.0 GA | high |
| OCPBUGS-15140 | Stale SNAT for completed pods | 4.13 | high |
| OCPBUGS-7317 | Stale SNAT entries by node | 4.12 | high |
| OCPBUGS-1520 | Incorrect SNAT logic | 4.11 | high |
| OCPBUGS-48828 | Dual-stack wrong IP family SNAT | 4.17 | high |
| OCPBUGS-38705 | Stale LRP nexthops on node delete | 4.16 | high |
| OCPBUGS-17123 | Stale status after master restart | 4.13 | high |
| BZ#2105265 | Stale conntrack with ECMP | 4.11 | high |
| BZ#1976215 | Dual-node attachment (original) | 4.9 | high |

---

## EgressIP Three-Plane Diagnostics Model

EgressIP troubleshooting requires validating three separate state planes. **Never conclude EgressIP health from a single plane.**

| Plane | Purpose | Primary Tools |
|-------|---------|---------------|
| **OVN Desired State** | Intended routing/NAT as programmed by ovnkube-controller | `ovn-nbctl lr-nat-list`, `ovn-nbctl lr-policy-list` |
| **OVN Database State** | Actual persisted entries in NB/SB databases | `ovsdb-client dump`, `ovn-sbctl lflow-list` |
| **Kernel Dataplane State** | Active packet forwarding, NAT, conntrack | `conntrack -L --zone 64000`, `ovs-ofctl dump-flows br-ex` |

**A cluster may appear healthy in one plane while failing in another:**

| Scenario | OVN Desired | OVN DB | Dataplane | Result |
|----------|-------------|--------|-----------|--------|
| Clean state | Correct | Correct | Correct | Working |
| Stale conntrack | Correct | Correct | **Stale** | Intermittent failures |
| Stale SNAT post-upgrade | Correct | **Stale** | Stale | Wrong source IP |
| Incomplete reconciliation | Correct | **Missing** | Missing | Traffic dropped |
| Dual-assignment bug | **Conflicting** | Conflicting | Conflicting | Random routing |

**Diagnostic rule:** Check all three planes. Cross-reference findings. A fix that addresses one plane may leave residual state in another.

---

## AWS EgressIP State Chain

AWS EgressIP assignment involves multiple reconciliation layers. A failure at any layer breaks egress.

```
EgressIP CR (Kubernetes API)
  → OVN desired state (ovnkube-controller writes NB DB)
    → CloudPrivateIPConfig / CPIC (cloud-controller reconciles)
      → AWS ENI secondary IP assignment (AWS API)
        → OVN SNAT programming (ovn-controller reads SB DB)
          → OVS flow rules on br-ex (dataplane)
            → conntrack state (zone 64000)
```

**A successful OVN assignment does NOT guarantee AWS ENI assignment succeeded.**

Always validate the full chain:

```bash
# 1. EgressIP CR status
oc get egressip <NAME> -o json | jq '.status.items'

# 2. CPIC object (AWS)
oc get cloudprivateipconfig -o yaml 2>/dev/null | grep -A5 "<EGRESS_IP>"

# 3. OVN NAT
ovn-nbctl lr-nat-list GR_<NODE>

# 4. OVS flows
ovs-ofctl dump-flows br-ex | grep "priority=(103|105)"

# 5. External observed source IP
curl http://<EXTERNAL_TEST_NODE>:8080
```

Confidence: high (validated on OCP 4.20.21 AWS)

---

## Bare Metal EgressIP State Chain

Bare metal EgressIP uses a fundamentally different mechanism than AWS. There is **no CPIC and no cloud controller**. IP assignment is handled locally by the `linkmanager` package within `ovnkube-node`, and L2 reachability depends on GARP/NDP announcements.

```
EgressIP CR (Kubernetes API)
  → OVN desired state (ovnkube-controller writes NB DB)
    → linkmanager AddAddress (netlink.AddrAdd — adds IP to host interface)
      → GARP/NDP announcement (ovn-controller pinctrl via br-ex)
        → upstream switch ARP cache updated
          → OVN SNAT (gateway router NAT entry)
            → OVS flow rules on br-ex/breth0 (dataplane)
              → conntrack state (zone 64000)
                → [Multi-NIC only] iptables SNAT + IP rules + routing table
```

### Layer-by-layer validation

```bash
# Layer 1: EgressIP CR
oc get egressip <NAME> -o json | jq '.status.items'

# Layer 2: OVN desired state (NB DB)
oc exec -n openshift-ovn-kubernetes <POD> -c ovnkube-controller -- \
  ovn-nbctl --no-leader-only lr-nat-list GR_<NODE>

# Layer 3: IP assigned to host interface (replaces CPIC)
oc debug node/<NODE> -- chroot /host ip addr show | grep <EGRESS_IP>

# Layer 4: GARP/NDP (bare-metal-only — no equivalent on AWS)
oc debug node/<NODE> -- chroot /host ip neigh show | grep <EGRESS_IP>
# Manual GARP remediation:
# arping -c 3 -A -I <INTERFACE> <EGRESS_IP>

# Layer 5: OVN SNAT (same check as AWS)
oc exec -n openshift-ovn-kubernetes <POD> -c ovnkube-controller -- \
  ovn-nbctl --no-leader-only lr-nat-list GR_<NODE> | grep <EGRESS_IP>

# Layer 6: OVS flows
oc exec -n openshift-ovn-kubernetes <POD> -c ovn-controller -- \
  ovs-ofctl dump-flows br-ex | grep -E "priority=(103|104|105)"
# Note: bridge may be breth0 on some bare metal — check with ovs-vsctl list-br

# Layer 7: Conntrack
oc exec -n openshift-ovn-kubernetes <POD> -c ovn-controller -- \
  conntrack -L --zone 64000 | grep <EGRESS_IP>
```

### Multi-NIC additional checks (Layer 7b)

When EgressIP is on a secondary (non-OVN) interface, iptables replaces OVN NAT:

```bash
# iptables SNAT chain
oc debug node/<NODE> -- chroot /host iptables-save -t nat | grep "EGRESS-IP-Multi-NIC"

# Mangle table CONNMARK (mark 0x3f0 = 1008)
oc debug node/<NODE> -- chroot /host iptables-save -t mangle | grep -i "connmark\|0x3f0"

# IP rules (priority 6000 for EgressIP routing)
oc debug node/<NODE> -- chroot /host ip rule show | grep "6000\|5999"

# EgressIP-specific routing table
oc debug node/<NODE> -- chroot /host ip route show table 1111
```

### Bare-metal-specific failure modes

| Failure Mode | Symptom | Detection | Root Cause |
|-------------|---------|-----------|------------|
| **Stale GARP** (OCPBUGS-62273/65618) | EgressIP assigned + NAT correct + no external traffic | `ip neigh show` missing ARP entry; check node uptime | ovn-controller sends stale GARP before SBDB sync |
| **ARP cache timeout** | Works initially, stops after hours | `ip neigh show` on upstream router — entry expired | Switch ARP aging; GARP not re-sent frequently enough |
| **GARP doesn't cross L2 boundary** | Works for some destinations, not others | EgressIP in different subnet than node primary IP | GARP is L2-only, doesn't cross routers |
| **IP conflict** | Intermittent connectivity, traffic flaps | `arping -D -c 3 -I <IF> <EIP>` — exit code 1 = duplicate | Another device uses the same IP on the L2 segment |
| **Multi-NIC routing conflict** | Wrong interface used for egress | `ip rule show` + `ip route show table 1111` | Conflicting IP rules or missing routing table |
| **Interface not up** | EgressIP assigned but IP not on node | `ip link show <IF>` — state not UP | Interface down or removed |
| **Stale NAT in NBDB** (BZ#2062842) | Return traffic goes to wrong node | `ovn-nbctl find nat external_ids:name=<EIP>` — duplicates | Orphaned NAT entries after migration |

### MetalLB BGP alternative (OCP 4.20+)

Starting in OCP 4.20, MetalLB can announce EgressIPs via BGP instead of GARP, avoiding all GARP-related failure modes:

```bash
# Check if MetalLB BGP is configured
oc get bgppeer -n metallb-system 2>/dev/null
oc get ipaddresspool -n metallb-system 2>/dev/null
```

Confidence: high (upstream design doc, KB-confirmed, field-observed)

---

## Selector Overlap Risk

Pods or namespaces matching multiple EgressIP objects may produce non-deterministic EgressIP assignment behavior.

### Detection

```bash
oc get egressip -o json | jq '.items[] | {
  name: .metadata.name,
  namespaceSelector: .spec.namespaceSelector,
  podSelector: .spec.podSelector,
  egressIPs: .spec.egressIPs
}'
```

### Risk indicators

- Same namespace matches multiple EgressIP CRs
- Same pod labels match multiple podSelectors
- Overlapping namespaceSelector + podSelector combinations

### Impact

- Unexpected source IP selection
- Intermittent SNAT behavior
- Difficult-to-debug routing inconsistencies

### Recommendation

Ensure selector combinations are mutually exclusive whenever deterministic EgressIP behavior is required.

Confidence: high (Red Hat official docs, field-observed)

---

## Egress Node Label Removal Behavior

Removing the `k8s.ovn.org/egress-assignable` label does NOT always cause traffic failure. The actual behavior depends on cluster state:

| Condition | Behavior |
|-----------|----------|
| Other eligible nodes exist in the same subnet | EgressIP reassigns to another node |
| No eligible nodes in the same subnet | EgressIP goes unassigned, traffic falls back to default node SNAT |
| No eligible nodes at all | EgressIP goes unassigned, traffic falls back to default node SNAT |
| Node reboots during reassignment (< 4.20.8) | Stale GARP may cause upstream ARP to point to wrong node |

### Validation after label change

```bash
# Check assignment status
oc get egressip -o yaml

# Verify actual source IP (OVN status alone is insufficient)
oc exec -n <NS> <POD> -- curl -s http://<EXTERNAL_TEST_NODE>:8080
```

**Observed external source IP must always be validated. OVN status alone is insufficient.**

Confidence: high (validated on OCP 4.20.21)

---

## Post-Upgrade Residual State Warning

Upgrading OpenShift does NOT automatically guarantee cleanup of:

- Stale SNAT entries in OVN NB database
- Stale logical router policies with old nexthops
- Stale conntrack flows in zone 64000
- Incorrect GARPs cached on upstream switches
- Duplicate EgressIP ownership remnants in CPIC objects

### Recommended validation after upgrade

```bash
# Check OVN NAT state
ovn-nbctl --no-leader-only lr-nat-list GR_<NODE>

# Check conntrack
conntrack -L --zone 64000 | head -20

# Check EgressIP status
oc get egressip -o yaml

# Verify external source IP
curl http://<EXTERNAL_TEST_NODE>:8080
```

### If stale state persists after upgrade

```bash
# Flush conntrack
conntrack -F --zone 64000

# Force OVN reconciliation
oc delete pod -n openshift-ovn-kubernetes -l app=ovnkube-node
```

Confidence: high (KB-confirmed, field-observed)

---

## Conntrack / OVN Database Diagnostics

### Inspecting OVN NB Database for stale SNAT

Adapted from KB 6247851 for OCP 4.20 (no `ovnkube-master` pod):

```bash
OVN_POD=$(oc get pods -n openshift-ovn-kubernetes -l app=ovnkube-node -o jsonpath='{.items[0].metadata.name}')

# Method 1: ovn-nbctl (human-readable) — checks OVN Desired State plane
oc exec -n openshift-ovn-kubernetes $OVN_POD -c ovnkube-controller -- \
  ovn-nbctl --no-leader-only lr-nat-list GR_<NODE_NAME>

# Method 2: ovsdb-client dump (raw database) — checks OVN Database State plane
oc exec -n openshift-ovn-kubernetes $OVN_POD -c nbdb -- \
  ovsdb-client dump unix:/var/run/ovn/ovnnb_db.sock OVN_Northbound NAT 2>&1 | \
  grep -i "egressip\|snat"
```

**Stale SNAT indicators:**
- SNAT entry on a GR for a node that is NOT the assigned egress node
- SNAT `external_ip` is a node IP instead of the EgressIP
- SNAT `logical_ip` is a pod IP that no longer exists
- Same EgressIP appears in NAT list of multiple GRs
- `k8s.ovn.org/owner-type` says EgressIP but the referenced pod/namespace doesn't match

### Inspecting conntrack entries (Kernel Dataplane State plane)

```bash
# Conntrack entries in zone 64000 (EgressIP SNAT zone)
oc exec -n openshift-ovn-kubernetes $OVN_POD -c ovn-controller -- \
  conntrack -L --zone 64000 2>&1 | head -20

# Filter for EgressIP-specific entries
oc exec -n openshift-ovn-kubernetes $OVN_POD -c ovn-controller -- \
  conntrack -L --zone 64000 -p tcp 2>&1 | grep "<EGRESS_IP>"

# Count total entries
oc exec -n openshift-ovn-kubernetes $OVN_POD -c ovn-controller -- \
  conntrack -C 2>&1
```

**Stale conntrack indicators:**
- Entries with `src=<OLD_EGRESS_IP>` after EgressIP was changed
- Entries in `TIME_WAIT` or `CLOSE` state that persist for abnormally long
- Entries referencing a destination that should be blocked by EgressFirewall
- Unusually high conntrack count (> 10000 on a node with few pods)

### Remediation: Flush conntrack + force OVN reconciliation

```bash
# Step 1: Flush stale conntrack in EgressIP zone (drops active connections briefly)
oc exec -n openshift-ovn-kubernetes $OVN_POD -c ovn-controller -- \
  conntrack -F --zone 64000

# Step 2: Restart ovnkube-node pod to force full OVN reconciliation
oc delete pod <OVNKUBE_NODE_POD> -n openshift-ovn-kubernetes

# Step 3 (nuclear): If individual pod restart doesn't help, restart all OVN pods
oc delete pods -n openshift-ovn-kubernetes -l app=ovnkube-node
oc delete pods -n openshift-ovn-kubernetes -l app=ovnkube-control-plane
```

### Red Hat KB Articles

- [KB 6247851 — EgressIP with OVN-K causes connectivity issues](https://access.redhat.com/solutions/6247851)
- [KB 6979823 — nodeIP instead of egressIP, incorrect NAT entries](https://access.redhat.com/solutions/6979823)
- [KB 7125049 — EgressIP traffic flow interrupted or failing intermittently](https://access.redhat.com/solutions/7125049)
- [KB 7124817 — EgressIP not working after migrating to 4.18](https://access.redhat.com/solutions/7124817)
- [KB 6664731 — Duplicate EgressIP node assignments](https://access.redhat.com/solutions/6664731)
- [KB 7005481 — How to validate EgressIP is working/assigned properly](https://access.redhat.com/solutions/7005481)

---

## Recommendation by Customer Version

| Version | Status | Action |
|---------|--------|--------|
| 4.20.0–4.20.7 | Missing critical EgressIP fixes | Upgrade to 4.20.8+ minimum |
| 4.20.8–4.20.10 | Has GARP/failover fixes, missing conntrack + CPIC fixes | Upgrade to 4.20.11+ |
| 4.20.11–4.20.14 | Has conntrack fixes, missing duplicate EIP fixes | Upgrade to 4.20.15+ |
| 4.20.15+ | Contains fixes for all currently tracked major EgressIP issues in this matrix. **Still validate for stale OVN/conntrack state after upgrades** — operational dataplane state is not guaranteed clean by version alone. | Current recommended minimum |
| 4.20.21 | Latest z-stream | Best option |

---

## Bug Entry Metadata Schema (for programmatic consumption)

Future structured format for agent consumption:

```yaml
- bug_id: OCPBUGS-62273
  title: Stale GARP after node reboot
  root_cause: >
    ovn-controller reads stale SB DB before ovnkube-controller
    completes reconciliation, sending GARPs for moved EgressIPs
  affected_versions: ["4.20.0", "4.20.1", "4.20.2", "4.20.3", "4.20.4", "4.20.5", "4.20.6", "4.20.7"]
  fixed_in: "4.20.8"
  symptoms:
    - wrong ARP ownership on upstream switch
    - intermittent egress failure after node reboot
    - traffic routed to previous egress node
  diagnostic_plane: [ovn-db, dataplane]
  validation: [release-notes, upstream-PR]
  confidence: high
  remediation:
    - restart ovnkube-node pod on affected node
    - flush stale ARP on upstream switch
    - validate lr-nat-list shows correct node assignment
    - verify external source IP matches EgressIP
```
