# AWS Cloud Architecture & Hands-On Projects

This repository showcases my hands-on AWS cloud infrastructure implementations, architecture diagrams, security configurations, and troubleshooting reports.

## Projects

### 1. [01 - AWS Secure Multi-Tier Network Architecture](./01%20-%20AWS%20Secure%20Multi-Tier%20Network%20Architecture)
* **Architecture:** Designed and deployed a segmented production VPC (`10.0.0.0/16`) across multiple Availability Zones with public and private subnets, an Internet Gateway, and a Regional NAT Gateway.
* **Security & Monitoring:** Configured stateful Security Groups, stateless Network ACLs (NACLs), and VPC Flow Logs streamed to CloudWatch (`ACCEPT` and `REJECT` traffic analysis).
* **Cross-Region Peering:** Connected Stockholm (`eu-north-1`) and Mumbai (`ap-south-1`) VPCs via VPC Peering for private-to-private communication.

### 2. [02 - AWS EC2 Project Highly Available Web Application](./02%20-%20AWS%20EC2%20Project%20Highly%20Available%20Web%20Application)
* **Golden AMI & Storage:** Built a custom Ubuntu + Nginx Golden AMI (`shopsmart-ami-v1`) and verified EBS volume persistence and snapshots.
* **High Availability & Load Balancing:** Deployed an internet-facing Application Load Balancer (`shopsmart-alb`) across two Availability Zones routing HTTP traffic to private EC2 instances via `shopsmart-tg`.
* **Auto Scaling & Alerting:** Configured an Auto Scaling Group (`Min: 2, Desired: 2, Max: 4`) with a Target Tracking CPU scaling policy, ELB health checks, and Amazon SNS email alerts.

### 3. [03 - AWS S3 Project Secure Document Storage and Disaster](./03%20-%20AWS%20S3%20Project%20Secure%20Document%20Storage%20and%20Disaster)
* **Storage Segmentation & Lifecycle:** Architected isolated buckets for production documents (`eu-north-1`), static website hosting, audit logging, and Object Lock WORM compliance, with versioning recovery and prefix-based lifecycle transitions (`incoming/` 7-day expiration, `archive/` 30-day transition to Glacier Flexible Retrieval).
* **Zero-Trust Security & Access:** Enforced Block Public Access, SSE-KMS (`aws/s3`) encryption with S3 Bucket Keys, least-privilege IAM/Bucket policies, scoped S3 Access Points (`docuvault-app-ap`), CORS, and time-limited Pre-Signed URLs.
* **Cross-Region Disaster Recovery & Auditing:** Configured Cross-Region Replication (CRR) to Mumbai (`ap-south-1`) for KMS-encrypted objects, alongside S3 Server Access Logging, CloudTrail Event History, and CloudWatch Request Metrics.

### 4. [04 - AWS MULTI-VPC NETWORKING, VPC PEERING, JUMP SERVER AND DATABASE CONNECTIVITY](./04%20-%20AWS%20MULTI-VPC%20NETWORKING%2C%20VPC%20PEERING%2C%20JUMP%20SERVER%20AND%20DATABASE%20CONNECTIVITY)
* **Multi-VPC Isolation & Peering:** Connected separate Application and Database VPCs across regions using VPC Peering and custom route tables.
* **Secure Access & Private RDS:** Deployed a Bastion Host for administrative jump access, a NAT Gateway for private outbound package updates, and a private Amazon RDS MySQL database (`TCP 3306`) restricted strictly to application security groups.
