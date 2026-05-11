---
source: https://docs.redhat.com/en/documentation/red_hat_openshift_service_on_aws_classic_architecture/4/html/ovn-kubernetes_network_plugin/configuring-egress-ips-ovn
fetch_date: "2026-05-12"
ocp_versions: ["4.x-ROSA"]
category: official-docs
note: >
  Red Hat docs returned HTTP 403 (bot protection). Content sourced from the
  openshift/openshift-docs GitHub repository (main branch), using the
  openshift-rosa AsciiDoc conditional variant to render ROSA-specific content.
  The same assembly file and modules are used for both OCP and ROSA, with
  ifdef/ifndef blocks controlling ROSA-specific differences.
---

# Configuring an Egress IP Address -- ROSA (Red Hat OpenShift Service on AWS)

As a cluster administrator, you can configure the OVN-Kubernetes Container Network Interface (CNI) network plugin to assign one or more egress IP addresses to a namespace, or to specific pods in a namespace.

---

## ROSA-Specific Differences from Self-Managed OCP

This section highlights the key differences when configuring EgressIP on ROSA compared to self-managed OpenShift Container Platform.

### 1. Node Labeling Uses `rosa` CLI Instead of `oc`

On ROSA, you label nodes for egress IP assignment using the `rosa` CLI and machine pools, NOT `oc label nodes`:

```terminal
$ rosa edit machinepool <machinepool_name> --cluster=<cluster_name> --labels "k8s.ovn.org/egress-assignable="
```

> **IMPORTANT:** This command replaces any existing node labels on your machinepool. You should include any of the desired labels to the `--labels` field to ensure that your existing node labels persist.

### 2. Sections NOT Available on ROSA

The following sections/features are excluded from ROSA documentation (filtered by `ifndef::openshift-rosa[]`):

- **Multi-NIC considerations** -- Egress IP on additional network interfaces is NOT available on ROSA
- **Dual-stack networking for EgressIP** -- Not available on ROSA
- **Azure-specific egress IP support note** -- Not applicable
- **GCP IP address capacity limits** -- Not applicable (ROSA is AWS-only)
- **Azure IP address capacity limits** -- Not applicable
- **egressIPConfig / failover configuration** -- Not available on ROSA (filtered by `ifndef::openshift-rosa,openshift-rosa-hcp[]`)
- **Linux network configuration warning** (ifcfg-eth0) -- Not shown on ROSA

### 3. Platform Support is AWS-Only

ROSA runs exclusively on AWS. Platform support table is not shown; only the AWS IP capacity limits section is relevant.

### 4. Control Plane Node Restriction

> **IMPORTANT:** The assignment of egress IP addresses to control plane nodes with the EgressIP feature is not supported on ROSA.

### 5. HCP (Hosted Control Planes) Considerations

In HCP ROSA clusters, application pods and ingress router pods run on the same node. If you configure an egress IP address for an application project in this scenario, the IP address is not used when you send a request to a route from the application project.

---

## Egress IP Address Architectural Design and Implementation

By using the ROSA egress IP address functionality, you can ensure that the traffic from one or more pods in one or more namespaces has a consistent source IP address for services outside the cluster network.

### AWS IP Address Capacity Limits

On AWS, constraints on IP address assignments depend on the instance type configured. For more information, see [IP addresses per network interface per instance type](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-eni.html#AvailableIpPerENI).

```
IP capacity = public cloud default capacity - sum(current IP assignments)
```

Check capacity: `oc get node <node_name> -o yaml` -- inspect `cloud.network.openshift.io/egress-ipconfig` annotation.

#### Example annotation on AWS

```yaml
cloud.network.openshift.io/egress-ipconfig: [
  {
    "interface":"eni-078d267045138e436",
    "ifaddr":{"ipv4":"10.0.128.0/18"},
    "capacity":{"ipv4":14,"ipv6":15}
  }
]
```

---

## EgressIP Object

```yaml
apiVersion: k8s.ovn.org/v1
kind: EgressIP
metadata:
  name: <name>
spec:
  egressIPs:
  - <ip_address>
  namespaceSelector:
    ...
  podSelector:
    ...
```

### Example with podSelector

```yaml
apiVersion: k8s.ovn.org/v1
kind: EgressIP
metadata:
  name: egress-group1
spec:
  egressIPs:
  - 192.168.126.11
  - 192.168.126.102
  podSelector:
    matchLabels:
      app: web
  namespaceSelector:
    matchLabels:
      env: prod
```

### Example with matchExpressions

```yaml
apiVersion: k8s.ovn.org/v1
kind: EgressIP
metadata:
  name: egress-group2
spec:
  egressIPs:
  - 192.168.127.30
  - 192.168.127.40
  namespaceSelector:
    matchExpressions:
    - key: environment
      operator: NotIn
      values:
      - development
```

---

## Assignment of Egress IPs to a Namespace, Nodes, and Pods

To assign one or more egress IPs to a namespace or specific pods in a namespace, the following conditions must be satisfied:

- At least one node in your cluster must have the `k8s.ovn.org/egress-assignable: ""` label.
- An `EgressIP` object exists that defines one or more egress IP addresses to use as the source IP address for traffic leaving the cluster from pods in a namespace.

> **IMPORTANT:** If you create `EgressIP` objects prior to labeling any nodes in your cluster for egress IP assignment, OpenShift Container Platform might assign every egress IP address to the first node with the `k8s.ovn.org/egress-assignable: ""` label.
>
> Always apply the label to the nodes you intend to host the egress IP addresses BEFORE creating any `EgressIP` objects.

Key behaviors:
- An egress IP address is never assigned to more than one node at a time.
- Egress IPs are equally balanced between available nodes.
- If a node becomes unavailable, egress IPs are automatically reassigned.
- No guarantee which egress IP is used when a pod matches multiple `EgressIP` objects.

---

## Assigning an Egress IP Address to a Namespace

### Prerequisites

- Install the OpenShift CLI (`oc`).
- Log in to the cluster as a cluster administrator.
- Configure at least one node to host an egress IP address (via `rosa edit machinepool`).

### Procedure

1. Create an `EgressIP` object:

   ```yaml
   apiVersion: k8s.ovn.org/v1
   kind: EgressIP
   metadata:
     name: egress-project1
   spec:
     egressIPs:
     - 192.168.127.10
     - 192.168.127.11
     namespaceSelector:
       matchLabels:
         env: qa
   ```

2. Apply the object:

   ```terminal
   $ oc apply -f <egressips_name>.yaml
   ```

3. Label the namespace:

   ```terminal
   $ oc label ns <namespace> env=qa
   ```

### Verification

```terminal
$ oc get egressip -o yaml
```

> **NOTE:** `oc get egressip` only returns one egress IP address. Use `-o yaml` or `-o json` for all addresses.

---

## Labeling a Node to Host Egress IP Addresses (ROSA)

On ROSA, use the `rosa` CLI:

```terminal
$ rosa edit machinepool <machinepool_name> --cluster=<cluster_name> --labels "k8s.ovn.org/egress-assignable="
```

> **IMPORTANT:** This command replaces any existing node labels on your machinepool. You should include any of the desired labels to the `--labels` field to ensure that your existing node labels persist.

This is the critical ROSA-specific difference from self-managed OCP, where you would use:

```terminal
$ oc label nodes <node_name> k8s.ovn.org/egress-assignable=""
```

---

## Features NOT Available on ROSA

The following features documented for self-managed OCP are NOT available on ROSA:

1. **EgressIP failover configuration** (`reachabilityTotalTimeoutSeconds`) -- Not configurable on ROSA
2. **Multi-NIC egress IP** -- Not available (ROSA is not bare-metal)
3. **Dual-stack networking for EgressIP** -- Not available on ROSA
4. **Secondary host network egress** -- Not available

---

## Additional Resources

- [LabelSelector meta/v1](https://docs.openshift.com/container-platform/4.14/rest_api/objects/index.html#labelselector-meta-v1)
- [LabelSelectorRequirement meta/v1](https://docs.openshift.com/container-platform/4.14/rest_api/objects/index.html#labelselectorrequirement-meta-v1)
