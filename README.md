# azure-enterprise-storage-lifecycle-lab

## Business Problem
Unmanaged cloud storage creates two major operational risks: escalating storage costs from keeping stale data in hot tiers, and data loss from accidental overwrites or deletions. This project demonstrates how to configure a secure, cost-optimized Azure Blob Storage environment with automated tiering and recovery controls.

## Architecture & Configuration
* **Storage Account:** Standard performance (`stentdatalab2026`) with private departmental containers (`finance-reports`, `hr-records`).
* **Data Protection:** Enabled **Blob Versioning** and 7-day **Soft Delete** for both blobs and containers.
* **Cost Optimization:** Configured an automated **Lifecycle Management Policy** targeting `finance-reports/` to transition blobs from **Hot → Cool (30 days) → Cold (90 days)**.
* **Infrastructure as Code:** Exported the policy definition to [`lifecycle-policy.json`](./lifecycle-policy.json).

## Key Learnings & Real-World Troubleshooting
* **Versioning + Soft Delete Recovery Behavior:** When both features are enabled, clicking *Undelete* restores previous blob versions rather than automatically restoring the active file. To make the file visible under active blobs again, the restored version must be promoted using **Make current version**.
* **Storage Tier & Redundancy Constraints:** Azure restricts the *Archive* tier depending on storage redundancy (e.g., ZRS/GZRS). Adapted the 90-day retention rule to use the **Cold** tier, lowering storage costs while keeping data online without rehydration delays.
* **FinOps & Cleanup:** Configured Subscription-level Cost Anomaly Alerts prior to deployment and deleted the entire Resource Group (`rg-enterprise-storage-lab`) immediately after validation to maintain zero ongoing charges.

## Implementation Proof

### 1. Storage Account Overview
![Storage Overview](screenshots/01-Storage-Overview.png)

### 2. Data Protection (Versioning & 7-Day Soft Delete)
![Data Protection](screenshots/02-Data-Protection.png)

### 3. Private Departmental Containers
![Data Storage Containers](screenshots/03-DataStorage-Containers.png)

### 4. Overwrite Recovery via Blob Versioning
![Blob Versioning](screenshots/04-Blob-Versioning.png)

### 5. Accidental Deletion Recovery via Soft Delete
![Soft Delete Recovery](screenshots/05-Soft-Delete-Recovery.png)

### 6. Automated Lifecycle Management Policy
![Lifecycle Policy](screenshots/06-Lifecycle-Policy.png)
