Here we provide namespace storage configuration for storing namespace data both in memory and on the persistent device as well.

For more details, visit [HDD Storage Engine with Data in Memory](https://www.aerospike.com/docs/operations/configure/namespace/storage/#recipe-for-an-hdd-storage-engine-with-data-in-memory)

## Create the namespace configuration
Following is the storage-specific config for the Aerospike cluster CR file.
```sh
  fileStorage:
    - storageClass: ssd
      volumeMounts:
        - mountPath: /opt/aerospike/data
          sizeInGB: 3
  aerospikeConfig:
    namespace:
      - name: test
        memory-size: 3000000000
        storage-engine:
          file:
            - /opt/aerospike/data/test.dat
          filesize: 2000000000
          data-in-memory: true
```
Get full CR file [here](https://github.com/citrusleaf/aerospike-kubernetes-operator/tree/master/deploy/samples/hdd_dim_storage_cluster_cr.yaml).

## Deploy the cluster
Follow the instructions [[here|Deploy-Aerospike-cluster#deploy-aerospike-cluster]] to deploy this configuration.
