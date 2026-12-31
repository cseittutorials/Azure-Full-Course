## 📊 Part 12: **Azure Monitor Services**

Observability unifies telemetry collection, log querying, APM tracing, and automated alerting so you can detect and resolve incidents faster.

---

### 🔹 **1. Metrics & Log Analytics**

- **Azure Monitor Metrics** – Low-latency numeric series for autoscaling and threshold alerts
- **Log Analytics Workspace** – Central store queried with **Kusto Query Language (KQL)** across resources
- **Diagnostic Settings** – Route platform and resource logs to Log Analytics, Storage, or Event Hubs

---

### 🔹 **2. Application Insights**

- Captures distributed traces, dependency maps, exceptions, and client/server latency
- Connects front-end user journeys to backend API and database bottlenecks

---

### 🔹 **3. Alerts & Action Groups**

- **Metric & Log Alerts** – Trigger on static thresholds, dynamic baselines, or KQL query results
- **Action Groups** – Dispatch notifications to email, SMS, webhooks, ITSM, or automation runbooks

> 🔧 Pair **Application Insights** correlation IDs with **Log Analytics** to pinpoint failing requests in seconds.

---

### 📌 Best Practices

- Standardize table retention and daily caps to control Log Analytics ingestion costs
- Alert on **symptoms** (error rates, latency, saturation) rather than noisy raw counters
- Attach runbooks or clear owner routing to every Action Group

---

> ✅ Actionable observability turns guesswork during outages into repeatable diagnostics.
