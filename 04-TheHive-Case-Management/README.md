# 04 — TheHive 6.0 Installation & Configuration on Proxmox

This guide covers deploying **TheHive 6.0.0** (Security Incident Response Platform) on an **Ubuntu Server 24.04 LTS** VM hosted in Proxmox VE, including its required backend dependencies: **Amazon Corretto Java**, **Apache Cassandra 4.1.x**, and **Elasticsearch 9.x**.

*Reference:* [StrangeBee TheHive Standalone Installation Guide](https://docs.strangebee.com/thehive/installation/installation-guide-linux-standalone-server/)

---

## Step 1: Provision Ubuntu Server 24.04 VM on Proxmox

1. Create a new VM on Proxmox (`VM ID 101`, `4 CPU cores`, `4–8 GB RAM`, `30 GB VirtIO disk`), attach the `ubuntu-24.04.2-live-server-amd64.iso` installer, and boot the console.

![Ubuntu Server Boot Console](./images/01-ubuntu-boot-console.png)

2. Complete the Ubuntu Server installation wizard (Language, Mirror address, LVM storage layout, profile credentials, and OpenSSH Server).

![Ubuntu Language Selection](./images/02-ubuntu-language.png)
![Ubuntu Mirror Configuration](./images/03-ubuntu-mirror.png)
![Ubuntu Storage Configuration](./images/04-ubuntu-storage.png)
![Ubuntu Profile Setup](./images/05-ubuntu-profile.png)
![Ubuntu Installing System](./images/06-ubuntu-installing.png)

3. After installation completes, unmount the `.iso` drive under **Hardware > CD/DVD Drive**, reboot, and sign in via console or SSH (`ssh <user>@<THEHIVE_VM_IP>`).

![Unmount Ubuntu ISO](./images/07-ubuntu-unmount-iso.png)
![Ubuntu Console Login](./images/08-ubuntu-console-login.png)
![SSH into Ubuntu Server](./images/09-ssh-ubuntu-server.png)

---

## Step 2: Install Core Dependencies & Amazon Corretto JDK

1. Update APT and install prerequisite packages:
   ```bash
   sudo apt update
   sudo apt install -y wget curl gnupg coreutils apt-transport-https git ca-certificates ca-certificates-java software-properties-common python3-pip lsb-release unzip
   ```

![Install Base Dependencies](./images/10-install-dependencies.png)

2. Add the Amazon Corretto repository and install Java 11 and Java 17:
   ```bash
   wget -qO- https://apt.corretto.aws/corretto.key | sudo gpg --dearmor -o /usr/share/keyrings/corretto.gpg
   echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" | sudo tee -a /etc/apt/sources.list.d/corretto.sources.list
   sudo apt update
   sudo apt install -y java-common java-11-amazon-corretto-jdk java-17-amazon-corretto-jdk
   echo 'JAVA_HOME="/usr/lib/jvm/java-11-amazon-corretto"' | sudo tee -a /etc/environment
   export JAVA_HOME="/usr/lib/jvm/java-11-amazon-corretto"
   ```

![Install Amazon Corretto JDK](./images/11-install-corretto-jdk.png)

3. Check `java -version` and set **Java 11** as the default system alternative (required by Apache Cassandra):
   ```bash
   java -version
   sudo update-alternatives --config java
   ```

![Verify Initial Java Version](./images/12-java-version-17.png)
![Configure Java 11 Alternative](./images/13-update-alternatives-java11.png)

---

## Step 3: Install & Configure Apache Cassandra

1. Add the Apache Cassandra GPG key and APT repository:
   ```bash
   wget -qO - https://downloads.apache.org/cassandra/KEYS | sudo gpg --dearmor -o /usr/share/keyrings/cassandra-archive.gpg
   echo "deb [signed-by=/usr/share/keyrings/cassandra-archive.gpg] https://debian.cassandra.apache.org 41x main" | sudo tee -a /etc/apt/sources.list.d/cassandra.sources.list
   ```

![Add Cassandra Repository](./images/14-add-cassandra-repo.png)

2. Install Cassandra and check its initial service status:
   ```bash
   sudo apt update
   sudo apt install -y cassandra
   sudo systemctl status cassandra
   ```

![Install Cassandra](./images/15-install-cassandra.png)
![Initial Cassandra Status](./images/16-cassandra-status-initial.png)

3. Set ownership on `/var/lib/cassandra` and edit `/etc/cassandra/cassandra.yaml`:
   ```bash
   sudo chown -R cassandra:cassandra /var/lib/cassandra
   sudo nano /etc/cassandra/cassandra.yaml
   ```
   Update the following parameters with your cluster name and TheHive VM's IP address (e.g., `192.168.100.30`):
   * `cluster_name: 'iFfii'`
   * `listen_address: <THEHIVE_VM_IP>`
   * `rpc_address: <THEHIVE_VM_IP>`
   * `seeds: "<THEHIVE_VM_IP>:7000"`

![Configure Cassandra Cluster Name](./images/17-cassandra-cluster-name.png)
![Configure Cassandra Listen Address](./images/18-cassandra-listen-address.png)
![Search RPC in Cassandra Config](./images/19-cassandra-search-rpc.png)
![Configure Cassandra RPC Address](./images/20-cassandra-rpc-address.png)
![Search Seed Provider](./images/21-cassandra-search-seeds.png)
![Configure Cassandra Seeds](./images/22-cassandra-seeds-ip.png)

4. Flush initial system data and restart Cassandra:
   ```bash
   sudo systemctl stop cassandra.service
   sudo rm -rf /var/lib/cassandra/*
   sudo systemctl start cassandra.service
   sudo systemctl status cassandra.service
   ```

![Restart Cassandra After Reconfiguration](./images/23-cassandra-restart.png)
![Verify Cassandra Running](./images/24-cassandra-running-verified.png)

---

## Step 4: Install & Configure Elasticsearch 9.x

1. Add the Elastic GPG key and 9.x repository:
   ```bash
   wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg
   echo "deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] https://artifacts.elastic.co/packages/9.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-9.x.list
   ```

![Add Elasticsearch Repository](./images/25-add-elasticsearch-repo.png)

2. Update package lists and install Elasticsearch:
   ```bash
   sudo apt update
   sudo apt install -y elasticsearch
   ```

![APT Update with Elastic Repo](./images/26-elasticsearch-apt-update.png)
![Install Elasticsearch](./images/27-install-elasticsearch.png)

3. Edit `/etc/elasticsearch/elasticsearch.yml` and uncomment/configure:
   * `cluster.name: iFfii`
   * `node.name: node-1`
   * `network.host: <THEHIVE_VM_IP>`
   * `cluster.initial_master_nodes: ["node-1"]`

![Configure Elasticsearch Cluster and Node](./images/28-elastic-cluster-node.png)
![Configure Elasticsearch Network Host](./images/29-elastic-network-host.png)
![Configure Elasticsearch Initial Master Nodes](./images/30-elastic-master-nodes.png)

4. Enable and start the Elasticsearch service:
   ```bash
   sudo systemctl enable elasticsearch
   sudo systemctl restart elasticsearch
   sudo systemctl status elasticsearch --no-pager
   ```

![Enable Elasticsearch Service](./images/31-enable-elasticsearch.png)
![Verify Elasticsearch Running](./images/32-elasticsearch-running.png)

---

## Step 5: Install & Configure TheHive 6.0.0

1. Download the TheHive `.deb` package, checksum, and signature files:
   ```bash
   wget -O /tmp/thehive_6.0.0-3_all.deb https://thehive.download.strangebee.com/6.0/deb/thehive_6.0.0-3_all.deb
   wget -O /tmp/thehive_6.0.0-3_all.deb.sha256 https://thehive.download.strangebee.com/6.0/sha256/thehive_6.0.0-3_all.deb.sha256
   wget -O /tmp/thehive_6.0.0-3_all.deb.asc https://thehive.download.strangebee.com/6.0/asc/thehive_6.0.0-3_all.deb.asc
   ```

![Download TheHive 6.0 Package](./images/33-download-thehive-deb.png)

2. Install the package using `apt-get`:
   ```bash
   sudo apt-get install -y /tmp/thehive_6.0.0-3_all.deb
   ```

![Install TheHive Package](./images/34-install-thehive-deb.png)

3. Set ownership on `/opt/thp`:
   ```bash
   sudo chown -R thehive:thehive /opt/thp
   ```

![Set Ownership on /opt/thp](./images/35-chown-opt-thp.png)

4. Edit `/etc/thehive/application.conf` to point `db.janusgraph`, `index.search`, and `application.baseUrl` to your TheHive VM IP and cluster name:
   ```hocon
   db.janusgraph {
     storage {
       backend = cql
       hostname = ["192.168.100.30"]
       cql {
         cluster-name = iFfii
         keyspace = thehive
       }
     }
     index.search {
       backend = elasticsearch
       hostname = ["192.168.100.30"]
       index-name = thehive
     }
   }

   application.baseUrl = "http://192.168.100.30:9000"
   play.http.context = "/"
   ```

![Configure JanusGraph and Elasticsearch in application.conf](./images/36-thehive-conf-db-search.png)
![Configure Base URL in application.conf](./images/37-thehive-conf-baseurl.png)

5. Start and enable `thehive`:
   ```bash
   sudo systemctl start thehive
   sudo systemctl enable thehive
   sudo systemctl status thehive
   ```

![Start and Enable TheHive Service](./images/38-start-enable-thehive.png)
![Verify TheHive Running](./images/39-thehive-service-running.png)

6. Open `http://<THEHIVE_VM_IP>:9000` in your browser and sign in with the default administrator credentials:
   * **Username:** `admin@thehive.local`
   * **Password:** `secret`

![TheHive Web Login](./images/40-thehive-login.png)
![TheHive Admin Organisation List](./images/41-thehive-admin-orgs.png)
