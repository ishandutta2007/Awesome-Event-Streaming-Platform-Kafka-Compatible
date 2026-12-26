# Awesome-Event-Streaming-Platform-Kafka-Compatible

# Top Event Streaming Platform (Kafka-Compatible) Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Kafka-Protocol-Compatible Streaming Brokers, Diskless Object-Storage Streaming Engines, Stream Processing & CDC Connectors, Schema Registries, Kubernetes Operators & Kafka Management UIs*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Event Streaming Platforms (Kafka-Compatible)**. These distributed commit logs, diskless S3-backed streaming engines, and ecosystem tools implement the Apache Kafka wire protocol—enabling high-throughput event ingestion, partitioned replayable storage, stateful stream processing, Change Data Capture (CDC), schema governance, and zero-cross-AZ-cost cloud architectures.

**Examples** include Oracle Cloud Infrastructure (OCI) Streaming, Confluent Cloud, Redpanda Cloud, Amazon MSK (Managed Streaming for Apache Kafka), Upstash Kafka, Aiven for Apache Kafka, Microsoft Azure Event Hubs, CloudKarafka (84codes), WarpStream (Confluent), and AutoMQ Cloud (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, core Kafka-compatible streaming brokers (Apache Kafka, Redpanda, AutoMQ, Apache Pulsar with KoP, Bufstream, Ursa), stream processing & CDC pipelines (Apache Flink, Redpanda Connect, Debezium, RisingWave), Schema Registries (Karapace, Apicurio Registry), and Kubernetes/UI operations tools (Strimzi, Kafbat UI, Redpanda Console, kcat) — ideal for data streaming architects, distributed systems engineers, SREs, and platform teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Cloud Infrastructure (OCI) Streaming](https://oracle.com)**  
  Fully managed, Apache Kafka-compatible real-time event streaming service integrated natively with OCI GoldenGate CDC, Functions, and Oracle Autonomous Database.

- **[Confluent Cloud](https://confluent.io)**  
  Cloud-native, fully managed Apache Kafka platform powered by the Kora engine featuring Freight/Enterprise clusters, Schema Registry, Tableflow (Apache Iceberg), and managed Apache Flink.

- **[Redpanda Cloud](https://redpanda.com)**  
  High-performance Kafka-API-compatible streaming platform written in C++ offering tiered object storage, ultra-low tail latency, and zero-JVM operational overhead across cloud and BYOC deployments.

- **[Amazon MSK (Managed Streaming for Apache Kafka)](https://amazon.com)**  
  Fully managed AWS service for building and running Apache Kafka clusters with Provisioned and Serverless modes, MSK Connect, IAM authentication, and tiered S3 storage.

- **[Upstash Kafka](https://upstash.com)**  
  Serverless, per-request priced Kafka-compatible streaming service featuring built-in HTTP/REST producers and consumers, global multi-region replication, and zero cluster provisioning.

- **[Aiven for Apache Kafka](https://aiven.io)**  
  Managed multi-cloud Apache Kafka service across AWS, GCP, Azure, and DigitalOcean bundling Kafka Connect, Karapace Schema Registry, Tiered Storage, and MirrorMaker2.

- **[Microsoft Azure Event Hubs](https://microsoft.com)**  
  Big-data streaming platform and event ingestion service providing a native Apache Kafka endpoint so existing Kafka producers and consumers run without code changes.

- **[CloudKarafka (by 84codes)](https://cloudkarafka.com)**  
  Managed Apache Kafka-as-a-Service offering dedicated clusters, automated upgrades, integrated schema registry, and developer-friendly monitoring tools.

- **[WarpStream (by Confluent)](https://warpstream.com)**  
  Apache Kafka-compatible streaming engine built directly on top of cloud object storage (S3/GCS/Azure Blob) with stateless agents, zero local disks, and zero inter-zone networking fees.

- **[AutoMQ Cloud](https://automq.com)**  
  Cloud-native, diskless Apache Kafka distribution separating stateless compute brokers from S3/object storage for instant partition auto-balancing and 10x cost efficiency.

## Open-Source GitHub Projects

- **[Apache Kafka (`apache/kafka`)](https://github.com)**  
  Flagship open-source distributed event streaming platform powering high-throughput, fault-tolerant publish-subscribe commit logs, Kafka Streams, Kafka Connect, and KRaft consensus without ZooKeeper.

- **[Redpanda (`redpanda-data/redpanda`)](https://github.com)**  
  Ultra-fast, Kafka-API-compatible streaming data engine engineered in C++ using a thread-per-core Seastar architecture with built-in Schema Registry, HTTP Pandaproxy, and tiered S3 storage.

- **[AutoMQ (`AutoMQ/automq`)](https://github.com)**  
  Next-generation open-source (Apache 2.0) cloud-native fork of Apache Kafka engineered for shared object storage (S3/MinIO) with sub-second partition reassignment, zero cross-AZ traffic, and 100% Kafka protocol compatibility.

- **[Apache Pulsar (`apache/pulsar` with Kafka-on-Pulsar `KoP`)](https://github.com)**  
  CNCF graduated distributed messaging and streaming platform separating stateless serving brokers from Apache BookKeeper storage while natively supporting the Kafka wire protocol via KoP.

- **[Ursa (`streamnative/ursa`)](https://github.com)**  
  Modern, lakehouse-native open-source Kafka-compatible streaming engine built by StreamNative storing data directly in open table formats (Apache Iceberg / Delta Lake) on object storage.

- **[Strimzi (`strimzi/strimzi-kafka-operator`)](https://github.com)**  
  Premier CNCF open-source Kubernetes Operator automating the deployment, rolling upgrades, mTLS/SCRAM security, Cruise Control partition rebalancing, and MirrorMaker2 geo-replication of Apache Kafka.

- **[Karapace (`Aiven-Open/karapace`) & Apicurio Registry (`Apicurio/apicurio-registry`)](https://github.com)**  
  Leading open-source Apache Kafka Schema Registries (Avro, Protobuf, JSON Schema) and Kafka REST Proxies enforcing data contracts and schema evolution compatibility.

- **[Debezium (`debezium/debezium`)](https://github.com)**  
  Industry-standard open-source Change Data Capture (CDC) platform streaming real-time row-level changes from PostgreSQL, MySQL, Oracle, SQL Server, and MongoDB directly into Kafka topics.

- **[Redpanda Connect (formerly Benthos `redpanda-data/connect`)](https://github.com)**  
  High-performance, single-binary open-source stream processor written in Go with stateless Bloblang transformations and native Kafka/S3/HTTP/SQL/NATS connectors (lightweight Kafka Connect alternative).

- **[Apache Flink (`apache/flink`)](https://github.com)**  
  Flagship open-source stateful stream processing and Flink SQL engine consuming and producing Kafka streams with exactly-once checkpointing, event-time windowing, and Iceberg lakehouse sinks.

- **[RisingWave (`risingwavelabs/risingwave`)](https://github.com)**  
  Cloud-native, PostgreSQL-compatible open-source streaming database written in Rust enabling engineers to join, aggregate, and maintain real-time materialized views directly over Kafka topics using standard SQL.

- **[Kafbat UI (`kafbat/kafka-ui`)](https://github.com)**  
  Popular, feature-rich open-source web UI for managing Apache Kafka clusters—browsing topics, inspecting Avro/Protobuf/JSON messages, monitoring consumer group lag, and configuring ACLs.

- **[Redpanda Console (`redpanda-data/console`) & AKHQ (`tchiotludo/akhq`)](https://github.com)**  
  Sleek open-source web dashboards for Apache Kafka and Redpanda offering real-time topic inspection, Schema Registry management, Kafka Connect monitoring, and RBAC authentication.

- **[kcat (formerly kafkacat `edenhill/kcat`)](https://github.com)**  
  Essential, ultra-fast open-source command-line producer, consumer, and metadata inspection Swiss Army knife for Apache Kafka built on `librdkafka`.

- **[librdkafka (`confluentinc/librdkafka`) & franz-go (`twmb/franz-go`)](https://github.com)**  
  High-performance open-source C/C++ and pure-Go Apache Kafka client libraries powering ultra-low-latency producers, consumers, and transactions across languages.

- **[Kroxylicious (`kroxylicious/kroxylicious`)](https://github.com)**  
  Extensible open-source Apache Kafka protocol-aware proxy framework enabling transparent envelope encryption, multi-tenant virtual clusters, schema validation, and traffic routing without modifying clients.

- **[Cruise Control (`linkedin/cruise-control`)](https://github.com)**  
  Open-source autonomous cluster-balancing engine developed at LinkedIn continuously monitoring broker CPU, disk, and network utilization to rebalance Kafka partitions and heal failed brokers automatically.

- **[KEDA (`kedacore/keda`)](https://github.com)**  
  CNCF graduated Kubernetes Event-driven Autoscaler dynamically scaling Kafka consumer deployments from `0 -> N` pods based on real-time consumer group lag.

- **[Burrow (`linkedin/Burrow`) & `kafka_exporter` (`danielqsj/kafka_exporter`)](https://github.com)**  
  Battle-tested open-source Kafka consumer-lag checkers exposing sliding-window lag evaluation and Prometheus metrics for Grafana alerting.

- **[Apache SeaTunnel (`apache/seatunnel`)](https://github.com)**
