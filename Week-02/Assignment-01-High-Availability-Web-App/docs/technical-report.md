# Technical Report — Week 02
## Deploy a Highly Available Web Application on AWS

**Student:** Muhammad Haseeb Akhtar  
**Program:** IT Simplera — Cloud Computing AWS  
**Report prepared:** 03 December 2026  
**AWS Region:** Asia Pacific (Mumbai), ap-south-1

## 1. Objective

The objective was to deploy a web application on two EC2 instances in separate Availability Zones and expose it through an internet-facing Application Load Balancer. The implementation demonstrates target health checks, traffic distribution, controlled unhealthy-target behavior, recovery, and backend network restrictions.

## 2. Implemented design

The lab uses the project-vpc VPC (10.0.0.0/16) with two public subnets: 10.0.0.0/20 in ap-south-1a and 10.0.16.0/20 in ap-south-1b.

The internet-facing ALB HA-Web-ALB listens on HTTP port 80 and forwards requests to HA-Web-TG. The target group uses HTTP port 80 and health-check path /. The registered backends are HA-Web-Server-1 and HA-Web-Server-2, both running Nginx on t3.micro instances.

## 3. Request flow

1. A user sends an HTTP request to the ALB DNS endpoint.
2. The ALB listener forwards the request to HA-Web-TG.
3. The target group selects a healthy registered EC2 target.
4. Nginx serves the application page from the selected instance.

The application page is branded Nimbus Ops. Each backend was configured with an instance-specific identifier to distinguish which server handled a request.

## 4. Security-group design

The ALB security group HA-ALB-SG permits inbound HTTP port 80 from the internet. The backend security group HA-EC2-SG permits inbound HTTP port 80 only when the source is the ALB security group. This keeps direct public HTTP access to the backend instances restricted while allowing the load balancer to reach them.

## 5. Health-check and failover test

The target group checks the root path / over HTTP on port 80. The supplied evidence includes a target-group screenshot showing two registered targets in Healthy state; a target-group screenshot showing one target Unhealthy while the other remains Healthy; an application screenshot showing the Nimbus Ops site; and ALB listener and both security-group configuration screenshots.

The unhealthy-target scenario demonstrates the intended failover behavior: once a target fails its health checks, the ALB stops routing new requests to it and continues using the healthy target. After the Nginx service is restored and the target passes health checks, it can receive traffic again.

**Test evidence boundary:** The supplied screenshots do not include a dedicated repeated-request log or capture that visibly alternates between both backend identifiers. This report therefore does not claim that the screenshots independently prove round-robin distribution to each backend. Add that capture if requested during instructor review.

## 6. Design trade-off and deviation

The assignment asks students to prefer private application subnets and use Systems Manager or another approved secure administration method. This lab placed the EC2 instances in public subnets, but the backend application ingress remained restricted to the ALB security group. This simplified the lab network and avoided adding a NAT Gateway, but it is not equivalent to placing application instances in private subnets. A production design would normally place the application instances in private subnets and provide controlled outbound access as required.

## 7. Cost and cleanup

The Application Load Balancer and running EC2 instances can incur charges. After instructor verification, delete the ALB, then its target group, terminate the EC2 instances, and remove only those security groups and networking resources that are no longer in use. Confirm dependencies before deleting shared VPC resources.

## 8. Conclusion

The implementation provides an internet-facing ALB in front of two Nginx EC2 instances in separate Availability Zones. The submitted screenshots document the target-group healthy state, an unhealthy-target test, the ALB listener and security-group configuration, and the application page. The design demonstrates health-based routing and recovery while keeping backend HTTP ingress restricted to the ALB security group.
