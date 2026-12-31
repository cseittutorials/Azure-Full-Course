## 🔐 Part 11: **Identity & Access Management (IAM)**

Identity is the primary control plane in Azure—governing who can sign in, which resources they can see, and what actions they are allowed to execute.

---

### 🔹 **1. Microsoft Entra ID**

- Central identity provider for **users, groups, SSO, MFA, and Conditional Access**
- Supports B2B guest collaboration and enterprise app federation
- Enforces phishing-resistant authentication for privileged accounts

---

### 🔹 **2. RBAC (Role-Based Access Control)**

- Evaluates **Security Principal + Role Definition + Scope** (Management Group, Subscription, Resource Group, Resource)
- Built-in roles like **Reader**, **Contributor**, and **Owner** cover common needs
- **Custom Roles** narrow permissions when built-ins are too broad

> 🔧 Role assignments are **additive**; **Deny Assignments** (e.g., from Blueprints/policy mechanisms) block even privileged users.

---

### 🔹 **3. Managed Identities & PIM**

- **System-Assigned Managed Identity** – Tied to a single resource's lifecycle; zero secret rotation.
- **User-Assigned Managed Identity** – Shared across multiple resources or pre-staged deployments.
- **Privileged Identity Management (PIM)** – Just-in-time elevation, approvals, and access reviews.

> 🔒 Eliminate long-lived service principal secrets wherever workload identity or Managed Identities are supported.

---

### 📌 Best Practices

- Apply **least privilege** and scope assignments to the smallest required resource group
- Use **PIM** for standing `Owner` or `User Access Administrator` access
- Audit role changes via Entra ID and Azure Activity Logs

---

> ✅ Strong identity hygiene stops lateral movement before network boundaries are even tested.
