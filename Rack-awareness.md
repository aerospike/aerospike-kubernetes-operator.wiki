## Description
The Aerospike Rack Awareness feature allows you to store different replicas of records (from non-master partitions) on different hardware failure groups (for example, if replication-factor is 2, the master copy of a partition and its replica will be stored on different hardware failure groups). 

For more details, visit [Rack Awareness](https://www.aerospike.com/docs/architecture/rack-aware.html).


## Add rack aware config

Rack specific config for aerospike cluster CR file.

```yaml
  rackConfig:
    namespaces:
      - test
    racks: 
      - id: 1
        zone: us-central1-b
        aerospikeConfig:
          service:
            proto-fd-max: 18000
        storage:
          filesystemVolumePolicy:
            initMethod: deleteFiles
            cascadeDelete: true
          blockVolumePolicy:
            cascadeDelete: true
          volumes:
            - storageClass: ssd
              path: /opt/aerospike
              volumeMode: filesystem
              sizeInGB: 1
            - path: /opt/aerospike/data
              storageClass: ssd
              volumeMode: filesystem
              sizeInGB: 3
      - id: 2
        zone: us-central1-a
        aerospikeConfig:
          service:
            proto-fd-max: 16000 
  .
  .
  .
  aerospikeConfig:
    service:
      feature-key-file: /etc/aerospike/secret/features.conf
    security:
      enable-security: true
    namespace:
      - name: test
        memory-size: 3000000000
        replication-factor: 1
        storage-engine:
          file:
            - /opt/aerospike/data/test.dat
          filesize: 2000000000
          data-in-memory: true
      - name: testMem
        memory-size: 3000000000
        replication-factor: 1
        storage-engine: memory
```
Get full CR file [here](https://github.com/aerospike/aerospike-kubernetes-operator/tree/master/deploy/samples/rack_enabled_cluster_cr.yaml).

## Deploy the cluster
Follow the instructions [[here|Deploy-Aerospike-cluster#deploy-aerospike-cluster]] to deploy this configuration.
