## 🛡️ Part 10: **Azure Security Services**

Azure Security Services implement defense-in-depth across posture management, secrets, network perimeters, and data encryption.

---

### 🔹 **1. Cloud Security Posture & Workload Protection**

- **Microsoft Defender for Cloud** – Tracks secure score, compliance benchmarks, attack paths, and alerts
- Protects VMs, containers, storage accounts, databases, and Kubernetes clusters

---

### 🔹 **2. Secrets, Keys & Certificates**

- **Azure Key Vault** – Centralized storage for secrets, cryptographic keys, and TLS certificates
- Supports **RBAC** authorization, soft-delete, purge protection, and HSM-backed keys

> 🔧 Reference Key Vault secrets from pipelines or apps via Managed Identity rather than storing plaintext values in Git.

---

### 🔹 **3. Network Perimeter & Threat Defense**

- **Azure Firewall** – Centralized L3–L7 egress/ingress filtering, FQDN rules, and threat intelligence
- **Azure DDoS Protection** – Mitigates volumetric and protocol attacks against public IP endpoints

---

### 📌 Best Practices

- Enforce **TLS 1.2+** in transit and encryption at rest (PMK or CMK)
- Enable **purge protection** and **private endpoints** on production Key Vaults
- Triage Defender recommendations by exploitability and blast radius

---

> ✅ Layered security ensures a single misconfiguration does not expose your entire estate.
