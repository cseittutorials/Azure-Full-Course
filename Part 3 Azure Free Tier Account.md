# 🆓 Part 3: Azure Free Tier Account

Microsoft Azure offers a Free Tier Account that allows beginners, students, and developers to explore, build, and test cloud services without any upfront cost.

🔹 **Setting up a Free Azure Account**
To create a free account, visit the official Azure portal and sign up using a Microsoft or GitHub account, a phone number for identity verification, and a valid credit or debit card (used strictly for verification—no charges apply unless you manually upgrade to Pay-As-You-Go).

🔹 **Understanding Free Tier Limits**
- **USD 200 Free Credit** – Valid for the first 30 days to test almost any paid Azure service.
- **12 Months Free Services** – Popular services available free for a full year (e.g., 750 hours/month of Linux & Windows B1s VMs, 5 GB Blob Storage, 5 GB Azure Files).
- **Always Free Services** – Over 65+ services that remain free permanently within monthly usage limits (e.g., Azure App Service, Azure Functions, Azure DevOps up to 5 users).

🔹 **Cost Management & Budgets**
- **Cost Analysis** – Track your current spending and forecasted costs directly inside the Azure Portal.
- **Budgets** – Set a monthly spending limit (e.g., $10 or ₹500) to keep your lab usage under control.
- **Alerts** – Configure automated email notifications when spending reaches 50%, 80%, or 100% of your budget.
- **Resource Cleanup** – Always stop or delete unused Virtual Machines, Public IPs, and Resource Groups after practice sessions to avoid unexpected charges.

🔹 **Best Practices for Beginners**
- **Use a Dedicated Resource Group** – Put all practice lab resources inside one group (e.g., `rg-practice-lab`) so you can delete everything in a single click.
- **Choose Free-Tier Eligible Sizes** – Always select sizes like `Standard_B1s` when creating Virtual Machines.
- **Enable Auto-Shutdown** – Schedule your VMs to shut down automatically every night so they do not burn free hours.
