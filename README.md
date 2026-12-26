<div align="center">

![Awesome Event Streaming Platforms (Kafka-Compatible) Banner](assets/banner.svg)

# 🚀 Awesome Event Streaming Platforms (Kafka-Compatible)

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Event-Streaming-Platform-Kafka-Compatible/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Event-Streaming-Platform-Kafka-Compatible?style=flat-square&color=gold" alt="GitHub_Stars"/></a>
<a href="https://github.com/ishandutta2007/Awesome-Event-Streaming-Platform-Kafka-Compatible/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

**A curated, SEO-friendly directory of Kafka-protocol-compatible event streaming platforms, diskless S3/object-storage streaming engines, stream processing & CDC pipelines, schema registries, and Kubernetes operators.**

*Last updated: December 2026*

</div>

---

## 📖 Overview

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Event Streaming Platforms (Kafka-Compatible)**. These distributed commit logs, diskless object-storage streaming engines, and ecosystem tools implement the Apache Kafka wire protocol—enabling high-throughput event ingestion, partitioned replayable storage, stateful stream processing, Change Data Capture (CDC), schema governance, and zero-cross-AZ-cost cloud architectures.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **Event Streaming & Real-Time Data Platform** market is estimated at **$15B–$25B+ annually** (projected to grow at a 18%–25% CAGR through 2030), driven by real-time AI/ML pipelines, microservices decoupling, and cloud-native CDC. The sector is **moderately fragmented**: while hyperscalers (AWS, Microsoft, Oracle) and Confluent (now part of IBM) capture the majority of enterprise spend, high-growth challengers—particularly diskless S3-native engines (WarpStream, AutoMQ) and C++ low-latency brokers (Redpanda)—are rapidly gaining share by eliminating cross-AZ networking and local disk overhead.

---

## ☁️ SaaS / Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Azure Event Hubs](https://microsoft.com)** | Big-data streaming platform and event ingestion service providing a native Apache Kafka endpoint so existing Kafka producers and consumers run without code changes. | Basic: ~$0.015/TU-hr (~$10.95/mo) + $0.028/M events; Standard (with Kafka): ~$0.03/TU-hr (~$21.90/mo) | No always-free SKU; Azure Free Account provides $200 credit for 30 days. | Microsoft: ~$245B+ annual revenue (~$3T+ market cap) |
| **[Amazon MSK (Managed Streaming for Apache Kafka)](https://amazon.com)** | Fully managed AWS service for building and running Apache Kafka clusters with Provisioned and Serverless modes, MSK Connect, IAM authentication, and tiered S3 storage. | MSK Serverless: ~$0.75/cluster-hr (~$547.50/mo) + $0.0015/partition-hr + $0.10/GB in | No AWS Free Tier for MSK; billed from cluster creation. | Amazon: ~$638B+ annual revenue (~$2T+ market cap) |
| **[Oracle Cloud Infrastructure (OCI) Streaming](https://oracle.com)** | Fully managed, Apache Kafka-compatible real-time event streaming service integrated natively with OCI GoldenGate CDC, Functions, and Oracle Autonomous Database. | Pay-as-you-go per GB transferred (PUT/GET) and GB-hour stored (24h–7d retention) | No Always Free tier; Oracle Cloud Free Trial provides $300 credit for 30 days. | Oracle: ~$53B+ annual revenue (~$400B+ market cap) |
| **[Confluent Cloud](https://confluent.io)** | Cloud-native, fully managed Apache Kafka platform powered by the Kora engine featuring Freight/Enterprise clusters, Schema Registry, Tableflow (Apache Iceberg), and managed Apache Flink. | Basic tier starts at $0 (scales to zero when idle; usage-based eCKU/GB) | $400 free credit valid for 30 days (no credit card required). | Confluent: $1.167B FY2025 revenue ($11B IBM acquisition valuation) |
| **[WarpStream (by Confluent)](https://warpstream.com)** | Apache Kafka-compatible streaming engine built directly on top of cloud object storage (S3/GCS/Azure Blob) with stateless agents, zero local disks, and zero inter-zone networking fees. | BYOC usage-based pricing per GiB uncompressed data written + storage | $400 free credits upon sign-up; credits never expire, no credit card required. | Confluent (Parent): $1.167B FY2025 revenue ($11B valuation; acquired WarpStream for $220M) |
| **[Aiven for Apache Kafka](https://aiven.io)** | Managed multi-cloud Apache Kafka service across AWS, GCP, Azure, and DigitalOcean bundling Kafka Connect, Karapace Schema Registry, Tiered Storage, and MirrorMaker2. | Developer tier starts at $35/month (~$0.04/hr, up to 1 MB/s throughput) | Promotional credits / trial available; legacy free Kafka tier retiring Jan 16, 2027. | Aiven: $3B valuation (~$100M+ ARR) |
| **[Redpanda Cloud](https://redpanda.com)** | High-performance Kafka-API-compatible streaming platform written in C++ offering tiered object storage, ultra-low tail latency, and zero-JVM operational overhead across cloud and BYOC deployments. | Serverless: ~$0.10/cluster-hr + partition-hr + GB in/out + storage | $100 free credits valid for 30 days (no credit card required). | Redpanda Data: $1B valuation (~$26M est. ARR) |
| **[CloudKarafka (by 84codes)](https://cloudkarafka.com)** | Managed Apache Kafka-as-a-Service offering dedicated clusters, automated upgrades, integrated schema registry, and developer-friendly monitoring tools. | Dedicated plans start at $95/month (single-node) | Developer Duck (always-free shared plan): max 5 topics, 10MB data per topic. | 84codes: ~$24M–$30.5M est. ARR (bootstrapped) |
| **[AutoMQ Cloud](https://automq.com)** | Cloud-native, diskless Apache Kafka distribution separating stateless compute brokers from S3/object storage for instant partition auto-balancing and 10x cost efficiency. | ~$0.411/broker-hr + ~$0.008–$0.02/GiB ingress + ~$0.005–$0.01/GiB retention | $1,400 free trial credits valid for 30 days (no credit card required). | AutoMQ: ~$10M–$14M total funding (private) |
| **[Upstash Kafka](https://upstash.com)** | Serverless, per-request priced Kafka-compatible streaming service featuring built-in HTTP/REST producers and consumers, global multi-region replication, and zero cluster provisioning. *(Deprecated/shut down)* | Deprecated (historically per-request/message; ~$0.60/100K messages) | Deprecated (historically always-free tier: 10,000 messages/day). | Upstash: ~$11.9M total funding (>$1M ARR) |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub_Stars (descending):

- **[Apache Kafka (`apache/kafka`)](https://github.com/apache/kafka)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/kafka?style=social&color=white)](https://github.com/apache/kafka/stargazers)  
  Flagship open-source distributed event streaming platform powering high-throughput, fault-tolerant publish-subscribe commit logs, Kafka Streams, Kafka Connect, and KRaft consensus without ZooKeeper.

- **[Apache Flink (`apache/flink`)](https://github.com/apache/flink)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/flink?style=social&color=white)](https://github.com/apache/flink/stargazers)  
  Industry-standard stateful stream processing engine for unbounded and bounded data streams with native Apache Kafka connectors, exactly-once semantics, and Flink SQL.

- **[Apache Pulsar (`apache/pulsar`)](https://github.com/apache/pulsar)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/pulsar?style=social&color=white)](https://github.com/apache/pulsar/stargazers)  
  CNCF graduated distributed messaging and streaming platform separating stateless serving brokers from Apache BookKeeper storage while natively supporting the Kafka wire protocol via Kafka-on-Pulsar (`KoP`).

- **[Debezium (`debezium/debezium`)](https://github.com/debezium/debezium)** [![GitHub_Stars](https://img.shields.io/github/stars/debezium/debezium?style=social&color=white)](https://github.com/debezium/debezium/stargazers)  
  Industry-standard open-source Change Data Capture (CDC) platform streaming real-time row-level changes from PostgreSQL, MySQL, Oracle, SQL Server, and MongoDB directly into Kafka topics.

- **[Redpanda (`redpanda-data/redpanda`)](https://github.com/redpanda-data/redpanda)** [![GitHub_Stars](https://img.shields.io/github/stars/redpanda-data/redpanda?style=social&color=white)](https://github.com/redpanda-data/redpanda/stargazers)  
  Ultra-fast, Kafka-API-compatible streaming data engine engineered in C++ using a thread-per-core Seastar architecture with built-in Schema Registry, HTTP Pandaproxy, and tiered S3 storage.

- **[Sarama (`IBM/sarama`)](https://github.com/IBM/sarama)** [![GitHub_Stars](https://img.shields.io/github/stars/IBM/sarama?style=social&color=white)](https://github.com/IBM/sarama/stargazers)  
  Pure Go client library for Apache Kafka supporting high-throughput producers, consumer groups, SASL/TLS authentication, and full protocol compatibility.

- **[Provectus Kafka UI (`provectus/kafka-ui`)](https://github.com/provectus/kafka-ui)** [![GitHub_Stars](https://img.shields.io/github/stars/provectus/kafka-ui?style=social&color=white)](https://github.com/provectus/kafka-ui/stargazers)  
  Popular open-source web UI for managing Apache Kafka clusters, inspecting topics/partitions, browsing messages, and monitoring consumer group lag.

- **[AutoMQ (`AutoMQ/automq`)](https://github.com/AutoMQ/automq)** [![GitHub_Stars](https://img.shields.io/github/stars/AutoMQ/automq?style=social&color=white)](https://github.com/AutoMQ/automq/stargazers)  
  Next-generation open-source (Apache 2.0) cloud-native fork of Apache Kafka engineered for shared object storage (S3/MinIO) with sub-second partition reassignment, zero cross-AZ traffic, and 100% Kafka protocol compatibility.

- **[RisingWave (`risingwavelabs/risingwave`)](https://github.com/risingwavelabs/risingwave)** [![GitHub_Stars](https://img.shields.io/github/stars/risingwavelabs/risingwave?style=social&color=white)](https://github.com/risingwavelabs/risingwave/stargazers)  
  Cloud-native, Postgres-compatible streaming SQL database that ingests Kafka streams in real time to maintain incrementally updated materialized views.

- **[Redpanda Connect (`redpanda-data/connect`)](https://github.com/redpanda-data/connect)** [![GitHub_Stars](https://img.shields.io/github/stars/redpanda-data/connect?style=social&color=white)](https://github.com/redpanda-data/connect/stargazers)  
  High-performance, declarative stream processor (formerly Benthos) with hundreds of connectors for bridging Kafka, S3, databases, and AI/LLM pipelines.

- **[Strimzi (`strimzi/strimzi-kafka-operator`)](https://github.com/strimzi/strimzi-kafka-operator)** [![GitHub_Stars](https://img.shields.io/github/stars/strimzi/strimzi-kafka-operator?style=social&color=white)](https://github.com/strimzi/strimzi-kafka-operator/stargazers)  
  Premier CNCF open-source Kubernetes Operator automating the deployment, rolling upgrades, mTLS/SCRAM security, Cruise Control partition rebalancing, and MirrorMaker2 geo-replication of Apache Kafka.

- **[kcat (`edenhill/kcat`)](https://github.com/edenhill/kcat)** [![GitHub_Stars](https://img.shields.io/github/stars/edenhill/kcat?style=social&color=white)](https://github.com/edenhill/kcat/stargazers)  
  Generic non-JVM command-line producer and consumer for Apache Kafka (formerly `kafkacat`), indispensable for debugging topics, offsets, and metadata.

- **[Confluent Kafka Go (`confluentinc/confluent-kafka-go`)](https://github.com/confluentinc/confluent-kafka-go)** [![GitHub_Stars](https://img.shields.io/github/stars/confluentinc/confluent-kafka-go?style=social&color=white)](https://github.com/confluentinc/confluent-kafka-go/stargazers)  
  Official Confluent Go client for Apache Kafka wrapping `librdkafka` for high-performance, low-latency event streaming.

- **[Redpanda Console (`redpanda-data/console`)](https://github.com/redpanda-data/console)** [![GitHub_Stars](https://img.shields.io/github/stars/redpanda-data/console?style=social&color=white)](https://github.com/redpanda-data/console/stargazers)  
  Developer-friendly web UI for Kafka and Redpanda offering topic exploration, Protobuf/Avro/JSON deserialization, ACL management, and Kafka Connect inspection.

- **[Kafbat UI (`kafbat/kafka-ui`)](https://github.com/kafbat/kafka-ui)** [![GitHub_Stars](https://img.shields.io/github/stars/kafbat/kafka-ui?style=social&color=white)](https://github.com/kafbat/kafka-ui/stargazers)  
  Actively maintained community fork of Kafka UI providing multi-cluster monitoring, Schema Registry integration, RBAC, and message filtering.

- **[Apicurio Registry (`Apicurio/apicurio-registry`)](https://github.com/Apicurio/apicurio-registry)** [![GitHub_Stars](https://img.shields.io/github/stars/Apicurio/apicurio-registry?style=social&color=white)](https://github.com/Apicurio/apicurio-registry/stargazers)  
  Open-source high-performance Schema Registry and API artifact store supporting Avro, Protobuf, JSON Schema, and Confluent-compatible REST APIs.

- **[Karapace (`Aiven-Open/karapace`)](https://github.com/Aiven-Open/karapace)** [![GitHub_Stars](https://img.shields.io/github/stars/Aiven-Open/karapace?style=social&color=white)](https://github.com/Aiven-Open/karapace/stargazers)  
  Open-source Apache Kafka Schema Registry and Kafka REST Proxy developed by Aiven as a drop-in replacement for Confluent Schema Registry.

---

## 🤝 How to Contribute

Contributions are welcome! Feel free to open a Pull Request to add or update entries:
1. Keep descriptions factual, concise, and link to official sites or GitHub repositories.
2. For SaaS entries, include specific starting prices, free tier/trial limits, and company size.
3. For Open-Source entries, include the GitHub Stars_Badge linking to `/stargazers` and maintain descending star order.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Event-Streaming-Platform-Kafka-Compatible&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Event-Streaming-Platform-Kafka-Compatible&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Event Streaming Platforms (Kafka-Compatible)**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your team and community
- ☕ **[Buy Me a Coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## ⚠️ Disclaimer

Pricing, free tier limits, company valuations, and GitHub Stars_Counts are periodically updated based on publicly available information and may change over time. Always verify current terms on each vendor's official website.
