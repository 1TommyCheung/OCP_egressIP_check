---
source: https://docs.redhat.com/en/documentation/openshift_container_platform/4.16/html/network_apis/egressip-k8s-ovn-org-v1
fetch_date: "2026-05-12"
ocp_versions: ["4.16", "4.18", "4.19", "4.20"]
category: official-docs
note: >
  Red Hat docs returned HTTP 403 (bot protection). Content sourced from the
  openshift/openshift-docs GitHub repository (enterprise-4.16 branch),
  rest_api/network_apis/egressip-k8s-ovn-org-v1.adoc. This API reference is
  auto-generated and remains stable across OCP versions 4.16-4.20.
---

# EgressIP API Reference [k8s.ovn.org/v1]

## Description

EgressIP is a CRD allowing the user to define a fixed source IP for all egress traffic originating from any pods which match the EgressIP resource according to its spec definition.

- **Type:** `object`
- **Required fields:** `spec`

---

## Specification (Top-Level)

| Property | Type | Description |
|---|---|---|
| `apiVersion` | `string` | APIVersion defines the versioned schema of this representation of an object. Servers should convert recognized schemas to the latest internal value, and may reject unrecognized values. |
| `kind` | `string` | Kind is a string value representing the REST resource this object represents. Servers may infer this from the endpoint the client submits requests to. Cannot be updated. In CamelCase. |
| `metadata` | `ObjectMeta` | Standard object's metadata. |
| `spec` | `object` | Specification of the desired behavior of EgressIP. |
| `status` | `object` | Observed status of EgressIP. Read-only. |

---

## .spec

**Description:** Specification of the desired behavior of EgressIP.

**Type:** `object`

**Required fields:** `egressIPs`, `namespaceSelector`

| Property | Type | Description |
|---|---|---|
| `egressIPs` | `array (string)` | EgressIPs is the list of egress IP addresses requested. Can be IPv4 and/or IPv6. This field is mandatory. |
| `namespaceSelector` | `object` | NamespaceSelector applies the egress IP only to the namespace(s) whose label matches this definition. This field is mandatory. |
| `podSelector` | `object` | PodSelector applies the egress IP only to the pods whose label matches this definition. This field is optional. If not set, the egress IP applies to all pods in the namespace(s) matched by the NamespaceSelector. If set, it is intersected with the NamespaceSelector, applying the egress IP only to the pods (in the matched namespaces) which also match this pod selector. |

---

## .spec.namespaceSelector

**Description:** NamespaceSelector applies the egress IP only to the namespace(s) whose label matches this definition. This field is mandatory.

**Type:** `object`

| Property | Type | Description |
|---|---|---|
| `matchExpressions` | `array` | matchExpressions is a list of label selector requirements. The requirements are ANDed. |
| `matchExpressions[]` | `object` | A label selector requirement is a selector that contains values, a key, and an operator that relates the key and values. |
| `matchLabels` | `object (string)` | matchLabels is a map of {key,value} pairs. A single {key,value} in the matchLabels map is equivalent to an element of matchExpressions, whose key field is "key", the operator is "In", and the values array contains only "value". The requirements are ANDed. |

---

## .spec.namespaceSelector.matchExpressions

**Description:** matchExpressions is a list of label selector requirements. The requirements are ANDed.

**Type:** `array`

---

## .spec.namespaceSelector.matchExpressions[]

**Description:** A label selector requirement is a selector that contains values, a key, and an operator that relates the key and values.

**Type:** `object`

**Required fields:** `key`, `operator`

| Property | Type | Description |
|---|---|---|
| `key` | `string` | key is the label key that the selector applies to. |
| `operator` | `string` | operator represents a key's relationship to a set of values. Valid operators are In, NotIn, Exists and DoesNotExist. |
| `values` | `array (string)` | values is an array of string values. If the operator is In or NotIn, the values array must be non-empty. If the operator is Exists or DoesNotExist, the values array must be empty. This array is replaced during a strategic merge patch. |

---

## .spec.podSelector

**Description:** PodSelector applies the egress IP only to the pods whose label matches this definition. This field is optional, and in case it is not set: results in the egress IP being applied to all pods in the namespace(s) matched by the NamespaceSelector. In case it is set: is intersected with the NamespaceSelector, thus applying the egress IP to the pods (in the namespace(s) already matched by the NamespaceSelector) which match this pod selector.

**Type:** `object`

| Property | Type | Description |
|---|---|---|
| `matchExpressions` | `array` | matchExpressions is a list of label selector requirements. The requirements are ANDed. |
| `matchExpressions[]` | `object` | A label selector requirement is a selector that contains values, a key, and an operator that relates the key and values. |
| `matchLabels` | `object (string)` | matchLabels is a map of {key,value} pairs. A single {key,value} in the matchLabels map is equivalent to an element of matchExpressions, whose key field is "key", the operator is "In", and the values array contains only "value". The requirements are ANDed. |

---

## .spec.podSelector.matchExpressions

**Description:** matchExpressions is a list of label selector requirements. The requirements are ANDed.

**Type:** `array`

---

## .spec.podSelector.matchExpressions[]

**Description:** A label selector requirement is a selector that contains values, a key, and an operator that relates the key and values.

**Type:** `object`

**Required fields:** `key`, `operator`

| Property | Type | Description |
|---|---|---|
| `key` | `string` | key is the label key that the selector applies to. |
| `operator` | `string` | operator represents a key's relationship to a set of values. Valid operators are In, NotIn, Exists and DoesNotExist. |
| `values` | `array (string)` | values is an array of string values. If the operator is In or NotIn, the values array must be non-empty. If the operator is Exists or DoesNotExist, the values array must be empty. This array is replaced during a strategic merge patch. |

---

## .status

**Description:** Observed status of EgressIP. Read-only.

**Type:** `object`

**Required fields:** `items`

| Property | Type | Description |
|---|---|---|
| `items` | `array` | The list of assigned egress IPs and their corresponding node assignment. |
| `items[]` | `object` | The per node status, for those egress IPs who have been assigned. |

---

## .status.items

**Description:** The list of assigned egress IPs and their corresponding node assignment.

**Type:** `array`

---

## .status.items[]

**Description:** The per node status, for those egress IPs who have been assigned.

**Type:** `object`

**Required fields:** `egressIP`, `node`

| Property | Type | Description |
|---|---|---|
| `egressIP` | `string` | Assigned egress IP |
| `node` | `string` | Assigned node name |

---

## Example EgressIP Resource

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
  podSelector:
    matchLabels:
      app: web
status:
  items:
  - node: node1
    egressIP: 192.168.126.10
  - node: node3
    egressIP: 192.168.126.102
```

---

## API Endpoints

### `/apis/k8s.ovn.org/v1/egressips`

| HTTP Method | Description |
|---|---|
| `DELETE` | Delete collection of EgressIP |
| `GET` | List objects of kind EgressIP |
| `POST` | Create an EgressIP |

**POST Query Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. Valid values: `All` |
| `fieldValidation` | `string` | Instructs the server on how to handle unknown or duplicate fields. Valid values: `Ignore`, `Warn`, `Strict` |

**POST HTTP Responses:**

| HTTP Code | Response Body |
|---|---|
| 200 - OK | `EgressIP` schema |
| 201 - Created | `EgressIP` schema |
| 202 - Accepted | `EgressIP` schema |
| 401 - Unauthorized | Empty |

### `/apis/k8s.ovn.org/v1/egressips/{name}`

**Path Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `name` | `string` | name of the EgressIP |

| HTTP Method | Description |
|---|---|
| `DELETE` | Delete an EgressIP |
| `GET` | Read the specified EgressIP |
| `PATCH` | Partially update the specified EgressIP |
| `PUT` | Replace the specified EgressIP |

**DELETE HTTP Responses:**

| HTTP Code | Response Body |
|---|---|
| 200 - OK | `Status` schema |
| 202 - Accepted | `Status` schema |
| 401 - Unauthorized | Empty |

**GET HTTP Responses:**

| HTTP Code | Response Body |
|---|---|
| 200 - OK | `EgressIP` schema |
| 401 - Unauthorized | Empty |

**PATCH Query Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `dryRun` | `string` | When present, modifications are not persisted. Valid values: `All` |
| `fieldValidation` | `string` | Handling of unknown/duplicate fields. Valid values: `Ignore`, `Warn`, `Strict` |

**PATCH HTTP Responses:**

| HTTP Code | Response Body |
|---|---|
| 200 - OK | `EgressIP` schema |
| 401 - Unauthorized | Empty |

**PUT Query Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `dryRun` | `string` | When present, modifications are not persisted. Valid values: `All` |
| `fieldValidation` | `string` | Handling of unknown/duplicate fields. Valid values: `Ignore`, `Warn`, `Strict` |

**PUT HTTP Responses:**

| HTTP Code | Response Body |
|---|---|
| 200 - OK | `EgressIP` schema |
| 201 - Created | `EgressIP` schema |
| 401 - Unauthorized | Empty |
