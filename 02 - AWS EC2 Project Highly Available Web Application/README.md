# ShopSmart — High Availability & Auto-Scaling Web Application

## Problem Statement & Requirements
Deploy a fault-tolerant e-commerce web tier capable of surviving server failures, balancing incoming traffic across Availability Zones, scaling automatically during CPU spikes, and alerting operations teams of scaling events.

## Architecture & Implementation
* **Custom Golden AMI & Storage:** Configured an Ubuntu web server with Nginx, validated persistent EBS volume mounting and snapshots, and baked a reusable Golden AMI (`shopsmart-ami-v1`).
* **Load Balancing:** Deployed an internet-facing Application Load Balancer (`shopsmart-alb`) across two public subnets, forwarding HTTP traffic to a Target Group (`shopsmart-tg`) with `/health` checks.
* **Auto Scaling & Self-Healing:** Configured an Auto Scaling Group (`Min: 2, Desired: 2, Max: 4`) spanning private subnets across two Availability Zones using a Launch Template (`shopsmart-lt-v1`), Target Tracking CPU scaling (`50%`), and ELB health check replacements.
* **Notifications:** Integrated Amazon SNS (`shopsmart-scaling-alerts`) to send real-time email alerts for instance launch and termination events.

## Deliverables
Architecture diagrams, AMI/Launch Template details, ALB load-balancing screenshots, scaling activity logs, SNS alert proofs, incident analysis, and an EC2 pricing comparison are available in the uploaded PDF inside this folder.
