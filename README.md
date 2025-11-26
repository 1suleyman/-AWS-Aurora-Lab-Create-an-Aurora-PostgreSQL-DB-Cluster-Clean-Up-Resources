# 🐬 AWS Aurora Lab — Create an Aurora PostgreSQL DB Cluster & Clean Up Resources

In this lab, I learned how to **create an Aurora PostgreSQL DB cluster, understand Aurora’s capabilities, retrieve cluster endpoints, identify ports, and delete Aurora resources correctly**.

---

## 📋 Lab Overview

**Goal:**

* Understand what Amazon Aurora is
* Create an Aurora PostgreSQL DB cluster
* Configure DB instance class, storage configuration, monitoring options
* Identify writer endpoint and port
* Delete the writer instance and Aurora cluster correctly

**Learning Outcomes:**

* Understand Aurora as a high-performance, managed database engine
* Deploy an Aurora PostgreSQL cluster using AWS Console
* Identify Aurora-specific endpoints (cluster + instance)
* Recognize Aurora’s compatibility with MySQL and PostgreSQL
* Clean up Aurora resources safely to avoid extra charges

---

## 🛠 Step-by-Step Journey

### **Step 1 — Log Into AWS Console**

Logged into the AWS Management Console using provided lab credentials.
Region: **US East (N. Virginia)**.

---

### **Step 2 — What is Amazon Aurora? (Theory Review)**

Aurora is:

✔ A fully managed relational database engine by AWS
✔ Compatible with **MySQL and PostgreSQL**
✔ Designed to combine commercial-grade performance with open-source simplicity
✔ Up to **5× faster than MySQL** and **3× faster than PostgreSQL**
✔ Works with existing MySQL/PostgreSQL tools and applications

This makes Aurora ideal for performance-critical, cloud-native workloads.

---

### **Step 3 — Create an Aurora PostgreSQL DB Cluster**

Navigated to:

**RDS → Create Database → Standard Create → Engine: Amazon Aurora**

**Configuration Details:**

| Setting              | Value                           |
| -------------------- | ------------------------------- |
| Engine               | Aurora PostgreSQL               |
| Template             | Dev/Test                        |
| Cluster Identifier   | `my-aurora-db`                  |
| Master Username      | `postgres`                      |
| Password             | Auto-generated                  |
| Instance Class       | Burstable (db.t3.medium)        |
| Storage              | Aurora Standard                 |
| Multi-AZ             | Do not create an Aurora Replica |
| Performance Insights | Disabled                        |
| Enhanced Monitoring  | Disabled                        |
| Encryption           | Disabled                        |
| Other Settings       | Default                         |

Clicked **Create Database**.

Saved the **master username** and **auto-generated password** for later.

---

### **Step 4 — Confirm Supported Aurora Engines**

Aurora supports these two engines:

1. **MySQL-compatible**
2. **PostgreSQL-compatible**

Correct answer entered.

---

### **Step 5 — Wait for Cluster to Become Available**

Watched the cluster and writer instance transition through:

```
Creating → Backing-up → Available
```

Once the writer instance was available, moved on to the next step.

---

### **Step 6 — Retrieve Port and Writer Endpoint**

Clicked on **my-aurora-db** and viewed instance details.

**Aurora Writer Port:**

```
5432
```

**Aurora Writer Endpoint:**

```
my-aurora-db.cluster-xxxxxxxxxx.us-east-1.rds.amazonaws.com
```

This endpoint is used for **write operations** (and often reads unless you add replicas).

---

### **Step 7 — Delete Aurora Resources (Cleanup)**

Important rule from Aurora:

➡️ **You must delete the writer instance BEFORE deleting the Aurora cluster.**

Performed cleanup:

1. Selected writer instance
2. Actions → **Delete**
3. Confirmed deletion with:

   ```
   delete me
   ```
4. Once writer was removed → deleted the Aurora cluster

All resources successfully deleted.

---

## 💡 Notes / Tips

* Aurora clusters contain a **cluster volume** + multiple DB instances
* Always delete **instances first**, then delete the **cluster**
* Writer/Reader endpoints simplify app failover
* Aurora delivers enterprise performance at a lower cost than traditional databases
* Autoscaling storage grows up to 128TB automatically

---

## 📌 Lab Summary

| Step                             | Status | Key Takeaways                                        |
| -------------------------------- | ------ | ---------------------------------------------------- |
| Learn Aurora basics              | ✅      | High-performance, MySQL/PostgreSQL-compatible engine |
| Create Aurora PostgreSQL cluster | ✅      | Cluster + writer instance deployed                   |
| Capture port + endpoint          | ✅      | Port 5432, writer endpoint recorded                  |
| Delete writer instance           | ✅      | Must be deleted before cluster                       |
| Delete cluster                   | ✅      | Resources fully cleaned up                           |

---

## 🔗 References

* [Amazon Aurora Overview](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-introduction.html)
* [Aurora PostgreSQL Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html)
* [Deleting Aurora Clusters](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-deleting.html)
