# Aerospike Kubernetes Operator

The Aerospike Kubernetes Operator automates deployment and management of **Aerospike enterprise clusters** on Kubernetes. The operator provides a controller that manages a [Custom Resource Definition (CRD)](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/) to extend the Kubernetes API for Aerospike enterprise clusters. Aerospike cluster deployment and life cycle management are performed by updating an Aerospike cluster Custom Resource (CR).

The operator is currently in beta and the custom resource specification might evolve and change.

The operator supports the following operations
 * Deployment of Aerospike clusters
 * Scaling up and down of Aerospike clusters
 * Aerospike version upgrade and downgrade
 * Configuration of persistent storage and resource allocation
 * Aerospike configuration validation and update
 * Cluster security management

Supported cloud providers
 * Google Cloud

Supported Aerospike versions
 * 4.6.* to 5.2.*

Supported K8s version
 * Client 1.6+
 * Server 1.6+

## Get started
 * [Deploy the operator](Deploy-operator)
 * [Deploy an Aerospike cluster](Deploy-Aerospike-cluster)

## See also
 * [Kubernetes](https://kubernetes.io)
 * [Limitations](Limitations)
