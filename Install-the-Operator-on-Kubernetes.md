
## Create a Kubernetes cluster

To use the Aerospike Kubernetes Operator, you will need a working Kubernetes cluster with version 1.16, 1.17 or 1.18.

### Production Kubernetes Cluster

If you need to set up a new cluster: [See here for official guides](https://kubernetes.io/docs/setup/production-environment/)

There are specific guides for:

* [Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/create-cluster.html) 
* [Google GKE](https://cloud.google.com/kubernetes-engine/docs/how-to/creating-a-zonal-cluster)
* [Microsoft AKS](https://docs.microsoft.com/en-us/azure/aks/tutorial-kubernetes-deploy-cluster)

### Development/test Cluster

For prototyping and testing it is useful to use a local Kubernetes deployment.

The ones we have used include: 

* [MicroK8s](https://microk8s.io/)
* [Minikube](https://github.com/kubernetes/minikube)

## Obtain the prerequisite files

Download the Aerospike Operator package [here](https://github.com/aerospike/aerospike-kubernetes-operator/tree/0.0.11-beta/deploy/), and unpack it on the same computer where you normally run kubectl. The Operator package contains contains the CRDs and other resource files necessary to deploy the operator along with sample Aerospike cluster deployment resource files. 

To clone the Aerospike Github Operator repository:

```sh
$ git clone https://github.com/aerospike/aerospike-kubernetes-operator.git
```

The deploy folder has the prerequisite files.

## Create a new Kubernetes namespace

Create a new Kubernetes namespace for Aerospike. This will help in putting all Aerospike related resource in a single logical space.

```sh
$ kubectl create namespace aerospike
```

## Register Aerospike CRDs

Use the [aerospike.com_aerospikeclusters_crd.yaml](https://github.com/aerospike/aerospike-kubernetes-operator/tree/0.0.11-beta/deploy/crds/aerospike.com_aerospikeclusters_crd.yaml) file to register the operator's CRDs.

```sh
$ kubectl apply -f deploy/crds/aerospike.com_aerospikeclusters_crd.yaml
```

## Setup RBAC

Setup [Role based access control (RBAC)](https://kubernetes.io/docs/reference/access-authn-authz/rbac/). RBAC helps in regulating access to the Kubernetes cluster and its resources based on the roles of individual users within your organization.

```sh
$ kubectl apply -f deploy/rbac.yaml
```

## Deploy the Aerospike Operator

Aerospike Kubernetes Operator can be deployed by applying [deploy/operator.yaml](https://github.com/aerospike/aerospike-kubernetes-operator/tree/0.0.11-beta/deploy/operator.yaml) file. This file has a deployment object containing the operator specs. This object can be modified to change specs, e.g. the number of Pods, log level for the operator, and imagePullPolicy. This will create a deployment having the specified number of Pods for the operator. For the high availability of the operator `spec.replicas` can be set to more than 1 in `.yaml`. The Operator will automatically elect a leader among all replicas.

```sh
$ kubectl apply -f deploy/operator.yaml
```

## Verify Operator is running

```sh
$ kubectl get pod -n aerospike
```

```
NAME                                             READY   STATUS    RESTARTS   AGE
aerospike-kubernetes-operator-5587bc7758-psn5t   1/1     Running   0          70s
```

This step could take some time initially as the operator image needs to be downloaded the first time.

## Check Operator logs

Use the pod name obtained above to check the Operator logs.
```sh
$ kubectl -n aerospike logs -f aerospike-kubernetes-operator-5587bc7758-psn5t
```
```
t=2020-03-26T06:23:42+0000 lvl=info msg="Operator Version: 0.0.1" module=cmd caller=main.go:79
t=2020-03-26T06:23:42+0000 lvl=info msg="Go Version: go1.13.4" module=cmd caller=main.go:80
t=2020-03-26T06:23:42+0000 lvl=info msg="Go OS/Arch: linux/amd64" module=cmd caller=main.go:81
t=2020-03-26T06:23:42+0000 lvl=info msg="Version of operator-sdk: v0.12.0+git" module=cmd caller=main.go:82
t=2020-03-26T06:23:43+0000 lvl=info msg="Set sync period" module=cmd period=nil caller=main.go:183
t=2020-03-26T06:23:43+0000 lvl=info msg="Registering Components" module=cmd caller=main.go:199
....
```

## Next
 - [Create the Aerospike cluster](Create-Aerospike-cluster)
 - [Cluster configuration settings](Cluster-configuration-settings)
