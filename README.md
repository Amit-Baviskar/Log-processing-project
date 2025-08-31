# Apache Kafka Setup on AWS EC2 (Log Processing Project)

This guide explains how to set up **Apache Kafka** and **ZooKeeper** on an AWS EC2 instance, create a topic, and test it with a producer and consumer.  
Later, you can connect this to your **Python Kafka Producer/Consumer scripts**.

---

## 🚀 Prerequisites
- AWS EC2 instance (Amazon Linux 2 / Fedora / RHEL / CentOS)
- Security Group: Open inbound ports **2181 (ZooKeeper)** and **9092 (Kafka)** to your IP
- Java 11 installed

---

## ⚙️ Step 1: Install Dependencies

```bash
# Install wget
sudo dnf install wget -y
````


## Download Kafka
```bash
wget https://downloads.apache.org/kafka/3.3.1/kafka_2.12-3.3.1.tgz

````


## Extract Kafka
```bash
tar -xvf kafka_2.12-3.3.1.tgz
cd kafka_2.12-3.3.1
````

# Step 2: Install Java

## Check Java version
```bash
java -version
````

## Install Java 11 if not available
```bash
sudo dnf install java-11-openjdk java-11-openjdk-devel -y
````

## Verify Java

```bash
java -version
````

# Step 3: Start ZooKeeper

```bash
cd kafka_2.12-3.3.1
bin/zookeeper-server-start.sh config/zookeeper.properties
```

Keep this running in one terminal.


# Step 4: Start Kafka Broker

Open a new SSH session into your EC2 instance.

```bash
export KAFKA_HEAP_OPTS="-Xmx256M -Xms128M"
cd kafka_2.12-3.3.1
bin/kafka-server-start.sh config/server.properties

```
## Configure Public Access

Edit server.properties so Kafka is reachable via your EC2 Public IP:

```bash
sudo nano config/server.properties
```

Find and update:
```bash
listeners=PLAINTEXT://:9092
advertised.listeners=PLAINTEXT://<YOUR_EC2_PUBLIC_IP>:9092
```

Save and restart Kafka.

# Step 5: Create a Topic

Open a new SSH session:
```bash
cd kafka_2.12-3.3.1
bin/kafka-topics.sh --create \
  --topic Log_processing \
  --bootstrap-server <YOUR_EC2_PUBLIC_IP>:9092 \
  --replication-factor 1 --partitions 1
```

Verify:

```bash
bin/kafka-topics.sh --list --bootstrap-server <YOUR_EC2_PUBLIC_IP>:9092
```

# Step 6: Start a Producer

```bash
cd kafka_2.12-3.3.1
bin/kafka-console-producer.sh \
  --topic Log_processing \
  --bootstrap-server <YOUR_EC2_PUBLIC_IP>:9092
```

Type messages (they’ll be sent to Kafka).

# Step 7: Start a Consumer

Open another SSH session:

```bash
cd kafka_2.12-3.3.1
bin/kafka-console-consumer.sh \
  --topic Log_processing \
  --bootstrap-server <YOUR_EC2_PUBLIC_IP>:9092 \
  --from-beginning
```


You should see the messages typed in the Producer terminal.

✅ Next Steps

* Replace the console producer with log_producer.py (Python script).

* Replace the console consumer with log_consumer_s3.py to store logs in S3 as Parquet.

🛠️ Tech Stack

 * Apache Kafka 3.3.1

 * ZooKeeper

 * Java 11

 * AWS EC2









