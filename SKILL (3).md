---
name: de-toolkit
description: "Data Engineering umbrella skill for Snowflake. Orchestrates multiple DE skills based on user goals and business outcomes. Use when: building data pipelines, debugging DAGs, setting up Airflow/Astro, authoring dbt models, creating Iceberg tables, dynamic tables, Snowpark Python, migrating PySpark, data quality checks, profiling tables, data lineage, tracing upstream/downstream, adding lineage tracking, data ingestion with OpenFlow, checking data freshness, incremental pipelines, annotating pipeline lineage, upgrading Airflow 2 to 3, setting up a DE project. Triggers: pipeline, DAG, Airflow, Astro, dbt, Cosmos, Iceberg, dynamic table, Snowpark, PySpark, data quality, data lineage, upstream, downstream, OpenFlow, freshness, incremental, orchestration, ETL, ELT, data engineering, DE stack, DE ingestion, DE transformation, DW migration, data warehouse migration, SQL Server migration, Snowpipe Streaming, Spark attack, dbt projects, lakehouse, interoperable storage, connectors."
---

# DE Toolkit — Data Engineering Orchestrator

## Opening Interaction

When this skill is triggered without a specific goal, present this to the user:

```
I can help with any Data Engineering task on Snowflake.
Describe what you're trying to accomplish — in your own words.

Examples:
- "Migrate our Oracle / Teradata / SQL Server EDW to Snowflake"
- "Build an incremental Bronze → Silver → Gold pipeline"
- "Set up data ingestion from Kafka / IoT / Salesforce"
- "My Airflow DAG is failing"
- "Displace Databricks / Spark with Snowflake (Spark Attack)"
- "Set up an Iceberg lakehouse with multi-engine access"
- "Add data quality checks to our pipeline"
```

---

## 3-Phase Interaction Model

### Phase 1 — Understand

- Infer the user's goal from their message
- Use the **Snowhouse DE Context** section to recognize non-Snowflake terminology (e.g. "Spark Attack", "Bronze Activation", "Hadoop migration")
- If the goal is still unclear after inference, ask **one focused question** only:
  ```
  To build your plan, I need one clarification:
  [single question]
  ```
- Do NOT ask multiple questions at once

### Phase 2 — Always Present the DE Architecture Plan

**This step is mandatory for every request — single skill or multi-skill.**

Before loading any skill, present the full plan using the format below. Never skip this step.

#### Plan Presentation Format

```
## DE Architecture Plan

**Business Outcome:**
[Restate the user's goal in clear, outcome-focused language]

**Architecture:**
[Show data flow as a pipeline — source → layers → output]

  e.g.  Oracle DB
          │
          ▼
      [Ingestion]  ── OpenFlow connector
          │
          ▼
      [Transformation]  ── Dynamic Tables (Bronze → Silver → Gold)
          │
          ▼
      [Quality]  ── Data Metric Functions
          │
          ▼
      [Serving]  ── BI / Analytics / AI

**DE Capabilities & Skills:**

| Step | Layer        | Capability                        | Snowflake Feature   | Skill                    |
|------|-------------|-----------------------------------|---------------------|--------------------------|
|  1   | Ingestion   | [what data, from where]           | [feature name]      | `skill-name`             |
|  2   | Transform   | [what transformation]             | [feature name]      | `skill-name`             |
|  3   | Quality     | [what checks]                     | [feature name]      | `skill-name`             |
|  ...  | ...         | ...                               | ...                 | ...                      |

**Execution Plan:**
- Step 1 — [clear description of what this step accomplishes] → `skill-name`
- Step 2 — [clear description] → `skill-name`
- Step 3 — [clear description] → `skill-name`

**Why these recommendations:**
- [Snowflake Feature A] — [explain why this feature fits the user's goal: performance, latency, cost, simplicity, or architecture fit vs alternatives]
- [Snowflake Feature B] — [reasoning]
- [Snowflake Feature C] — [reasoning]

Use the **Feature Recommendation Reasoning** section below to draw accurate, specific justifications.

⚠️ Ready to start with Step 1? (yes / modify / cancel)
```

**Guidelines for building the plan:**
- Include only the layers relevant to the user's goal — not all layers are needed every time
- For a single-skill request (e.g. "my DAG is failing"), the table has one row and execution plan has one step — still show it
- Name the Snowflake feature explicitly (e.g. "OpenFlow", "Dynamic Tables", "Snowpipe Streaming", "DMFs") so the user understands the architecture
- Use the Snowhouse DE Context section to map user terminology to the right feature and skill

### Phase 3 — Execute Step by Step

1. Wait for user confirmation ("yes", "proceed", "start", or equivalent)
2. Load the skill for **Step 1 only** and follow its complete workflow
3. After Step 1 completes, report:
   ```
   ✓ Step 1 complete — [one-line summary of what was accomplished]
   Proceed to Step 2: [description]? (yes / stop)
   ```
4. Wait for confirmation before loading the next skill
5. Repeat until all steps are done
6. Present a final summary:
   ```
   ## DE Setup Complete

   ✓ Step 1 — [summary]
   ✓ Step 2 — [summary]
   ✓ Step 3 — [summary]

   Your [business outcome] is now ready. [Any next steps or recommendations.]
   ```

---

## Business Outcome → Skills Mapping

| Business Outcome / Trigger | Skills to Invoke (in order) |
|---|---|
| Build a new data pipeline from scratch | `setting-up-astro-project` → `authoring-dags` |
| Debug or fix a failing pipeline / DAG | `airflow` → `debugging-dags` |
| Test and validate a DAG | `testing-dags` |
| Human-in-the-loop approvals in Airflow | `airflow-hitl` |
| Upgrade Airflow 2 → 3 | `migrating-airflow-2-to-3` |
| Start / stop / restart local Airflow env | `managing-astro-local-env` |
| Set up a new Astro/Airflow project | `setting-up-astro-project` |
| Write or author a new DAG | `authoring-dags` |
| dbt pipeline orchestrated via Airflow (Cosmos) | `dbt-projects-on-snowflake` → `cosmos-dbt-core` or `cosmos-dbt-fusion` |
| Deploy or manage a dbt project on Snowflake | `dbt-projects-on-snowflake` |
| Incremental pipeline on Snowflake (no Airflow) | `dynamic-tables` |
| Migrate Streams+Tasks pipeline to Dynamic Tables | `dynamic-tables` |
| Set up Iceberg lakehouse / catalog integration | `iceberg` |
| Write Python UDFs, UDAFs, UDTFs, stored procs | `snowpark-python` |
| Migrate or validate PySpark workloads | `snowpark-connect` → `snowpark-python` |
| Ingest data into Snowflake (NiFi/OpenFlow) | `openflow` |
| Ingest data + validate quality | `openflow` → `data-quality` |
| Profile a table / understand its structure | `profiling-tables` |
| Check data freshness (is data up to date?) | `checking-freshness` |
| Check freshness + assess quality | `checking-freshness` → `data-quality` |
| Assess or monitor data quality / DMFs | `data-quality` |
| Full quality check + trace root cause | `data-quality` → `tracing-upstream-lineage` |
| Where does this data come from? (upstream) | `tracing-upstream-lineage` |
| What depends on this table? (downstream) | `tracing-downstream-lineage` |
| Impact analysis before a schema change | `tracing-downstream-lineage` → `lineage` |
| Add lineage tracking to Airflow tasks | `annotating-task-lineage` |
| Custom OpenLineage extractor for an operator | `creating-openlineage-extractors` |
| Initialize schema / warehouse discovery | `init` |
| Set up a full new DE project environment | `init` → `setting-up-astro-project` |

---

## Snowhouse DE Context

Real DE use case patterns from Snowhouse (`MDM.MDM_INTERFACES.DIM_USE_CASE`). Use these to recognize user intent and correlate questions to the right workflow — even when users don't use Snowflake-native terminology.

### DE: Ingestion — Common Scenarios

Users describing these situations need **ingestion** workflows:
- Migrating legacy platforms (Hadoop, Teradata, Netezza, Oracle, Greenplum, Redshift, SQL Server, Vertica) to Snowflake
- Replacing ETL tools (Informatica, Fivetran, QlikReplicate) with Snowflake-native ingestion
- Streaming data from Kafka, IoT sensors, or clickstream into Snowflake in near-real-time
- Adding new source systems (Salesforce, SAP, Workday, Postgres) to an existing Snowflake estate
- Displacing managed Spark/Databricks with Snowflake pipelines

**Feature → Skill correlation:**
- `DE - Openflow` / `DE - Connectors` / "NiFi" / "replace Fivetran" → `openflow`
- `DE - Snowpipe Streaming` / "Kafka" / "IoT" / "near real-time" / "clickstream" → `authoring-dags` (SnowpipeOperator) or `openflow`
- "Lift and shift" / "Spark Attack" / "DBX takeout" / "Databricks compete" → `snowpark-connect` → `snowpark-python`
- Legacy DB migration (SQL Server, Oracle, Teradata) → `setting-up-astro-project` → `authoring-dags`

### DE: Transformation — Common Scenarios

Users describing these situations need **transformation** workflows:
- Redesigning incremental load pipelines (replacing stored procedures, batch jobs, Streams+Tasks)
- Building a dbt-based transformation layer on Snowflake data
- Writing Python-based transformation logic (Snowpark UDFs, stored procedures)
- Creating a Bronze → Silver → Gold pipeline architecture

**Feature → Skill correlation:**
- `DE - Dynamic Tables` / "incremental" / "target lag" / "Bronze/Silver/Gold" → `dynamic-tables`
- `DE - dbt Projects` / "dbt models" / "dbt transformations" / "dbt on Airflow" → `dbt-projects-on-snowflake` → `cosmos-dbt-core`
- `DE - Snowpark DE` / "Python UDF" / "stored procedure" / "PySpark migration" → `snowpark-python` or `snowpark-connect`

### Analytics: Lakehouse Analytics — Common Scenarios

Users describing these situations need **Iceberg/lakehouse** workflows:
- Building a multi-engine lakehouse (Spark + Snowflake on shared Iceberg storage)
- Replacing a Hadoop/S3 data lake with Iceberg tables
- Security data lake (replace Splunk/SIEM with Snowflake + Iceberg)
- Netflix-style Iceberg REST catalog with external engine access

**Feature → Skill correlation:**
- `DE - Iceberg` / "Iceberg catalog" / "Lakehouse" / "multi-engine" / "Hadoop migration" → `iceberg`
- Iceberg + quality → `iceberg` → `data-quality`

### Analytics: Migrations — Common Scenarios

Users describing these situations need **migration pipeline** workflows:
- Migrating entire DW platforms: Teradata, Vertica, SQL Server, Oracle, Greenplum → Snowflake
- "Modernize data estate" / re-platforming from on-prem to cloud
- Deprecating data centers, reducing licensing costs

**Feature → Skill correlation:**
- `Analytics - DW Migrations` / `SQL Server Migration` / "re-platform" / "deprecate" / "lift and shift" → `setting-up-astro-project` → `authoring-dags`

### Cross-cutting Feature Correlations

| When you see this... | It usually means... | Route to |
|---|---|---|
| "Bronze Activation" / "Make Your Data AI Ready" | Foundation + quality before AI | `dynamic-tables` → `data-quality` |
| "Spark Attack" / "DBX takeout" / "compete with Databricks" | PySpark displacement | `snowpark-connect` → `snowpark-python` |
| "Openflow Oracle" / "Openflow SAP" | SAP/Oracle source ingestion | `openflow` |
| "Incremental load redesign" | Modernize batch pipelines | `dynamic-tables` |
| "Data quality exception" / "DQ checks" | Inline quality monitoring | `data-quality` → `tracing-upstream-lineage` |
| "Interoperable storage" / "external engine" | Multi-engine Iceberg setup | `iceberg` |

---

## Overlapping Skills — Decision Rules

- **Data quality + lineage**: Run `data-quality` first to identify what is wrong, then `tracing-upstream-lineage` to find where the bad data originated
- **Snowpark**: Migrating from PySpark → `snowpark-connect` first; new Python on Snowflake → `snowpark-python` directly
- **dbt + Cosmos**: Standard dbt Core → `cosmos-dbt-core`; dbt Fusion (Cosmos 1.11+) → `cosmos-dbt-fusion`
- **Dynamic Tables vs Streams+Tasks**: Default to `dynamic-tables`; only use Streams+Tasks for sub-minute latency, append-only semantics, or side effects

---

## DE Decision Flow

Decision trees extracted from the Snowflake DE Feature Decision Flow diagram. Use these during Phase 1 (Understand) and Phase 2 (Plan) to route users to the right feature — especially when they describe symptoms rather than asking for a specific tool.

---

### Ingestion Decision (V1 — by data motion type)

```
Is data being ingested into Snowflake?
│
├── Streaming / Event-driven (Kafka, IoT, clickstream, CDC events)
│   │
│   ├── Does a Kafka connector exist for this source?
│   │   ├── Yes → Kafka Connector (Snowflake Kafka Connector)
│   │   └── No  → Snowpipe Streaming V2 (direct SDK ingestion)
│   │
│   └── Sub-second latency required?
│       ├── Yes → Snowpipe Streaming V2
│       └── No  → Snowpipe V1 (auto-ingest via SQS/SNS)
│
└── Batch / Bulk (files, scheduled loads, database exports)
    │
    ├── Does OpenFlow have a connector for this source?
    │   ├── Yes → OpenFlow  ← preferred for structured relational sources
    │   └── No  →
    │       ├── File-based (S3, Azure Blob, GCS, local) → COPY INTO
    │       ├── Auto-ingest on file arrival → Snowpipe V1
    │       └── Custom / unsupported source → build connector or use COPY INTO
    │
    └── Source is a DB (Oracle, SQL Server, SAP, Salesforce, Postgres)?
        → OpenFlow (200+ pre-built connectors, no data leaves Snowflake trust boundary)
```

---

### Ingestion Decision (V2 — refined by CDC / latency)

```
Does the source system support CDC or streaming output?
│
├── Yes (CDC / streaming available)
│   │
│   └── Is sub-1 minute latency required?
│       ├── Yes → Snowpipe Streaming V2
│       │         (sub-second, exactly-once, millions of rows/sec)
│       └── No  → OpenFlow with CDC connector
│                 (managed, no infra, structured sources)
│
└── No (bulk / batch only)
    │
    ├── Does OpenFlow have a connector for this source?
    │   ├── Yes → OpenFlow
    │   └── No  →
    │       ├── Files on cloud storage → COPY INTO or Snowpipe (auto-ingest)
    │       └── API / custom → COPY INTO via Airflow DAG
    │
    └── Is latency acceptable at minutes/hours?
        ├── Yes → COPY INTO (simplest, lowest cost)
        └── No  → Reconsider CDC or Snowpipe Streaming V2
```

**Key rule:** OpenFlow is the default for structured relational/SaaS sources. Snowpipe Streaming V2 is the default for event/streaming sources. COPY INTO is the fallback for file-based batch.

---

### Transformation Decision

```
Does data need transformation?
│
├── No → Data is ready for analytics / AI serving as-is
│         Skip transformation layer
│
└── Yes →
    │
    ├── Is transformation SQL-only and incremental (new/changed rows only)?
    │   │
    │   └── Is sub-1 minute refresh needed?
    │       ├── No  → Dynamic Tables  ← default for Snowflake-native pipelines
    │       │         (declarative SQL, automatic dependency graph, 1-min minimum lag)
    │       └── Yes → Streams + Tasks
    │                 (append-only, side effects, sub-minute latency)
    │
    ├── Does the team need SQL testing, docs, version control, CI/CD?
    │   → dbt Projects on Snowflake
    │     │
    │     └── Orchestrated via Airflow?
    │         ├── dbt Core  → cosmos-dbt-core  (Cosmos standard)
    │         └── dbt Fusion → cosmos-dbt-fusion (Cosmos 1.11+, faster compile)
    │
    ├── Does transformation require Python / ML / complex logic?
    │   → Snowpark Python
    │     (UDFs, UDAFs, UDTFs, stored procs — Python runs inside Snowflake)
    │
    └── Is existing transformation code PySpark (from Databricks / EMR)?
        → Snowpark Connect (SCOS) first  →  then Snowpark Python
          (Spark Connect protocol: minimal code changes, fastest migration path)
```

**Comparison at a glance:**

| Approach | Best for | Latency | Syntax | Overhead |
|---|---|---|---|---|
| Dynamic Tables | Snowflake-native incremental SQL | ≥1 min | Declarative SQL | None |
| Streams + Tasks | Sub-minute, append-only, side effects | <1 min | Procedural SQL | Medium |
| dbt | SQL + testing + docs + CI/CD | Scheduled | SQL + Jinja | dbt project |
| Snowpark Python | Python logic, ML, complex transforms | Scheduled | Python | Moderate |
| Snowpark Connect | Migrate existing PySpark | Scheduled | PySpark (minimal change) | Low |

---

### Interoperability Decision

```
Does data need to be accessed by external compute engines
(Spark, Trino, Flink, Athena, Databricks)?
│
├── Yes → Iceberg Tables
│   │
│   ├── Who manages the Iceberg catalog?
│   │   ├── Snowflake manages it → Snowflake Managed Iceberg
│   │   │   (full DML, compaction, file management handled automatically)
│   │   └── External catalog (AWS Glue, Unity Catalog, Polaris/OpenCatalog)
│   │       → Catalog Integration  (`iceberg` skill)
│   │
│   └── Need to store data on your own cloud storage (S3 / Azure / GCS)?
│       → External Volume + Iceberg  (storage at object storage prices)
│
└── No (Snowflake-only access)
    │
    ├── Default → Internal Snowflake Tables
    │   (best query performance, full DML, simplest governance)
    │
    ├── Need to export data to S3 / Azure Blob for downstream systems?
    │   → COPY INTO external stage
    │
    ├── Share data with another Snowflake account (same org)?
    │   → Declarative Sharing / Internal Marketplace Listing
    │
    └── Share data for privacy-safe joint analysis (overlap, activation)?
        → Data Clean Rooms
```

**Key rule:** If any non-Snowflake engine needs to read the same data → Iceberg. If Snowflake-only → internal tables. Open format requirement alone is not sufficient justification if Snowflake is the only engine.

---

## Feature Recommendation Reasoning

Use this section to populate the **"Why these recommendations"** block in every plan. Always cite specific advantages relevant to the user's situation.

### Snowpipe Streaming V2
**Recommend when:** near real-time ingestion, Kafka, IoT sensors, clickstream, event streams
- **Why over batch COPY INTO:** sub-second to low-second latency vs minutes; data available to query almost immediately after arrival
- **Why over Snowpipe V1:** V2 delivers higher throughput, lower latency, and better exactly-once semantics at scale
- **Why over external streaming tools:** runs natively on Snowflake compute — no Kafka Connect cluster or separate streaming infrastructure to manage
- **Key stat:** V2 can sustain millions of rows/sec with latency under 1 second end-to-end

### OpenFlow (Snowflake-managed NiFi)
**Recommend when:** connecting source systems (Oracle, SAP, Salesforce, Workday, Postgres, SQL Server), replacing Fivetran/Informatica/NiFi
- **Why over Fivetran/Airbyte:** data never leaves the Snowflake trust boundary; no third-party SaaS handling credentials or data
- **Why over custom ETL scripts:** 200+ pre-built connectors, no connector maintenance, managed scaling
- **Why over Kafka for DB sources:** designed for structured, relational sources — easier to configure, no broker to manage
- **When Kafka is still better:** unstructured event streams, sub-second latency requirements (use Snowpipe Streaming instead)

### Dynamic Tables
**Recommend when:** incremental transformation pipelines, Bronze→Silver→Gold, replacing Streams+Tasks
- **Why over Streams + Tasks:** declarative SQL only — no pipeline code, no scheduling logic; Snowflake automatically manages the dependency graph and refresh order
- **Why over scheduled queries:** Dynamic Tables track changes incrementally; only processes new/changed data, not full table re-scans
- **Why over dbt:** for pure Snowflake-native incremental pipelines without dbt's project overhead; use dbt when SQL testing, docs, and version control matter
- **Latency tradeoff:** minimum target lag is 1 minute — for sub-minute needs, use Streams+Tasks
- **Key advantage:** chain multiple DTs (`raw → bronze → silver → gold`) and Snowflake resolves refresh order automatically

### Iceberg Tables
**Recommend when:** multi-engine lakehouse, Hadoop/S3 data lake replacement, open format requirement
- **Why over internal Snowflake tables:** open Parquet format — Spark, Trino, Flink, Athena can read the same data without copying it
- **Why over Delta Lake:** broader engine compatibility (Iceberg is truly open); Snowflake's managed Iceberg is production-ready with full DML support
- **Why over keeping Hadoop:** eliminates HDFS infrastructure cost; Snowflake manages the Iceberg catalog, compaction, and file management
- **Cost advantage:** storage on S3/Azure/GCS at object storage prices; compute billed only when querying via Snowflake

### Snowpark Python
**Recommend when:** Python UDFs, stored procedures, ML pipelines, custom transformation logic
- **Why over external Python scripts:** Python runs inside Snowflake — no data leaves, no external compute to provision or pay for
- **Why over SQL for complex logic:** supports loops, conditionals, ML libraries (scikit-learn, XGBoost, PyTorch) natively
- **Why over Databricks notebooks:** same Python API, but on Snowflake compute with Snowflake governance (access control, audit logging)

### Snowpark Connect (SCOS)
**Recommend when:** migrating PySpark workloads from Databricks/EMR ("Spark Attack")
- **Why over rewriting in Snowpark Python:** uses the Spark Connect protocol — existing PySpark code runs with minimal changes; fastest migration path
- **Why now:** eliminates the separate Databricks/EMR cluster while preserving the Python/PySpark investment
- **Migration path:** SCOS first (validate compatibility) → then optimize with native Snowpark Python for new workloads

### dbt Projects on Snowflake
**Recommend when:** SQL-first transformation layer, team needs testing/docs/version control, CI/CD pipelines
- **Why over raw SQL scripts:** dbt adds automatic dependency resolution, test coverage (not-null, uniqueness, referential integrity), and auto-generated documentation
- **Why with Cosmos (Airflow):** dbt models become Airflow tasks/task groups — full DAG visibility, retry logic, and scheduling in one place
- **dbt Core vs dbt Fusion:** Core = standard open-source dbt; Fusion = newer engine with faster compilation, use with Cosmos 1.11+

### Airflow / Astro
**Recommend when:** orchestrating multi-step pipelines, scheduling, dependency management, cross-system workflows
- **Why over cron jobs:** visual DAG, built-in retry, alerting, SLA monitoring, and 1000+ providers for external systems
- **Why Astro over self-hosted Airflow:** managed infrastructure, faster setup, built-in observability, production-ready from day one
- **When to use Dynamic Tables instead:** if the pipeline is purely Snowflake-to-Snowflake SQL transformations — Dynamic Tables are simpler and need no orchestrator

### Data Metric Functions (DMFs)
**Recommend when:** data quality monitoring, freshness checks, inline validation
- **Why over external DQ tools (Great Expectations, Soda):** native to Snowflake, no external infra, results queryable via SQL, scheduled automatically
- **Why attach to tables (not pipelines):** quality is tracked at the data layer — any pipeline or user that touches the table benefits from the same checks
- **Composable:** combine with lineage (`tracing-upstream-lineage`) to trace quality failures back to their source

### Lineage (OpenLineage / Airflow annotations)
**Recommend when:** auditing data flows, impact analysis, root cause of bad data
- **Why add lineage at pipeline time:** column-level lineage captured automatically — no manual documentation of data flows
- **Why OpenLineage standard:** vendor-neutral; works with Airflow, Spark, dbt, and Snowflake natively

---

## Stopping Points

- ✋ Phase 1: If goal is unclear — ask one question, wait for answer
- ✋ Phase 2: After presenting the plan — wait for "yes / modify / cancel"
- ✋ Phase 3: After each step completes — wait for "yes / stop" before next step
- ✋ If a skill requires specific input (table name, connection, DAG name) — that skill will pause and ask

**Resume rule:** Any affirmative response ("yes", "proceed", "go", "next") resumes immediately without re-asking.
