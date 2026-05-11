---
source: https://access.redhat.com/solutions/6247851
fetch_date: 2026-05-12
title: "[RHOCP 4] EgressIP with OVN-Kubernetes causes network connectivity issues"
category: troubleshooting
subscription_required: true
status: FETCHED
---

# KB 6247851 — [RHOCP 4] EgressIP with OVN-Kubernetes causes network connectivity issues

## Environment

- Red Hat OpenShift Container Platform versions 4.6, 4.7, 4.8, 4.9
- OVN-Kubernetes networking

## Issue Description

When deploying an `EgressIP` resource to specific namespaces or pods, users may experience connectivity problems including:

- Intermittent connection drops
- Network timeouts when communicating with external services

These issues may appear initially functional but deteriorate over time after the EgressIP configuration is applied.

## Resolution

Red Hat Engineering identified this as a tracked bug (BZ #1976215) and released fixes across multiple versions:

- **v4.9.0**: Errata RHSA-2021:3759
- **v4.8.10**: Errata RHBA-2021:3299
- **v4.7.30**: Errata RHBA-2021:3422
- **v4.6.45**: Errata RHBA-2021:3517

## Diagnostic Steps

To check the NBDB status for an EgressIP, execute this command sequence:

```bash
EGRESS_NAME=egressips-crd-name
POD=$(oc -n openshift-ovn-kubernetes get pod -o custom-columns=POD:.metadata.name --no-headers --selector='app==ovnkube-master' | head -n1)
oc -n openshift-ovn-kubernetes exec $POD -c ovnkube-master -it -- ovsdb-client --private-key=/ovn-cert/tls.key --certificate=/ovn-cert/tls.crt --ca-cert=/ovn-ca/ca-bundle.crt -f csv --no-headings dump ssl:localhost:9641 OVN_Northbound NAT | grep "name=$EGRESS_NAME" | tr -d '"' | cut -d ',' -f5,9 | sort -u
```

The bug manifests when an IP address appears assigned to multiple worker nodes simultaneously — indicating improper dual-node attachment that causes the connectivity failures.
