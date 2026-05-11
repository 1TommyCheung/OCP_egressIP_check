---
source: https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/ovn-kubernetes_network_plugin/configuring-egress-ips-ovn
fetch_date: "2026-05-12"
ocp_versions: ["4.20"]
category: official-docs
note: >
  Red Hat docs returned HTTP 403 (bot protection). Content sourced from the
  openshift/openshift-docs GitHub repository, enterprise-4.20 branch and main
  branch modules, which is the upstream source for the rendered documentation.
  AsciiDoc conditionals resolved for the OCP (non-ROSA) product variant.
---

# Configuring an Egress IP Address -- OCP 4.20 (OVN-Kubernetes)

As a cluster administrator, you can configure the OVN-Kubernetes Container Network Interface (CNI) network plugin to assign one or more egress IP addresses to a namespace, or to specific pods in a namespace.

---

## Egress IP Address Architectural Design and Implementation

By using the OpenShift Container Platform egress IP address functionality, you can ensure that the traffic from one or more pods in one or more namespaces has a consistent source IP address for services outside the cluster network.

For example, you might have a pod that periodically queries a database that is hosted on a server outside of your cluster. To enforce access requirements for the server, a packet filtering device is configured to allow traffic only from specific IP addresses. To ensure that you can reliably allow access to the server from only that specific pod, you can configure a specific egress IP address for the pod that makes the requests to the server.

An egress IP address assigned to a namespace is different from an egress router, which is used to send traffic to specific destinations.

In some cluster configurations, application pods and ingress router pods run on the same node. If you configure an egress IP address for an application project in this scenario, the IP address is not used when you send a request to a route from the application project.

> **IMPORTANT:** Egress IP addresses must not be configured in any Linux network configuration files, such as `ifcfg-eth0`.

### Platform Support

The Egress IP address feature that runs on a primary host network is supported on the following platforms:

| Platform | Supported |
|---|---|
| Bare metal | Yes |
| VMware vSphere | Yes |
| Red Hat OpenStack Platform (RHOSP) | Yes |
| Amazon Web Services (AWS) | Yes |
| Google Cloud Platform (GCP) | Yes |
| Microsoft Azure | Yes |
| IBM Z and IBM LinuxONE | Yes |
| IBM Z and IBM LinuxONE for RHEL KVM | Yes |
| IBM Power | Yes |
| Nutanix | Yes |

> **IMPORTANT:** Support for egress IP addresses in Microsoft Azure is restricted to the infra subnet. As a workaround for this limitation, you can use a Network Address Translation (NAT) gateway instead of a general purpose public load balancer.

The Egress IP address feature that runs on secondary host networks is supported on the following platform:

| Platform | Supported |
|---|---|
| Bare metal | Yes |

> **IMPORTANT:** The assignment of egress IP addresses to control plane nodes with the EgressIP feature is not supported on a cluster provisioned on Amazon Web Services (AWS). ([BZ#2039656](https://bugzilla.redhat.com/show_bug.cgi?id=2039656)).

### Public Cloud Platform Considerations

Typically, public cloud providers place a limit on egress IP addresses. This means that there is a constraint on the absolute number of assignable IP addresses per node for clusters provisioned on public cloud infrastructure. The maximum number of assignable IP addresses per node, or the _IP capacity_, can be described in the following formula:

```
IP capacity = public cloud default capacity - sum(current IP assignments)
```

While the Egress IP addresses capability manages the IP address capacity per node, it is important to plan for this constraint in your deployments. For example, if a public cloud provider limits IP address capacity to 10 IP addresses per node, and you have 8 nodes, the total number of assignable IP addresses is only 80. To achieve a higher IP address capacity, you would need to allocate additional nodes.

To confirm the IP capacity and subnets for any node in your public cloud environment, you can enter the `oc get node <node_name> -o yaml` command. The `cloud.network.openshift.io/egress-ipconfig` annotation includes capacity and subnet information for the node.

The annotation value is an array with a single object with fields that provide the following information for the primary network interface:

- `interface`: Specifies the interface ID on AWS and Azure and the interface name on GCP.
- `ifaddr`: Specifies the subnet mask for one or both IP address families.
- `capacity`: Specifies the IP address capacity for the node. On AWS, the IP address capacity is provided per IP address family. On Azure and GCP, the IP address capacity includes both IPv4 and IPv6 addresses.

Automatic attachment and detachment of egress IP addresses for traffic between nodes are available.

> **NOTE:** When an OpenStack cluster administrator assigns a floating IP to the reservation port, OpenShift Container Platform cannot delete the reservation port. The `CloudPrivateIPConfig` object cannot perform delete and move operations until an OpenStack cluster administrator unassigns the floating IP from the reservation port.

#### Example `cloud.network.openshift.io/egress-ipconfig` annotation on AWS

```yaml
cloud.network.openshift.io/egress-ipconfig: [
  {
    "interface":"eni-078d267045138e436",
    "ifaddr":{"ipv4":"10.0.128.0/18"},
    "capacity":{"ipv4":14,"ipv6":15}
  }
]
```

#### Example `cloud.network.openshift.io/egress-ipconfig` annotation on GCP

```yaml
cloud.network.openshift.io/egress-ipconfig: [
  {
    "interface":"nic0",
    "ifaddr":{"ipv4":"10.0.128.0/18"},
    "capacity":{"ip":14}
  }
]
```

#### Amazon Web Services (AWS) IP Address Capacity Limits

On AWS, constraints on IP address assignments depend on the instance type configured. For more information, see [IP addresses per network interface per instance type](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-eni.html#AvailableIpPerENI).

#### Google Cloud Platform (GCP) IP Address Capacity Limits

On GCP, the networking model implements additional node IP addresses through IP address aliasing, rather than IP address assignments. However, IP address capacity maps directly to IP aliasing capacity.

The following capacity limits exist for IP aliasing assignment:

- Per node, the maximum number of IP aliases, both IPv4 and IPv6, is 100.
- Per VPC, the maximum number of IP aliases is unspecified, but OpenShift Container Platform scalability testing reveals the maximum to be approximately 15,000.

For more information, see [Per instance quotas](https://cloud.google.com/vpc/docs/quota#per_instance) and [Alias IP ranges overview](https://cloud.google.com/vpc/docs/alias-ip).

#### Microsoft Azure IP Address Capacity Limits

On Azure, the following capacity limits exist for IP address assignment:

- Per NIC, the maximum number of assignable IP addresses, for both IPv4 and IPv6, is 256.
- Per virtual network, the maximum number of assigned IP addresses cannot exceed 65,536.

For more information, see [Networking limits](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits?toc=/azure/virtual-network/toc.json#networking-limits).

### Architectural Diagram of an Egress IP Address Configuration

The following diagram depicts an egress IP address configuration. The diagram describes four pods in two different namespaces running on three nodes in a cluster. The nodes are assigned IP addresses from the `192.168.126.0/18` CIDR block on the host network.

Both Node 1 and Node 3 are labeled with `k8s.ovn.org/egress-assignable: ""` and thus available for the assignment of egress IP addresses.

The dashed lines in the diagram depict the traffic flow from pod1, pod2, and pod3 traveling through the pod network to egress the cluster from Node 1 and Node 3. When an external service receives traffic from any of the pods selected by the example `EgressIP` object, the source IP address is either `192.168.126.10` or `192.168.126.102`. The traffic is balanced roughly equally between these two nodes.

#### Namespace objects

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: namespace1
  labels:
    env: prod
---
apiVersion: v1
kind: Namespace
metadata:
  name: namespace2
  labels:
    env: prod
```

#### EgressIP object

```yaml
apiVersion: k8s.ovn.org/v1
kind: EgressIP
metadata:
  name: egressips-prod
spec:
  egressIPs:
  - 192.168.126.10
  - 192.168.126.102
  namespaceSelector:
    matchLabels:
      env: prod
status:
  items:
  - node: node1
    egressIP: 192.168.126.10
  - node: node3
    egressIP: 192.168.126.102
```

For the configuration in the previous example, OpenShift Container Platform assigns both egress IP addresses to the available nodes. The `status` field reflects whether and where the egress IP addresses are assigned.

---

## Considerations for Using an Egress IP Address on Additional Network Interfaces

In OpenShift Container Platform, egress IP addresses provide administrators a way to control network traffic. Egress IP addresses can be used with a `br-ex` Open vSwitch (OVS) bridge interface and any physical interface that has IP connectivity enabled.

You can inspect your network interface type by running the following command:

```terminal
$ ip -details link show
```

The primary network interface is assigned a node IP address which also contains a subnet mask. Information for this node IP address can be retrieved from the Kubernetes node object for each node within your cluster by inspecting the `k8s.ovn.org/node-primary-ifaddr` annotation. In an IPv4 cluster, this annotation is similar to the following example: `"k8s.ovn.org/node-primary-ifaddr: {"ipv4":"192.168.111.23/24"}"`.

If the egress IP address is not within the subnet of the primary network interface subnet, you can use an egress IP address on another Linux network interface that is not of the primary network interface type. By doing so, OpenShift Container Platform administrators are provided with a greater level of control over networking aspects such as routing, addressing, segmentation, and security policies.

If the egress IP address is not within the subnet of the primary network interface, then the selection of another network interface for egress traffic might occur if they are present on a node.

You can determine which other network interfaces might support egress IP address addresses by inspecting the `k8s.ovn.org/host-cidrs` Kubernetes node annotation.

> **NOTE:** OVN-Kubernetes provides a mechanism to control and direct outbound network traffic from specific namespaces and pods. This ensures that it exits the cluster through a particular network interface and with a specific egress IP address.

### Requirements

As an administrator who wants an egress IP address and traffic to route over a particular interface that is not the primary network interface, you must meet the following conditions:

- OpenShift Container Platform is installed on a bare-metal cluster. This feature is disabled within a cloud or a hypervisor environment.
- Your OpenShift Container Platform pods are not configured as _host-networked_.
- You understand that if a network interface is removed or if the IP address and subnet mask which allows the egress IP address to be hosted on the interface is removed, reconfiguration of the egress IP address occurs.
- If you use an Egress IP address on a secondary network interface card (NIC), you must use the Node Tuning Operator to enable IP forwarding on the secondary NIC.
- You configured a NIC with routes by ensuring a gateway exists in the main routing table. As a postinstallation task, Red Hat does not support configuring a NIC on a cluster that uses OVN-Kubernetes.
- Routes associated with an egress interface get copied from the main routing table to the routing table that was created to support the Egress IP object.

---

## EgressIP Object

The following YAML describes the API for the `EgressIP` object. The scope of the object is cluster-wide and is not created in a namespace.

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

Where:

- `<name>` -- The name for the `EgressIPs` object.
- `<egressIPs>` -- An array of one or more IP addresses.
- `<namespaceSelector>` -- One or more selectors for the namespaces to associate the egress IP addresses with.
- `<podSelector>` -- Optional parameter. One or more selectors for pods in the specified namespaces to associate egress IP addresses with. Applying these selectors allows for the selection of a subset of pods within a namespace.

> **IMPORTANT:** When the `EgressIP` namespace selector matches the label on multiple namespaces, consider:
> - All traffic for selected pods must pass through a single node. During times of high traffic, the network interface of the node might experience performance issues.
> - An error in a label selector might change the outbound IP address for many cluster namespaces.
> - Only a cluster administrator can create or change cluster-scoped objects.
> - Packets must move from a pod that exists in a node to the named host node that is referenced in the `EgressIP` object. This approach adds a network hop.
>
> Do not create egress rules, such as a single label selector, that forces all namespaces that exist in a cluster to use the same outbound IP address. This configuration can cause the node that hosts the IP address to crash during times of high network traffic.

### Namespace Selector Stanza

```yaml
namespaceSelector:
  matchLabels:
    <label_name>: <label_value>
```

### Pod Selector Stanza (Optional)

```yaml
podSelector:
  matchLabels:
    <label_name>: <label_value>
```

### Example EgressIP Object (with podSelector)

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

### Example EgressIP Object (with matchExpressions)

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
> To ensure that egress IP addresses are widely distributed across nodes in the cluster, always apply the label to the nodes you intend to host the egress IP addresses before creating any `EgressIP` objects.

When creating an `EgressIP` object, the following conditions apply to nodes that are labeled with the `k8s.ovn.org/egress-assignable: ""` label:

- An egress IP address is never assigned to more than one node at a time.
- An egress IP address is equally balanced between available nodes that can host the egress IP address.
- If the `spec.EgressIPs` array in an `EgressIP` object specifies more than one IP address, the following conditions apply:
  - No node will ever host more than one of the specified IP addresses.
  - Traffic is balanced roughly equally between the specified IP addresses for a given namespace.
- If a node becomes unavailable, any egress IP addresses assigned to it are automatically reassigned, subject to the previously described conditions.

When a pod matches the selector for multiple `EgressIP` objects, there is no guarantee which of the egress IP addresses that are specified in the `EgressIP` objects is assigned as the egress IP address for the pod.

Additionally, if an `EgressIP` object specifies multiple egress IP addresses, there is no guarantee which of the egress IP addresses might be used. For example, if a pod matches a selector for an `EgressIP` object with two egress IP addresses, `10.10.20.1` and `10.10.20.2`, either might be used for each TCP connection or UDP conversation.

---

## Assigning an Egress IP Address to a Namespace

You can assign one or more egress IP addresses to a namespace or to specific pods in a namespace.

### Prerequisites

- Install the OpenShift CLI (`oc`).
- Log in to the cluster as a cluster administrator.
- Configure at least one node to host an egress IP address.

### Procedure

1. Create an `EgressIP` object:

   a. Create a `<egressips_name>.yaml` file where `<egressips_name>` is the name of the object.

   b. In the file that you created, define an `EgressIP` object, as in the following example:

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

2. To create the object, enter the following command:

   ```terminal
   $ oc apply -f <egressips_name>.yaml
   ```

   Example output:

   ```
   egressips.k8s.ovn.org/<egressips_name> created
   ```

3. Optional: Store the `<egressips_name>.yaml` file so that you can make changes later.

4. Add labels to the namespace that requires egress IP addresses:

   ```terminal
   $ oc label ns <namespace> env=qa
   ```

### Verification

To show all egress IP addresses that are in use in your cluster, enter the following command:

```terminal
$ oc get egressip -o yaml
```

> **NOTE:** The command `oc get egressip` only returns one egress IP address regardless of how many are configured. This is not a bug and is a limitation of Kubernetes. As a workaround, you can pass in the `-o yaml` or `-o json` flags to return all egress IP addresses in use.

Example output:

```yaml
# ...
spec:
  egressIPs:
  - 192.168.127.10
  - 192.168.127.11
# ...
```

---

## Understanding EgressIP Failover Control

The `reachabilityTotalTimeoutSeconds` parameter controls how quickly the system detects a failing `egressIP` node and initiates a failover. This parameter directly determines the maximum time the platform waits before declaring a node unreachable.

> **IMPORTANT:** When you configure `egressIP` with multiple egress nodes, the complete failover time from node failure to recovery on a new node is expected to be on the order of seconds or longer. This is because the new IP assignment can only begin after the `reachabilityTotalTimeoutSeconds` period has fully elapsed without a successful check.

To ensure traffic uses the correct external path, `egressIP` traffic on a node will always egress through the network interface on which the `egressIP` address has been assigned.

### Configuring the EgressIP Failover Time Limit

Follow this procedure to configure the `reachabilityTotalTimeoutSeconds` parameter and control how quickly the system detects a failing `egressIP` node and initiates a failover.

#### Prerequisites

- Install the OpenShift CLI (`oc`).
- Log in to the cluster as a cluster administrator.

#### Procedure

1. Edit the `Network` custom resource by running the following command:

   ```bash
   $ oc edit network.operator cluster
   ```

2. Navigate to the `egressIPConfig: {}` section under `spec:defaultNetwork:ovnKubernetesConfig:`

3. Modify the block to include the `reachabilityTotalTimeoutSeconds` parameter with your chosen value, 5 seconds for example. Make sure to use the correct indentation:

   ```yaml
     defaultNetwork:
       ovnKubernetesConfig:
         egressIPConfig:
           reachabilityTotalTimeoutSeconds: 5
   ```

   > **NOTE:** The value must be an integer between 0 and 60. For details on possible values, see the "EgressIP failover settings" section.

4. Save and exit the editor. The operator automatically applies the changes.

#### Verification

1. Verify that the system correctly accepted the `reachabilityTotalTimeoutSeconds` parameter by running the following command:

   ```terminal
   $ oc get network.operator cluster -o yaml
   ```

2. Inspect the output and confirm that the `reachabilityTotalTimeoutSeconds` parameter is correctly nested under `spec:defaultNetwork:ovnKubernetesConfig:egressIPConfig:` with your intended value:

   ```yaml
    # ...
     spec:
       # ...
       defaultNetwork:
         ovnKubernetesConfig:
           egressIPConfig:
             reachabilityTotalTimeoutSeconds: 5
           gatewayConfig:
     # ...
   ```

### EgressIP Failover Settings

The `reachabilityTotalTimeoutSeconds` parameter defines the total time limit in seconds for the platform health check process before a node is declared down.

| Parameter Value (Seconds) | Effect on reachability check | Failover impact and use case |
|---|---|---|
| `0` | Disables the reachability check. | No automatic failover: Use only if an external system handles node health monitoring and failover. The platform will not automatically react to node failures. |
| `1 - 60` | Sets the total time limit for reachability probing. | Directly controls detection time: This value defines the lower limit for your overall failover time. A smaller value leads to faster failover but might increase network traffic. Default: 1 second. The maximum accepted integer value is 60. |

---

## Labeling a Node to Host Egress IP Addresses

You can apply the `k8s.ovn.org/egress-assignable=""` label to a node in your cluster so that OpenShift Container Platform can assign one or more egress IP addresses to the node.

### Prerequisites

- Install the OpenShift CLI (`oc`).
- Log in to the cluster as a cluster administrator.

### Procedure

To label a node so that it can host one or more egress IP addresses, enter the following command:

```terminal
$ oc label nodes <node_name> k8s.ovn.org/egress-assignable=""
```

> **TIP:** You can alternatively apply the following YAML to add the label to a node:
>
> ```yaml
> apiVersion: v1
> kind: Node
> metadata:
>   labels:
>     k8s.ovn.org/egress-assignable: ""
>   name: <node_name>
> ```

---

## Configuring Dual-Stack Networking for an EgressIP Object

For a cluster configured for dual-stack networking, you can apply dual-stack networking to a single `EgressIP` object. The `EgressIP` object can then extend dual-stack networking capabilities to a pod.

> **IMPORTANT:** Red Hat does not support creating two `EgressIP` objects to represent dual-stack networking capabilities. For example, specifying IPv4 addresses with one object and using another object to specify IPv6 addresses. This configuration limit impacts address-type assignments to pods.

### Prerequisites

- You created two egress nodes so that an `EgressIP` object can allocate IPv4 addresses to one node and IPv6 addresses to the other node.

### Procedure

Create an `EgressIP` object and configure IPv4 and IPv6 addresses for the object:

```yaml
kind: EgressIP
metadata:
  name: egressip-dual
spec:
  egressIPs:
    - 192.168.118.30
    - 2600:52:7:94::30
  namespaceSelector:
    matchLabels:
      env: qa
  podSelector:
    matchLabels:
      egressip: ds
```

### Verification

1. Create a Pod manifest file to test and validate your `EgressIP` object:

   ```yaml
   apiVersion: v1
   kind: Pod
   metadata:
     name: ubi-egressip-pod
     namespace: test
     labels:
       egressip: ds
   spec:
     containers:
     - name: fedora-curl
       image: registry.redhat.io/ubi9/ubi
       command: ["/bin/bash", "-c", "sleep infinity"]
   ```

2. Run a `curl` request from inside a pod to an external server:

   ```terminal
   $ curl <ipv_address>
   ```

---

## Additional Resources

- [LabelSelector meta/v1](https://docs.openshift.com/container-platform/4.14/rest_api/objects/index.html#labelselector-meta-v1)
- [LabelSelectorRequirement meta/v1](https://docs.openshift.com/container-platform/4.14/rest_api/objects/index.html#labelselectorrequirement-meta-v1)
