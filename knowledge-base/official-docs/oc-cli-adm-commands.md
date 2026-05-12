# OpenShift CLI (`oc adm`) Administrator Command Reference

**Source:** `oc adm --help` and `oc adm <command> --help` (oc client v4.19.16, compatible with OCP 4.19–4.20)
**Captured:** 2026-05-12
**Applicable versions:** OCP 4.19.x, 4.20.x

This reference covers `oc adm` subcommands used in the EgressIP diagnostic runbooks:
`top node`, `top pod`, `cordon`, `uncordon`, `drain`, `taint`, `node-logs`, `must-gather`,
`inspect`, `policy` (add-cluster-role-to-user, add-role-to-user, who-can), `upgrade`,
`release info`, `node-image`, `certificate`.

---

# oc adm
Administrative Commands

 Actions for administering an OpenShift cluster are exposed here.

Available Commands:
  build-chain                          Output the inputs and dependencies of your builds
  catalog                              Tools for managing the OpenShift OLM Catalogs
  certificate                          Approve or reject certificate requests
  copy-to-node                         Copy specified files to the node
  cordon                               Mark node as unschedulable
  create-bootstrap-project-template    Create a bootstrap project template
  create-error-template                Create an error page template
  create-login-template                Create a login template
  create-provider-selection-template   Create a provider selection template
  drain                                Drain node in preparation for maintenance
  groups                               Manage groups
  inspect                              Collect debugging data for a given resource
  migrate                              Migrate data in the cluster
  must-gather                          Launch a new instance of a pod for gathering debug information
  new-project                          Create a new project
  node-image                           Add nodes to an existing cluster
  node-logs                            Display and filter node logs
  ocp-certificates                     Tools for managing a cluster's certificates
  policy                               Manage cluster authorization and security policy
  prune                                Remove older versions of resources from the server
  reboot-machine-config-pool           Initiate reboot of the specified MachineConfigPool
  release                              Tools for managing the OpenShift release process
  restart-kubelet                      Restart kubelet on the specified nodes
  taint                                Update the taints on one or more nodes
  top                                  Show usage statistics of resources on the server
  uncordon                             Mark node as schedulable
  upgrade                              Upgrade a cluster or adjust the upgrade channel
  verify-image-signature               Verify the image identity contained in the image signature
  wait-for-node-reboot                 Wait for nodes to reboot after running `oc adm reboot-machine-config-pool`
  wait-for-stable-cluster              Wait for the platform operators to become stable

Usage:
  oc adm [flags] [options]

Use "oc adm <command> --help" for more information about a given command.
Use "oc options" for a list of global command-line options (applies to all commands).

---
# oc adm top node
Display resource (CPU/memory) usage of nodes.

 The top-node command allows you to see the resource consumption of nodes.

Aliases:
node, nodes, no

Examples:
  # Show metrics for all nodes
  oc adm top node
  
  # Show metrics for a given node
  oc adm top node NODE_NAME

Options:
    --no-headers=false:
	If present, print output without headers

    -l, --selector='':
	Selector (label query) to filter on, supports '=', '==', and '!='.(e.g. -l key1=value1,key2=value2). Matching objects must satisfy all of the specified label constraints.

    --show-capacity=false:
	Print node resources based on Capacity instead of Allocatable(default) of the nodes.

    --sort-by='':
	If non-empty, sort nodes list using specified field. The field can be either 'cpu' or 'memory'.

    --use-protocol-buffers=true:
	Enables using protocol-buffers to access Metrics API.

Usage:
  oc adm top node [NAME | -l label] [options]

Use "oc options" for a list of global command-line options (applies to all commands).

---
# oc adm top pod
Display resource (CPU/memory) usage of pods.

 The 'top pod' command allows you to see the resource consumption of pods.

 Due to the metrics pipeline delay, they may be unavailable for a few minutes since pod creation.

Aliases:
pod, pods, po

Examples:
  # Show metrics for all pods in the default namespace
  oc adm top pod
  
  # Show metrics for all pods in the given namespace
  oc adm top pod --namespace=NAMESPACE
  
  # Show metrics for a given pod and its containers
  oc adm top pod POD_NAME --containers
  
  # Show metrics for the pods defined by label name=myLabel
  oc adm top pod -l name=myLabel

Options:
    -A, --all-namespaces=false:
	If present, list the requested object(s) across all namespaces. Namespace in current context is ignored even if specified with --namespace.

    --containers=false:
	If present, print usage of containers within a pod.

    --field-selector='':
	Selector (field query) to filter on, supports '=', '==', and '!='.(e.g. --field-selector key1=value1,key2=value2). The server only supports a limited number of field queries per type.

    --no-headers=false:
	If present, print output without headers.

    -l, --selector='':
	Selector (label query) to filter on, supports '=', '==', and '!='.(e.g. -l key1=value1,key2=value2). Matching objects must satisfy all of the specified label constraints.

    --sort-by='':
	If non-empty, sort pods list using specified field. The field can be either 'cpu' or 'memory'.

    --sum=false:
	Print the sum of the resource usage

    --use-protocol-buffers=true:
	Enables using protocol-buffers to access Metrics API.

Usage:
  oc adm top pod [NAME | -l label] [options]

Use "oc options" for a list of global command-line options (applies to all commands).

---
# oc adm cordon
Mark node as unschedulable.

Examples:
  # Mark node "foo" as unschedulable
  oc adm cordon foo

Options:
    --dry-run='none':
	Must be "none", "server", or "client". If client strategy, only print the object that would be sent, without sending it. If server strategy, submit server-side request without persisting the resource.

    -l, --selector='':
	Selector (label query) to filter on, supports '=', '==', and '!='.(e.g. -l key1=value1,key2=value2). Matching objects must satisfy all of the specified label constraints.

Usage:
  oc adm cordon NODE [options]

Use "oc options" for a list of global command-line options (applies to all commands).

---
# oc adm uncordon
Mark node as schedulable.

Examples:
  # Mark node "foo" as schedulable
  oc adm uncordon foo

Options:
    --dry-run='none':
	Must be "none", "server", or "client". If client strategy, only print the object that would be sent, without sending it. If server strategy, submit server-side request without persisting the resource.

    -l, --selector='':
	Selector (label query) to filter on, supports '=', '==', and '!='.(e.g. -l key1=value1,key2=value2). Matching objects must satisfy all of the specified label constraints.

Usage:
  oc adm uncordon NODE [options]

Use "oc options" for a list of global command-line options (applies to all commands).

---
# oc adm drain
Drain node in preparation for maintenance.

 The given node will be marked unschedulable to prevent new pods from arriving. 'drain' evicts the pods if the API server supports https://kubernetes.io/docs/concepts/workloads/pods/disruptions/ eviction https://kubernetes.io/docs/concepts/workloads/pods/disruptions/ . Otherwise, it will use normal DELETE to delete the pods. The 'drain' evicts or deletes all pods except mirror pods (which cannot be deleted through the API server).  If there are daemon set-managed pods, drain will not proceed without --ignore-daemonsets, and regardless it will not delete any daemon set-managed pods, because those pods would be immediately replaced by the daemon set controller, which ignores unschedulable markings.  If there are any pods that are neither mirror pods nor managed by a replication controller, replica set, daemon set, stateful set, or job, then drain will not delete any pods unless you use --force.  --force will also allow deletion to proceed if the managing resource of one or more pods is missing.

 'drain' waits for graceful termination. You should not operate on the machine until the command completes.

 When you are ready to put the node back into service, use oc adm uncordon, which will make the node schedulable again.

https://kubernetes.io/images/docs/oc adm_drain.svg Workflowhttps://kubernetes.io/images/docs/oc adm_drain.svg

Examples:
  # Drain node "foo", even if there are pods not managed by a replication controller, replica set, job, daemon set, or stateful set on it
  oc adm drain foo --force
  
  # As above, but abort if there are pods not managed by a replication controller, replica set, job, daemon set, or stateful set, and use a grace period of 15 minutes
  oc adm drain foo --grace-period=900

Options:
    --chunk-size=500:
	Return large lists in chunks rather than all at once. Pass 0 to disable. This flag is beta and may change in the future.

    --delete-emptydir-data=false:
	Continue even if there are pods using emptyDir (local data that will be deleted when the node is drained).

    --disable-eviction=false:
	Force drain to use delete, even if eviction is supported. This will bypass checking PodDisruptionBudgets, use with caution.

    --dry-run='none':
	Must be "none", "server", or "client". If client strategy, only print the object that would be sent, without sending it. If server strategy, submit server-side request without persisting the resource.

    --force=false:
	Continue even if there are pods that do not declare a controller.

    --grace-period=-1:
	Period of time in seconds given to each pod to terminate gracefully. If negative, the default value specified in the pod will be used.

    --ignore-daemonsets=false:
	Ignore DaemonSet-managed pods.

    --pod-selector='':
	Label selector to filter pods on the node

    -l, --selector='':
	Selector (label query) to filter on, supports '=', '==', and '!='.(e.g. -l key1=value1,key2=value2). Matching objects must satisfy all of the specified label constraints.

    --skip-wait-for-delete-timeout=0:
	If pod DeletionTimestamp older than N seconds, skip waiting for the pod.  Seconds must be greater than 0 to skip.

    --timeout=0s:
	The length of time to wait before giving up, zero means infinite

Usage:
  oc adm drain NODE [options]

Use "oc options" for a list of global command-line options (applies to all commands).

---
# oc adm taint
Update the taints on one or more nodes.

  *  A taint consists of a key, value, and effect. As an argument here, it is expressed as key=value:effect.
  *  The key must begin with a letter or number, and may contain letters, numbers, hyphens, dots, and underscores, up to 253 characters.
  *  Optionally, the key can begin with a DNS subdomain prefix and a single '/', like example.com/my-app.
  *  The value is optional. If given, it must begin with a letter or number, and may contain letters, numbers, hyphens, dots, and underscores, up to 63 characters.
  *  The effect must be NoSchedule, PreferNoSchedule or NoExecute.
  *  Currently taint can only apply to node.

Examples:
  # Update node 'foo' with a taint with key 'dedicated' and value 'special-user' and effect 'NoSchedule'
  # If a taint with that key and effect already exists, its value is replaced as specified
  oc adm taint nodes foo dedicated=special-user:NoSchedule
  
  # Remove from node 'foo' the taint with key 'dedicated' and effect 'NoSchedule' if one exists
  oc adm taint nodes foo dedicated:NoSchedule-
  
  # Remove from node 'foo' all the taints with key 'dedicated'
  oc adm taint nodes foo dedicated-
  
  # Add a taint with key 'dedicated' on nodes having label myLabel=X
  oc adm taint node -l myLabel=X  dedicated=foo:PreferNoSchedule
  
  # Add to node 'foo' a taint with key 'bar' and no value
  oc adm taint nodes foo bar:NoSchedule

Options:
    --all=false:
	Select all nodes in the cluster

    --allow-missing-template-keys=true:
	If true, ignore any errors in templates when a field or map key is missing in the template. Only applies to golang and jsonpath output formats.

    --dry-run='none':
	Must be "none", "server", or "client". If client strategy, only print the object that would be sent, without sending it. If server strategy, submit server-side request without persisting the resource.

    --field-manager='kubectl-taint':
	Name of the manager used to track field ownership.

    -o, --output='':
	Output format. One of: (json, yaml, name, go-template, go-template-file, template, templatefile, jsonpath, jsonpath-as-json, jsonpath-file).

    --overwrite=false:
	If true, allow taints to be overwritten, otherwise reject taint updates that overwrite existing taints.

    -l, --selector='':
	Selector (label query) to filter on, supports '=', '==', and '!='.(e.g. -l key1=value1,key2=value2). Matching objects must satisfy all of the specified label constraints.

    --show-managed-fields=false:
	If true, keep the managedFields when printing objects in JSON or YAML format.

    --template='':
	Template string or path to template file to use when -o=go-template, -o=go-template-file. The template format is golang templates [http://golang.org/pkg/text/template/#pkg-overview].

    --validate='ignore':
	Must be one of: strict (or true), warn, ignore (or false). "true" or "strict" will use a schema to validate the input and fail the request if invalid. It will perform server side validation if ServerSideFieldValidation is enabled on the api-server, but will fall back to less reliable client-side validation if not. "warn" will warn about unknown or duplicate fields without blocking the request if server-side field validation is enabled on the API server, and behave as "ignore" otherwise. "false" or "ignore" will not perform any schema validation, silently dropping any unknown or duplicate fields.

Usage:
  oc adm taint NODE NAME KEY_1=VAL_1:TAINT_EFFECT_1 ... KEY_N=VAL_N:TAINT_EFFECT_N [options]

Use "oc options" for a list of global command-line options (applies to all commands).

---
# oc adm node-logs
Display and filter node logs.

 This command retrieves logs for the node. The default mode is to query the systemd journal on supported operating systems, which allows searching, time based filtering, and unit based filtering. You may also use the --path argument to see a list of log files available under /var/log/ and view those contents directly.

 Node logs may contain sensitive output and so are limited to privileged node administrators. The system:node-admins role grants this permission by default. You check who has that permission via:

 oc adm policy who-can --all-namespaces get nodes/log

Examples:
  # Show kubelet logs from all control plane nodes
  oc adm node-logs --role master -u kubelet
  
  # See what logs are available in control plane nodes in /var/log
  oc adm node-logs --role master --path=/
  
  # Display cron log file from all control plane nodes
  oc adm node-logs --role master --path=cron

Options:
    --boot=0:
	 Show messages from a specific boot. Use negative numbers, allowed [-100, 0], passing invalid boot offset will fail retrieving logs. Only applies to node service logs.

    --case-sensitive=true:
	Filters are case sensitive by default. Pass --case-sensitive=false to do a case insensitive filter.

    -g, --grep='':
	Filter log entries by the provided regex pattern. Only applies to node service logs.

    -o, --output='':
	Display service logs in an alternate format (short, cat, json, short-unix). Only applies to node service logs.

    --path='journal':
	Retrieve the specified path within the node's /var/log/ folder. The 'journal' value will allow querying the services on supported operating systems.

    --raw=false:
	Perform no transformation of the returned data.

    --role='':
	Set a label selector by node role.

    -l, --selector='':
	Selector (label query) to filter on.

    --since='':
	Return logs after a specific ISO timestamp or relative date. Only applies to node service logs.

    --tail=0:
	Return up to this many lines (not more than 100k) from the end of the log. Only applies to node service logs.

    --unify=false:
	Interleave logs by sorting the output. Defaults on when viewing node service logs.

    -u, --unit=[]:
	Return log entries from the specified services(s) Only applies to node service logs.

    --until='':
	Return logs before a specific ISO timestamp or relative date. Only applies to node service logs.

Usage:
  oc adm node-logs [-l LABELS] [NODE...] [options]

Use "oc options" for a list of global command-line options (applies to all commands).

---
# oc adm must-gather
Launch a pod to gather debugging information.

 This command will launch a pod in a temporary namespace on your cluster that gathers debugging information and then downloads the gathered information.

Examples:
  # Gather information using the default plug-in image and command, writing into ./must-gather.local.<rand>
  oc adm must-gather
  
  # Gather information with a specific local folder to copy to
  oc adm must-gather --dest-dir=/local/directory
  
  # Gather audit information
  oc adm must-gather -- /usr/bin/gather_audit_logs
  
  # Gather information using multiple plug-in images
  oc adm must-gather --image=quay.io/kubevirt/must-gather --image=quay.io/openshift/origin-must-gather
  
  # Gather information using a specific image stream plug-in
  oc adm must-gather --image-stream=openshift/must-gather:latest
  
  # Gather information using a specific image, command, and pod directory
  oc adm must-gather --image=my/image:tag --source-dir=/pod/directory -- myspecial-command.sh

Options:
    --all-images=false:
	Collect must-gather using the default image for all Operators on the cluster annotated with operators.openshift.io/must-gather-image

    --dest-dir='':
	Set a specific directory on the local machine to write gathered data to.

    --host-network=false:
	Run must-gather pods as hostNetwork: true - relevant if a specific command and image needs to capture host-level data

    --image=[]:
	Specify a must-gather plugin image to run. If not specified, OpenShift's default must-gather image will be used.

    --image-stream=[]:
	Specify an image stream (namespace/name:tag) containing a must-gather plugin image to run.

    --node-name='':
	Set a specific node to use - by default a random master will be used

    --node-selector='':
	Set a specific node selector to use - only relevant when specifying a command and image which needs to capture data on a set of cluster nodes simultaneously

    --run-namespace='':
	An existing privileged namespace where must-gather pods should run. If not specified a temporary namespace will be generated.

    --since=0s:
	Only return logs newer than a relative duration like 5s, 2m, or 3h. Defaults to all logs. Plugins are encouraged but not required to support this. Only one of since-time / since may be used.

    --since-time='':
	Only return logs after a specific date (RFC3339). Defaults to all logs. Plugins are encouraged but not required to support this. Only one of since-time / since may be used.

    --source-dir='/must-gather/':
	Set the specific directory on the pod copy the gathered data from.

    --timeout='10m':
	The length of time to gather data, like 5s, 2m, or 3h, higher than zero. Defaults to 10 minutes.

    --volume-percentage=30:
	Specify maximum percentage of must-gather pod's allocated volume that can be used. If this limit is exceeded, must-gather will stop gathering, but still copy gathered data.

Usage:
  oc adm must-gather [flags] [options]

Use "oc options" for a list of global command-line options (applies to all commands).

---
# oc adm inspect
Gather debugging information for a resource.

 This command downloads the specified resource and any related resources for the purpose of gathering debugging information.

Examples:
  # Collect debugging data for the "openshift-apiserver" clusteroperator
  oc adm inspect clusteroperator/openshift-apiserver
  
  # Collect debugging data for the "openshift-apiserver" and "kube-apiserver" clusteroperators
  oc adm inspect clusteroperator/openshift-apiserver clusteroperator/kube-apiserver
  
  # Collect debugging data for all clusteroperators
  oc adm inspect clusteroperator
  
  # Collect debugging data for all clusteroperators and clusterversions
  oc adm inspect clusteroperators,clusterversions

Options:
    -A, --all-namespaces=false:
	If present, list the requested object(s) across all namespaces. Namespace in current context is ignored even if specified with --namespace.

    --as='':
	Username to impersonate for the operation. User could be a regular user or a service account in a namespace.

    --as-group=[]:
	Group to impersonate for the operation, this flag can be repeated to specify multiple groups.

    --as-uid='':
	UID to impersonate for the operation.

    --cache-dir='/Users/tommycheung/.kube/cache':
	Default cache directory

    --certificate-authority='':
	Path to a cert file for the certificate authority

    --client-certificate='':
	Path to a client certificate file for TLS

    --client-key='':
	Path to a client key file for TLS

    --cluster='':
	The name of the kubeconfig cluster to use

    --context='':
	The name of the kubeconfig context to use

    --dest-dir='':
	Root directory used for storing all gathered cluster operator data. Defaults to $(PWD)/inspect.local.<rand>

    --disable-compression=false:
	If true, opt-out of response compression for all requests to the server

    --events-file='':
	A path to an events.json file to create a HTML page from

    --insecure-skip-tls-verify=false:
	If true, the server's certificate will not be checked for validity. This will make your HTTPS connections insecure

    --kubeconfig='':
	Path to the kubeconfig file to use for CLI requests.

    -n, --namespace='':
	If present, the namespace scope for this CLI request

    --request-timeout='0':
	The length of time to wait before giving up on a single server request. Non-zero values should contain a corresponding time unit (e.g. 1s, 2m, 3h). A value of zero means don't timeout requests.

    -s, --server='':
	The address and port of the Kubernetes API server

    --since=0s:
	Only return logs newer than a relative duration like 5s, 2m, or 3h. Defaults to all logs. Only one of since-time / since may be used.

    --since-time='':
	Only return logs after a specific date (RFC3339). Defaults to all logs. Only one of since-time / since may be used.

    --tls-server-name='':
	Server name to use for server certificate validation. If it is not provided, the hostname used to contact the server is used

    --token='':
	Bearer token for authentication to the API server

    --user='':
	The name of the kubeconfig user to use

Usage:
  oc adm inspect (TYPE[.VERSION][.GROUP] [NAME] | TYPE[.VERSION][.GROUP]/NAME ...) [flags] [options]

Use "oc options" for a list of global command-line options (applies to all commands).

---
# oc adm policy
Manage policy on the cluster

 These commands allow you to assign and manage the roles and policies that apply to users. The reconcile commands allow you to reset and upgrade your system policies to the latest default policies.

 To see more information on roles and bindings, use the 'get' and 'describe' commands on the following resources: 'clusterroles', 'clusterrolebindings', 'roles', 'rolebindings', and 'scc'.

Available Commands:
  add-cluster-role-to-group        Add a role to groups for all projects in the cluster
  add-cluster-role-to-user         Add a role to users for all projects in the cluster
  add-role-to-group                Add a role to groups for the project
  add-role-to-user                 Add a role to users or service accounts for the current project
  add-scc-to-group                 Add a security context constraint to groups
  add-scc-to-user                  Add a security context constraint to users or a service account
  remove-cluster-role-from-group   Remove a role from groups for all projects in the cluster
  remove-cluster-role-from-user    Remove a role from users for all projects in the cluster
  remove-group                     Remove group from the project
  remove-role-from-group           Remove a role from groups for the project
  remove-role-from-user            Remove a role from users for the project
  remove-scc-from-group            Remove a group from a security context constraint
  remove-scc-from-user             Remove a user from a security context constraint
  remove-user                      Remove user from the project
  scc-review                       Check which service account can create a pod
  scc-subject-review               Check whether a user or a service account can create a pod
  who-can                          List who can perform the specified action on a resource

Usage:
  oc adm policy [flags] [options]

Use "oc adm policy <command> --help" for more information about a given command.
Use "oc options" for a list of global command-line options (applies to all commands).

---
# oc adm policy add-cluster-role-to-user
Add a role to users or service accounts across all projects

 This command allows you to grant a user access to specific resources and actions within the cluster, by assigning them to a role. It creates or modifies a cluster role binding referencing the specified cluster role, adding the user(s) or service account(s) to the list of subjects. This command does not require that the matching cluster role or user/service account resources exist and will create the binding successfully even when the role or user/service account do not exist or when the user does not have access to view them.

 If the --rolebinding-name argument is supplied, it will look for an existing cluster role binding with that name. The role on the matching cluster role binding MUST match the role name supplied to the command. If no role binding name is given, a default name will be used.

 To learn more, see information about RBAC and policy, or use the 'get' and 'describe' commands on the following resources: 'clusterroles', 'clusterrolebindings', 'roles', 'rolebindings', 'users', 'groups', and 'serviceaccounts'.

Examples:
  # Add the 'system:build-strategy-docker' cluster role to the 'devuser' user
  oc adm policy add-cluster-role-to-user system:build-strategy-docker devuser

Options:
    --allow-missing-template-keys=true:
	If true, ignore any errors in templates when a field or map key is missing in the template. Only applies to golang and jsonpath output formats.

    --dry-run='none':
	Must be "none", "server", or "client". If client strategy, only print the object that would be sent, without sending it. If server strategy, submit server-side request without persisting the resource.

    -o, --output='':
	Output format. One of: (json, yaml, name, go-template, go-template-file, template, templatefile, jsonpath, jsonpath-as-json, jsonpath-file).

    --rolebinding-name='':
	Name of the rolebinding to modify or create. If left empty creates a new rolebindo.RoleBindingNameg with a default name

    -z, --serviceaccount=[]:
	service account in the current namespace to use o.SANamess a user

    --show-managed-fields=false:
	If true, keep the managedFields when printing objects in JSON or YAML format.

    --template='':
	Template string or path to template file to use when -o=go-template, -o=go-template-file. The template format is golang templates [http://golang.org/pkg/text/template/#pkg-overview].

Usage:
  oc adm policy add-cluster-role-to-user ROLE (USER | -z serviceaccount) [user]... [flags] [options]

Use "oc options" for a list of global command-line options (applies to all commands).

---
# oc adm policy add-role-to-user
Add a role to users or service accounts for the project.

 This command allows you to grant a user access to specific resources and actions within the current project, by assigning them to a role. It creates or modifies a role binding referencing the specified role adding the user(s) or service account(s) to the list of subjects. The command does not require that the matching role or user/service account resources exist and will create the binding successfully even when the role or user/service account do not exist or when the user does not have access to view them.

 If the --rolebinding-name argument is supplied, it will look for an existing role binding with that name. The role on the matching role binding MUST match the role name supplied to the command. If no role binding name is given, a default name will be used. When --role-namespace argument is specified as a non-empty value, it MUST match the current namespace. When role-namespace is specified, the role binding will reference a namespaced role. Otherwise, the role binding will reference a cluster role resource.

 To learn more, see information about RBAC and policy, or use the 'get' and 'describe' commands on the following resources: 'clusterroles', 'clusterrolebindings', 'roles', 'rolebindings', 'users', 'groups', and 'serviceaccounts'.

Examples:
  # Add the 'view' role to user1 for the current project
  oc adm policy add-role-to-user view user1
  
  # Add the 'edit' role to serviceaccount1 for the current project
  oc adm policy add-role-to-user edit -z serviceaccount1

Options:
    --allow-missing-template-keys=true:
	If true, ignore any errors in templates when a field or map key is missing in the template. Only applies to golang and jsonpath output formats.

    --dry-run='none':
	Must be "none", "server", or "client". If client strategy, only print the object that would be sent, without sending it. If server strategy, submit server-side request without persisting the resource.

    -o, --output='':
	Output format. One of: (json, yaml, name, go-template, go-template-file, template, templatefile, jsonpath, jsonpath-as-json, jsonpath-file).

    --role-namespace='':
	namespace where the role is located: empty means a role defined in cluster policy

    --rolebinding-name='':
	Name of the rolebinding to modify or create. If left empty creates a new rolebinding with a default name

    -z, --serviceaccount=[]:
	service account in the current namespace to use as a user

    --show-managed-fields=false:
	If true, keep the managedFields when printing objects in JSON or YAML format.

    --template='':
	Template string or path to template file to use when -o=go-template, -o=go-template-file. The template format is golang templates [http://golang.org/pkg/text/template/#pkg-overview].

Usage:
  oc adm policy add-role-to-user ROLE (USER | -z SERVICEACCOUNT) [USER ...] [flags] [options]

Use "oc options" for a list of global command-line options (applies to all commands).

---
# oc adm upgrade
Check on upgrade status or upgrade the cluster to a newer version

 This command assists with cluster upgrades. If no arguments are passed the command will retrieve the current version info and display whether an upgrade is in progress or whether any errors might prevent an upgrade, as well as show the suggested updates available to the cluster. Information about compatible updates is periodically retrieved from the update server and cached on the cluster - these are updates that are known to be supported as upgrades from the current version.

 Passing --to=VERSION or --to-image=IMAGE will upgrade the cluster to one of the available updates or report an error if no such version exists. The cluster will then upgrade itself and report status that is available via "oc get clusterversion" and "oc describe clusterversion".

 Passing --to-multi-arch will upgrade the cluster from a single-architecture to a multi-architecture cluster at the current version.

 If there are no versions available, or a bug in the cluster version operator prevents updates from being retrieved, --to-image may be combined with the more powerful and dangerous --allow-explicit-upgrade. This instructs the cluster to upgrade to the contents of the specified release image, regardless of whether that upgrade is known to be recommended for the current version. While rolling back to a previous patch (z stream) version (4.1.2 -> 4.1.1) may be safe, upgrading more than one minor version ahead (4.1 -> 4.3) or downgrading one minor version (4.2 -> 4.1) is likely to cause data corruption or to completely break a cluster.

 There are two layers of upgrade guards: client-side and cluster-side.

 Client-side guards include checks for whether the cluster is already being upgraded, or if the cluster is reporting a failure.  It is usually best to give these conditions time to resolve, or to actively work to resolve them.  But if you decide to trigger the update regardless of these concerns, use --allow-upgrade-with-warnings.

 Cluster-side guards include checks for release verification and upgradeable conditions. Again, it is usually best to give these conditions time to resolve, or to actively work to resolve them.  But if you decide to trigger the update regardless of these concerns, use --force, which is passed through to ClusterVersion's spec.desiredUpdate.force.

Examples:
  # View the update status and available cluster updates
  oc adm upgrade
  
  # Update to the latest version
  oc adm upgrade --to-latest=true

Available Commands:
  channel       Set or clear the update channel

Options:
    --allow-explicit-upgrade=false:
	Upgrade even if the upgrade target is not listed in the available versions list.

    --allow-not-recommended=false:
	Allows upgrade to a version when it is supported but not recommended for updates.

    --allow-upgrade-with-warnings=false:
	Upgrade regardless of client-side guard failures, such as upgrades in progress or failing clusters.

    --clear=false:
	If an upgrade has been requested but not yet downloaded, cancel the update. This has no effect once the update has started.

    --force=false:
	Upgrade regardless of cluster-side guard failures, such as release verification or upgradeable conditions.

    --include-not-recommended=false:
	Display additional updates which are not recommended based on your cluster configuration.

    --to='':
	Specify the version to upgrade to. The version must be on the list of available updates.

    --to-image='':
	Provide a release image to upgrade to.

    --to-latest=false:
	Use the latest (highest Semantic Version) available version.

    --to-multi-arch=false:
	Upgrade current version to multi architecture.

Usage:
  oc adm upgrade --to=VERSION [flags] [options]

Use "oc adm upgrade <command> --help" for more information about a given command.
Use "oc options" for a list of global command-line options (applies to all commands).

---
# oc adm release info
Show information about an OpenShift release.

 This command retrieves, verifies, and formats the information describing an OpenShift update. Updates are delivered as container images with metadata describing the component images and the configuration necessary to install the system operators. A release image is usually referenced via its content digest, which allows this command and the update infrastructure to validate that updates have not been tampered with.

 If no arguments are specified the release of the currently connected cluster is displayed. Specify one or more images via pull spec to see details of each release image. You may also pass a semantic version (4.11.2) as an argument, and if cluster version object has seen such a version in the upgrades channel it will find the release info for that version.

 The --commits flag will display the Git commit IDs and repository URLs for the source of each component image. The --pullspecs flag will display the full component image pull spec. --size will show a breakdown of each image, their layers, and the total size of the payload. --contents shows the configuration that will be applied to the cluster when the update is run. If you have specified two images the difference between the first and second image will be shown. You may use -o name, -o digest, or -o pullspec to output the tag name, digest for image, or pullspec of the images referenced in the release image.

 The --verify flag will display one summary line per input release image and verify the integrity of each. The command will return an error if the release has been tampered with. Passing a pull spec with a digest (e.g. quay.io/openshift/release@sha256:a9bc...) instead of a tag when verifying an image is recommended since it ensures an attacker cannot trick you into installing an older, potentially vulnerable version.

 The --bugs and --changelog flags will use git to clone the git history of the release and display the code changes that occurred between the two release arguments. This operation is slow and requires sufficient disk space on the selected drive to clone all repositories.

 Additionally, the --rpmdb-cache flag will cache rpmdb content for images in the release. Then, the --rpmdb flag will display the RPM contents of an image. The --rpmdb-diff flag will display RPM changes that occurred between the two release arguments. For images optimized for this operation (e.g. recent enough machine-os images), this is quite fast and efficient. Otherwise, it is a slow operation that requires sufficient disk space. By default, the image containing the machine-os component is targeted for RPM queries. Other images can be targeted with --rpmdb-image.

 If the specified image supports multiple operating systems, the image that matches the current operating system will be chosen. Otherwise you must pass --filter-by-os to select the desired image.

Examples:
  # Show information about the cluster's current release
  oc adm release info
  
  # Show the source code that comprises a release
  oc adm release info 4.11.2 --commit-urls
  
  # Show the source code difference between two releases
  oc adm release info 4.11.0 4.11.2 --commits
  
  # Show where the images referenced by the release are located
  oc adm release info quay.io/openshift-release-dev/ocp-release:4.11.2 --pullspecs
  
  # Show information about linux/s390x image
  # Note: Wildcard filter is not supported; pass a single os/arch to extract
  oc adm release info quay.io/openshift-release-dev/ocp-release:4.11.2 --filter-by-os=linux/s390x

Options:
    --allow-missing-template-keys=true:
	If true, ignore any errors in templates when a field or map key is missing in the template. Only applies to golang and jsonpath output formats.

    --bugs='':
	Generate bug listings from the changelogs in the git repositories extracted to this path.

    --certificate-authority='':
	The path to a certificate authority bundle to use when communicating with the managed container image registries. If --insecure is used, this flag will be ignored. 

    --changelog='':
	Generate changelog output from the git directories extracted to this path.

    --changes-from='':
	Show changes from this image to the requested image.

    --commit-urls=false:
	Display a link (if possible) to the source code.

    --commits=false:
	Display information about the source an image was created with.

    --contents=false:
	Display the contents of a release.

    --dir='':
	The directory on disk that file:// images will be copied under.

    --filter-by-os='':
	A regular expression to control which images are considered when multiple variants are available. Images will be passed as '<platform>/<architecture>[/<variant>]'.

    --idms-file='':
	Path to an ImageDigestMirrorSet file. If set, data from this file will be used to find alternative locations for images.

    --image-for='':
	Print the pull spec of the specified image or an error if it does not exist.

    --include-images=false:
	When displaying JSON output of a release output the images the release references.

    --insecure=false:
	Allow push and pull operations to registries to be made over HTTP

    --max-per-registry=4:
	Number of concurrent requests allowed per registry.

    -o, --output='':
	Display the release info in an alternative format: digest|json|name|pullspec|template|jsonpath.

    --pullspecs=false:
	Display the pull spec of each image instead of the digest.

    -a, --registry-config='':
	Path to your registry credentials. Alternatively REGISTRY_AUTH_FILE env variable can be also specified. Defaults to ${XDG_RUNTIME_DIR}/containers/auth.json, /run/containers/${UID}/auth.json, ${XDG_CONFIG_HOME}/containers/auth.json, ${DOCKER_CONFIG}, ~/.docker/config.json, ~/.dockercfg. The order can be changed via the REGISTRY_AUTH_PREFERENCE env variable (deprecated) to a "docker" value to prioritizes Docker credentials over Podman's.

    --rpmdb=false:
	List RPM packages in image.

    --rpmdb-cache='':
	Cache rpmdb content in this directory.

    --rpmdb-diff=false:
	Generate RPM package diff.

    --rpmdb-image='':
	The image to use for RPM queries.

    --size=false:
	Display the size of each image including overlap.

    --skip-bug-check=false:
	Do not check bug statuses when running generating bug listing with --output=name

    --skip-verification=false:
	Skip verifying the integrity of the retrieved content. This is not recommended, but may be necessary when importing images from older image registries. Only bypass verification if the registry is known to be trustworthy.

    --template='':
	Template string or path to template file to use when -o=go-template, -o=go-template-file. The template format is golang templates [http://golang.org/pkg/text/template/#pkg-overview].

    --verify=false:
	Generate bug listings from the changelogs in the git repositories extracted to this path.

Usage:
  oc adm release info IMAGE [--changes-from=IMAGE] [--verify|--commits|--pullspecs] [flags] [options]

Use "oc options" for a list of global command-line options (applies to all commands).

---
# oc adm node-image
The subcommands allow you to create an ISO image to be used for adding the desired nodes to an OpenShift cluster, and also to monitor the process.

Available Commands:
  create        Create an ISO image for booting the nodes to be added to the target cluster
  monitor       Monitor new nodes being added to an OpenShift cluster

Use "oc adm node-image <command> --help" for more information about a given command.

---
# oc adm certificate
Modify certificate resources.

Available Commands:
  approve       Approve a certificate signing request
  deny          Deny a certificate signing request

Usage:
  oc adm certificate SUBCOMMAND [options]

Use "oc adm certificate <command> --help" for more information about a given command.
Use "oc options" for a list of global command-line options (applies to all commands).
