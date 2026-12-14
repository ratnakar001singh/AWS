# Multi-VPC Networking, VPC Peering, Bastion Host & Private RDS Connectivity

## Problem Statement & Requirements
Isolate an organization's Application Department and Database Department into separate VPC networks while enabling secure administrative jump access, outbound package updates for private servers, and private relational database connectivity without exposing the database to the internet.

## Architecture & Implementation
* **Independent VPCs & Peering:** Created separate non-overlapping VPCs (`10.0.0.0/16` and `10.20.0.0/16`) connected via VPC Peering with explicit cross-VPC route table entries.
* **Bastion Host & Private Compute:** Deployed a public Bastion Host restricted to administrative SSH access (`Port 22`) as the sole entry point to private EC2 instances.
* **NAT Gateway:** Configured a NAT Gateway in the public subnet so private instances can reach external repositories (`apt`) for software installation while remaining unreachable from the internet.
* **Private Amazon RDS MySQL:** Deployed an RDS MySQL instance inside a Multi-AZ DB Subnet Group (`Public access: No`) protected by a dedicated database Security Group (`db-sg`) allowing `TCP 3306` exclusively from the application tier.

## Deliverables
Network architecture diagrams, VPC/Peering/NAT configurations, Bastion jump-host proofs, MySQL database/table query outputs, and outbound Security Group troubleshooting notes are available in the uploaded PDF inside this folder.
