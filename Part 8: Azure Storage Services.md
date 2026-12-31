## 🗄️ Part 8: **Azure Storage Services**

Azure Storage provides durable, scalable, and cost-tiered cloud storage for unstructured objects, shared file systems, message queues, and key-value tables.

---

### 🔹 **1. Core Storage Types**

- **Blob Storage** – Object storage for media, backups, logs, and data lakes (with **ADLS Gen2** hierarchical namespace).
- **Azure Files** – Fully managed **SMB/NFS** file shares mountable across Windows, Linux, and VMs.
- **Queue Storage** – Asynchronous message queues for decoupling producers and consumers.
- **Table Storage** – NoSQL key-value store for lightweight semi-structured metadata.

> 🔧 Every storage account gives you a unique namespace with encryption at rest enabled by default.

---

### 🔹 **2. Access Tiers & Lifecycle Management**

#### **Access Tiers**
- **Hot** – Frequent reads/writes; lowest access cost
- **Cool / Cold** – Infrequent access with longer minimum retention windows
- **Archive** – Offline/rarely accessed data; requires rehydration before reading

#### **Lifecycle Policies**
- Automate tier transitions and expiration rules based on last-modified age

---

### 🔹 **3. Redundancy & Replication**

- **LRS / ZRS** – Local or Availability Zone redundancy within a region
- **GRS / GZRS** – Cross-region replication for disaster recovery
- **Read-Access Variants (RA-GRS / RA-GZRS)** – Read secondary endpoints during outages

> 🔒 Combine **Private Endpoints**, **SAS/Entra ID auth**, and **Soft Delete** to block accidental deletion or exfiltration.

---

### 📌 Best Practices

- Disable shared-key access where **Microsoft Entra ID RBAC** can be enforced
- Enable **Blob Versioning** and **Soft Delete** on critical containers
- Use **Lifecycle Management** to move old logs to Cool/Archive automatically

---

> ✅ Right-sizing storage tiers and redundancy protects data while keeping GB costs predictable.
