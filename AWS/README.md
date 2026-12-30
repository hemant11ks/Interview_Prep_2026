# AWS DevOps Notes — EC2 & Load Balancing

Beginner-friendly study notes and hands-on labs for AWS Console practice and DevOps interviews. All chapters use one example: **ShopEasy**, a simple e-commerce website served by Nginx on Amazon Linux 2023. The lab is a static demonstration, not a full shopping application.

## Study order

| Chapter | Topics | Suggested time |
|---|---|---:|
| [01 — EC2](01-EC2.md) | Instances, families, pricing models, launch and deploy website | 25 min |
| [02 — AMI and Launch Template](02-AMI-and-Launch-Template.md) | Golden images, snapshots, reusable configuration | 20 min |
| [03 — EC2 Access](03-EC2-Access.md) | SSH, Instance Connect, SSM, bastion, RDP, serial console | 20 min |
| [04 — EBS](04-EBS.md) | Volume types, attachment, mounting, backup | 25 min |
| [05 — ELB and Auto Scaling](05-ELB-and-Auto-Scaling.md) | ALB, NLB, GWLB, CLB, target groups, ASG practical | 35 min |
| [06 — Interview Revision](06-Interview-Revision.md) | Short answers and troubleshooting scenarios | 20 min |
| [07 — Cost and Cleanup](07-Cost-and-Cleanup.md) | Free account precautions and resource deletion | 10 min |

Times are estimates for reading and active practice; provisioning can take longer.

## Example architecture

```mermaid
flowchart TD
    U[Website users] --> LB[Application Load Balancer]
    subgraph VPC[VPC - two Availability Zones]
      LB --> A[EC2 A - Nginx]
      LB --> B[EC2 B - Nginx]
      A --- E1[EBS A]
      B --- E2[EBS B]
      AMI[Custom AMI] --> LT[Launch Template]
      LT --> ASG[Auto Scaling Group]
      ASG -. manages .-> A
      ASG -. manages .-> B
    end
```

| Service | Purpose |
|---|---|
| EC2 | Virtual server running the website |
| AMI | Image containing the OS and preinstalled software |
| Launch Template | Reusable server launch configuration |
| EBS | Persistent block storage for each server |
| ELB | Routes incoming traffic to registered targets |
| ASG | Manages capacity and replaces unhealthy instances |
| VPC | Isolated network environment |
| Security group | Stateful network access control |

## Prerequisites and safety

- Region: Mumbai (`ap-south-1`); use the same region throughout.
- AWS Console and configured AWS CLI; the CLI commands are optional verification steps.
- Default VPC and two public subnets for the lab. In production, place application servers in private subnets with appropriate connectivity.
- Check Free account eligibility and remaining credits before launching resources. `t3.micro` and 8 GiB gp3 are examples, not guarantees of free usage.
- Do not create NAT gateways, paid Marketplace images or large instances for this lab.
- Complete one chapter at a time. If continuing later, clean up and recreate resources as needed. Keep required resources only for a continuous session.
- Never commit `.pem` files, AWS credentials or Terraform state to a public repository.

## Practice workflow

Concept → Console → CLI verification → Troubleshooting → Interview revision → Cleanup.

After completing these chapters, study VPC networking, IAM, S3/EFS, RDS, Route 53/ACM, CloudWatch/CloudTrail, ECS/EKS, and finally recreate the infrastructure with Terraform modules.

> The diagrams use Mermaid, which GitHub renders automatically. Commands are examples to run in your own account; no AWS resources were provisioned or tested by this document.
