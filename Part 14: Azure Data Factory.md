## 🔄 Part 14: **Azure Data Factory (ADF)**

Azure Data Factory is a serverless data integration service for orchestrating ETL and ELT workflows across cloud and on-premises data stores.

---

### 🔹 **1. Core Pipeline Components**

- **Linked Services** – Connection definitions to sources, sinks, and compute engines
- **Datasets** – Metadata abstractions describing files, tables, or collections
- **Pipelines & Activities** – Orchestration logic (`Copy Data`, `Data Flow`, `Execute Pipeline`, `Stored Procedure`)

---

### 🔹 **2. Triggers & Integration Runtimes**

- **Triggers** – Schedule, tumbling window, and storage-event triggers
- **Integration Runtime (IR)** – **Azure IR** (cloud), **Self-Hosted IR** (on-prem/private VNet), and **Azure-SSIS IR**

> 🔧 Partition large `Copy Data` loads and use parameterized datasets to avoid duplicating pipelines per table.

---

### 📌 Best Practices

- Externalize secrets to **Key Vault** linked services
- Implement idempotent loads (watermarks, staging merges, or partition overwrites)
- Monitor pipeline runs with failure alerts and dead-letter logging

---

> ✅ Clean orchestration keeps ingestion resilient against schema drift and upstream delays.
