Here we provide configuration for a specialized namespace where records have a single-bin and fit in 8 bytes.

For more details, visit [configuration of HDD Storage Engine with Data in Index Engine](https://www.aerospike.com/docs/operations/configure/namespace/storage/#recipe-for-a-hdd-storage-engine-with-data-in-index-engine).

## Create the namespace configuration
Following is the storage-specific config for the Aerospike cluster CR file.
```sh
  fileStorage:
    - storageClass: ssd
      volumeMounts:
        - mountPath: /opt/aerospike/data/test
          sizeInGB: 3
  aerospikeConfig:
    namespace:
      - name: test
        memory-size: 2000000000
        single-bin: true
        data-in-index: true
        replication-factor: 1
        storage-engine:
          file:
            - /opt/aerospike/data/test/test.dat
          filesize: 2000000000
          data-in-memory: true
```
Get full CR file [here](https://github.com/citrusleaf/aerospike-kubernetes-operator/tree/master/deploy/samples/hdd_dii_storage_cluster_cr.yaml).

## Deploy the cluster
Follow the instructions [[here|Deploy-Aerospike-cluster#deploy-aerospike-cluster]] to deploy this configuration.
