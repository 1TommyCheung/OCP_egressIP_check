# EgressIP Diagnostic Runbooks — Test Report

**Date:** 2026-05-12
**Cluster:** OCP 4.20.21 on AWS (us-east-2)
**VPC:** 10.0.0.0/16 (vpc-0bc0e676b5a8639c4)

---

## Test Environment

| Component | Details |
|-----------|---------|
| OCP Version | 4.20.21 |
| CNI | OVN-Kubernetes |
| Platform | AWS (us-east-2) |
| Worker-1 (egress node) | ip-10-0-12-250 (10.0.12.250), subnet 10.0.0.0/19, ENI capacity 14 |
| Worker-2 | ip-10-0-49-162 (10.0.49.162), subnet 10.0.32.0/19 |
| External test node | EC2 t3.micro (10.0.97.8), public subnet 10.0.96.0/21, Python HTTP server on port 8080 |
| EgressIP | 10.0.12.200, assigned to worker-1 |
| Test namespace | `egressip-test` (label: `env=egressip-test`) |
| Test pod | `test-pod` in `egressip-test` namespace (UBI 9 minimal) |
| Baseline pod | `baseline-pod` in `default` namespace |

---

## Phase 1: Runbook 1 (Pre-requisite Check)

### Results

| Step | Check | Result | Notes |
|------|-------|--------|-------|
| 0 | RBAC | PASS | All 6 checks returned `yes` |
| 1 | CNI = OVNKubernetes | PASS | |
| 1 | OCP >= 4.12 | PASS | 4.20.21 |
| 1 | reachabilityTotalTimeoutSeconds | PASS | `{}` = default (1 second) |
| 1 | Platform = AWS | PASS | |
| 2 | Egress-assignable nodes | INFO | Zero nodes labeled (expected — pre-setup) |
| 2 | AWS guard (no control plane labeled) | PASS | |
| 2 | ENI capacity | PASS | 14 available on worker-1 |
| 3 | Existing EgressIP objects | PASS | None (clean slate) |
| 3 | Existing EgressFirewall objects | PASS | None |
| 3 | UDN objects | PASS | None |

### EgressIP Setup

- Labeled worker-1: `oc label node ip-10-0-12-250.us-east-2.compute.internal k8s.ovn.org/egress-assignable=""`
- Created EgressIP CR: `egressip-test` with IP `10.0.12.200`, namespaceSelector `env=egressip-test`
- **Result:** EgressIP assigned to worker-1 within 5 seconds

---

## Phase 2: Verification

### Baseline (before EgressIP)

| Source | Destination | Seen Source IP |
|--------|-------------|---------------|
| test-pod (egressip-test) | 10.0.97.8:8080 | 10.0.12.250 (worker node IP) |
| baseline-pod (default) | 10.0.97.8:8080 | 10.0.12.250 (worker node IP) |

### After EgressIP Enabled

| Source | Destination | Seen Source IP | Expected |
|--------|-------------|---------------|----------|
| test-pod (egressip-test) | 10.0.97.8:8080 | **10.0.12.200** (EgressIP) | PASS |
| baseline-pod (default) | 10.0.97.8:8080 | 10.0.12.250 (node IP) | PASS |

### OVN Internals Verification (while working)

| Component | Expected | Actual | Status |
|-----------|----------|--------|--------|
| LR policy priority 102 | East-west exemption exists | Present (10.128.0.0/14 → allow) | PASS |
| LR policy priority 100 | Reroute for pod CIDR | Present (10.131.0.12 → 100.64.0.5) | PASS |
| NAT on GR_worker-1 | snat 10.131.0.12 → 10.0.12.200 | Present | PASS |
| OVS br-ex priority 105 | SNAT rule with pkt_mark=0x3f0 | Present | PASS |
| OVS br-ex priority 104 | Allow local pod subnet | Present | PASS |
| OVS br-ex priority 103 | Drop unmatched pod traffic | Present | PASS |

---

## Phase 3: Break Scenarios + Runbook 2 Validation

### Scenario A: Remove node label

**Break method:** `oc label node ip-10-0-12-250.us-east-2.compute.internal k8s.ovn.org/egress-assignable-`

**Observed behavior:** Traffic did NOT stop — it fell back to default SNAT (node IP 10.0.12.250). The EgressIP status showed `items: []` (unassigned).

**Runbook 2 Quick Triage results:**
- Check A (missing node label): **HIT** — zero nodes labeled
- Check B (EgressIP unassigned): **HIT** — `status.items` empty
- Root cause correctly identified. Quick Triage took < 2 minutes.

**Fix:** `oc label node ip-10-0-12-250.us-east-2.compute.internal k8s.ovn.org/egress-assignable=""`

**Recovery verified:** EgressIP reassigned within 5 seconds, source IP back to 10.0.12.200.

### Scenario C: EgressFirewall deny-all

**Break method:** Created EgressFirewall in `egressip-test` namespace with Allow 10.128.0.0/14, Deny 0.0.0.0/0

**Observed behavior:** EgressIP pod could NOT reach external node (curl timeout exit code 28). Baseline pod in default namespace still worked fine.

**Runbook 2 diagnostic flow:**
- Quick Triage: NO HIT (nodes labeled, EgressIP assigned)
- Step 3 (CR inspection): EgressIP assigned correctly
- Step 5 (Controller logs): No errors — showed `Adding egressFirewall default in namespace egressip-test`
- Step 6 (OVN internals): SNAT entry present and correct
- Step 7 (EgressFirewall check): **ROOT CAUSE FOUND** — deny rule on 0.0.0.0/0 blocks external after SNAT

**Fix:** `oc delete egressfirewall default -n egressip-test`

**Recovery verified:** External connectivity restored, source IP 10.0.12.200.

---

## Runbook Issues Found and Fixed

### Issue 1: OVS bridge name (CRITICAL)

**Problem:** Runbook 2 Step 6e referenced `breth0` as the OVS external bridge. On OCP 4.20 AWS, the bridge is `br-ex`.

**Root cause:** The upstream OVN-Kubernetes design doc uses `breth0` (the historic convention). OCP 4.20 on AWS uses `br-ex` by default.

**Fix:** Updated Step 6e to use `br-ex` with a note to verify via `ovs-vsctl list-br`. Added note that bare metal may use `breth0`.

### Issue 2: OVS container name (CRITICAL)

**Problem:** Runbook 2 Step 6e used `-c ovnkube-node` for OVS commands. This container does not exist on OCP 4.20.

**Actual containers on OCP 4.20 ovnkube-node pod:**
- `ovn-controller` — for OVS commands (`ovs-ofctl`, `ovs-vsctl`)
- `ovnkube-controller` — for OVN commands (`ovn-nbctl`, `ovn-sbctl`)
- `northd`, `nbdb`, `sbdb` — OVN daemon containers
- `ovn-acl-logging`, `kube-rbac-proxy-node`, `kube-rbac-proxy-ovn-metrics` — utility containers

**Fix:** Updated Step 6e to use `-c ovn-controller` for OVS commands. The `ovnkube-controller` container reference for `ovn-nbctl`/`ovn-sbctl` was already correct.

### Issue 3: Missing priority 104 (MINOR)

**Problem:** Runbook 2 Step 6e only searched for priorities 103 and 105. Priority 104 (allow local pod subnet) is also present and relevant.

**Fix:** Updated grep pattern to include priority 104 in both the runbook and spec.

### Issue 4: Scenario A behavior clarification (INFORMATIONAL)

**Observation:** Removing the egress-assignable label does NOT cause traffic to stop — it causes the EgressIP to become unassigned and traffic falls back to default SNAT (node IP). This is different from the Runbook 2 stated symptom of "traffic stops."

The "traffic stops" symptom specifically occurs when the EgressIP is assigned but OVN programming is broken (e.g., missing SNAT on gateway router, priority 103 drop rule active). The label removal scenario is more of a "wrong source IP" problem.

---

## AWS Test Infrastructure Created

| Resource | ID | Notes |
|----------|-----|-------|
| EC2 instance | i-0505c5709f7e0171f | t3.micro, 10.0.97.8, egressip-test-node |
| Security group | sg-00437d8290879c5f9 | egressip-test-node (TCP 8080 from VPC, SSH) |
| Key pair | egressip-test-key | Private key at /tmp/egressip-test-key.pem |

**Cleanup commands (when done):**
```bash
aws ec2 terminate-instances --instance-ids i-0505c5709f7e0171f
aws ec2 delete-security-group --group-id sg-00437d8290879c5f9
aws ec2 delete-key-pair --key-name egressip-test-key
oc delete egressip egressip-test egressip-app-b egressip-app-c
oc delete pod test-pod -n egressip-test
oc delete pod test-pod-b -n egressip-app-b
oc delete pod test-pod-c -n egressip-app-c
oc delete pod baseline-pod -n default
oc delete namespace egressip-test egressip-app-b egressip-app-c
oc label node ip-10-0-12-250.us-east-2.compute.internal k8s.ovn.org/egress-assignable-
oc label node ip-10-0-49-162.us-east-2.compute.internal k8s.ovn.org/egress-assignable-
```

---

## Phase 4: Multi-Namespace Multi-Node Test

### Setup

| Namespace | EgressIP | Assigned Node | Purpose |
|-----------|----------|---------------|---------|
| `egressip-test` | 10.0.12.200 | worker-1 (10.0.12.250) | Existing — single EgressIP on node |
| `egressip-app-b` | 10.0.49.200 | worker-2 (10.0.49.162) | Different node, different subnet |
| `egressip-app-c` | 10.0.12.201 | worker-1 (10.0.12.250) | Second EgressIP on same node |

### Verification Matrix

| Pod | Namespace | Expected Source IP | Actual Source IP | Result |
|-----|-----------|-------------------|-----------------|--------|
| test-pod | egressip-test | 10.0.12.200 | **10.0.12.200** | PASS |
| test-pod-b | egressip-app-b | 10.0.49.200 | **10.0.49.200** | PASS |
| test-pod-c | egressip-app-c | 10.0.12.201 | **10.0.12.201** | PASS |
| baseline-pod | default | 10.0.12.250 (node IP) | **10.0.12.250** | PASS |

### OVN State Verification

| Gateway Router | Expected SNAT entries | Actual | Result |
|----------------|----------------------|--------|--------|
| GR_worker-1 | 10.0.12.200 → 10.131.0.12, 10.0.12.201 → 10.131.0.15 | Match | PASS |
| GR_worker-2 | 10.0.49.200 → 10.131.0.14 | Match | PASS |
| No stale SNAT on any GR | No EgressIP on non-assigned GRs | Clean | PASS |

### Isolation Test

**Action:** Removed `egress-assignable` label from worker-2.

| Check | Expected | Actual | Result |
|-------|----------|--------|--------|
| NS-B EgressIP status | Unassigned (empty) | `[]` | PASS |
| NS-B connectivity | Fallback to node IP | 10.0.12.250 (fallback) | PASS |
| NS-A (worker-1) still works | 10.0.12.200 | 10.0.12.200 | PASS |
| NS-C (worker-1) still works | 10.0.12.201 | 10.0.12.201 | PASS |

**Recovery:** Re-labeled worker-2. NS-B recovered to 10.0.49.200 within 5 seconds.

### What This Validated

1. Multiple EgressIPs on different nodes with different subnets — PASS
2. Multiple EgressIPs on the same node (different source IPs per namespace) — PASS
3. Cross-node OVN rerouting (pod on worker-1, egress through worker-2) — PASS
4. ENI capacity (worker-1 holds 2 secondary IPs simultaneously) — PASS
5. Namespace isolation (breaking one EgressIP doesn't affect others) — PASS
6. EgressIP failover recovery on re-labeling — PASS
