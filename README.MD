# ID Platform GCP Deployer

This project contains the deployment code and configuration to provision a standalone Identity (ID) Platform within a single Google Cloud Project.

## Architecture Components

The ID Platform infrastructure consists of the following core components:

1. **Google Kubernetes Engine (GKE)**
   - Hosts the core identity services, microservices, and APIs.
   - Provides scalable and resilient compute for containerized workloads.

2. **Virtual Machine (Compute Engine)**
   - Acts as a bastion host, administrative node, or runs legacy/specific workloads that require a dedicated VM environment.

3. **Database (Stateful Workload on GKE)**
   - Provides persistent storage for user identities, sessions, and platform configuration.
   - Deployed directly within GKE using StatefulSets, Persistent Volumes, and a Kubernetes Operator (e.g., Cassandra managed by K8ssandra). Runs on a dedicated, tainted GKE node pool to ensure performance and isolation.

## Prerequisites

- [Google Cloud SDK (gcloud)](https://cloud.google.com/sdk/docs/install) installed and configured.
- Appropriate IAM permissions on the target Google Cloud Project to provision GKE and Compute Engine resources.
- Terraform or other Infrastructure as Code tools (if applicable).

## Deployment

*(Add specific deployment instructions here, e.g., Terraform commands, gcloud scripts, etc.)*

## Components Detail

- **ID Platform Services**: Deployed and orchestrated on GKE.
- **Admin/Utility Services**: Accessible via the dedicated VM.
- **Data Layer**: Deployed as a containerized database (e.g., Cassandra) within GKE, utilizing GCP Local SSDs or Persistent Disks, and automated via a Kubernetes Operator.

## Cost & Effort Savings Analysis: Automated GKE vs. Manual VMs

By deploying the database as a stateful workload within GKE via an Operator instead of managing a separate manual VM cluster, significant engineering man-hours are saved.

### Scenario A: Manual Deployment (VM Cluster + Manual App Deploy)
*   **Initial Setup (Day 1):** ~28 - 44 hours (Provisioning VMs, configuring networks, installing DB clusters, deploying apps).
*   **Ongoing Maintenance (Day 2 / Year 1):** ~192 hours/year (Manual OS patching, DB upgrades, scaling, backups).
*   **Total Year 1 Effort:** **~228 hours**

### Scenario B: Automated Deployment (GKE + DB Operator via IaC)
*   **Initial Setup (Day 1):** ~13 - 21 hours (Writing Terraform for GKE and Helm charts/Manifests for the apps and Database Operator).
*   **Ongoing Maintenance (Day 2 / Year 1):** ~48 hours/year (Automated node upgrades, automated DB backups/repairs via Operator).
*   **Total Year 1 Effort:** **~65 hours**

### Estimated Total Savings (Per Environment)
*   **Man-Hours Saved:** **~163 Engineering Hours / Year** (Over 70% reduction in operational toil).
*   **Financial Impact:** At an assumed fully-loaded cost of $100/hr, this represents roughly **$16,300 in savings per environment** deployed in the first year alone. These savings compound when standing up identical Staging, QA, or UAT environments.
