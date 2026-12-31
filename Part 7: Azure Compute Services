### `07-compute-services.md`
```markdown
## 🔧 Part 7: **Azure Compute Services**

Azure offers compute options spanning full OS control to serverless and container orchestration so you can match operational overhead to workload requirements.

---

### 🔹 **1. Overview of Azure Compute Options**

- **IaaS (Virtual Machines / VMSS)**: Maximum OS/kernel control and legacy lift-and-shift.
- **PaaS (App Service)**: Managed web hosting with built-in deployment slots, scaling, and TLS.
- **Serverless (Azure Functions)**: Event-driven execution billed per invocation and duration.
- **Containers (ACI & AKS)**: Portable packaging for microservices and batch jobs.

---

### 🔹 **2. Azure App Services**

Managed platform for web apps, REST APIs, and mobile backends supporting Linux and Windows runtimes.

- **Deployment Slots**: Stage and warm up builds (for example, `staging` to `production`) with zero-downtime swaps.
- **VNet Integration**: Reach private databases or internal APIs without exposing them publicly.

---

### 🔹 **3. Azure Functions**

Event-driven compute triggered by HTTP requests, timers, queues, blobs, or event hubs.

- **Hosting Plans**: Consumption (scale-to-zero), Flex Consumption / Elastic Premium (VNet support, warmer instances), and Dedicated App Service plans.

---

### 🔹 **4. Azure Container Instances (ACI) & AKS**

- **ACI**: Fast, single-pod or small container groups without managing cluster control planes.
- **AKS (Azure Kubernetes Service)**: Managed Kubernetes for multi-service orchestration, autoscaling, ingress controllers, and enterprise governance.

> 🔧 Best practice: Start with **App Service** or **Functions** for standard web/API workloads; adopt **AKS** when multi-service orchestration and custom cluster policies justify the overhead.

---

### 🔄 Compute Selection Map:

```plaintext
Compute Choice
 ├── Need full OS / custom drivers? -> Virtual Machines / VMSS
 ├── Web app or API with minimal ops? -> App Service
 ├── Short event-driven tasks? -> Azure Functions
 └── Containerized microservices? -> ACI (quick/burst) or AKS (orchestrated)
