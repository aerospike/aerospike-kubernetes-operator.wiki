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

## Cluster node distribution in racks

Cluster nodes are distributed across nodes as equally as possible. NumberOfNodes is divided by NumberOfRacks to get NumberOfNodesForRack. If there are any extra nodes then they are also distributed one by one in all racks starting from first rack.

e.g.

Nodes: 10, Racks: 4

Topology: 
  - NodesForRack1: 3
  - NodesForRack2: 3
  - NodesForRack3: 2
  - NodesForRack4: 2

## Adding a new rack in config

Add a new rack section in config yaml file under `rackConfig.racks` section and apply config file using kubectl.

```yaml
  rackConfig:
    namespaces:
      - test
    racks: 
      .
      .
      .
      - id: 3
        zone: us-central1-c
```
Operator redistribute cluster nodes across racks whenever cluster size is updated or number or racks is changed. If user adds a rack without increasing cluster size then old racks will be scaled down and new new rack will be scaled up based on new nodes redistribution. 

## Setting rack lavel storage and aerospikeConfig

Rack also provide for setting local storage and aerospikeConfig. If local storage is given for rack then rack will use this storage otherwise common global storage will be used. Here aerospikeConfig is config patch which will be merged with common global aerospikeConfig and will be used for rack. See [[merging-aerospikeConfig|Configuration#merging-aerospike-config]]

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
```

## Removing rack from config

Remove the desired rack section in config yaml file under `rackConfig.racks` section and apply config file using kubectl.

This will try to scale down the desired rack to size 0. One node at a time will be removed from rack. After removing all the nodes from the rack, rack will also be removed. If user is removing rack without decreasing cluster size then other racks will be scaled up based on new node redistribution.

## Simultaneously add and remove rack

If operator has to scale up some racks and scale down some other racks in single call then operator will always scale up first then it will scale down the racks. Hence for a short duration actual cluster size may be more than desired cluster size.