# PostgreSQL High Availability Cluster with Patroni, etcd, and HAProxy

A production-ready PostgreSQL cluster configuration utilizing Patroni for orchestrating replication, etcd for Distributed Consensus (DCS), and HAProxy for smart traffic routing between the primary and replica nodes.



## Table of Contents
- [1. The Story of PostgreSQL Cluster: Why Do We Need It?](#1-the-story-of-postgresql-cluster-why-do-we-need-it)
  - [The Single Database Problem](#the-single-database-problem)
  - [High Availability (HA) to the Rescue](#high-availability-ha-to-the-rescue)
  - [Failover: The Automatic Switch](#failover-the-automatic-switch)
  - [Hot Backup: No Downtime Backups](#hot-backup-no-downtime-backups)
- [2. System Architecture & Tech Stack](#2-system-architecture--tech-stack)
  - [Architecture Diagram](#architecture-diagram)
  - [How the Architecture Works](#how-the-architecture-works)
  - [Tech Stack & Components](#tech-stack--components)
- [3. Demo Video](#3-demo-video)
- [4. Deployment and Evidence Analysis](#4-deployment-and-evidence-analysis)
  - [Evidence 1: Docker Stack Deployment](#evidence-1-docker-stack-deployment)
  - [Evidence 2: Checking Master & Replication Status](#evidence-2-checking-master--replication-status)
  - [Evidence 3: High Availability and Cluster Topology](#evidence-3-high-availability-and-cluster-topology)
  - [Evidence 4: Database Connection via HAProxy](#evidence-4-database-connection-via-haproxy)
  - [Evidence 5: Write Restriction on Replica Nodes](#evidence-5-write-restriction-on-replica-nodes)
  - [Evidence 6: Replication Verification](#evidence-6-replication-verification)
  - [Evidence 7: PostgreSQL Engine Version Verification](#evidence-7-postgresql-engine-version-verification)

---

## 1. The Story of PostgreSQL Cluster: Why Do We Need It?

### The Single Database Problem
Imagine you run a very busy online shop. All your customers search for products, add items to carts, and pay for orders. Every single transaction goes to a single database server. One night, the power supply of that database server fails. The server turns off. 
Suddenly, your online shop cannot load. Customers get errors, you lose sales, and your data might even get corrupted. This is the **Single Point of Failure (SPOF)**. Having only one database is highly risky.

### High Availability (HA) to the Rescue
To prevent this disaster, we need **High Availability (HA)**. High Availability means your database system is designed to be online and working 99.999% of the time, even if hardware components fail. 
Instead of one database server, we run a cluster of multiple database servers (nodes) that have the exact same copy of the data. If one node breaks, the other nodes are ready to take over the work immediately. The shop stays online, and the customers never know anything went wrong.

### Failover: The Automatic Switch
In a database cluster, we have one **Leader (Master)** node and multiple **Follower (Replica)** nodes. All write operations (like inserting new orders) go to the Leader, which then copies the new data to the Followers.
But what if the Leader dies?
This is where **Failover** comes in. In a traditional setup, a human administrator would have to wake up in the middle of the night, manually configure a replica to become the new leader, and update the application configuration.
With an automated cluster, the system performs an **automatic failover**. The cluster nodes talk to each other. When they notice the Leader is dead, they vote and promote one of the healthy replica nodes to become the new Leader in a matter of seconds.

### Hot Backup: No Downtime Backups
In the past, backing up a database meant locking all tables or shutting down the database so that data did not change during the backup process. This meant scheduled downtime.
With our cluster, we use **Hot Backups** (streaming replication). The replica nodes constantly stream transactions from the leader in real-time. This means we have live, hot backups ready to go at any millisecond without ever interrupting the users. We can also run heavy read-only analytical queries on the replica nodes, freeing up the leader's resources for writing data.



## 2. System Architecture & Tech Stack

### Architecture Diagram
Here is the visual design of our cluster setup:

![Cluster Architecture](design/arsitekur.png)

### How the Architecture Works
1. **Client Application Interaction**: The client application does not connect to the database nodes directly. Instead, it connects to **HAProxy**.
2. **Smart Routing**: 
   - Write queries (insert, update, delete) are sent to Port `5000`. HAProxy routes these requests exclusively to the current active **Leader** (Master).
   - Read queries (select) are sent to Port `5001`. HAProxy distributes these queries among the active **Replicas** (Followers) using a round-robin load balancing algorithm.
3. **Cluster Coordination**: **Patroni** runs alongside PostgreSQL inside each database container. Patroni constantly reports the state of its PostgreSQL instance to **etcd**.
4. **Health Checking**: HAProxy queries Patroni's REST API on port `8008` (checking paths like `/primary` or `/replica`). If Patroni reports a node is healthy and is the primary, HAProxy directs write traffic to it.

### Tech Stack & Components

#### HAProxy (High Availability Proxy)
* **What it is**: A high-performance, TCP/HTTP load balancer and proxying server.
* **How it works**: HAProxy listens on Port `5000` and Port `5001`. It performs continuous HTTP health checks on each database container at port `8008`. 
  - For the **Primary** backend, HAProxy looks for a `200 OK` response from the `/primary` endpoint. Only one node will return `200 OK`.
  - For the **Replica** backend, HAProxy looks for a `200 OK` response from the `/replica` endpoint. Healthy followers return `200 OK` here, and HAProxy balances traffic between them.

#### Zalando Spilo
* **What it is**: A docker packaged solution created by Zalando that combines PostgreSQL, Patroni, and extra backup tools into a single, easy-to-use Docker image.
* **The Goal**: Spilo simplifies running PostgreSQL in containerized environments (like Docker and Kubernetes) by packaging all necessary clustering libraries, configuration templates, and administrative scripts together.

URL Repository : https://github.com/orgs/zalando/packages 

#### Patroni
* **What it is**: A template-driven template manager that orchestrates and manages PostgreSQL High Availability.
* **How it works**: Patroni acts as a controller or supervisor for PostgreSQL. It monitors PostgreSQL's health, handles bootstrap actions, starts/stops the database, and automatically configures replication parameters. It uses the DCS (etcd) to store the leader key. If the leader fails to renew its lease in etcd, Patroni initiates an election to elect a new leader.

#### etcd
* **What it is**: A distributed, consistent key-value store used as the Distributed Consensus Store (DCS).
* **How it works**: etcd acts as the "single source of truth" for the cluster. It stores state information, configurations, and most importantly, the leader lock. Because etcd uses consensus algorithms (Raft), it guarantees that all healthy nodes agree on who the current PostgreSQL Leader is. This prevents "split-brain" scenarios where two database nodes think they are both the Master.



## 3. Demo Video

Here is a full demonstration video showing the PostgreSQL cluster initialization, failover mechanisms, and load balancer configurations:

<video src="video/postgress-cluster-demo.mp4" controls width="100%"></video>

---

## 4. Deployment and Evidence Analysis

Below is the detailed walkthrough of the cluster deployment and verification steps using evidence gathered from the system.



### Evidence 1: Docker Stack Deployment
![Docker Stack Tech](ss/1-deployment-docker-stack-tech.jpg)

**Description**:
This screenshot shows the initialization and startup phase of our PostgreSQL cluster stack using Docker Compose. 
* We see `etcd` starting up and binding its client/peer URLs.
* The database nodes (`pg-node1`, `pg-node2`, `pg-node3`) start up and initialize their Patroni controllers.
* The nodes contact `etcd` to register themselves under the cluster scope `pg-cluster`.
* During this bootstrap, `pg-node1` successfully acquires the leader lock in `etcd` and starts creating the primary database, while `pg-node2` and `pg-node3` bootstrap themselves as streaming replicas pointing to `pg-node1`.
* Finally, the `haproxy` load balancer container starts and begins monitoring the nodes.



### Evidence 2: Checking Master & Replication Status
![Master Replication Check](ss/2-check-master-replication-postgress.jpg)

**Description**:
This terminal log displays the internal status of the PostgreSQL replication processes inside the active Leader container (`pg-node1`).
* Running the query `SELECT * FROM pg_stat_replication;` reveals two active replication streams.
* The output lists the application names (`spilo_pg_node2` and `spilo_pg_node3`) and their respective IP addresses.
* The state is shown as `streaming`, which confirms that write operations on `pg-node1` are successfully being broadcasted to both `pg-node2` and `pg-node3` in real-time.
* We can see the Write-Ahead Log (WAL) positions matching, indicating zero replication lag.



### Evidence 3: High Availability and Cluster Topology
![HA Master Check](ss/3-check-ha-master.jpg)

**Description**:
This screenshot shows the Patroni command-line administration tool (`patronictl`) running inside the cluster.
* Executing `patronictl -c /home/postgres/postgres.yml topology` prints a clean, text-based table representation of the cluster.
* **pg-node1** is listed with the Role of `Leader` and state `running`.
* **pg-node2** and **pg-node3** are listed with the Role of `Sync Standby` and `Replica` respectively, and their states are `running`.
* This confirms that the Distributed Consensus Store (etcd) has successfully mapped the topology, and Patroni is actively managing the cluster health.



### Evidence 4: Database Connection via HAProxy
![PostgreSQL Connection](ss/4-postgres-database-connection.jpg)

**Description**:
Here, we connect to the PostgreSQL cluster using a GUI client (DBeaver) through HAProxy.
* The connection string points to `localhost` on Port `5000` (which is the HAProxy Port mapped to the Leader node).
* The connection test is successful, showing that HAProxy is doing its job: it intercepts the connection, finds the active Leader node (`pg-node1`), and routes the client query to it transparently.



### Evidence 5: Write Restriction on Replica Nodes
![Try Write on Replica Info](ss/5-info-try-write-on-replication-node.jpg)

**Description**:
To test the behavior of the read-only replica path, we attempted to execute a write operation (`INSERT` statement) directly on port `5001` (HAProxy Replica frontend).
* The database engine rejected the query and returned the error: `ERROR: cannot execute INSERT in a read-only transaction`.
* This verifies that HAProxy successfully routed the client query to a replica node, and Patroni/PostgreSQL successfully prevented write commands from running on replica instances, ensuring data integrity across the cluster.



### Evidence 6: Replication Verification
![Replication Success Verification](ss/6-postgres-database-replikasi-success.jpg)

**Description**:
This screenshot confirms the end-to-end data replication cycle.
1. We inserted data (creating a table and inserting rows) through Port `5000` (connecting to the Master).
2. We then queried the table from Port `5001` (connecting to the Replicas).
3. The records were returned successfully, proving that data written to the Leader is immediately and correctly replicated to the Follower nodes within milliseconds.



### Evidence 7: PostgreSQL Engine Version Verification
![PostgreSQL Version Check](ss/7-postgres-database-cek-version.jpg)

**Description**:
This output shows the PostgreSQL engine version query: `SELECT version();`.
* The cluster is running `PostgreSQL 15.6 (Ubuntu 15.6-1.pgdg22.04+1) on x86_64-pc-linux-gnu, compiled by gcc`.
* This confirms that the Zalando Spilo image package (`ghcr.io/zalando/spilo-15:3.1-p1`) has deployed PostgreSQL 15 as its underlying database engine.
