---
source: https://rcarrata.com/openshift/egress-ip-ovn/
fetch_date: 2026-05-12
category: community
description: "End-to-end EgressIP walkthrough with OVN-K, includes ovn-nbctl debugging from ovnkube-master pod"
---

# Managing Egress IP in OpenShift 4 with OVN Kubernetes CNI plugin using OpenShift-GitOps

## Overview

When workloads in an OpenShift cluster reach external hosts or resources, cluster egress traffic gets Network Address Translated (NAT'ed) to the node IP where the workload is deployed. This creates a problem: external firewalls and security systems cannot distinguish traffic from different pods because the source IP depends on which OpenShift node is running the workload.

EgressIP is an OpenShift feature that "allows for the assignment of an IP to a namespace so that all outbound traffic from that namespace appears as if it is originating from that IP address." This provides applications with a static IP for egress traffic regardless of which node the workload runs on, enabling firewall whitelisting and improved traffic control.

While the implementation varies slightly between CNI providers, egress IP addresses are implemented as additional IP addresses on the primary network interface of nodes and must be in the same subnet as the node's primary IP address. This post focuses on OVN Kubernetes, the default CNI in OpenShift 4.6+.

## Microservices Demo Provisioning

The demonstration uses two namespaces ("Simpson" and "Bouvier") with microservices:

- Marge and Homer services run in the Simpson namespace
- Selma and Patty services run in the Bouvier namespace

### Deployment Steps

Provision namespaces and ArgoCD projects:

```bash
kubectl apply -k argo-projects/
```

Access ArgoCD server:

```bash
echo https://$(kubectl get route openshift-gitops-server -n openshift-gitops -o jsonpath='{.spec.host}{"\n"}')
```

Retrieve admin password:

```bash
kubectl get secret/openshift-gitops-cluster -n openshift-gitops -o jsonpath='{.data.admin\.password}' | base64 -d
```

Deploy applications via ApplicationSet:

```bash
kubectl apply -f argo-apps/dev-env-apps.yaml
```

Verify pod deployment:

```bash
kubectl get pods -o wide -n simpson
kubectl get pods -o wide -n bouvier
```

Test application functionality:

```bash
kubectl -n bouvier exec -ti deploy/patty-deployment -- ./container-helper check
kubectl -n bouvier exec -ti deploy/selma-deployment -- ./container-helper check
kubectl -n simpson exec -ti deploy/homer-deployment -- ./container-helper check
kubectl -n simpson exec -ti deploy/selma-deployment -- ./container-helper check
```

## EgressIP Prerequisites

To demonstrate default behavior and trace source IPs, set up an external HTTP server on a bastion host:

```bash
bastion # sudo yum install -y httpd

# grep ^[^#] /etc/httpd/conf/httpd.conf | grep Listen
Listen 8080

bastion # cat > /var/www/html/index.html << EOF
<html>
<head/>
<body>OK</body>
</html>
EOF

bastion # sudo systemctl start httpd
```

Configure firewall:

```bash
bastion # sudo firewall-cmd --zone=public --permanent --add-port=8080/tcp
bastion # systemctl restart firewalld
bastion # IP=$(hostname -I | awk '{print $1}')
```

Test connectivity:

```bash
bastion # curl $IP:8080
<html>
<head/>
<body>OK</body>
</html>

# tail /var/log/httpd/access_log
10.1.8.72 - - [25/Nov/2021:07:50:45 -0500] "GET / HTTP/1.1" 200 39 "-" "curl/7.61.1"
```

### Observing Default NAT Behavior

List cluster nodes with their IPs:

```bash
kubectl get nodes -o custom-columns=NAME:.metadata.name,HOST_IP:.status.addresses[0].address
NAME                       HOST_IP
ocp-8vr6j-master-0         192.168.126.11
ocp-8vr6j-master-1         192.168.126.12
ocp-8vr6j-master-2         192.168.126.13
ocp-8vr6j-worker-0-82t6f   192.168.126.53
ocp-8vr6j-worker-0-8b45f   192.168.126.54
ocp-8vr6j-worker-0-kvxr9   192.168.126.52
ocp-8vr6j-worker-0-sl79n   192.168.126.51
```

The cluster uses machineNetwork CIDR 192.168.126.0/24:

```bash
# cat install-config.yaml | grep machineNetwork -A1
  machineNetwork:
  - cidr: 192.168.126.0/24
```

Pod IPs in the Bouvier namespace:

```bash
kubectl get pod -n bouvier -o custom-columns=NAME:.spec.containers[0].name,NODE:.spec.nodeName,POD_IP:.status.podIP,HOST_IP:.status.hostIP
NAME               NODE                       POD_IP         HOST_IP
container-helper   ocp-8vr6j-worker-0-82t6f   10.128.3.139   192.168.126.53
container-helper   ocp-8vr6j-worker-0-82t6f   10.128.3.138   192.168.126.53
```

Pod IPs in the Simpson namespace:

```bash
kubectl get pod -n simpson -o custom-columns=NAME:.spec.containers[0].name,NODE:.spec.nodeName,POD_IP:.status.podIP,HOST_IP:.status.hostIP
NAME               NODE                       POD_IP         HOST_IP
container-helper   ocp-8vr6j-worker-0-sl79n   10.129.3.232   192.168.126.51
container-helper   ocp-8vr6j-worker-0-sl79n   10.129.3.233   192.168.126.51
```

### Testing External Connectivity

Request from Bouvier namespace pods:

```bash
for i in {1..4}; do kubectl exec -ti -n bouvier deploy/patty-deployment -- curl -s -o /dev/null -I -w "%{http_code}" http://192.168.126.1:8080; echo "-> num $i" ; done
200-> num 1
200-> num 2
200-> num 3
200-> num 4
```

Check httpd access logs:

```bash
tail -n5 /var/log/httpd/access_log
10.1.8.72 - - [25/Nov/2021:07:50:45 -0500] "GET / HTTP/1.1" 200 39 "-" "curl/7.61.1"
192.168.126.53 - - [25/Nov/2021:08:04:35 -0500] "HEAD / HTTP/1.1" 200 - "-" "curl/7.61.1"
192.168.126.53 - - [25/Nov/2021:08:04:35 -0500] "HEAD / HTTP/1.1" 200 - "-" "curl/7.61.1"
192.168.126.53 - - [25/Nov/2021:08:04:35 -0500] "HEAD / HTTP/1.1" 200 - "-" "curl/7.61.1"
192.168.126.53 - - [25/Nov/2021:08:04:35 -0500] "HEAD / HTTP/1.1" 200 - "-" "curl/7.61.1"
```

The source IP is the worker's HOST_IP (192.168.126.53), not the pod IP. This demonstrates default NAT behavior where traffic is translated to the node IP.

Request from Simpson namespace pods:

```bash
for i in {1..4}; do kubectl exec -ti -n simpson deploy/homer-deployment -- curl -s -o /dev/null -I -w "%{http_code}" http://192.168.126.1:8080; echo "-> num $i" ; done
200-> num 1
200-> num 2
200-> num 3
200-> num 4
```

Check logs:

```bash
tail -n5 /var/log/httpd/access_log
192.168.126.51 - - [25/Nov/2021:08:33:12 -0500] "HEAD / HTTP/1.1" 200 - "-" "curl/7.61.1"
192.168.126.51 - - [25/Nov/2021:08:33:14 -0500] "HEAD / HTTP/1.1" 200 - "-" "curl/7.61.1"
192.168.126.51 - - [25/Nov/2021:08:33:14 -0500] "HEAD / HTTP/1.1" 200 - "-" "curl/7.61.1"
192.168.126.51 - - [25/Nov/2021:08:33:15 -0500] "HEAD / HTTP/1.1" 200 - "-" "curl/7.61.1"
```

The source IP reflects the different worker (192.168.126.51). This unpredictability complicates firewall management across namespaces.

## Egress IP with OpenShift OVN Kubernetes

The Container Platform egress IP functionality "allows you to ensure that the traffic from one or more pods in one or more namespaces has a consistent source IP address for services outside the cluster network."

To assign egress IPs, two conditions must be satisfied:

- At least one node must have the `k8s.ovn.org/egress-assignable: ""` label
- An EgressIP object must exist defining the egress IP addresses

**Platform Support Note:** Check official documentation for platform supportability before implementing EgressIP.

### Assigning EgressIP to a Specific Worker

Identify the worker running Homer pod:

```bash
WORKER_EGRESS=$(kubectl get pod -l app=homer -n simpson -o jsonpath='{.items[0].spec.nodeName}')

echo $WORKER_EGRESS
ocp-8vr6j-worker-0-sl79n
```

Label the worker with the egress-assignable marker:

```bash
kubectl label nodes $WORKER_EGRESS k8s.ovn.org/egress-assignable=""
node/ocp-8vr6j-worker-0-sl79n labeled
```

Verify Simpson namespace labels:

```bash
kubectl get namespace simpson -o jsonpath='{.metadata.labels}' | jq -r .
{
  "house": "simpson",
  "kubernetes.io/metadata.name": "simpson"
}
```

Define the EgressIP address (must be in the same CIDR as worker nodes):

```bash
EGRESS_IP1="192.168.126.100"
```

### Applying EgressIP with NamespaceSelector

Deploy the EgressIP object via GitOps:

```bash
kubectl apply -f argo-apps/egressip-simpson.yaml
```

The ArgoCD Application deploys the EgressIP using kustomize and GitOps:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: simpson-egressip
  namespace: openshift-gitops
spec:
  destination:
    namespace: simpson
    server: https://kubernetes.default.svc
  project: default
  source:
    path: egressip/overlays/egressip-simpson
    repoURL: https://github.com/RedHat-EMEA-SSA-Team/ns-apps
    targetRevision: egressip
  syncPolicy:
    automated:
      prune: true
      selfHeal: false
    syncOptions:
    - CreateNamespace=true
```

The EgressIP object definition:

```yaml
apiVersion: k8s.ovn.org/v1
kind: EgressIP
metadata:
  labels:
    app.kubernetes.io/instance: simpson-egressip
  name: egressip-demo
spec:
  egressIPs:
    - 192.168.126.100
  namespaceSelector:
    matchLabels:
      house: simpson
```

Key elements:

- `apiVersion: k8s.ovn.org/v1` indicates OVN Kubernetes plugin
- `egressIPs` specifies the assigned IP address
- `namespaceSelector` uses `matchLabels` to select the Simpson project

Verify EgressIP assignment:

```bash
kubectl get egressip
NAME            EGRESSIPS         ASSIGNED NODE              ASSIGNED EGRESSIPS
egressip-demo   192.168.126.100   ocp-8vr6j-worker-0-sl79n   192.168.126.100
```

Inspect detailed EgressIP status:

```yaml
apiVersion: k8s.ovn.org/v1
kind: EgressIP
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"k8s.ovn.org/v1","kind":"EgressIP","metadata":{"annotations":{},"labels":{"app.kubernetes.io/instance":"simpson-egressip"},"name":"egressip-demo"},"spec":{"egressIPs":["192.168.126.100"],"namespaceSelector":{"matchLabels":{"house":"simpson"}}}}
  creationTimestamp: "2021-11-26T20:40:43Z"
  generation: 3
  labels:
    app.kubernetes.io/instance: simpson-egressip
  name: egressip-demo
  resourceVersion: "10348402"
  uid: ae1ccb00-70b6-4322-a538-f646cccd4ec4
spec:
  egressIPs:
  - 192.168.126.100
  namespaceSelector:
    matchLabels:
      house: simpson
  podSelector: {}
status:
  items:
  - egressIP: 192.168.126.100
    node: ocp-8vr6j-worker-0-82t6f
```

### OVN Kubernetes EgressIP Implementation

Check OVN Northbound database for NAT rules:

```bash
kubectl -n openshift-ovn-kubernetes exec -ti ovnkube-master-7m58n -c northd -- ovn-nbctl show | grep -B1 -A3 "192.168.126.100"
    nat 385dd68c-62a2-4394-a3ef-6b86afc3ed43
        external ip: "192.168.126.100"
        logical ip: "10.129.3.232"
        type: "snat"
    nat a211749e-e47a-4db2-bcf5-d4c8c73d87ce
        external ip: "192.168.126.100"
        logical ip: "10.129.3.233"
        type: "snat"
```

The output shows SNAT (Source Network Address Translation) rules mapping pod logical IPs to the external EgressIP.

Identify which pods these logical IPs correspond to:

```bash
kubectl get pod -n simpson -o wide | egrep -i '10.129.3.232|10.129.3.233'
NAME                                READY   STATUS    RESTARTS   AGE     IP             NODE                       NOMINATED NODE   READINESS GATES
homer-deployment-5b7857cc48-fs2w4   1/1     Running   0          6d23h   10.129.3.232   ocp-8vr6j-worker-0-sl79n   <none>           <none>
marge-deployment-75474c9ff-jpkkv    1/1     Running   0          6d23h   10.129.3.233   ocp-8vr6j-worker-0-sl79n   <none>           <none>
```

The logical IPs correspond to the two pods in the Simpson namespace. Since the EgressIP uses a namespaceSelector, all pods in the Simpson namespace use the EgressIP for external traffic.

### Testing EgressIP Functionality

Request from Simpson namespace with EgressIP assigned:

```bash
for i in {1..4}; do kubectl exec -ti -n simpson deploy/homer-deployment -- curl -s -o /dev/null -I -w "%{http_code}" http://192.168.126.1:8080; echo "-> num $i" ; done
200-> num 1
200-> num 2
200-> num 3
200-> num 4
```

```bash
tail -n4 /var/log/httpd/access_log
192.168.126.100 - - [26/Nov/2021:12:53:13 -0500] "HEAD / HTTP/1.1" 200 - "-" "curl/7.61.1"
192.168.126.100 - - [26/Nov/2021:12:53:15 -0500] "HEAD / HTTP/1.1" 200 - "-" "curl/7.61.1"
192.168.126.100 - - [26/Nov/2021:12:53:16 -0500] "HEAD / HTTP/1.1" 200 - "-" "curl/7.61.1"
192.168.126.100 - - [26/Nov/2021:12:53:18 -0500] "HEAD / HTTP/1.1" 200 - "-" "curl/7.61.1"
```

All requests now appear from the EgressIP (192.168.126.100) regardless of which node the pod runs on.

Request from Bouvier namespace (without EgressIP):

```bash
for i in {1..4}; do kubectl exec -ti -n bouvier deploy/patty-deployment -- curl -s -o /dev/null -I -w "%{http_code}" http://192.168.126.1:8080; echo "-> num $i" ; done
200-> num 1
200-> num 2
200-> num 3
200-> num 4
```

```bash
tail -n4 /var/log/httpd/access_log
192.168.126.53 - - [26/Nov/2021:13:23:37 -0500] "HEAD / HTTP/1.1" 200 - "-" "curl/7.61.1"
192.168.126.53 - - [26/Nov/2021:13:23:38 -0500] "HEAD / HTTP/1.1" 200 - "-" "curl/7.61.1"
192.168.126.53 - - [26/Nov/2021:13:23:40 -0500] "HEAD / HTTP/1.1" 200 - "-" "curl/7.61.1"
192.168.126.53 - - [26/Nov/2021:13:23:42 -0500] "HEAD / HTTP/1.1" 200 - "-" "curl/7.61.1"
```

The Bouvier namespace requests still use the worker's node IP since no EgressIP namespaceSelector targets it.

### EgressIP Assignment Rules

When creating an EgressIP object, the following conditions apply to nodes labeled with `k8s.ovn.org/egress-assignable`:

- An egress IP address is never assigned to more than one node at a time
- An egress IP address is equally balanced between available nodes that can host the egress IP address
- If the `spec.EgressIPs` array specifies more than one IP address, no node hosts more than one specified address

### Automatic Failover of EgressIP

If a node becomes unavailable, any egress IP addresses assigned to it are automatically reassigned according to the above rules.

Label another worker as a failover node:

```bash
kubectl label nodes ocp-8vr6j-worker-0-82t6f k8s.ovn.org/egress-assignable=""
```

Shut down the primary EgressIP worker:

```bash
kubectl debug node/$WORKER_EGRESS
Starting pod/ocp-8vr6j-worker-0-sl79n-debug ...
To use host binaries, run `chroot /host`
Pod IP: 192.168.126.51
If you don't see a command prompt, try pressing enter.
sh-4.4# chroot /host bash
[root@ocp-8vr6j-worker-0-sl79n /]#
[root@ocp-8vr6j-worker-0-sl79n /]# shutdown now
```

Check node status:

```bash
kubectl get nodes -l k8s.ovn.org/egress-assignable=
NAME                       STATUS     ROLES    AGE   VERSION
ocp-8vr6j-worker-0-82t6f   Ready      worker   18d   v1.22.0-rc.0+a44d0f0
ocp-8vr6j-worker-0-sl79n   NotReady   worker   18d   v1.22.0-rc.0+a44d0f0
```

Verify automatic EgressIP reassignment:

```bash
kubectl get egressip
NAME            EGRESSIPS         ASSIGNED NODE              ASSIGNED EGRESSIPS
egressip-demo   192.168.126.100   ocp-8vr6j-worker-0-82t6f   192.168.126.100
```

The EgressIP automatically migrated to the healthy node.

Test connectivity after failover:

```bash
for i in {1..4}; do kubectl exec -ti -n simpson deploy/homer-deployment -- curl -s -o /dev/null -I -w "%{http_code}" http://192.168.126.1:8080; echo "-> num $i" ; done
200-> num 1
200-> num 2
200-> num 3
200-> num 4
```

```bash
tail -n4 /var/log/httpd/access_log
192.168.126.100 - - [26/Nov/2021:13:05:14 -0500] "HEAD / HTTP/1.1" 200 - "-" "curl/7.61.1"
192.168.126.100 - - [26/Nov/2021:13:05:15 -0500] "HEAD / HTTP/1.1" 200 - "-" "curl/7.61.1"
192.168.126.100 - - [26/Nov/2021:13:05:17 -0500] "HEAD / HTTP/1.1" 200 - "-" "curl/7.61.1"
192.168.126.100 - - [26/Nov/2021:13:05:19 -0500] "HEAD / HTTP/1.1" 200 - "-" "curl/7.61.1"
```

OVN automatically handled the node failure, maintaining consistent EgressIP behavior throughout the failover process.

---

*Blog originally written by Roberto Carratala in November 2021. Special thanks to Daniel Mellado for expertise and guidance on OVN implementation.*
