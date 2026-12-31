---
type: reference
title: "Appendix G: Security Data Stack Vendor Landscape"
created: 2026-01-09
tags: [vendor-landscape, siem, query-engine, iceberg, security-data, cost-comparison]
---

# Appendix G: Vendor Landscape

The vendor-evaluation material in Chapters 1 and 6 needs a map of who sells what across the modern security data stack, and that map is what follows, with each vendor given a category, a short description, deployment options, a cost profile and an evidence rating. It is meant to be read alongside the Appendix A worksheets, which do the actual scoring against your requirements.

**Purpose**: A reference of vendors across the modern security data stack. Each entry carries a category, a short description, deployment options, a cost profile, and an evidence-quality rating.

**How to use**: Reference this appendix when evaluating vendors for your architecture. Use the Decision Worksheets (Appendix A) to score vendors against your requirements. The evidence ratings (A-D) tell you how well each vendor's claims are validated, so for production work I'd start from the Tier A/B entries and treat C/D as needing your own due diligence first.

**Data Source**: This appendix is maintained manually; the content and link sweep last ran July 10, 2026 (full 93-row link sweep: 1 dead URL fixed, 7 moved URLs repointed, 6 rebrand/ownership annotations added), pricing was re-verified July 13, 2026 on rows marked "(verified 2026-07)", and a targeted December 30, 2026 primary-source refresh updated rows marked "(verified 2026-12)" against vendor pricing pages/APIs, SEC EDGAR filings, and GitHub releases (the July 2026 vendor-delta pass applied 16 primary-verified 2026 changes from the Gemini DR-2 intake; see repo CHANGELOG).

**Last Updated**: content and link sweep July 10, 2026; targeted primary-source refresh December 30, 2026
**Pricing basis**: Q3 2026 review 2026-07-13 plus targeted December 30, 2026 checks (per-entry "(verified 2026-07)" and "(verified 2026-12)" mark what was re-verified; unmarked figures remain Q4 2025); due for quarterly review. Cost ranges are quoted in the currency of the cited pricelist: USD unless marked £, because some G-Cloud 14 schedules publish in GBP (Chronicle, CrowdStrike Falcon LogScale) while others are dollar-denominated (Splunk's EMEA distributor schedule), and GBP figures are left as published with no conversion applied. Figures are based on publicly available pricing and practitioner-reported costs as of Q4 2025, except for rows carrying "(verified 2026-07)" or "(verified 2026-12)", which were re-checked against the vendor's public pricing page, API, or legal schedule during that review. Volume baselines are specified per vendor (e.g., "for 5TB/day"). Actual costs vary by contract terms, volume commitments, and negotiation.

**Sourcing note (read this first)**: This is a vendor *landscape*, so most rows describe what each vendor says it does. Treat the capability and performance language in the Description column as vendor-stated (Tier C) unless an entry carries an explicit independent source. Pricing figures fall into two buckets: rows tagged **G-Cloud 14** are anchored to the UK Government Digital Marketplace G-Cloud 14 pricelist (2024, `RM1557.14`, expired 2026-10-28 and superseded by G-Cloud 15, `RM1557.15`; the same historical anchor used in Appendix A.6), and everything else is vendor-published list pricing or practitioner-reported and should be read as Tier C, a starting point for your own due diligence, not an independently verified quote. The per-row Evidence rating (A-D, defined at the foot of this appendix) is the formal version of this same caution, and the line it draws on the cost column is this: a figure anchored to an independently checkable published pricelist or public rate card (a G-Cloud 14 schedule, a hyperscaler price page, a vendor's posted per-unit rates) can rate A because the list rate itself is verifiable even though your negotiated cost will differ, while a practitioner-reported range or an unpublished estimate rates C regardless of how established the vendor is, which matches how Appendix A tiers the same figures. Where the two bases disagree the letter follows the weaker one, because a rate you can look up tells you nothing about whether the product does what its Description column says, so a row whose capability evidence is the vendor's own material still rates D overall even when its prices are posted, and the rows in that position carry the split in the Evidence cell so you can see which half of the rating you are relying on.

---

## Quick Navigation

- [SIEM](#siem) (23 vendors)
- [Detection & Response](#detection--response) (7 vendors)
- [Query Engine](#query-engine) (10 vendors)
- [Streaming Platform](#streaming-platform) (10 vendors)
- [Data Lakehouse](#data-lakehouse) (8 vendors)
- [Data Catalog & Governance](#data-catalog--governance) (8 vendors)
- [ETL/ELT Platform](#etlelt-platform) (10 vendors)
- [Observability Platform](#observability-platform) (7 vendors)
- [Object Storage](#object-storage) (5 vendors)
- [Data Virtualization](#data-virtualization) (4 vendors)
- [Other](#other) (1 vendor)

---

## SIEM

| Vendor | Description | Deployment | Cost Range | Evidence |
|--------|-------------|------------|------------|----------|
| [Anvilogic](https://www.anvilogic.com) | AI-powered multi-data-platform SIEM enabling detection-as-code across Snowflake, Databricks, Splunk, and Sentinel without moving data; decouples detection from log storage | cloud, on-prem, hybrid | $80K-575K/yr by employee tier (2k-100k employees); +$3K/seat/yr (per-employee, not per-volume) | B |
| [Google SecOps (formerly Chronicle)](https://cloud.google.com/security/products/security-operations) | Cloud-native SIEM on Google infrastructure; petabyte-scale threat detection with Mandiant-enriched threat intelligence. Legacy Data Export API shut down June 2026, and new customers are restricted from legacy forwarders (April 2026) per the vendor deprecation schedule. (Old chronicle.security site serves stale pre-rebrand content; link updated 2026-07-09.) | cloud | £2,000/TB/yr volumetric (G-Cloud 14, 12-mo hot retention); or ~$60-95/employee/yr headcount (Enterprise tier) | A |
| [CrowdStrike Falcon LogScale](https://www.crowdstrike.com/platform/next-gen-siem/falcon-logscale) | Index-free streaming log management (formerly Humio); Scala/JVM streaming query engine (bundled JVM) and decoupled storage for real-time threat hunting. CrowdStream (the Cribl-powered CrowdStrike ingest service) EOL announced March 2026. `CrowdStrike/falcon-mcp` moved to maintenance mode (security fixes only; v0.20.2, 2026-11-03) in favor of hosted CrowdStrike MCP. Q4 2026 M&A (SEC 8-K/10-Q): closed Dreadnode (2026-11-20, $77.2M total: $74.6M net cash + $2.6M equity); pending Fiddler Labs ($400.0M base, signed 2026-10-29, target Q4 FY27) and Zscaler (~$43.9B all-stock, 1.135 CRWD/ZS share, signed 2026-11-22, target H2 FY28) (verified 2026-12). | cloud, on-prem, hybrid | Next-Gen SIEM £200/daily-GB/yr ingest + £615 retention; standalone LogScale Cloud £1,370/daily-GB/yr (G-Cloud 14, 2024); AWS PAYG since late 2025 | A |
| [Devo Platform](https://www.devo.com) | Cloud-native security data platform (SIEM, SOAR, UEBA); vendor-stated high-throughput indexing with 400-day hot retention for large enterprises. | cloud, on-prem, hybrid | $90K/yr for 100GB/day to $675K/yr for 1TB/day (400-day retention), practitioner-reported | C |
| [Elastic Security (SIEM)](https://www.elastic.co/security) | Security analytics built on Elastic Stack. Per-endpoint pricing for Elastic Security XDR eliminated March 2026 (vendor press release). Standalone `elastic/mcp-server-elasticsearch` (v0.4.7, 2026-12-10) is deprecated for security fixes only, superseded by the Elastic Agent Builder MCP endpoint in Elastic 9.2.0+ and Serverless (verified 2026-12). | cloud, on-prem | $1M-5M for 5TB/day (practitioner-reported range) | C |
| [Exabeam Fusion SIEM](https://www.exabeam.com) | SIEM + UEBA on the New-Scale platform (2024 Exabeam-LogRhythm merger); behavioral analytics and vendor-stated unlimited storage, with self-hosted LogRhythm retained for on-prem compliance | cloud, on-prem, hybrid | $200K-1.5M for 500GB/day (practitioner-reported range) | C |
| [Grafana Loki](https://grafana.com/oss/loki) | Open-source index-free log aggregation optimized for Prometheus; compresses metadata and scales horizontally, a low-cost SIEM alternative. | cloud, on-prem, hybrid | OSS free (AGPLv3); Grafana Cloud logs $0.40/GB written + $0.05/GB processed + $0.10/GB retained, after a 50GB/mo free allowance (verified 2026-07) | A |
| [Graylog](https://www.graylog.org) | Open-source log management and SIEM; guided ingestion and schema mapping for mid-market compliance, low TCO, rapid deployment. Graylog 7.1 (May 2026) added anomaly detectors, impossible-travel detection, and case-based triage. | cloud, on-prem, hybrid | OSS free (SSPL); Enterprise from $15K/yr and Graylog Security from $18K/yr, by daily volume or annual consumption (verified 2026-07) | A |
| [Gurucul Next-Gen SIEM](https://gurucul.com) | Analytics-driven SIEM combining UEBA, identity profiling, and automated response across clouds; Open XDR architecture. | cloud, on-prem, hybrid | contact-sales (no public list; via Optiv/SHI GSA, custom private offers) | B |
| [IBM QRadar SIEM](https://www.ibm.com/qradar) | Enterprise SIEM with a long install base in regulated industries; IBM sold the QRadar SaaS assets to Palo Alto Networks (2024) and cloud QRadar reached end-of-life 14 Apr 2026 (on-prem continues; Cortex XSIAM is the migration path; the remaining PANW-run SaaS suite of EDR/XDR/X-Force TI/Advisor reached EOL 31 Aug 2026) | on-prem | $1M-5M for 5TB/day (practitioner-reported range) | C |
| [Microsoft Sentinel](https://www.microsoft.com/en-us/security/business/siem-and-xdr/microsoft-sentinel) | Cloud-native SIEM (formerly Azure Sentinel); SOAR-style automated response and Microsoft 365/Azure integration. Azure portal support ends 2027-03-31 (Defender portal only after; Microsoft Learn billing doc, verified 2026-12). | cloud | East US (Azure Retail Prices API, verified 2026-12): Analytics PAYG $4.30/GB, 50 GB/day promo $161.25/day (signup ends 2026-12-31, locked to 2027-03-31), 100 GB/day $296/day ($2.96/GB), 500 GB/day $1,265/day ($2.53/GB), 1,000 GB/day $2,480/day ($2.48/GB), 50,000 GB/day $102,600/day ($2.052/GB); retention >90d $0.10/GB-mo. Data Lake tier: $0.05/GB ingest + $0.10/GB processing + $0.026/GB-mo storage (6:1 uniform compression) + $0.005/GB query; notebooks $0.15/hr, graphs $3.00/hr | A |
| [Palo Alto Networks Cortex XSIAM](https://www.paloaltonetworks.com/cortex/cortex-xsiam) | AI-driven platform unifying SIEM, SOAR, and endpoint security natively; the QRadar SaaS migration path. Pending Q4 2026 acquisitions (all target PANW FQ3 2027 close): Applied Compute ($4.5B all-stock, signed 2026-11-18, SEC 8-K), Clutch Security (2026-12-17, Prisma AIRS, terms undisclosed), and Terra Security (2026-12-23, Cortex, terms undisclosed) (verified 2026-12). | cloud | $70/endpoint/yr or $100/employee/yr (3 endpoints/user); non-endpoint ingest $360/daily-GB/yr hot (G-Cloud 14, 2024) | A |
| [Panther](https://panther.com) | Cloud-native, serverless SIEM pairing Snowflake storage with Python detection-as-code; vendor-stated petabyte-scale security telemetry. Databricks completed its acquisition of Panther in August 2026 (announced June 2026), integrating it into Databricks Lakewatch (verified 2026-12). | cloud | $8.1K-80K/yr base platform (Q4 2025 practitioner-reported; vendor site quote-only as of 2026-07), plus separate cloud warehouse compute | B |
| [Query.ai](https://www.query.ai) | Federated search platform translating queries across 150+ distributed, un-ingested security sources without replicating data. | cloud | contact-sales (flat fee per integrated connector, unlimited search; community-reported) | C |
| [Rapid7 Incident Command](https://www.rapid7.com/products/siem) | AI-native SaaS SIEM (launched July 29, 2025, extending InsightIDR onto the Rapid7 Command Platform) combining cloud log management, UEBA, and native deception technology; asset-based pricing, rapid deployment. | cloud | from $2,156/mo, 500-asset minimum, billed annually | A |
| [Securonix Unified Defense SIEM](https://www.securonix.com) | AI-driven SIEM on decoupled storage with native UEBA and SOAR; unified threat detection and response. | cloud, on-prem, hybrid | $67K-100K/yr per 1,000 monitored identities (Basic→UDS Advanced); MSSP $150K (AWS Marketplace; identity-based, not volume) | A |
| [SentinelOne Singularity AI SIEM](https://www.sentinelone.com/platform/ai-siem/) | Cloud-native SIEM on the Singularity Data Lake; vendor-stated OCSF normalization, AI threat hunting, automated response. Purple AI one-click Auto Investigation GA March 2026; Prompt AI Agent Security announced same day (not stated GA). | cloud | $179.99-229.99/device/yr vendor-published list (Complete/Commercial; Core $69.99, Enterprise contact-sales) (verified 2026-07); cloud security separate | A |
| [Splunk Enterprise Security](https://www.splunk.com) | Schema-on-read SIEM (Cisco subsidiary since the 2024 $28B acquisition) with one of the market's largest detection-content libraries; ingest-volume licensing drives the high cost at scale. Cisco completed its acquisition of WideField Security (2026-07-31, announced 2026-06-18) and acquired Crimson Ray Inc. (2026-12-10, AI security tooling for Splunk; terms undisclosed) per Cisco's acquisitions list (verified 2026-12). | cloud, on-prem | G-Cloud 14 (expired 2026-10-28; superseded by `RM1557.15`) = $1,196/GB/day/yr (5,000-9,999 GB/day band, Standard Support); at 5TB/day this implies ~$6M list (~$3-6M discounted, practitioner-reported) for platform+ES | A |
| [Stellar Cyber Open XDR](https://stellarcyber.ai) | Open XDR platform unifying NG-SIEM, NDR, UEBA, SOAR, and TIP; orchestrates alerts across multi-vendor environments with ML. | cloud, on-prem, hybrid | contact-sales (unified "one-price" platform license; via Carahsoft/Oracle Gov Cloud) | B |
| [Sumo Logic Cloud SIEM](https://www.sumologic.com/solutions/cloud-siem) | Cloud-native SIEM with ML-assisted detection and MITRE ATT&CK mapping. | cloud | $200K-1M for 5TB/day (practitioner-reported range) | C |
| [Sysdig Platform](https://sysdig.com/products/platform) | Kubernetes-native CNAPP (the Secure product line, now marketed as Sysdig Platform) on the Falco engine; eBPF runtime container threat detection and cloud security posture. | cloud, on-prem, hybrid | $72/unit/mo CNAPP Enterprise (20-unit min), plus event overages (Q4 2025 list; vendor site quote-only as of 2026-07) | D |
| [Torq AI SOC Platform](https://torq.io) | AI-native security hyperautomation (formerly HyperSOC); agentic multi-agent system (HyperAgents/Socrates) that triages, investigates, and remediates SOC alerts across 300+ integrations; acquired Jit (May 2026), folding its AI Context Graphs into the platform | cloud, hybrid | $60K-378K/yr (Vendr median ~$179K), contact-sales | B |
| [Wazuh](https://wazuh.com) | Free open-source XDR and SIEM built on OpenSearch (Wazuh indexer and dashboard forks; external Elastic Stack forwarding is optional); file-integrity monitoring, vulnerability detection, MITRE ATT&CK, active response. | cloud, on-prem, hybrid | OSS free (GPLv2); Wazuh Cloud from $571/mo for 100 agents (verified 2026-07); support $16,234/yr (Q4 2025, not published on the current site) | A |

## Detection & Response

| Vendor | Description | Deployment | Cost Range | Evidence |
|--------|-------------|------------|------------|----------|
| [FunnyWolf agentic-soc-platform](https://github.com/FunnyWolf/agentic-soc-platform) | Open-source on-prem agentic SOC platform; alert aggregation over a unified ELK/Splunk search abstraction, MCP-integrated. Noise-reduction claims vendor-stated and unmeasured. | on-prem | OSS free (MIT); self-hosted infra/maintenance only | C |
| [LimaCharlie](https://limacharlie.io) | SecOps Cloud Platform, an API-first, infrastructure-as-code set of security building blocks (EDR, telemetry, detection/response, multi-tenant) with agentic AI operators, MSSP-focused | cloud, hybrid | $3/endpoint/mo + $0.20/GB ingested/stored, pay-as-you-go (verified 2026-07) | B |
| [Tracecat](https://github.com/TracecatHQ/tracecat) | Open-source security-automation/SOAR platform for teams and AI agents; case management, Git-synced Python actions, nsjail-sandboxed execution orchestrated on Temporal. | cloud, on-prem, hybrid | OSS free (AGPL-3.0; enterprise add-ons) | B |
| [Velociraptor](https://docs.velociraptor.app/) | Open-source endpoint visibility and DFIR platform; VQL-driven threat hunting, triage, and raw endpoint-state collection at scale. | on-prem, hybrid, cloud | OSS free (AGPLv3); self-hosted infra/maintenance only | A |
| [Vigil (DeepTempo)](https://github.com/Vigil-SOC/vigil) | Open-source AI-SOC platform; MCP-based agent orchestration with confidence-gated auto-approval, marketed as own-not-rent. Self-hostable; capability claims vendor-stated and unmeasured. | cloud, on-prem, hybrid | OSS free (Apache 2.0); self-hosted infra/maintenance only | C |
| [Wazuh (agentic AI)](https://wazuh.com) | Open-source XDR/SIEM with an agentic-AI integration; a local model (e.g. Qwen3 via Ollama) reads telemetry read-only and drafts/tests decoders. Air-gappable. | cloud, on-prem, hybrid | OSS free (GPLv2); self-hosted infra/maintenance only | B |
| [Zeek](https://zeek.org/) | Open-source network security monitoring and IDS framework; turns packet streams into 50+ structured transaction log types. | on-prem, cloud, hybrid | OSS free (BSD 3-Clause); Corelight commercial support contact-sales | A |

## Query Engine

| Vendor | Description | Deployment | Cost Range | Evidence |
|--------|-------------|------------|------------|----------|
| [Amazon Athena](https://aws.amazon.com/athena) | Serverless interactive SQL query engine over S3 data lakes; pay-per-TB-scanned, optimized for partitioned columnar formats. | cloud | $5.00/TB scanned (on-demand), 10MB/query min; Capacity $0.30/DPU-hour (verified 2026-07) | A |
| [Apache Drill](https://drill.apache.org) | Open-source schema-free distributed SQL query engine; explores large structured and unstructured datasets in place across stores. | cloud, on-prem, hybrid | OSS free (Apache 2.0); self-managed hosting/support only | A |
| [Apache Impala](https://impala.apache.org) | Open-source MPP SQL query engine for low-latency ad-hoc analysis on HDFS or object storage. | cloud, on-prem, hybrid | OSS free (Apache 2.0); self-managed hosting/support only | A |
| [Apache Pinot](https://pinot.apache.org) | Open-source real-time distributed OLAP datastore; sub-second, high-concurrency analytics on high-throughput security log streams. | cloud, on-prem, hybrid | OSS free (Apache 2.0); self-managed hosting/support only | A |
| [ClickHouse](https://clickhouse.com) | Open-source columnar OLAP database for high-performance real-time analytics on compressed security logs. Vendor-reported $250M ARR and 4,000 customers (May 2026); ClickHouse Agents and CostBench launched Q2 2026. | cloud, on-prem, hybrid | OSS free (Apache 2.0); Cloud Basic from $66.52/mo, Scale from $499.38/mo | A |
| [Google BigQuery](https://cloud.google.com/bigquery) | Serverless enterprise data warehouse with built-in ML capabilities. | cloud | $100K-500K for 5TB/day (modeled from GCP published on-demand/capacity rates; varies by query pattern) | A |
| [Hydrolix](https://hydrolix.io) | Cloud-native columnar log database with decoupled architecture; vendor-stated high-density storage and real-time S3 query performance. | cloud, on-prem, hybrid | from $0.20/GB effective (ingest+storage+query), vendor-published calculator: $12,654/mo total at 2TB/day ingest, 12-month retention, 15× compression, on EKS (verified 2026-07) | C |
| [PrestoDB](https://prestodb.io) | Open-source distributed SQL query engine (Meta origin); fast federated analytic queries over heterogeneous, un-ingested data. | cloud, on-prem, hybrid | OSS free (Apache 2.0); self-managed hosting/support only | A |
| [StarRocks](https://www.starrocks.io) | Open-source MPP vectorized database for sub-second real-time analytics and high-volume structured log analysis. | cloud, on-prem, hybrid | OSS free (Apache 2.0); self-managed hosting/support only | A |
| [Trino](https://trino.io) | Open-source distributed SQL query engine for fast ad-hoc federated analytics across heterogeneous, decoupled data lakes. | cloud, on-prem, hybrid | OSS free (Apache 2.0); self-managed hosting/support only | A |

## Streaming Platform

| Vendor | Description | Deployment | Cost Range | Evidence |
|--------|-------------|------------|------------|----------|
| [Amazon Kinesis Data Streams](https://aws.amazon.com/kinesis) | Serverless AWS streaming service for real-time ingestion and buffering of high-velocity security event logs. | cloud | On-Demand $0.08/GB written, $0.04/GB read, $0.04/stream-hour (verified 2026-07) | A |
| [Apache Flink](https://flink.apache.org) | Open-source stateful stream processing with exactly-once semantics; low-latency computation over bounded and unbounded log streams. | cloud, on-prem, hybrid | OSS free (Apache 2.0); self-managed infra/routing only | A |
| [Apache Kafka](https://kafka.apache.org) | Open-source distributed event streaming platform; the industry standard for high-throughput log ingestion pipelines. | cloud, on-prem, hybrid | OSS free (Apache 2.0); self-managed infra/routing only | A |
| [Apache Pulsar](https://pulsar.apache.org) | Open-source distributed messaging and streaming with decoupled storage, multi-tenancy, geo-replication, and tiered storage. | cloud, on-prem, hybrid | OSS free (Apache 2.0); self-managed infra/routing only | A |
| [Apache Storm](https://storm.apache.org) | Open-source distributed real-time computation system; fault-tolerant, guaranteed processing of unbounded security data streams. | cloud, on-prem, hybrid | OSS free (Apache 2.0); self-managed infra/routing only | A |
| [Azure Event Hubs](https://azure.microsoft.com/services/event-hubs) | Managed event streaming service with Kafka-compatible APIs; autoscaling, billed by throughput or capacity units. | cloud | Standard $0.03/TU/hr + $0.028/M ingress events; Dedicated from $4K/mo | A |
| [Confluent Platform](https://www.confluent.io) | Enterprise Kafka distribution with managed cloud; serverless autoscaling, managed connectors, Schema Registry, stream governance. IBM completed its ~$11B acquisition of Confluent 17 Mar 2026. | cloud, on-prem, hybrid | Basic $0.14/eCKU-hour (first eCKU free) + $0.05/GB transfer; Standard $0.75/eCKU-hour, ~$385/mo starting; storage $0.08/GB-mo; Dedicated contact-sales (verified 2026-07) | A |
| [Google Cloud Pub/Sub](https://cloud.google.com/pubsub) | Serverless GCP messaging service; global scale, at-least-once delivery, message replication, native Dataflow integration. | cloud | $40/TB ($0.04/GB) ingestion after 10GB/mo free | A |
| [RabbitMQ](https://www.rabbitmq.com) | Open-source multi-protocol message broker; AMQP, flexible routing, clustering, easy deployment across hybrid networks. | cloud, on-prem, hybrid | OSS free (MPL); self-managed infra/routing only | A |
| [Redpanda](https://redpanda.com) | Kafka-compatible streaming platform; C++ rewrite with no JVM or Zookeeper for high throughput and low overhead. | cloud, on-prem, hybrid | Serverless $0.045/GB written, $0.04/GB read, $0.09/GB-mo retention | B |

## Data Lakehouse

| Vendor | Description | Deployment | Cost Range | Evidence |
|--------|-------------|------------|------------|----------|
| [Apache Druid](https://druid.apache.org) | Open-source distributed column-oriented real-time analytics database; rapid ingestion and sub-second slice-and-dice queries. | cloud, on-prem | OSS free (Apache 2.0); self-managed infra/compute only | A |
| [Apache Hudi](https://hudi.apache.org) | Open-source transactional data lake table format (Uber origin); incremental processing and record-level updates. | cloud, on-prem, hybrid | OSS free (Apache 2.0); self-managed infra/compute only | A |
| [Apache Iceberg](https://iceberg.apache.org) | Open-source high-performance table format for analytical datasets; ACID transactions and metadata-driven schema evolution. | cloud, on-prem, hybrid | OSS free (Apache 2.0); self-managed infra/compute only | A |
| [Apache Paimon](https://paimon.apache.org) | Apache streaming lakehouse table format with LSM-tree storage; high-throughput ingestion and real-time analytics. | cloud, on-prem, hybrid | OSS free (Apache 2.0); self-managed infra/compute only | A |
| [Databricks Lakebase](https://www.databricks.com/product/lakebase) | Transactional serverless Postgres inside the Databricks lakehouse; serves ML features and real-time application state. Foundation of the LTAP architecture announced June 2026 (one governed copy for OLTP+OLAP, no ETL; LTAP itself coming-soon, not GA). | cloud | $0.092/Capacity-Unit-hour (50% promo to 2027-01-31); storage $0.345/GB-mo | D on capability, A on the published rate |
| [Databricks Lakehouse Platform](https://www.databricks.com) | Unified analytics platform on Apache Spark with Delta Lake and Unity Catalog; open formats, governed serverless compute. Lakehouse//RT carries a 30% promotional discount through 2027-01-31 (verified 2026-12). | cloud | Azure Databricks East US (Azure Retail Prices API, verified 2026-12): Standard Jobs $0.15, Standard All-purpose $0.40, Premium Jobs $0.30, Premium Automated Serverless $0.45, Premium All-purpose $0.55, Premium Serverless SQL $0.70 per DBU-hour (static AWS pricing HTML omits raw rate tables) | A |
| [Delta Lake](https://delta.io) | Open-source storage framework adding ACID transactions and metadata management over existing object storage (Databricks origin). | cloud, on-prem, hybrid | OSS free (Apache 2.0); self-managed infra/compute only | A |
| [Snowflake Data Cloud](https://www.snowflake.com) | Cloud-native data warehouse with lakehouse capabilities; decoupled compute and storage, multi-cloud, credit-based billing. Self-serve edition switching (ALTER ACCOUNT SET EDITION) GA May 2026; redesigned Snowsight cost management July 2026. | cloud | Service Consumption Table PDF (eff. 2026-12-29, AWS US East N. Virginia, verified 2026-12): On-Demand $2.00 Standard, $3.00 Enterprise, $4.00 Business Critical, $6.00 VPS (+ annual fee) per Platform Credit; AI Credits $2.00 Global / $2.20 Regional; Gen 2 warehouses burn 1.35× credits/hr on AWS/GCP (1.25× Azure) vs Gen 1 (XS=1 to 6XL=512); Standard storage $23.00/TB-mo ($13.80 at Tier 7) | A |

**AWS Security Lake reference rates (US East N. Virginia, verified 2026-12).** Separate from the commercial lakehouse rows above, AWS's public pricing feed (`meteredUnitMaps/securitylake/USD/current/securitylake.json` and `aws.amazon.com/security-lake/pricing/`) lists CloudTrail delivery at $0.75/GB, other AWS-native log delivery at $0.25/GB (first 10 TB/mo), $0.15/GB (next 20 TB/mo), $0.075/GB (next 20 TB/mo), and $0.05/GB (over 50 TB/mo), and OCSF Apache Parquet normalization at $0.035/GB. Custom and third-party OCSF sources incur no Security Lake charge; underlying Amazon S3 storage and Amazon Athena scan charges bill separately.

## Data Catalog & Governance

| Vendor | Description | Deployment | Cost Range | Evidence |
|--------|-------------|------------|------------|----------|
| [AWS Glue Data Catalog](https://aws.amazon.com/glue) | Serverless AWS metadata catalog; schema discovery, partition management, lineage; first million objects free, Lake Formation. | cloud | first 1M objects free; then $1.00 per 100K objects/mo (verified 2026-07) | D on capability, A on the published rate |
| [Alation Intelligence Operating System (AIOS)](https://www.alation.com) | Enterprise data catalog (formerly Alation Data Intelligence Platform; rebranded AIOS) with 120+ connectors; automated curation, business glossaries, and behavioral usage analytics. | cloud, on-prem, hybrid | from ~$60K/yr; practitioner-reported deployments from $198K/yr for 25 Creator users | C |
| [Apache Atlas](https://atlas.apache.org) | Open-source metadata management for Hadoop and beyond; data lineage, classification, and business glossary. | cloud, on-prem, hybrid | OSS free (Apache 2.0); self-hosted infra/maintenance only | A |
| [Atlan](https://atlan.com) | Active-metadata platform for data and AI governance; automated cataloging and end-to-end lineage, named a Leader in Gartner's 2025 catalog Magic Quadrant. | cloud, hybrid | contact-sales; estimated $40K-120K+/yr by user seats (no public list; estimate, Tier C) | C |
| [Collibra Platform](https://www.collibra.com) | Data catalog plus governance, quality, and AI-governance modules (formerly Collibra Data Intelligence; homepage now fronts "The Enterprise AI Control Plane"); placed in the Leaders quadrant of Gartner's 2025 governance Magic Quadrant. | cloud, on-prem, hybrid | $170K-510K for 10K tables (vendor-quoted, no public list; D-tier) | D |
| [DataHub](https://datahub.com) | Open-source, API-first metadata platform (LinkedIn origin); search, discovery, observability, and column-level lineage. datahubproject.io now 301s to datahub.com, which fronts the commercial DataHub Cloud (Acryl Data); the OSS project lives on GitHub. | cloud, on-prem, hybrid | OSS free (Apache 2.0); self-managed infra/maintenance only | B |
| [Microsoft Purview Data Governance](https://www.microsoft.com/en-us/security/business/risk-management/microsoft-purview-data-governance/) | Unified data governance; Jan 2025 pay-as-you-go model charges per governed asset with free background Data Map scanning | cloud | $0.50/governed asset/month (Jan 2025 PAYG); ~$6K/yr per 1,000 assets | A |
| [Select Star](https://www.selectstar.com) | Modern data governance platform; automated column-level lineage and business glossary indexing. Snowflake announced a definitive agreement to acquire the Select Star team and platform technology (November 24, 2025; verified 2026-12). | cloud | Growth $9,720/yr (20 users, 1K tables); Enterprise $73,765/yr (100 users, 5K tables), Q4 2025 list; vendor site quote-only as of 2026-07 | B |

**Open-source Iceberg REST catalog releases (GitHub API, verified 2026-12-30).** These catalogs sit alongside the commercial and governance rows above when teams run Apache Iceberg tables independently of a vendor warehouse:

| Catalog | Latest Release | Published (UTC) | Source |
|---------|----------------|-----------------|--------|
| Apache Polaris | `apache-polaris-1.10.0` | 2026-12-25 | [GitHub release](https://github.com/apache/polaris/releases/tag/apache-polaris-1.10.0) |
| Unity Catalog OSS | `v0.8.0` | 2026-12-10 | [GitHub release](https://github.com/unitycatalog/unitycatalog/releases/tag/v0.8.0) |
| Lakekeeper | `v0.15.3` | 2026-12-11 | [GitHub release](https://github.com/lakekeeper/lakekeeper/releases/tag/v0.15.3) |
| Apache Gravitino | `v2.0.0` | 2026-12-07 | [GitHub release](https://github.com/apache/gravitino/releases/tag/v2.0.0) |
| Project Nessie | `nessie-0.110.2` | 2026-12-18 | [GitHub release](https://github.com/projectnessie/nessie/releases/tag/nessie-0.110.2) |

## ETL/ELT Platform

| Vendor | Description | Deployment | Cost Range | Evidence |
|--------|-------------|------------|------------|----------|
| [Airbyte](https://airbyte.com) | Open-source ELT platform with 600+ connectors; capacity-based Data Workers pricing (introduced Feb 2025) or credit-based, with a free self-hosted tier. | cloud, on-prem, hybrid | OSS Core free; Cloud Standard from $10/mo (volume-based); Cloud Plus from $500/mo; Agents/Team $299/mo (10K agent operations); Pro capacity-based, contact-sales (verified 2026-07) | A |
| [Apache NiFi](https://nifi.apache.org) | Open-source real-time dataflow automation with drag-and-drop UI; low-code routing and integration with provenance tracking. | cloud, on-prem, hybrid | OSS free (Apache 2.0); self-managed hosting/support only | A |
| [Cribl Stream](https://cribl.io/stream) | Telemetry pipeline routing, filtering, and transforming security and observability data in-flight before downstream ingestion. Cribl Search moved to a dual-engine architecture (Federated + new Lakehouse Engine, Cloud Credits) March 2026. | cloud, on-prem, hybrid, edge | Free up to 1 TB/day (no license); Cloud billed in credits (no USD/GB rate printed on `cribl.io/pricing/plan/`; US East N. Virginia table shows 0.18/hr, 0.06/GB credits). Self-managed annual license list: Standard $4,800 (≤100 GB/day), $20,000 (≤500 GB/day), $34,000 (≤1 TB/day), $56,000 (≤2 TB/day), $120,000 (≤5 TB/day); Enterprise $50,000 (≤500 GB/day), $84,000 (≤1 TB/day) (verified 2026-12) | B |
| [DataBee](https://www.databee.ai) | Security data fabric (from Comcast) normalizing and enriching raw log telemetry into Apache Iceberg tables; OCSF output. | cloud | contact-sales (custom private offers via AWS Marketplace / Carahsoft) | C |
| [Databahn.ai](https://www.databahn.ai) | AI-powered security-native data pipeline; vendor-stated collection from 500+ sources with volume compression and automated routing. | cloud, hybrid | $0.01/GB ingested+committed (12-mo contract); overage $0.08/GB (vendor-published, Tier C) | C |
| [Estuary](https://estuary.dev) | Real-time data pipeline with CDC and streaming; sub-second schema evolution, automated replication, millisecond routing. | cloud | free to 10GB/mo (2 concurrent connectors); Cloud $0.50/GB moved + $100/connector for the first 6, $50/mo each beyond (Task Hours retired) (verified 2026-07) | D on capability, A on the published rate |
| [Fivetran](https://www.fivetran.com) | Automated ELT with 700+ connectors; Monthly Active Row billing moved per-connector in 2024 (a change widely reported to raise multi-connector cost); Fivetran and dbt Labs merged (2026); 2026 pricing adds a $5/mo per-connection minimum and bills deletes, history-mode repeats, and Activations separately (from Feb 2026) | cloud | $25K-200K for 100GB-1TB/day (per-connector MAR, practitioner-reported) | C |
| [Matillion Data Productivity Cloud](https://www.matillion.com) | Cloud-native ELT for Snowflake, Redshift, and BigQuery; visual orchestration with push-down execution and Maia AI agents (homepage now fronts Maia, with Data Productivity Cloud demoted to an existing-customers link). | cloud | $2.00-2.70/credit by edition (Matillion's own G-Cloud 14 listing, 2024, quoted in USD); 500-1,000-credit/month edition minimums ≈ $12K-32.4K/yr | A |
| [Qlik Talend Cloud](https://www.talend.com) | Enterprise data integration suite with 1000+ connectors; batch ETL, real-time replication, quality, and governance. | cloud, on-prem, hybrid | contact-sales; estimated ~$12K-50K+/yr enterprise (no public list; estimate, Tier C) | C |
| [Tenzir](https://tenzir.com) | Open-source security data pipeline with MCP-enabled AI parser generation; vendor-stated automatic source-to-OCSF mapping, normalization, and SIEM-routing cost reduction (Tier D, not independently validated). Standalone `tenzir/mcp` repo was archived 2026-12-10 and superseded by the hosted server at `https://platform.tenzir.com/mcp` (`tenzir.com/docs/reference/mcp/`, verified 2026-12). | cloud, on-prem, hybrid | Community free up to 100 GB/day self-hosted ingress (beyond that, credit-based usage; verified 2026-12); Enterprise/Sovereign contact-sales | D |

**Measured pipeline-engine throughput (Tier B, first-party).** The capability language above is vendor-stated, so for the OSS pipeline engines I ran my own throughput bench rather than take the marketing numbers at face value. The workload is a light filter-and-route over 1,000,000 Zeek conn.log NDJSON events (0.397 GB), parse the JSON, drop three `conn_state` values, on a single 14-vCPU WSL2 host with warm cache and medians over three trials (sdw-lab-benchmarks `sdpp-ingest-throughput`, run 2026-06-08). The numbers are host-specific absolutes, not universal constants, but the shape is what transfers across hosts. The fair comparison is the JSON-parsing class, where every engine does the same work of lifting the NDJSON and filtering on a parsed field:

| Engine (version) | Shape | Discard sink (events/s, no write) | File-write sink (events/s) |
|---|---|---|---|
| Vector 0.40.0 | stdin | ~120,337 | ~26,137 |
| rsyslog 8.2312.0 (`mmjsonparse`) | daemon | ~110,627 | ~93,740 |
| OpenTelemetry Collector Contrib 0.153.0 | daemon | ~103,824 | ~30,496 |
| Tenzir 6.0.0 | stdin | ~88,339 | ~89,606 |
| Grafana Alloy 1.16.3 | daemon | ~63,919 | ~22,096 |

Read the shape column before comparing rows, because the two shapes carry different timing models. Vector and Tenzir drain the corpus off a pipe and exit at EOF, so they are timed to process exit, while rsyslog, the OpenTelemetry Collector, and Alloy tail the file as daemons that never exit at EOF and are polled to completion instead, which means you should compare within a shape first and across shapes with care.

The ordering reshuffles once you add the real cost of re-serializing and writing to a file (Tenzir held roughly flat while Vector, OTel Collector, and Alloy each lost most of their headroom), so the engine that wins the read-and-filter race is not the one that wins the full read-filter-write route. Two honesty caveats sit on these numbers. The Tenzir 6.0.0 static build segfaulted intermittently on shutdown (roughly one trial in six, on both sink types), so its row is a reliability finding about that build as much as a throughput number, and the medians are over the trials that completed. Upstream Tenzir Node v7.0.0 shipped December 8, 2026, after this June 2026 run, so both the throughput figure and the 6.0.0 shutdown segfault remain version-bound to Tenzir 6.0.0 pending a rerun. And rsyslog has a faster raw-line-match mode (about 206,970 events/s discard, 149,182 to file) that beats everything here, but it substring-matches the raw line instead of parsing the JSON and filtering a field, so it is solving a lighter, different problem and is not in the comparison class. What this is not is a measurement of mapping fidelity, how faithfully any engine normalizes Zeek to OCSF, which is a separate question this bench does not touch.

## Observability Platform

| Vendor | Description | Deployment | Cost Range | Evidence |
|--------|-------------|------------|------------|----------|
| [Axiom](https://axiom.co) | Serverless event platform storing high-volume logs, metrics, and traces cheaply via index-free APL query pipelines. | cloud | Personal free to 500GB/mo; Axiom Cloud from $25/mo (1,000GB ingest included); beyond that, credit-based data-loading rates of 0.06-0.12 credits/GB with volume discounts (verified 2026-07) | D on capability, A on the published rate |
| [Datadog](https://www.datadoghq.com) | Cloud-scale monitoring, security, and analytics platform; 600+ integrations correlating metrics, traces, and logs with anomaly detection. | cloud | Infra Pro $15/host/mo annual ($18 on-demand); log ingest $0.10/GB + indexing $1.70/M events annual ($2.55 on-demand) (verified 2026-07) | A |
| [Dynatrace](https://www.dynatrace.com) | AI-powered full-stack observability; Davis causal-graph reasoning and automatic indexing for root-cause analysis. | cloud, on-prem, hybrid | Infrastructure Monitoring $0.04/host-hour; Full-Stack $0.01/memory-GiB-hour (≈$58/mo for an 8 GiB host) (verified 2026-07) | A |
| [Grafana Cloud](https://grafana.com/products/cloud/) | Managed full-stack observability with Loki (logs), Tempo (traces), and Mimir (metrics) across cloud environments. | cloud, on-prem, hybrid | free to 3 users, 10K active series, 50GB logs (14-day retention); Pro from $19/mo platform fee + usage-based (verified 2026-07) | A |
| [Honeycomb](https://www.honeycomb.io) | High-cardinality observability for distributed systems; BubbleUp anomaly detection and interactive trace debugging. | cloud | Free ≤20M events/mo (unlimited seats); Pro from $150/mo (up to 750M events/mo, unlimited seats) + telemetry pipeline from $0.10/GB; Enterprise custom, base allowance 10B events/yr (verified 2026-07) | A |
| [New Relic](https://newrelic.com) | Unified observability platform with AI-powered insights; full-stack APM and log correlation, 100GB/month free tier. | cloud | free to 100GB/mo; overage $0.30/GB ingest; Core users $49/mo | A |
| [Splunk Observability Cloud](https://www.splunk.com/en_us/products/observability.html) | Full-stack observability with APM, infrastructure monitoring, and RUM; real-time metrics, tracing, AI-driven incident correlation. | cloud | $25/$95/$125 per host/mo (Infra / App+Infra / End-to-End suites; 100-200 host min); G-Cloud 14 | A |

## Object Storage

| Vendor | Description | Deployment | Cost Range | Evidence |
|--------|-------------|------------|------------|----------|
| [Amazon S3](https://aws.amazon.com/s3) | Cloud object storage with 11-nines durability; the default data-lake foundation, lifecycle policies, versioning, cold tiers. | cloud | $0.023/GB/mo Standard (US East); retrieval + API requests separate | A |
| [Azure Blob Storage](https://azure.microsoft.com/services/storage/blobs) | Object storage with 11-nines durability; Hot, Cool, and Archive tiers and SFTP for Microsoft-centric workloads. | cloud | Hot $0.021, Cool $0.015, Archive $0.00099 per GB/mo (US East list) | A |
| [Ceph Object Storage (RGW)](https://ceph.io) | Open-source distributed storage with S3-compatible API; customizable redundancy on commodity hardware nodes. | cloud, on-prem, hybrid | OSS free (LGPL 2.1); self-hosted infra/hardware only | A |
| [Google Cloud Storage](https://cloud.google.com/storage) | Scalable GCP object storage with multi-class tiers; unified API, geo-replication, lifecycle transitions, BigQuery integration. | cloud | $0.020/GB/mo Standard; internet egress $0.04-0.12/GB | A |
| [MinIO](https://min.io) | S3-compatible object storage for AI/ML; vendor-stated multi-gigabit throughput, Kubernetes-native. The web console moved behind an enterprise license in late 2025, and the open-source `minio/minio` GitHub repository was archived read-only on April 25, 2026 (no further community commits or security patches; verified 2026-12); commercial product is now marketed as AIStor. | cloud, on-prem, hybrid, edge | $30K-300K for 100TB+ (Q4 2025 practitioner-reported; vendor site quote-only as of 2026-07, where the free tier is single-node AIStor and Enterprise tiers are quote-only); console requires Enterprise license | C |

## Data Virtualization

| Vendor | Description | Deployment | Cost Range | Evidence |
|--------|-------------|------------|------------|----------|
| [Apache Calcite](https://calcite.apache.org) | Open-source query planning and optimization framework; SQL parser and adapters across heterogeneous data engines. | cloud, on-prem, hybrid | OSS free (Apache 2.0); self-managed hosting/support only | A |
| [Denodo Platform](https://www.denodo.com) | Logical data warehouse with real-time data virtualization; query federation across cloud and on-prem sources. | cloud, on-prem, hybrid | Professional from $6.27/hr on Azure Marketplace (30-day free trial) | A |
| [Dremio](https://www.dremio.com) | Data lakehouse platform with semantic layer and query acceleration. Dremio is now part of SAP (site banner). | cloud, on-prem | $200K-800K for 10TB/day (practitioner-reported range) | C |
| [Starburst Enterprise](https://www.starburst.io) | Commercial Trino distribution; high-concurrency federated SQL across heterogeneous, decentralized cloud data sources. *(Also serves as Query Engine)* | cloud, on-prem, hybrid | $0.50 (Pro), $0.75 (Enterprise), $1.00 (Mission-Critical) per credit, starting rates (verified 2026-07) | A |

## Other

| Vendor | Description | Deployment | Cost Range | Evidence |
|--------|-------------|------------|------------|----------|
| [Knostic](https://www.knostic.ai) | Need-to-know access control for LLMs, MCP servers, and coding agents; prevents unauthorized sensitive-data disclosure. | cloud, on-prem | contact-sales (value-based pricing tied to AI-tool adoption; early-stage, founded 2023) | D |

**Additional Q4 2026 MCP and M&A checkpoints (verified 2026-12-30).** Outside the 93 vendor rows above, `VantaInc/vanta-mcp-server` is archived (last pushed 2026-06-17) and redirects to Vanta's hosted MCP server (`developer.vanta.com/docs/vanta-mcp`). Two notable Q4 2026 AI-security and DSPM transactions verified via SEC EDGAR and official press releases: **Proofpoint completed its acquisition of Varonis Systems** on 2026-12-28 (approximately $6.3B all-cash, $49.75/share per Varonis's 2026-10-15 Form 8-K, 2026-12-28 Form S-8 POS, and Proofpoint's closing release), and **F5 signed an agreement to acquire Zenity, Ltd.** on 2026-12-03 for approximately $700M cash-free debt-free, expected to close in F5 Q2 FY2027 (SEC Form 8-K filed 2026-12-04).

---

## Evidence Quality Ratings

Evidence quality ratings indicate the validation level for each vendor's capabilities and cost information:

| Rating | Description | Validation Source |
|--------|-------------|-------------------|
| **A** | Production-validated | Direct production experience, expert interviews, verified case studies, or cost figures anchored to an independently checkable published pricelist (G-Cloud 14 schedules, public rate cards) |
| **B** | Expert-validated | Thought leader endorsement, published benchmarks, analyst reports |
| **C** | Community-validated | Blog posts, conference talks, GitHub adoption metrics |
| **D** | Vendor-claimed | Marketing materials or documentation only; requires independent validation |

**Recommendation**: Read these letters as a guide to how far each row's figures can be checked. A row can rate A because its prices sit on a public rate card while its capability evidence is the vendor's own, and those rows show the split in their Evidence cell. Before a production deployment, check which half of a rating a row rests on, and run your own due diligence on any capability claim that rests on vendor material, whatever its letter.

---

## Methodology

This vendor landscape is maintained using the following methodology:

1. **Initial Population**: Vendors identified through literature review, expert interviews, and industry analysis
2. **Capability Mapping**: Each vendor is summarized here by category, description, deployment model, cost profile, and evidence-quality rating
3. **Evidence Collection**: Cost and capability claims are checked against available sources and tiered A-D by how well they are corroborated; many capability and list-price claims are vendor-published (Tier C/D) and carry that caveat rather than an independent validation
4. **Continuous Updates**: Maintained manually; the content and link sweep last ran July 10, 2026, pricing was re-verified July 13, 2026, and a targeted primary-source refresh ran December 30, 2026
5. **Expert Review**: Quarterly review with industry practitioners for accuracy

**Contributing**: If you identify missing vendors or inaccurate information, please open an issue or PR against this repository.

---

*This appendix is maintained manually; the content and link sweep last ran July 10, 2026, pricing was re-verified July 13, 2026, and a targeted primary-source refresh ran December 30, 2026.*

