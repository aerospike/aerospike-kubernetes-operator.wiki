For this example assume that cluster is deployed using a file named `aerospike-cluster.yaml`.

## Change the build
Change the `spec.build` field in the aerocluster CR to the desired Aerospike enterprise server docker image.

```yaml
apiVersion: aerospike.com/v1alpha1
kind: AerospikeCluster
metadata:
  name: aerocluster
  namespace: aerospike
spec:
  size: 2
  build: aerospike/aerospike-server-enterprise:4.7.0.10
  .
  .
```

## Apply the change
```sh
$ kubectl apply -f aerospike-cluster.yaml
```

## Check the pods

The pods will undergo a rolling restart.

```sh
$ kubectl get pods -n aerospike
NAME          READY   STATUS              RESTARTS   AGE
aerocluster-0-0     1/1     Running         0          3m6s
aerocluster-0-1     1/1     Running         0          3m6s
aerocluster-0-2     1/1     Running         0          30s
aerocluster-0-3     1/1     Terminating     0          30s
```
After all the pods have restarted, use kubectl describe to get the status of the cluster. Check `Build` for all Nodes.
```sh
$ kubectl -n aerospike describe aerospikecluster aerocluster
Name:         aerocluster
Namespace:    aerospike
Kind:         AerospikeCluster
.
.
Status:
  .
  .
  Nodes:
    Build:         4.7.0.11
    Ip:            192.168.1.34
    Port:          31702
```
