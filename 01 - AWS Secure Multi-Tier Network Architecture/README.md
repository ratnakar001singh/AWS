# SecureBank — Multi-Tier Enterprise VPC Architecture

## Problem Statement & Requirements
Build a segmented, production-grade AWS network environment for a financial application that isolates public entry points from private backend servers, provides controlled outbound internet access for updates, logs network traffic for security auditing, and enables private cross-region connectivity.

## Architecture & Implementation
* **VPC & Subnet Segmentation:** Created a `10.0.0.0/16` VPC in Stockholm (`eu-north-1`) divided across multiple Availability Zones into public subnets (for the Bastion Host and NAT Gateway) and private subnets (for backend servers).
* **Routing & Internet Access:** Attached an Internet Gateway for public subnet traffic and configured a Regional NAT Gateway so private instances can download updates without exposing inbound public IPs.
* **Defense-in-Depth Security:** Layered stateful Security Groups with stateless Network ACLs (NACLs) to enforce strict port and protocol rules.
* **Observability:** Enabled VPC Flow Logs streamed to Amazon CloudWatch to inspect and verify `ACCEPT` and `REJECT` network traffic.
* **Cross-Region VPC Peering:** Established VPC Peering between Stockholm (`10.0.0.0/16`) and Mumbai (`10.20.0.0/16`) with updated route tables for private-to-private server communication.

## Deliverables
Full architecture diagrams, subnet/route-table mappings, Security Group/NACL rule tables, Flow Log captures, and incident troubleshooting reports are available in the uploaded PDF inside this folder.
