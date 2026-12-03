# Highly Available Web Application on AWS

A highly available web application deployed on AWS using an internet-facing Application Load Balancer (ALB), two Amazon EC2 instances, and Nginx. This project demonstrates traffic distribution across Availability Zones, target health monitoring, and continued application availability during a backend failure.

**Internship:** IT Simplera · Week 02  
**Author:** Muhammad Haseeb Akhtar · [SkyInfra](https://github.com/SkyInfra)

**Live application:** [Open the web application](http://HA-Web-ALB-252883399.ap-south-1.elb.amazonaws.com)

## Project overview

The application runs on two EC2 instances in separate Availability Zones in the AWS Mumbai Region (`ap-south-1`). An Application Load Balancer receives HTTP requests and forwards them to a target group containing both instances. The ALB uses health checks to identify healthy targets and routes traffic only to healthy instances.

## Architecture

```mermaid
flowchart TB
    U[Internet users] -->|HTTP :80| ALB[Application Load Balancer<br/>HA-Web-ALB]
    ALB --> TG[Target Group<br/>HA-Web-TG]
    subgraph VPC["project-vpc · 10.0.0.0/16"]
      subgraph AZ1["Availability Zone · ap-south-1a"]
        S1["Public subnet<br/>10.0.0.0/20"]
        EC1["EC2 · HA-Web-Server-1<br/>Nginx · HTTP :80"]
        S1 --> EC1
      end
      subgraph AZ2["Availability Zone · ap-south-1b"]
        S2["Public subnet<br/>10.0.16.0/20"]
        EC2["EC2 · HA-Web-Server-2<br/>Nginx · HTTP :80"]
        S2 --> EC2
      end
    end
    TG --> EC1
    TG --> EC2
```

The ALB is deployed across public subnets in both Availability Zones. Both EC2 instances are registered in the same target group. When a target becomes unhealthy, the ALB stops routing new requests to it and continues using healthy targets.

## AWS infrastructure

| Component | Configuration |
|---|---|
| AWS Region | Asia Pacific (Mumbai), `ap-south-1` |
| VPC | `project-vpc` · `10.0.0.0/16` |
| Availability Zones | `ap-south-1a`, `ap-south-1b` |
| Public subnet 1 | `10.0.0.0/20` |
| Public subnet 2 | `10.0.16.0/20` |
| Load balancer | `HA-Web-ALB` · internet-facing · HTTP :80 |
| Target group | `HA-Web-TG` · HTTP :80 · health check `/` |
| Web server 1 | `HA-Web-Server-1` · `t3.micro` · Nginx |
| Web server 2 | `HA-Web-Server-2` · `t3.micro` · Nginx |

## Network security

- The ALB security group allows inbound HTTP traffic on port 80.
- The EC2 security group allows inbound HTTP on port 80 only from the ALB security group.
- The target group performs HTTP health checks on the root path (`/`).
- Backend instances are not exposed directly to unrestricted inbound HTTP traffic.

## Implementation

1. Created a VPC with two public subnets in separate Availability Zones.
2. Configured security groups for the ALB and backend EC2 instances.
3. Launched two EC2 instances and installed Nginx.
4. Configured the web pages to identify the responding backend server.
5. Created the target group and registered both EC2 instances.
6. Deployed an internet-facing ALB across both public subnets and configured its HTTP listener to forward traffic to the target group.
7. Verified application access through the ALB DNS endpoint and checked target health.
8. Tested failover by stopping Nginx on one instance, confirming the application remained available through the healthy instance, and restoring the stopped service.

## Validation results

- [x] Both EC2 instances registered in the target group.
- [x] ALB HTTP listener forwards requests to `HA-Web-TG`.
- [x] Application reachable through the ALB DNS endpoint.
- [x] Backend HTTP access restricted to the ALB security group.
- [x] Controlled unhealthy-target and recovery behavior tested.

## Project evidence

The repository is organized to keep implementation evidence alongside the assignment documentation.

| Directory | Contents |
|---|---|
| `architecture/` | Exported SVG architecture diagram |
| `screenshots/` | AWS configuration, target health, security groups, application, and failover evidence |
| `docs/` | Supporting technical notes and report |

*Add the exported SVG and screenshots to these folders, then link or embed them here using their repository-relative paths.*

## Cost awareness and cleanup

The Application Load Balancer and running EC2 instances can incur AWS charges. Review the deployed resources after the assessment and remove resources that are no longer required. Confirm dependencies before deleting networking or load-balancing components.

## About this repository

This project is part of the [IT Simplera Internship](https://github.com/SkyInfra/IT-Simplera-Internship), a collection of hands-on cloud and DevOps assignments.

**GitHub:** [SkyInfra](https://github.com/SkyInfra)
