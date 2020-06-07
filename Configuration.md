## Custom Resource Definition and Custom Resource

The operator [CRD](https://github.com/aerospike/aerospike-kubernetes-operator/blob/master/deploy/crds/aerospike.com_aerospikeclusters_crd.yaml) specifies the CR that the operator uses. The Aerospike cluster Custom Resource (CR) based on this CRD drives the deployment and management of Aerospike clusters. To create and deploy an Aerospike cluster, create a CR yaml file.

This custom resource can be edited later on to make any changes in the Aerospike cluster.

## Example CR
A sample AerospikeCluster resource yaml file that sets up a persistent namespace and an in-memory namespace is below.

```yaml
apiVersion: aerospike.com/v1alpha1
kind: AerospikeCluster
metadata:
  name: aerocluster
  namespace: aerospike

spec:
  size: 2
  build: aerospike/aerospike-server-enterprise:4.7.0.10

  blockStorage:
    - storageClass: local-ssd
      volumeDevices:
        - devicePath: "/dev/nvme0n1"
          sizeInGB: 5
    - storageClass: ssd
      volumeDevices:
        - devicePath: "/dev/sdf"
          sizeInGB: 5

  fileStorage:
    - storageClass: ssd
      volumeMounts:
        - mountPath: /opt/aerospike/data
          sizeInGB: 3
        - mountPath: /opt/aerospike/xdr
          sizeInGB: 5

  multiPodPerHost: true

  aerospikeConfigSecret:
    secretName: aerospike-secret
    mountPath:  /etc/aerospike/secret

  aerospikeAccessControl:
    users:
      admin:
        secretName: auth-secret
        roles:
          - sys-admin
          - user-admin
    roles:
      read-only:
        privileges:
          - read

  aerospikeConfig:
    service:
      feature-key-file: /etc/aerospike/secret/features.conf
    security:
      enable-security: true
    namespace:
      - name: users
        memory-size: 3000000000
        replication-factor: 2
        storage-engine:
          device:
            - /dev/nvme0n1    /dev/sdf
      - name: sessions
        memory-size: 3000000000
        replication-factor: 2
        storage-engine: memory

  resources:
    requests:
      memory: 5Gi
      cpu: 200m
```

Other sample Aerospike Cluster CR objects can be found [here](https://github.com/aerospike/aerospike-kubernetes-operator/tree/master/deploy/samples)

## Configuration
The initial part of the CR selects the CRD and the namespace to use for the Aerospike cluster.

```yaml
apiVersion: aerospike.com/v1alpha1
kind: AerospikeCluster
metadata:
  name: aerocluster
  namespace: aerospike
```

## Spec

The spec section provides the configuration for the cluster.

The fields are described below

| Field                 | Required | Type      | Default | Description                                                                                                                                                                                    |
|-----------------------|----------|-----------|---------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| size                  | Yes      | Integer   |         | The size/number of Aerospike node pods to run for this cluster.                                                                                                                                |
| build                 | Yes      | String    |         | The official Aerospike Enterprise Server docker image to use for the node in the cluster.                                                                                                      |
| resources             | Yes      | Structure |         | Configures the memory and CPU to use for the Aerospike server container.                                                                                                                       |
| blockStorage          | No       | Structure |         | Required if you want to use raw device storage for namespaces. See [Block Storage](#block-storage) for details.                                                                               |
| fileStorage           | No       | Structure |         | Required if you want to use mounted filesystem storage for namespaces or files mounted on external storage. See [File Storage](#file-storage) for  details                                |
| multiPodPerHost       |          | Boolean   |         | Indicates if this configuration should run multiple pods per Kubernetes cluster host.                                                                                                          |
| aerospikeConfigSecret | No       | Structure |         | The names of the Kubernetes secret containing files containing sensitive data like licenses, credentials, and certificates.See [Aerospike Config Secret](#aerospike-config-secret) for details. |
| aerospikeAccessControl   | No       | Structure |         | Required if Aerospike security is enabled. See [Access Control](#aerospike-access-control) for  details                                                                                              |
| aerospikeConfig       | Yes      | Map       |         | A free form map confirming to the configuration schema for the deployed Aerospike server version. See [Aerospike Config](#aerospike-config) for details.                                        |

## Block Storage
The block storage section defines raw storage devices to provision and attach to the Aerospike cluster node container.

The fields in this structure are described below.

| Field                 | Required | Type              | Default | Description                                                                                                                                                                                    |
|-----------------------|----------|-------------------|---------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| storageClass          | Yes      | String            |         | The name of the storage class to use.                                                                                                                                                          |
| volumeDevices         | Yes      | List of Structures |         | The list of volumes the attach to the containers. See [Volume Devices](#volume-devices) for details.                                                                                          |

### Volume Devices
It contains the following fields.

| Field                 | Required | Type      | Default | Description                                 |
|-----------------------|----------|-----------|---------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| devicePath            | Yes      | String    |         | The device path on the container where this device will be attached.                                                                                                                           |
| sizeInGB              | Yes      | Integer   |         | The size in GB (gigabytes) to provision for this device.                                                                                                                                      |

## File Storage
The file storage section configures filesystem volumes to mount for the Aerospike cluster node containers.

The fields in this structure are described below.

| Field        | Required | Type   | Default | Description                           |
|--------------|----------|--------|---------|---------------------------------------|
| storageClass | Yes      | String |         | The name of the storage class to use. |
| volumeMounts | Yes | List of Structures |   | The list of volumes the mount on the containers. See [Volume Mounts](#volume-mounts) for details. |

### Volume Mounts
It contains the following fields.

| Field                 | Required | Type      | Default | Description   |
|-----------------------|----------|-----------|---------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| mountPath            | Yes      | String    |         | The path on the container where this storage will be mounted.                                                                                                                           |
| sizeInGB              | Yes      | Integer   |         | The size in GB (gigabytes) to provision for this device. |

##  Aerospike Access Control

Provides Aerospike [access control](https://www.aerospike.com/docs/operations/configure/security/access-control/index.html) configuration for the Aerospike cluster.

| Field        | Required | Type   | Default | Description                           |
|--------------|----------|--------|---------|---------------------------------------|
| roles | Yes      | Map of Structures |         | A map from role name to a [Role](#aerospike-role) structures with an entry for each role.|
| users | Yes      | Map of Structures |         | A map from user name to a [User](#aerospike-user) structures with an entry for each user.|

An entry for "admin" user having at least "sys-admin" and "user-admin" roles is mandatory.

### Aerospike Role
Configures roles to have in the Aerospile cluster.

| Field                 | Required | Type      | Default | Description   |
|-----------------------|----------|-----------|---------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| privileges            | Yes      | List of Strings    |         | The privileges to grant this role. |

### Aerospike User
Configures users to have for the aerospile cluster.

| Field                 | Required | Type      | Default | Description   |
|-----------------------|----------|-----------|---------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| secretName            | Yes      | String    |         | The name of the secret containing this user's password. |
| roles            | Yes      | List of Strings    |         | The roles to grant this user. |

## Aerospike Config Secret
Configures the name of the secret to use and mount path to mount the secret files on the container.

| Field                 | Required | Type      | Default | Description   |
|-----------------------|----------|-----------|---------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| secretName            | Yes      | String    |         | The name of the secret |
| mountPath              | Yes      | String   |         | The path where the secret files will be mounted in the container. |

##  Aerospike Config

Provides the Aerospike Server configuration to use for the server process. It is a yaml form for specifying the configuration in **aerospike.conf** file.

The schema depends on the Aerospike version deployed. Please check [config-schemas](https://github.com/aerospike/aerospike-kubernetes-operator/tree/master/docs/config-schemas) for JSON schemas for all supported versions.

## Next

- [Scale up/down](Scaling)
- [Aerospike version upgrade/downgrade](Version-change)
- [Aerospike configuration change](Aerospike-configuration-change)
