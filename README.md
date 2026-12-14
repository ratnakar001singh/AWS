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

### 3. 03 - AWS S3 Project Secure Document Storage and Disaster *(In Progress)*
* **Enterprise Storage & DR:** Implementing S3 bucket segmentation, versioning recovery, lifecycle storage-class transitions, SSE-KMS encryption, pre-signed URLs, static website hosting, Cross-Region Replication (CRR), and Object Lock.

### 4. [04 - AWS MULTI-VPC NETWORKING, VPC PEERING, JUMP SERVER AND DATABASE CONNECTIVITY](./04%20-%20AWS%20MULTI-VPC%20NETWORKING%2C%20VPC%20PEERING%2C%20JUMP%20SERVER%20AND%20DATABASE%20CONNECTIVITY)
* **Multi-VPC Isolation & Peering:** Connected separate Application and Database VPCs across regions using VPC Peering and custom route tables.
* **Secure Access & Private RDS:** Deployed a Bastion Host for administrative jump access, a NAT Gateway for private outbound package updates, and a private Amazon RDS MySQL database (`TCP 3306`) restricted strictly to application security groups.
