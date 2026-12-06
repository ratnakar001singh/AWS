# AWS Cloud Architecture & Hands-On Projects

This repository contains my hands-on AWS infrastructure implementations, architecture diagrams, security configurations, and incident troubleshooting reports.

## Projects

### 1. [Project-VPC](./Project-VPC) — Multi-Region Enterprise VPC Architecture (SecureBank)
* **Architecture:** Designed and deployed a segmented production VPC (`10.0.0.0/16`, `eu-north-1`) across multiple Availability Zones with public and private subnets, an Internet Gateway, and a Regional NAT Gateway.
* **Security & Monitoring:** Implemented stateful Security Groups, stateless Network ACLs (NACLs), and VPC Flow Logs streamed to CloudWatch (`ACCEPT` and `REJECT` traffic analysis).
* **Cross-Region Connectivity:** Configured VPC Peering between Stockholm (`eu-north-1`, `10.0.0.0/16`) and Mumbai (`ap-south-1`, `10.20.0.0/16`) for private-to-private instance communication.

### 2. [Project-Auto-Scaling](./Project-Auto-Scaling) — Auto-Scaling E-Commerce Infrastructure (ShopSmart)
* **Golden AMI & Storage:** Built a custom Ubuntu + Nginx Golden AMI (`shopsmart-ami-v1`) and validated EBS volume persistence and snapshots.
* **High Availability & Load Balancing:** Deployed an internet-facing Application Load Balancer (`shopsmart-alb`) across two Availability Zones routing HTTP traffic to private EC2 instances via `shopsmart-tg`.
* **Auto Scaling & Alerting:** Configured an Auto Scaling Group (`Min: 2, Desired: 2, Max: 4`) with a Target Tracking CPU scaling policy, ELB health checks, and Amazon SNS email notifications.
