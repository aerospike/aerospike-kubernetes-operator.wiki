## Description
This is specific to cloud environments. Here namespace storage-engine can be configured to use extremely high-performance cloud instance attached local SSDs that are ephemeral. Writes will also be duplicated to another network-attached shadow device for persistence in case the cloud instance terminates.

For more details, visit [configuration of shadow devices](https://www.aerospike.com/docs/operations/configure/namespace/storage/#recipe-for-shadow-device).


## Create a local provisioner and local storage class
Follow the instructions [[here|Storage-provisioning#local-volume]] to create a local volume provisioner and appropriate storage class.

## Create the namespace configuration
Storage specific config for aerospike cluster CR file.
```sh
  blockStorage:
    - storageClass: local-ssd
      volumeDevices:
        - devicePath: "/dev/nvme0n1"
          sizeInGB: 5
    - storageClass: ssd
      volumeDevices:
        - devicePath: "/dev/sdf"
          sizeInGB: 5
  aerospikeConfig:
    namespace:
      - name: test
        memory-size: 3000000000
        storage-engine:
          device:
            - /dev/nvme0n1    /dev/sdf
```
Get full CR file [here](https://github.com/citrusleaf/aerospike-kubernetes-operator/tree/master/deploy/samples/shadow_device_cluster_cr.yaml).

## Deploy the cluster
Follow the instructions [[here|Deploy-Aerospike-cluster#deploy-aerospike-cluster]] to deploy this configuration.
