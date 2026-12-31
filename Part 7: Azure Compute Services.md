## 🔧 Part 7: **Azure Compute Services**

Azure Compute Services provide the processing power needed to run applications, APIs, batch jobs, and microservices across a spectrum from full OS control to serverless and container orchestration.

---

### 🔹 **1. Overview of Azure Compute Options**

- **IaaS (Virtual Machines / VMSS)** – Full OS control, custom drivers, and legacy lift-and-shift migrations.
- **PaaS (Azure App Service)** – Managed hosting for web apps and REST APIs with built-in scaling and deployment slots.
- **Serverless (Azure Functions)** – Event-driven execution billed per invocation and duration.
- **Containers (ACI & AKS)** – Portable packaging for isolated tasks and multi-service orchestration.

> 🔧 Choose the lowest operational overhead that still satisfies your runtime, networking, and compliance needs.

---

### 🔹 **2. Azure App Services**

#### **Web & API Hosting**
- Supports Linux and Windows runtimes (Node.js, Python, .NET, Java, PHP)
- Built-in TLS certificates, custom domains, and autoscaling

#### **Deployment Slots**
- Stage and warm up builds (e.g., `staging`) before swapping to `production`
- Enables zero-downtime releases and fast rollbacks

#### **Private Connectivity**
- Uses **VNet Integration** to reach internal APIs or private databases securely

---

### 🔹 **3. Azure Functions**

- Event-driven compute triggered by **HTTP**, **timers**, **queues**, **blobs**, or **event hubs**
- Supports **Consumption** (scale-to-zero), **Flex Consumption / Elastic Premium**, and **Dedicated** plans
- Ideal for short-lived webhooks, file processing, and glue automation

---

### 🔹 **4. Azure Container Instances (ACI) & AKS**

#### **Azure Container Instances (ACI)**
- Fast serverless container groups without managing a Kubernetes control plane
- Great for burst jobs, CI runners, and isolated sidecars

#### **Azure Kubernetes Service (AKS)**
- Managed Kubernetes for production microservices, ingress controllers, and node autoscaling
- Integrates with Entra ID, Azure Policy, and Azure Monitor

> 🌐 Use App Service for standard web apps, Functions for events, ACI for quick containers, and AKS for complex clusters.

---

### 📌 Best Practices

- Prefer **Managed Identities** over connection strings in app settings
- Enable **health probes** and **deployment slots** on App Service
- Keep Azure Functions stateless and idempotent for retries
- Isolate AKS node pools by workload (system vs. user vs. GPU)

---

> ✅ Matching compute to workload shape reduces patching overhead and cloud spend.
