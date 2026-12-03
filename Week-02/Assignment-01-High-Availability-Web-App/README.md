# Week 02 — Deploy a Highly Available Web Application

<sub>IT Simplera · Cloud Computing AWS · Individual hands-on assignment · Documentation prepared: 03 December 2026</sub>

A two-instance Nginx web application deployed in the AWS Mumbai Region and exposed through an internet-facing Application Load Balancer. The implementation demonstrates multi-AZ placement, target health checks, security-group source restriction and controlled unhealthy-target behavior.

**Author:** Muhammad Haseeb Akhtar · [SkyInfra](https://github.com/SkyInfra)  
**Live application:** [Open the application](http://HA-Web-ALB-252883399.ap-south-1.elb.amazonaws.com)

## 1. Assignment objective

Deploy a static or lightweight web application on two EC2 instances in separate Availability Zones. Users access the application through the ALB DNS name. The project demonstrates healthy targets, traffic distribution, a controlled unhealthy-target test, restoration, and secure backend access.

## 2. Architecture

![AWS high-availability architecture](./architecture/aws-ha-architecture.svg)

The deployment uses one VPC with two public subnets in separate Availability Zones. The internet-facing ALB listens on HTTP port 80 and forwards requests to the HA-Web-TG target group. The target group health-check path is /.

## 3. AWS resources

| Resource | Deployed configuration |
|---|---|
| Region | Asia Pacific (Mumbai), ap-south-1 |
| VPC | project-vpc, 10.0.0.0/16 |
| Availability Zones | ap-south-1a and ap-south-1b |
| Public subnet 1 | 10.0.0.0/20 |
| Public subnet 2 | 10.0.16.0/20 |
| Load balancer | HA-Web-ALB, internet-facing, HTTP :80 |
| Target group | HA-Web-TG, instance targets, HTTP :80, health check / |
| EC2 instance 1 | HA-Web-Server-1, t3.micro, Nginx, AZ ap-south-1a |
| EC2 instance 2 | HA-Web-Server-2, t3.micro, Nginx, AZ ap-south-1b |
| ALB security group | HA-ALB-SG |
| EC2 security group | HA-EC2-SG |

**Network design note:** The assignment recommends private application subnets where possible. This lab used public subnets for the EC2 instances, while restricting their application ingress to the ALB security group. This is a documented deviation from the preferred design, not a private-subnet deployment.

## 4. Implementation summary

1. Used the project-vpc network and two public subnets in separate Availability Zones.
2. Created an ALB security group allowing inbound HTTP on port 80.
3. Created an EC2 security group allowing inbound HTTP on port 80 only from HA-ALB-SG.
4. Launched two t3.micro EC2 instances and installed Nginx on each.
5. Configured the same Nimbus Ops web experience on both instances, with an instance-specific backend identifier.
6. Created HA-Web-TG, configured HTTP port 80 and the root path health check, and registered both instances.
7. Created the internet-facing HA-Web-ALB across both public subnets and configured its HTTP listener to forward to HA-Web-TG.
8. Opened the application using the ALB DNS name and performed a controlled Nginx stop/start test to observe target health and recovery.

## 5. Security controls

- HA-ALB-SG: inbound HTTP port 80 from 0.0.0.0/0 so internet users can reach the public load balancer.
- HA-EC2-SG: inbound HTTP port 80 sourced only from HA-ALB-SG.
- The backend application port is not opened to all internet sources.
- Do not commit AWS credentials, access keys, private keys, account-specific secrets or personal data.

## 6. Validation and evidence

The submitted evidence document contains screenshots for these checks:

| Evidence | What it demonstrates |
|---|---|
| Target group — healthy state | Both registered EC2 targets show Healthy. |
| Target group — unhealthy test | One target is shown Unhealthy while the other remains Healthy. |
| Application page | Nimbus Ops web application is served through the ALB endpoint. |
| ALB listener | HTTP listener forwards to the target group. |
| EC2 security group | Backend HTTP ingress is sourced from the ALB security group. |
| ALB security group | Public HTTP ingress to the load balancer. |
| Architecture SVG | VPC, AZs, subnets, ALB, target group, EC2 instances and failover flow. |

### Health-check and failover explanation

The target group sends HTTP health checks to path / on the registered instances over port 80. When Nginx is stopped on one instance, that target fails health checks and becomes Unhealthy. The ALB stops selecting that target for new requests and continues forwarding to the remaining healthy target. After Nginx is started again and health checks pass, the recovered instance returns to service.

**Evidence limitation:** The screenshots show the healthy target state and a one-unhealthy/one-healthy state. A separate repeated-request capture explicitly showing responses from both backend identifiers is not included in the supplied evidence set. Capture that test if the instructor expects standalone proof of request distribution to both backends.

## 7. Prerequisites and deployment outline

- An AWS account with permission to create VPC, EC2, security groups, target groups and an Application Load Balancer.
- A VPC with two suitable subnets in different Availability Zones.
- Two Linux EC2 instances with Nginx installed and a working application page.
- An ALB security group and a backend security group with the source relationship described above.
- A target group configured with the application's protocol, port and successful health-check path.

Deployment sequence: prepare networking → launch/configure both instances → configure security groups → create/register target group → create ALB and listener → validate health → test failover → restore both instances.

## 8. Cleanup

After instructor verification, remove billable resources in dependency order:

1. Delete the Application Load Balancer.
2. Delete the target group after it is no longer associated with the ALB.
3. Terminate the EC2 instances when no longer required.
4. Delete unused security groups and networking resources only after confirming that no other resources depend on them.

ALBs and running EC2 instances can incur charges. Confirm the lab budget and instructor approval before deployment and clean up temporary resources after assessment.

## 9. Submission checklist

- [x] Working application URL through the ALB DNS name.
- [x] Architecture diagram showing ALB, target group, EC2 instances and Availability Zones.
- [x] Target-health evidence.
- [x] ALB listener evidence.
- [x] Security-group evidence.
- [x] Controlled unhealthy-target evidence.
- [ ] Separate repeated-request evidence showing traffic reaching both backend identifiers, if required by the instructor.
- [x] Deployment, validation and cleanup documentation.
- [ ] Live demonstration to instructor.

## 10. Technical report

See [technical-report.md](./docs/technical-report.md) for the implementation narrative, design decisions, test observations and limitations.
