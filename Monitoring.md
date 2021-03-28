To enable monitoring of your Aerospike cluster you need to add the Aerospike Prometheus Exporter to each Aerospike instance in the cluster.

This can be done by adding the exporter as a sidecar to each Aerospike server pod using the [PodSpec configuration](Cluster-configuration-settings#pod-spec) like so


```yaml
spec:
 .
 .
 .

  podSpec:
    sidecars:
      - name: aerospike-prometheus-exporter
        image: "aerospike/aerospike-prometheus-exporter:1.1.6"
        ports:
          - containerPort: 9145
            name: exporter

 .
 .
 .
```

[Create or update](Create-Aerospike-cluster) your clusters once the Prometheus exporter sidecar is added.


Please refer to [Aerospike Monitoring Stack](https://aerospike.com/docs/tools/monitorstack/install/k8s.html) installation and setup guide for Kubernetes and Helm, to set up the monitoring stack and monitor your Aerospike clusters created with the operator.
