# 06 — DevOps Interview Revision

[Back to index](README.md) | [Next: cost and cleanup](07-Cost-and-Cleanup.md)

## Quick definitions

| Question | Short interview answer |
|---|---|
| What is EC2? | On-demand compute capacity, usually virtual servers, with configurable CPU, RAM and networking. |
| What is an AMI? | Launchable machine image containing OS, software and block device configuration. |
| What is a Golden AMI? | A standardized, maintained image with required software and security configuration. |
| What is a Launch Template? | Versioned reusable instance launch configuration. |
| AMI vs Launch Template? | AMI defines software image; template defines launch settings. |
| AMI vs snapshot? | AMI is a launchable image; snapshot backs up volume data. |
| Ways to access EC2? | SSH, Instance Connect, Session Manager, bastion, Instance Connect Endpoint, RDP and Serial Console. |
| How do you access private EC2? | Session Manager with required connectivity, Instance Connect Endpoint, VPN/private network or bastion. |
| What is EBS? | Persistent block storage for EC2. |
| Can EBS exist without EC2? | Yes, an unattached volume persists and can incur charges. |
| Can EBS attach across AZs? | No; restore a snapshot as a volume in the destination AZ. |
| Stop vs terminate? | Stop preserves an EBS-backed instance and volumes; terminate removes the instance, with volume deletion according to settings. |
| What is ELB? | Managed traffic distribution across registered targets. |
| ALB vs NLB? | Layer 7 request routing vs Layer 4 connection routing. |
| What is GWLB? | Load balancer for virtual network security appliances. |
| What is CLB? | Previous-generation load balancer for legacy applications. |
| What is a target group? | Backends and associated forwarding/health settings. |
| Listener vs target group? | Listener accepts incoming connections; target group defines backend destinations. |
| ALB static IP? | Normally use DNS; NLB can provide static IP per enabled AZ. |
| What is ASG? | Automatically maintains desired EC2 capacity and scales according to policy. |
| Vertical vs horizontal scaling? | Larger instance vs more instances. |
| Security group vs NACL? | Stateful network-interface-level allow rules vs stateless subnet-level allow/deny rules. |
| Public vs private subnet? | Public subnet has a route to an internet gateway; private subnet does not have a direct internet-gateway route. |
| What is user data? | Initialization script typically executed at first instance boot. |

## Scenario questions

**1. Website is not opening on EC2. What will you check?**

Verify instance status, public IP, route table, security group port 80, NACL and OS firewall. SSH or use SSM, check `systemctl status nginx`, `ss -lntp`, `curl localhost`, and cloud-init/application logs.

**2. ALB target is unhealthy. What will you check?**

Check registration, enabled AZ, target port, health path/status code, security groups, application health and listener rules. Use `aws elbv2 describe-target-health` to see the reason.

**3. Traffic suddenly increases during a sale. How do you handle it?**

Use ALB across multiple AZs and ASG with target tracking. Monitor CloudWatch metrics, ensure downstream capacity and use stateless servers. Scale down once demand decreases.

**4. EC2 fails. How do you maintain availability?**

ALB sends traffic to remaining healthy targets; ASG can replace the failed instance using the Launch Template. Preserve important data in suitable durable storage instead of relying only on the instance.

**5. How do you standardize Jenkins build agents?**

Create a tested Golden AMI containing build tools, Java, Git and approved dependencies. Define a versioned Launch Template with selected instance family, EBS, networking and IAM role. Provision on demand or through ASG, publish artifacts to Nexus or S3 and monitor performance. This is an architecture proposal, not a claim that a specific project already uses it.

**6. How do you reduce AWS cost?**

Right-size instances, terminate unused resources, remove orphaned EBS volumes and snapshots, avoid unnecessary public IPs and load balancers, monitor billing and use Spot only for interruptible workloads.

## 45-second architecture explanation

For a website, I would create EC2 instances from a standardized AMI and Launch Template across multiple Availability Zones. An Application Load Balancer receives HTTP or HTTPS requests and forwards them to healthy instances in a target group. EBS provides persistent block storage, and an Auto Scaling Group adjusts server capacity. I would restrict security group access, use Session Manager for administration when possible, monitor application health through CloudWatch, and automate provisioning with Terraform. The website servers should be stateless to support horizontal scaling.

## Command cheat sheet

```bash
aws ec2 describe-instances --output table
aws ec2 describe-volumes --output table
aws ec2 describe-images --owners self --output table
aws ec2 describe-launch-templates --output table
aws elbv2 describe-load-balancers --output table
aws elbv2 describe-target-groups --output table
aws autoscaling describe-auto-scaling-groups --output table

lsblk
findmnt
df -h
sudo systemctl status nginx
sudo ss -lntp
curl -I http://localhost
```

Run AWS CLI commands in the intended region (e.g. add `--region ap-south-1`).
