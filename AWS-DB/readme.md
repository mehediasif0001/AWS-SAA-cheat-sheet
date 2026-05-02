AWS SAA — Database Section 🗄️
চলো শুরু করি একটা একটা করে সার্ভিস দিয়ে। প্রথমটা দিচ্ছি:

🔴 Amazon RDS (Relational Database Service)
📌 Basic Concept
RDS হলো AWS-এর managed relational database service। তুমি নিজে EC2-তে MySQL install করলে সব manage করতে হয় — কিন্তু RDS-এ AWS নিজেই patching, backups, replication, failover সব handle করে।
Supported Engines:

MySQL
PostgreSQL
MariaDB
Oracle
Microsoft SQL Server
Amazon Aurora (AWS-এর নিজস্ব — আলাদা সার্ভিস হিসেবে পরে আসবে)


🏗️ Architecture — Deep Dive
RDS Instance Types
db.t3.micro   → Dev/Test (Burstable)
db.m5.large   → General Purpose
db.r5.large   → Memory Optimized (Heavy queries)
db.x1e.32xlarge → Highest memory
Storage Types
TypeUse CaseIOPSgp2 (General Purpose SSD)Default, most workloads3 IOPS/GB, burst to 3000gp3gp2 এর নতুন version, সস্তা3000 baseline, max 16000io1 (Provisioned IOPS)High performance, critical DB64000 max IOPSMagneticLegacy, avoidকম performance

⚠️ SAA Trick: gp2 তে storage বাড়ালে IOPS automatically বাড়ে। কিন্তু storage autoscaling enable করলে RDS নিজেই threshold পেরিয়ে গেলে scale করে — কিন্তু scale down হয় না কখনো!


🔁 RDS Multi-AZ — Reliability এর Core
                    ┌─────────────────────┐
                    │   Route 53 / CNAME  │
                    │  (DNS Endpoint)     │
                    └──────────┬──────────┘
                               │
              ┌────────────────▼───────────────┐
              │         PRIMARY RDS             │
              │      (AZ: ap-south-1a)         │
              │   Handles READ + WRITE         │
              └────────────────┬───────────────┘
                               │ Synchronous Replication
                               │ (Block-level)
              ┌────────────────▼───────────────┐
              │         STANDBY RDS             │
              │      (AZ: ap-south-1b)         │
              │   No traffic (not readable!)   │
              └────────────────────────────────┘
Key Points:

Synchronous replication — Primary লিখলে Standby-তেও একসাথে লেখা হয়
Standby readable না — শুধু failover এর জন্য
Failover time: 60-120 seconds (DNS switches automatically)
Failover triggers: AZ failure, DB crash, manual reboot with failover, storage failure
Endpoint change হয় না — DNS same থাকে, আন্ডারে IP change হয়


⚠️ SAA Trick: Multi-AZ is for Availability (HA), NOT for performance/scaling!


📖 RDS Read Replicas — Performance Scaling
              ┌─────────────────────┐
              │    PRIMARY RDS      │
              │  (Read + Write)     │
              └─────┬───────┬───────┘
                    │       │  Asynchronous Replication
          ┌─────────▼─┐  ┌──▼──────────┐
          │  Read      │  │  Read       │
          │  Replica 1 │  │  Replica 2  │
          │  (Same AZ) │  │  (Diff AZ)  │
          └────────────┘  └─────────────┘
                                │
                    ┌───────────▼──────────┐
                    │   Read Replica 3     │
                    │  (Different Region!) │
                    └──────────────────────┘
Key Points:

Asynchronous replication → slight lag সম্ভব (replication lag)
Max 5 Read Replicas per RDS instance
Read Replica কে promote করা যায় → standalone DB হয়ে যায়
Cross-region Read Replica possible → Disaster Recovery এর জন্য
Read Replica এর আলাদা endpoint থাকে

Pricing Gotcha:

Same AZ Read Replica → free data transfer
Cross-AZ Read Replica → data transfer cost আছে
Cross-Region → data transfer cost আছে


⚠️ SAA Trick: Read Replica কে Multi-AZ বানানো যায়! তাহলে Read Replica নিজেও HA পায়।


🔐 RDS Security
Encryption
At Rest:
├── AWS KMS (AES-256)
├── Enable করতে হয় creation time এ
├── Encrypted instance এর Read Replica ও encrypted
├── Unencrypted → Encrypted: Snapshot নাও → Copy with encryption → Restore
└── DB Snapshot ও encrypt হয়

In Transit:
└── SSL/TLS certificates (force SSL with parameter group)
Network Security
VPC
└── Private Subnet (RDS should NEVER be in public subnet!)
    └── Security Group
        └── Allow only App Server SG (not 0.0.0.0/0!)
IAM Authentication

Password-based (default)
IAM Database Authentication — EC2/Lambda IAM role দিয়ে login, password লাগে না
Supports: MySQL, PostgreSQL


⚠️ SAA Trick: Encrypted RDS এর snapshot অন্য account এ share করতে হলে custom KMS key দরকার — AWS managed key দিয়ে share হয় না!


💾 RDS Backup & Restore
Automated Backups

Daily full backup (maintenance window এ)
Transaction logs every 5 minutes → Point-in-Time Recovery (PITR)
Retention: 1-35 days (default 7)
Stored in S3 (তুমি দেখতে পাবে না)
Restore = নতুন DB instance তৈরি হয়

Manual Snapshots

তুমি নিজে নাও
Retention: indefinitely (তুমি delete না করা পর্যন্ত)
Cross-region copy করা যায়
RDS delete করলেও snapshot থাকে (automated backup থাকে না)


⚠️ SAA Trick: RDS delete করার সময় final snapshot নেওয়ার option আসে। automated backup কিন্তু delete হয়ে যায়!


⚙️ RDS Parameter Groups & Option Groups
Parameter Group:

DB engine এর configuration (e.g., max_connections, innodb_buffer_pool_size)
Static parameter → reboot লাগে
Dynamic parameter → reboot লাগে না

Option Group:

Additional features (e.g., Oracle TDE, SQL Server Backup/Restore to S3)


🔄 RDS Proxy
Lambda Functions (thousands!)
        │
        ▼
   RDS Proxy          ← Connection Pooling
        │
        ▼
   RDS Instance
কেন দরকার?

Lambda function প্রতিটা invocation এ নতুন DB connection খোলে → connection exhaustion
RDS Proxy connections pool করে রাখে
Failover time 66% কমে (connection maintain করে রাখে)
IAM authentication enforce করতে পারে
Secrets Manager integration আছে


⚠️ SAA Trick: Lambda + RDS combination দেখলেই → RDS Proxy মনে রাখো!


🌍 Multi-Region Architecture with RDS
Region: us-east-1 (Primary)          Region: eu-west-1 (DR)
┌─────────────────────┐              ┌─────────────────────┐
│  RDS Primary        │──────────────▶ RDS Read Replica    │
│  Multi-AZ enabled   │  Async Repl  │  (can be promoted)  │
└─────────────────────┘              └─────────────────────┘
Disaster Recovery Strategy:

RTO (Recovery Time Objective) → Promote করতে কত সময়?
RPO (Recovery Point Objective) → Async replication lag কতটুকু?


🔗 Multi-Service Integration Flows
Flow 1: Web App + RDS + ElastiCache
User Request
    │
    ▼
ALB (Application Load Balancer)
    │
    ▼
EC2 / ECS (App Layer)
    │
    ├──→ ElastiCache (Redis)  ← Cache hit? Return fast!
    │         │ Cache miss?
    │         ▼
    └──→ RDS Read Replica  ← Read queries
    │
    └──→ RDS Primary  ← Write queries
Flow 2: Serverless + RDS
API Gateway
    │
    ▼
Lambda
    │
    ▼
RDS Proxy  ← Connection pooling
    │
    ▼
RDS (MySQL/PostgreSQL)
    │
    └── Secrets Manager (credentials store করে)
Flow 3: RDS Backup to S3 + Analytics
RDS
 │ Export snapshot
 ▼
S3 (Parquet format)
 │
 ▼
Athena / Redshift Spectrum (Query directly)

🏛️ AWS Well-Architected Pillars — RDS
1️⃣ Operational Excellence

Automated backups + PITR enable করো
Enhanced Monitoring (1-60 sec granularity, OS-level metrics)
Performance Insights — DB load দেখো, slow queries identify করো
CloudWatch Alarms for FreeStorageSpace, CPUUtilization, DatabaseConnections
Event Notifications via SNS (failover, backup complete etc.)

2️⃣ Security

RDS private subnet এ রাখো — public access = NO
Security Groups — only app layer SG allow করো
Encryption at rest (KMS) + in transit (SSL/TLS)
IAM Database Authentication — password rotation ছাড়া
Secrets Manager — automatic credential rotation
VPC Security — no direct internet access
Audit logs → CloudWatch Logs এ send করো

3️⃣ Reliability

Multi-AZ deployment — automatic failover
Read Replicas — read load distribute করো
Cross-region Read Replica — regional disaster recovery
Storage Autoscaling — disk full হওয়া prevent করো
Backup retention 7-35 days রাখো
RDS Proxy — failover এর সময় connection loss কমায়

4️⃣ Performance Efficiency

Right-sizing — db.t3 vs db.m5 vs db.r5 workload অনুযায়ী
Read Replicas — read-heavy workload scale করো
ElastiCache সামনে রাখো — DB query কমাও
gp3 storage — gp2 এর চেয়ে cost-effective, better baseline
io1 — IOPS-intensive workload (OLTP, high transaction)
Performance Insights দিয়ে bottleneck find করো
Connection pooling via RDS Proxy

5️⃣ Cost Optimization

Reserved Instances (1 or 3 year) — On-demand এর চেয়ে 40-60% সস্তা
Dev/Test — Single-AZ, db.t3 use করো
Storage Autoscaling — over-provision করো না
gp3 > gp2 (same performance, কম cost)
Snapshot lifecycle policy — পুরোনো snapshot delete করো
Read Replica same AZ এ রাখো — cross-AZ data transfer cost বাঁচাও
Stop RDS (up to 7 days) — dev environment এ রাত্রে বন্ধ করো

6️⃣ Sustainability

Right-sizing — অপ্রয়োজনীয় বড় instance avoid করো
Multi-AZ same region এ রাখো — unnecessary data transfer কমাও
Aurora Serverless consider করো — idle time এ resource use নেই
Graviton (arm64) instances — db.m6g, db.r6g → ৪০% better price/performance, কম energy


🎯 SAA Exam — Tricky Scenarios
ScenarioAnswer"Read performance বাড়াতে হবে"Read Replica add করো"HA দরকার, single point of failure নেই"Multi-AZ enable করো"Lambda + RDS = too many connections"RDS Proxy use করো"Unencrypted RDS কে encrypted করতে হবে"Snapshot → encrypted copy → restore"RDS delete করলেও data রাখতে হবে"Manual snapshot নাও আগে"Cross-region DR দরকার, কম RPO"Cross-region Read Replica"DB credentials securely manage করতে হবে"Secrets Manager + auto rotation"OS level metrics দরকার RDS এর"Enhanced Monitoring"SQL query কোনটা slow"Performance Insights"Multi-AZ standby কি readable?"না! শুধু failover এর জন্য"Maintenance window এ কি downtime হয়?"Multi-AZ = no downtime, Single-AZ = yes"Storage কমানো যাবে RDS এ?"না! শুধু বাড়ানো যায়
