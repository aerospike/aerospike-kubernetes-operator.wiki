## What does it support?

The Aeropsike Operator deploys and manages Aerospike Database Enterprise Edition, versions 4.6.0 and later.  

The Operator is supported on the following platforms:

 * Kubernetes 1.16, 1.17, 1.18
 * Amazon Elastic Kubernetes Service 
 * Google Kubernetes Engine
 * Microsoft Azure Kubernetes Service

## How does it work?

The Aerospike Operator extends Kubernetes by defining types that represent Aerospike clusters. These types are declarative; they define what the cluster should look like. The Operator monitors Kubernetes for Aeropsike resources, creating or updating Aeropsike Clusters to match the defined specification. 

## Get started
 * [Install the Operator](Install-the-Operator-on-Kubernetes)
 * [Create the Aerospike cluster](Create-the-Aerospike-cluster)

## See also
 * [Kubernetes](https://kubernetes.io)
 * [Limitations](Limitations)