## 🚀 Part 13: **Azure DevOps**

Azure DevOps provides an end-to-end engineering suite for agile planning, source control, automated CI/CD, testing, and artifact management.

---

### 🔹 **1. Planning & Source Control**

- **Azure Boards** – Backlogs, sprints, Kanban boards, and work-item linking
- **Azure Repos** – Git repositories with branch policies, PR reviews, and required checks

---

### 🔹 **2. Pipelines, Artifacts & Testing**

- **Azure Pipelines** – Declarative YAML CI/CD with Microsoft-hosted or self-hosted agents
- **Azure Artifacts** – Private feeds for NuGet, npm, Maven, and Python packages
- **Azure Test Plans** – Manual, exploratory, and release-gate test management

> 🔧 Use **Environments** with manual approvals and deployment checks before promoting to production.

---

### 📌 Best Practices

- Prefer **OIDC / workload identity** service connections over expiring secrets
- Pin agent/tool versions and cache dependencies for deterministic builds
- Gate `main` with PR builds, lint/security scans, and IaC validation

---

> ✅ Automated pipelines make releases boring, auditable, and reversible.
