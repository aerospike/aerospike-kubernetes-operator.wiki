The operator uses a YAML form of Aerospike server configuration **aerospike.conf** file.

Different Aerospike Server versions have may have different aerospike.conf and yaml representations.Please check [config-schemas](https://github.com/aerospike/aerospike-kubernetes-operator/tree/master/docs/config-schemas) for JSON schemas for all supported versions.

Here are the rule to translate aerospike.conf configuration to yaml.

## Simple key and values
Simple key value pairs in the .conf file translate verbative to yaml. Exception being [#storage-sizes](storage sizes).
E.g.
.conf
```sh
replication-factor 2
memory-size 4G
```

yaml translation
```yaml
replication-factor: 2
memory-size: 4294967296
```

## Storage Sizes
Memory, file, devices sizes in the YAML format are integers and need to be speicified as number of bytes.

.conf
```sh
memory-size 4G
memory-size 400M
```
yaml
```yaml
memory-size: 4294967296 #4G
memory-size: 419430400  # 400M
```

## Lists of simple values
Lists of simple values are written in Aerospike by repeating the same configuration key multiple times.
They translate to a list in yaml format with the configuration key's plural form.
Refer to the [plural form translations](#plurals).

E.g.
.conf
```sh
address 192.168.1.1
address 192.168.5.1
```

yaml translation
```yaml
addresses:
  - 192.168.1.1
  - 192.168.5.1
```

.conf
```sh
file /opt/aerospike/ns1.dat
file /opt/aerospike/ns2.dat
```

yaml translation
```yaml
files:
  - /opt/aerospike/ns1.dat
  - /opt/aerospike/ns2.dat
```

## Fixed Sections
Section having fixed names containing key-value pairs and look like maps or objects in .conf file are directly translated to map in .yaml file. e.g. service, security, network etc.

Service section from .conf file
```sh
service {
  service-threads 4
  proto-fd-max 15000
}
```
Translated yaml
```yaml
service:
  service-threads: 4
  proto-fd-max: 15000
```

## Named sections
Named sections which can have multiple named entries in .conf file like `namespace`, `dc`, `datacenter`, etc. will be translated to a named list of maps in .yaml file like so.
The name of the list will be the plural form of the .conf section.
Refer to the [plural form translations](#plurals).
Example, following is the translation for namespaces in .conf file.

.conf file
```sh
namespace test {
    replication-factor 2
    memory-size 4G
    storage-engine device {
            file /opt/aerospike/data/test1.dat
            file /opt/aerospike/data/test2.dat
            filesize 4G
            data-in-memory true
    }
}
namespace bar {
    replication-factor 2
    memory-size 4G
    storage-engine memory
}

```
.yaml file
```yaml
namespaces:
  - name: test
    replication-factor: 2
    memory-size: 4294967296
    storage-engine:
      files:
        - /opt/aerospike/data/test1.dat
        - /opt/aerospike/data/test2.dat
      filesize: 4294967296
      data-in-memory: true
  - name: bar
    replication-factor: 2
    memory-size: 4294967296
    storage-engine: memory
```

## Plurals

Here is the complete .conf names to the plural form translation table.

| .conf                   |  YAML |
| ----                    |  ---- |
|access-address           |access-addresses|
|address                  |addresses|
|alternate-access-address |alternate-access-addresses|
|datacenter               |datacenters|
|dc                       |dcs|
|dc-int-ext-ipmap         |dc-int-ext-ipmap|
|dc-node-address-port     |dc-node-address-ports|
|device                   |devices|
|file                     |files|
|http-url                 |http-urls|
|ignore-bin               |ignore-bins|
|ignore-set               |ignore-sets|
|logging                  |logging|
|mesh-seed-address-port   |mesh-seed-address-ports|
|multicast-group          |multicast-groups|
|namespace                |namespaces|
|node-address-port        |node-address-ports|
|report-data-op           |report-data-op|
|role-query-pattern       |role-query-patterns|
|set                      |sets|
|ship-bin                 |ship-bins|
|ship-set                 |ship-sets|
|tls                      |tls|
|tls-access-address       |tls-access-addresses|
|tls-address              |tls-addresses|
|tls-alternate-access-address |tls-alternate-access-addresses|
|tls-mesh-seed-address-port   |tls-mesh-seed-address-ports|
|tls-node                 |tls-nodes|
|xdr-remote-datacenter    |xdr-remote-datacenters|

## Complete sample

aerospike.conf
```sh

service {                # Tuning parameters and process owner
    proto-fd-max 15000
}

security {               # (Optional, Enterprise Edition only) to enable
                         # ACL on the cluster
    enable-security true
}

logging {               # Logging configuration
    console {
        context any info
    }
    file /var/log/aerospike/aerospike.log {
        context any info
    }
}

xdr {
    enable-xdr true # Globally enable/disable XDR on local node.
    xdr-digestlog-path /opt/aerospike/digestlog 5G # Track digests to be shipped.
    xdr-compression-threshold 1000
    datacenter REMOTE_DC_1 {
            dc-node-address-port 172.68.17.123 3000
            dc-security-config-file /etc/aerospike/secret/security_credentials_DC1.txt
    }
}

namespace test {       # Define namespace record policies and storage engine
    enable-xdr true
    xdr-remote-datacenter REMOTE_DC_1
    replication-factor 2
    memory-size 4G
    storage-engine device {
            file /opt/aerospike/data/test.dat
            filesize 4G
            data-in-memory true # Store data in memory in addition to file.
    }
}

mod-lua {                # location of UDF modules
    user-path /opt/aerospike/usr/udf/lua
}
```

YAML form
```yaml
service:
  proto-fd-max: 15000

security:
  enable-security: true

logging:
  - name: console
    any: info
  - name: /var/log/aerospike/aerospike.log
    any: info

xdr:
  enable-xdr: true
  xdr-digestlog-path: /opt/aerospike/xdr/digestlog 5G
  xdr-compression-threshold: 1000
  datacenters:
    - name: REMOTE_DC_1
      dc-node-address-ports:
       - 172.68.17.123 3000
      dc-security-config-file: /etc/aerospike/secret/security_credentials_DC1.txt

namespaces:
  - name: test
    enable-xdr: true
    xdr-remote-datacenter: REMOTE_DC_1
    replication-factor: 2
    memory-size: 4294967296
    storage-engine:
      files:
        - /opt/aerospike/data/test.dat
      filesize: 4294967296
      data-in-memory: true # Store data in memory in addition to file.

mod-lua:
  user-path: /opt/aerospike/usr/udf/lua
```
