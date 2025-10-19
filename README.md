## Cassandra:

Apache Cassandra is a highly scalable, distributed, **NoSQL database** designed to handle **large volumes of data** across many servers with no single point of failure. It’s widely used for applications that require high availability, fault tolerance, and linear scalability—especially in big data and real-time analytics environments.


### Key Features of Cassandra:

1. Distributed Architecture:
    - Data is distributed across multiple nodes (servers) in a cluster.
    - Every node is equal—no master-slave relationship.
    - Can span multiple data centers for global scalability.

2. High Availability & Fault Tolerance:
    - No single point of failure — if one node fails, others continue serving data.
    - Data is replicated across nodes; the **replication factor** defines how many copies exist.

3. Scalability:
    - Linear scalability — add more nodes to increase capacity with almost no downtime.
    - Ideal for **petabyte-scale** workloads.

4. Tunable Consistency:
    - You can choose the consistency level per query:
        - ONE: Fast but might read stale data.
        - QUORUM: Balanced between consistency and performance.
        - ALL: Strong consistency, slower performance.

5. Query Language (CQL):
    -Uses **Cassandra Query Language** (CQL) — similar to SQL but for NoSQL operations.

6. Write-Optimized:
    - Designed for high write throughput.
    - Data is first written to a **commit log** (for durability), then to **memtables**, and later flushed to **SSTables** on disk.

7. Data Model:
    - Based on a **wide-column store** model:
        - Data organized by **keyspace** (like a database).
        - Tables with **rows and columns**, but schema can vary per row.

8. Supports Multi-Data Center Replication:
    - Great for **geo-distributed** applications.
    - Automatically syncs data between regions.


### Common Use Cases:
- IoT and sensor data storage
- Time-series data (metrics, logs, events)
- Messaging and real-time analytics
- Recommendation systems
- E-commerce inventory and personalization
- Financial transaction tracking



---
---


## Installation Cassandra:


### Prerequisites:
- Install the latest version of Java 11 or Java 17, from one of the following locations:
    - Oracle Java Standard Edition 11 Archived Version
    - Oracle Java Standard Edition 17
    - OpenJDK 11
    - OpenJDK 17
- For using `cqlsh`, the latest version of Python 3.6+ or Python 2.7 (support deprecated). 
- Cassandra runs on a wide array of Linux distributions including (but not limited to):
    - Ubuntu, most notably LTS releases 16.04 to 18.04
    - CentOS & RedHat Enterprise Linux (RHEL) including 6.6 to 7.7
    - Amazon Linux AMIs including 2016.09 through to Linux 2
    - Debian versions 8 & 9
    - SUSE Enterprise Linux 12
    - AlmaLinux
- Firewall: Open these ports:
    - 7000: intra-node cluster communication
    - 7001: TLS intra-node
    - 9042: CQL clients
    - 7199: JMX




### Installation method: 

There are three methods of installing Cassandra that are common:
- Docker image
- Tarball binary file
- Package installation (RPM, YUM)



### Installing the APT packages: 

Add the Apache repository of Cassandra to the file `cassandra.sources.list`. The latest major version is {41_version} and the corresponding distribution name is `41x` (with an "x" as the suffix). For older releases use:

- 50x for C* {50_version} series
- 41x for C* {41_version} series
- 40x for C* 4.0 series
- 311x for C* {311_version} series
- 30x for C* {30_version} series


_To enable access to the repositories using HTTPS:_
```
apt install apt-transport-https curl wget 
```



_Add the Apache Cassandra repository keys to the list of trusted keys on the server:_
```
curl -o /etc/apt/keyrings/apache-cassandra.asc https://downloads.apache.org/cassandra/KEYS
```



_To add the repository for version {41_version} (41x):_
```
echo "deb [signed-by=/etc/apt/keyrings/apache-cassandra.asc] https://debian.cassandra.apache.org 41x main" | sudo tee -a /etc/apt/sources.list.d/cassandra.sources.list 

deb https://debian.cassandra.apache.org 41x main
```


_To add the repository for version {50_version} (50x):_
```
echo "deb [signed-by=/etc/apt/keyrings/apache-cassandra.asc] https://debian.cassandra.apache.org 50x main" | sudo tee -a /etc/apt/sources.list.d/cassandra.sources.list 

deb https://debian.cassandra.apache.org 50x main
```




_Install Cassandra with APT:_
```
apt update
apt install -y cassandra
```



```
cassandra -v

4.1.10
```


```
systemctl enable cassandra
systemctl start cassandra

systemctl status cassandra
```



### Configure Apache Cassandra:


#### Main runtime properties: 
Configuring Cassandra is done by setting yaml properties in the `cassandra.yaml` file. At a minimum you should consider setting the following properties:

- `cluster_name`: Set the name of your cluster.
- `seeds`: A comma separated list of the IP addresses of your cluster seed nodes.
- `storage_port`: Check that you don’t have the default port of 7000 blocked by a firewall.
- `listen_address`: The listen address is the IP address of a node that allows it to communicate with other nodes in the cluster. Set to localhost by default. Alternatively, you can set `listen_interface` to tell Cassandra which interface to use, and consecutively which address to use. Set one property, not both.
- `native_transport_port`: Check that you don’t have the default port of 9042 blocked by a firewall, so that clients like cqlsh can communicate with Cassandra on this port


#### Changing the location of directories
The following yaml properties control the location of directories:

- `data_file_directories`: One or more directories where data files, like SSTables are located.
- `commitlog_directory`: The directory where commitlog files are located.
- `saved_caches_directory`: The directory where saved caches are located.
- `hints_directory`: The directory where hints are located.




_Edit the Cassandra configuration file:_
```
vim /etc/cassandra/cassandra.yaml


cluster_name: 'Test Cluster'

data_file_directories:
    - /var/lib/cassandra/data

commitlog_directory: /var/lib/cassandra/commitlog

saved_caches_directory: /var/lib/cassandra/saved_caches

seed_provider:
  - class_name: org.apache.cassandra.locator.SimpleSeedProvider
    parameters:
      # Ex: "<ip1>,<ip2>,<ip3>"
      - seeds: "127.0.0.1:7000"


storage_port: 7000
ssl_storage_port: 7001
listen_address: localhost
rpc_address: localhost

## Address to broadcast to clients (external/public IP)
# broadcast_rpc_address: <your-server-public-ip>
```


```
systemctl restart cassandra
```



```
nodetool status


Datacenter: datacenter1
=======================
Status=Up/Down
|/ State=Normal/Leaving/Joining/Moving
--  Address    Load        Tokens  Owns (effective)  Host ID                               Rack
UN  127.0.0.1  142.68 KiB  16      100.0%            7cb8fcac-0ce3-4294-9270-4abf06640271  rack1
```



### Test Cassandra Command-Line Shell:

`cqlsh` is a command-line shell for interacting with Cassandra using CQL.

```
cqlsh

Connected to Test Cluster at 127.0.0.1:9042
[cqlsh 6.1.0 | Cassandra 4.1.10 | CQL spec 3.4.6 | Native protocol v5]
Use HELP for help.
```


```
cqlsh> SELECT cluster_name FROM system.local;

 cluster_name
--------------
 Test Cluster
```








---
---






### Installing the RPM packages: 

Add the Apache repository of Cassandra to the file `/etc/yum.repos.d/cassandra.repo` (as the root user).


The latest major version is {50_version} and the corresponding distribution name is 50x (with an "x" as the suffix). For older releases use:
- 50x for C* {50_version} series
- 41x for C* {41_version} series
- 40x for C* 4.0 series



_To add the repository for version {41_version} (41x):_
```
[cassandra]
name=Apache Cassandra
baseurl=https://redhat.cassandra.apache.org/41x/
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://downloads.apache.org/cassandra/KEYS
```


_To add the repository for version {50_version} (50x):_
```
[cassandra]
name=Apache Cassandra
baseurl=https://redhat.cassandra.apache.org/42x/
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://downloads.apache.org/cassandra/KEYS
```


_Install Cassandra with YUM:_
```
yum install cassandra
```


```
systemctl enable cassandra
systemctl start cassandra

systemctl status cassandra
```




