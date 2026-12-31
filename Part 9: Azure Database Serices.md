## 🗃️ Part 9: **Azure Database Services**

Azure Database Services deliver managed relational, analytical, and globally distributed NoSQL engines with automated patching, backups, and high-availability options.

---

### 🔹 **1. Relational Databases**

- **Azure SQL Database** – PaaS SQL Server engine (Single DB, Elastic Pools, Hyperscale).
- **Azure Database for PostgreSQL** – Managed open-source relational engine for transactional and geospatial workloads.
- **Azure Database for MySQL** – Managed MySQL for web applications and CMS platforms.

---

### 🔹 **2. NoSQL & Distributed Databases**

- **Azure Cosmos DB** – Globally distributed, multi-model NoSQL service with tunable consistency and low-latency SLAs.
- **Azure Managed Redis / Cache** – Low-latency in-memory caching for sessions and hot reads.

> 🔧 Use **Elastic Pools** when multiple databases share spiky, unpredictable utilization.

---

### 🔹 **3. Connectivity, Scaling & Recovery**

- **Private Endpoints** – Keep database traffic inside your VNet and disable public network exposure
- **Read Replicas** – Offload reporting and analytics queries from primary writers
- **Point-in-Time Restore (PITR)** – Recover from accidental deletes or bad migrations

---

### 📌 Best Practices

- Use **Entra ID authentication** and **Managed Identities** instead of hardcoded passwords
- Separate read-heavy reporting traffic onto replicas
- Test backup restores regularly and enforce TLS connections

---

> ✅ Managed databases free teams from routine DBA toil while preserving enterprise recovery guarantees.
