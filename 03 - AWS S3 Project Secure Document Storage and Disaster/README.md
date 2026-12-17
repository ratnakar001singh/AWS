# DocuVault — Enterprise Document Storage & Disaster Recovery Platform (Amazon S3)

## Problem Statement & Requirements
Design and implement a secure, compliant, and cost-optimized enterprise document storage platform on Amazon S3 that separates public web assets from private documents, enforces encryption and least-privilege access, automates data lifecycle tiering, and provides cross-region disaster recovery.

## Architecture & Implementation
* **Multi-Bucket Isolation:** Separated workloads across dedicated buckets in Stockholm (`eu-north-1`) for private production storage (`docuvault-prod-rs001`), public static website hosting (`docuvault-site-rs001`), centralized server access logs (`docuvault-audit-rs001`), and Object Lock WORM compliance (`docuvault-worm-test-rs001`).
* **Versioning & Lifecycle Automation:** Enabled S3 Versioning to recover from accidental deletions (delete marker removal) and configured prefix-based lifecycle rules (`incoming/` expiring after 7 days; `archive/` transitioning to Glacier Flexible Retrieval after 30 days).
* **Encryption & Scoped Access Control:** Applied SSE-KMS (`aws/s3`) default encryption with S3 Bucket Keys, least-privilege IAM and Bucket policies, an S3 Access Point (`docuvault-app-ap`) scoped strictly to `documents/*`, CORS rules, and time-limited Pre-Signed URLs.
* **Cross-Region Replication (CRR) & Observability:** Replicated versioned, KMS-encrypted objects asynchronously to Mumbai (`ap-south-1`, `docuvault-dr-rs001`) and monitored activity via Server Access Logging, CloudTrail Event History, EventBridge, and CloudWatch Request Metrics.

## Deliverables
Multi-region architecture diagram, bucket inventory matrix, IAM/Bucket/Access Point JSON policies, versioning/pre-signed URL/lifecycle proofs, CRR verification, logging/metrics captures, DR runbook (RPO/RTO), KMS replication incident report, and cost-optimization proposal are available in the uploaded PDF inside this folder.
