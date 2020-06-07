## Port access
When the Aerospike cluster is deployed in single pod per kubernetes host mode, port `3000 (service port)` and `4333 (tls port)` should be open for client and tools access on all kubernetes hosts.

When aerospike cluster is deployed in multiple pod per kubernetes host node, port-range `(30000–32767)` should be open for client and tools access on all kubernetes hosts.

Configure the firewall rules for the Kubernetes cluster accordingly.

Also see [[Configuration]] file for the use of `multiPodPerHost` setting.

## Obtain the Aerospike node endpoints
Use kubectl describe to get status of the cluster. The **Status > Nodes*** section provides nodewise access address, access port and tls name (if configured) to be used to access the cluster.

```sh
$ kubectl -n aerospike describe aerospikecluster aerocluster
Name:         aerocluster
Namespace:    aerospike
Labels:       <none>
Annotations:  API Version:  aerospike.com/v1alpha1
Kind:         AerospikeCluster
Metadata:
  Creation Timestamp:  2020-04-13T22:22:32Z
  Generation:          4
  Managed Fields:
    API Version:  aerospike.com/v1alpha1
    Fields Type:  FieldsV1
    fieldsV1:
      f:status:
        f:nodes:
        f:size:
    Manager:      aerospike-kubernetes-operator
    Operation:    Update
    Time:         2020-04-13T22:27:12Z

 .
 .
 .

Status:
  Aerospike Access Control:
    Roles:
      Read - Only:
        Privileges:
          read
    Users:
      Admin:
        Roles:
          sys-admin
          user-admin
        Secret Name:  auth-secret
  
  Aerospike Config:
    Logging:
      Any:   info
      Name:  /var/log/aerospike/aerospike.log
      Any:   info
      Name:  console
    Namespace:
      Memory - Size:         3000000000
      Name:                  test
      Replication - Factor:  2
      Storage - Engine:      memory

  .
  .
  .

  Nodes:
    Build:         4.7.0.10
    Cluster Name:  aerocluster
    Ip:            192.168.1.34
    Node ID:       A0
    Port:          31702
    Tlsname:
    Build:         4.7.0.10
    Cluster Name:  aerocluster
    Ip:            192.168.1.34
    Node ID:       A1
    Port:          30352
    Tlsname:
    Build:         4.7.0.10
    Cluster Name:  aerocluster
    Ip:            192.168.1.34
    Node ID:       A2
    Port:          31994
    Tlsname:
  Resources:
    Requests:
      Cpu:     200m
      Memory:  1Gi
  Size:        3
Events:        <none>

```
