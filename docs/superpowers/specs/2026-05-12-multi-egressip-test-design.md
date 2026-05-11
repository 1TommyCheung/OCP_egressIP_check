# Multi-Namespace Multi-Node EgressIP Test — Design Spec

## Goal

Test EgressIP with multiple namespaces, multiple EgressIP addresses, and multiple egress nodes to validate the full capability.

## Test Matrix

| Namespace | EgressIP | Assigned Node | Subnet | Tests |
|-----------|----------|---------------|--------|-------|
| `egressip-test` (existing) | 10.0.12.200 | worker-1 (10.0.12.250) | 10.0.0.0/19 | Existing setup — already verified |
| `egressip-app-b` | 10.0.49.200 | worker-2 (10.0.49.162) | 10.0.32.0/19 | Different node, different subnet |
| `egressip-app-c` | 10.0.12.201 | worker-1 (10.0.12.250) | 10.0.0.0/19 | Second EgressIP on same node |

## What This Validates

1. **Multiple EgressIPs on different nodes** — traffic from ns-B routes through worker-2, not worker-1
2. **Multiple EgressIPs on same node** — two different namespaces using worker-1 get different source IPs
3. **Cross-node OVN routing** — pods on worker-1 in ns-B get rerouted to worker-2 for egress
4. **ENI capacity** — worker-1 holds 2 secondary IPs, worker-2 holds 1
5. **Isolation** — changing/breaking one EgressIP doesn't affect the others

## Infrastructure

- External test node: 10.0.97.8:8080 (already running)
- worker-1 already labeled `egress-assignable`
- worker-2 needs `egress-assignable` label (already labeled from earlier, may need re-check)

## Execution Steps

1. Verify worker-2 is labeled egress-assignable
2. Create namespace `egressip-app-b` with label `env=app-b`
3. Create namespace `egressip-app-c` with label `env=app-c`
4. Create EgressIP CR for ns-B (10.0.49.200, worker-2 subnet)
5. Create EgressIP CR for ns-C (10.0.12.201, worker-1 subnet)
6. Deploy test pods in each namespace
7. Verify each pod shows correct EgressIP on external node
8. Cross-test: verify ns isolation (ns-B pod doesn't use ns-A's EgressIP)
9. Break test: remove worker-2 label, verify ns-B EgressIP goes unassigned while ns-A/C still work
10. Document results
