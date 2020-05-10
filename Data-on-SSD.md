Here we provide namespace storage configuration for storing namespace data on a provisioned SSD storage device.

For more details, visit [configuration of SSD Storage Engine](https://www.aerospike.com/docs/operations/configure/namespace/storage/#recipe-for-an-ssd-storage-engine).

## Create the namespace configuration
Following is the Storage specific config for aerospike cluster CR file.

```sh
  blockStorage:
    - storageClass: ssd
      volumeDevices:
        - devicePath: /test/dev/xvdf
          sizeInGB: 2
  aerospikeConfig:
    namespace:
      - name: test
        memory-size: 3000000000
        storage-engine:
          device:
            - /test/dev/xvdf
```
Get full CR file [here](https://github.com/citrusleaf/aerospike-kubernetes-operator/tree/master/deploy/samples/ssd_storage_cluster_cr.yaml).

## Deploy the cluster
Follow the instructions [[here|Deploy-Aerospike-cluster#deploy-aerospike-cluster]] to deploy this configuration.
