# AWS DevOps Notes — EC2 & Load Balancing

Beginner-friendly study notes and hands-on labs for AWS Console practice and DevOps interviews. All chapters use one example: **ShopEasy**, a simple e-commerce website served by Nginx on Amazon Linux 2023. The lab is a static demonstration, not a full shopping application.

## Study order

| Chapter | Topics | Suggested time |
|---|---|---:|
| 01 — EC2 | Instances, families, pricing models, launch and deploy website | 25 min |
| 02 — AMI and Launch Template | Golden images, snapshots, reusable configuration | 20 min |
| 03 — EC2 Access | SSH, Instance Connect, SSM, bastion, RDP, serial console | 20 min |
| 04 — EBS | Volume types, attachment, mounting, backup | 25 min |
| 05 — ELB and Auto Scaling | ALB, NLB, GWLB, CLB, target groups, ASG practical | 35 min |
| 06 — Interview Revision | Short answers and troubleshooting scenarios | 20 min |
| 07 — Cost and Cleanup | Free account precautions and resource deletion | 10 min |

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

---

## 01 — Amazon EC2

### Definition

**Elastic Compute Cloud (EC2)** provides on-demand compute capacity. An EC2 instance is usually a virtual server with CPU, RAM, networking and storage configuration. Bare-metal instance types also exist.

**Use cases:** web applications, Jenkins controllers and agents, Docker hosts, APIs and compilation workloads.

| Family | Purpose | Example |
|---|---|---|
| T | Burstable general purpose | Small web servers, development |
| M | Balanced general purpose | Enterprise applications |
| C | Compute optimized | Compilation and CPU-heavy processing |
| R | Memory optimized | In-memory workloads |
| I | Storage optimized | High local-storage I/O |
| G/P | Accelerated computing | Graphics and AI/ML |

Example: `t3.micro` → T family, generation 3, micro size. Burstable instances use CPU credits; unlimited mode can incur additional charges under sustained CPU usage.

### EC2 purchasing options

| Option | Use case |
|---|---|
| On-Demand | Short labs and unpredictable workloads |
| Spot | Interruptible builds and fault-tolerant batch jobs |
| Savings Plans | Commitment-based savings for predictable usage |
| Reserved Instances | Billing discounts with eligible usage commitments |
| Dedicated Hosts | Licensing and compliance requirements |

Do not purchase long-term commitments for this practice.

### Practical — deploy ShopEasy

Open [EC2 Console](https://console.aws.amazon.com/ec2/) → Instances → Launch instances.

| Setting | Example value |
|---|---|
| Name | ShopEasy-WebServer-01 |
| AMI | Amazon Linux 2023 (x86_64) |
| Instance type | t3.micro if eligible |
| Key pair | shopeasy-key (download PEM, keep private) |
| VPC/subnet | Default VPC / public subnet |
| Auto-assign public IP | Enable for this lab |
| Security group | ShopEasy-Web-SG |
| Inbound SSH | TCP 22 from My IP only |
| Inbound HTTP | TCP 80 from 0.0.0.0/0 temporarily |
| Root volume | 8 GiB gp3, encrypted, delete on termination |

The public subnet needs a route to an internet gateway; the instance also needs outbound connectivity to install packages. Use an AWS-owned AMI and avoid Marketplace software charges.

Under Advanced details → User data:

```bash
#!/bin/bash
set -eux
dnf install -y nginx
systemctl enable --now nginx
cat > /usr/share/nginx/html/index.html <<HTML
<!DOCTYPE html>
<html><head><title>ShopEasy</title></head>
<body><h1>Welcome to ShopEasy</h1><p>Server: $(hostname)</p></body></html>
HTML
```

User data normally runs during the first boot. It automates server setup without manual login.

After the instance is running and status checks pass, open `http://PUBLIC_IP` in a browser. Initialization may still be in progress after status checks pass.

### Verify using AWS CLI and Linux

From your local terminal:

```bash
aws ec2 describe-instances --region ap-south-1 \
  --filters 'Name=tag:Name,Values=ShopEasy-WebServer-01' \
  --query 'Reservations[].Instances[].{ID:InstanceId,State:State.Name,IP:PublicIpAddress,AZ:Placement.AvailabilityZone}' \
  --output table

curl http://PUBLIC_IP
```

Replace `PUBLIC_IP` with the address in your console. After connecting by SSH (see chapter 03):

```bash
sudo systemctl status nginx
curl http://localhost
sudo ss -lntp
sudo tail -n 50 /var/log/cloud-init-output.log
sudo journalctl -u nginx -n 30
```

### Lifecycle

| Operation | Meaning |
|---|---|
| Reboot | Restarts OS, generally retains public IP |
| Stop | Stops EBS-backed instance; EBS remains, compute charges normally stop |
| Start | Restarts stopped instance; auto-assigned public IPv4 can change |
| Terminate | Permanently removes instance; volume deletion depends on settings |

**Interview answer:** EC2 supplies the compute layer; EBS supplies persistent disk storage. EC2 can scale vertically by changing instance type or horizontally by adding instances.

**DevOps connection:** For a Jenkins/AOSP build agent, select instance family using measured CPU, memory, storage throughput, build duration and cost. Spot can suit retryable builds.

Official reference: [Amazon EC2 documentation](https://docs.aws.amazon.com/ec2/).

---

## 02 — AMI and Launch Template

### AMI — Amazon Machine Image

An AMI is a launchable image that specifies the operating system, installed software, block device mappings and launch permissions required for an EC2 instance. EBS-backed AMIs reference EBS snapshots.

**Use case:** Create a golden image with Nginx, Java, Docker or build tools already installed so new servers start with consistent software.

Types by source: AWS-provided, custom, community and Marketplace AMIs. Review ownership and licensing before using third-party images.

```mermaid
flowchart LR
    A[EC2 with Nginx] --> B[Create image]
    B --> C[Custom AMI + snapshots]
    C --> D[New EC2 A]
    C --> E[New EC2 B]
```

#### Practical: Create an AMI

1. Verify the website on your EC2 instance from chapter 01.
2. EC2 → Instances → select server → Actions → Image and templates → Create image.
3. Name: `ShopEasy-AMI-v1`.
4. Keep the default reboot behavior for a more consistent disk image. A reboot interrupts the lab website briefly.
5. Create image; open EC2 → AMIs → wait for `Available`.
6. Launch an instance from the AMI, using the same network/security settings, and verify Nginx works without manually installing it again.

**Important:** Do not bake credentials, SSH private keys or sensitive application data into images. AMIs are regional; copy an AMI for use in another region. The associated snapshots consume storage.

### Launch Template

A Launch Template stores reusable EC2 launch settings. It can specify an AMI, instance type, key pair, security groups, storage, user data, tags, IAM instance profile and network configuration. It supports versions.

#### Practical: Create a Launch Template

EC2 → Launch Templates → Create launch template.

| Setting | Value |
|---|---|
| Name | ShopEasy-Template |
| AMI | ShopEasy-AMI-v1 |
| Instance type | t3.micro (if eligible) |
| Key pair | shopeasy-key |
| Security group | ShopEasy-Web-SG |
| Root storage | 8 GiB gp3 (or inherited AMI minimum) |
| Subnet | Leave unspecified; choose at launch or in ASG |

For the two-public-subnet lab, ensure public IP assignment at launch if needed. Do not hardcode a single subnet in the template for a multi-AZ ASG.

Optional user data to update the hostname in the cloned website, so different backends can be identified:

```bash
#!/bin/bash
printf '<h1>Welcome to ShopEasy</h1>\n<p>Server: %s</p>\n' "$(hostname)" \
  > /usr/share/nginx/html/index.html
systemctl enable --now nginx
```

Create template. Select it → Actions → Launch instance from template. Select subnet and confirm the configuration. Use this new instance as the second backend later; avoid launching unnecessary additional servers.

### AMI vs Launch Template vs Snapshot vs EC2

| Resource | Question answered |
|---|---|
| AMI | What operating system and software should be installed? |
| Launch Template | How should the instance be configured and launched? |
| Snapshot | What point-in-time volume data is backed up? |
| EC2 | Where does the application actually run? |

A new launch template version does not automatically update existing instances. For ASG deployments, select the required version and use a controlled instance refresh when appropriate.

**Interview answer:** AMI standardizes software; Launch Template standardizes infrastructure configuration. Together they provide repeatable EC2 provisioning.

Official references: [Create an EBS-backed AMI](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/creating-an-ami-ebs.html) · [Create a Launch Template](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/create-launch-template.html).

---

## 03 — Ways to access EC2

| Method | Network requirement | Use case |
|---|---|---|
| SSH | TCP 22 | Linux administration |
| EC2 Instance Connect | TCP 22, IAM permission | Temporary SSH key / browser access |
| Systems Manager Session Manager | Outbound HTTPS 443 to SSM endpoints | Administration without inbound SSH |
| Bastion / jump host | TCP 22 on appropriate paths | Access private Linux instances |
| EC2 Instance Connect Endpoint | Private path, target port and IAM permissions | Private SSH or supported TCP tunnel |
| RDP | TCP 3389 | Windows GUI access |
| EC2 Serial Console | IAM/account permissions and supported instance | Boot and networking recovery |

### 1. SSH (Linux)

On your Ubuntu machine:

```bash
chmod 400 shopeasy-key.pem
ssh -i shopeasy-key.pem ec2-user@PUBLIC_IP
```

Amazon Linux user: `ec2-user`; Ubuntu AMI user: `ubuntu`.

SSH requires a reachable instance, allowed port 22, correct username and matching private key. Restrict the source CIDR to your IP, not the entire internet.

### 2. EC2 Instance Connect

EC2 → Instances → select instance → Connect → EC2 Instance Connect.

It uses IAM authorization to publish a short-lived SSH public key. Requires supported instance software and a working SSH network path. Browser-based public connections may require an inbound rule from the regional EC2 Instance Connect service IP range instead of your own IP. Use official regional ranges and remove temporary access when finished.

### 3. Systems Manager Session Manager (SSM)

A preferred production option when supported because standard interactive sessions do not require inbound SSH or a public IP.

Requirements:
- SSM Agent running on instance.
- EC2 IAM instance profile with appropriate permissions, e.g. `AmazonSSMManagedInstanceCore`.
- IAM permission for the administrator to start sessions.
- Outbound HTTPS connectivity to relevant SSM service endpoints, via public internet or appropriate private connectivity. Interface VPC endpoints can incur charges.
- Session Manager plugin installed locally if using AWS CLI.

Console: EC2 → Connect → Session Manager, or Systems Manager → Session Manager.

```bash
aws ssm start-session --target i-REPLACE_ME --region ap-south-1
```

### 4. Bastion Host

```mermaid
flowchart LR
    A[Developer laptop] -->|SSH 22| B[Bastion - public subnet]
    B -->|SSH 22| C[Application EC2 - private subnet]
```

Private EC2 security group allows SSH from the bastion security group. Bastion allows SSH only from administrator's IP.

```bash
ssh -i shopeasy-key.pem \
  -J ec2-user@BASTION_PUBLIC_IP ec2-user@PRIVATE_IP
```

The example assumes the key works for both hosts; SSH configuration can specify separate keys. Do not copy private keys to the bastion. Bastion costs an additional instance; skip creating one for this lab.

### 5. EC2 Instance Connect Endpoint

Creates a private connection path to supported instances without public IPs or a traditional bastion. Configure endpoint and instance security groups and IAM permissions. The endpoint and target need suitable network connectivity.

### 6. RDP and Serial Console

RDP is typically used to access Windows servers on TCP 3389. Restrict access to trusted sources or use a private access path.

EC2 Serial Console is used for recovery from boot and network configuration problems. It does not depend on normal instance networking, but needs supported instances, account-level configuration and appropriate IAM access.

### Troubleshooting SSH

| Error | Check |
|---|---|
| Connection timed out | Public IP, routes, security group, NACL, instance state |
| Permission denied (publickey) | Username, key pair, SSH authorization |
| Connection refused | SSH service, target port, OS firewall |
| SSM target not connected | Agent, instance role, endpoint access and region |

**Interview answer:** I prefer Session Manager for routine administration where available, SSH for controlled Linux access, and Serial Console for recovery.

Official reference: [EC2 documentation](https://docs.aws.amazon.com/ec2/) · [AWS Systems Manager documentation](https://docs.aws.amazon.com/systems-manager/).

---

## 04 — Amazon EBS (Elastic Block Store)

### Definition

EBS is persistent block storage for EC2. Think of it as a virtual SSD or hard disk that can hold an operating system, application files, databases or logs.

| Type | Category | Typical use case |
|---|---|---|
| gp3 | General purpose SSD | OS, websites, development (preferred for this lab) |
| gp2 | General purpose SSD | General workloads |
| io1 | Provisioned IOPS SSD | I/O-intensive applications |
| io2 | Provisioned IOPS SSD | Critical databases |
| st1 | Throughput optimized HDD | Large sequential workloads |
| sc1 | Cold HDD | Infrequently accessed sequential data |

IOPS = input/output operations per second. Throughput = data transferred per second, normally measured in MiB/s. Latency = time taken to complete an operation.

### Practical — attach a second volume

1. EC2 → Volumes → Create volume.
2. Type: gp3; size: 1 GiB; encryption: enabled.
3. Select the same Availability Zone as your ShopEasy EC2.
4. Create → wait for Available → Actions → Attach volume → select EC2.
5. SSH into EC2 and list disks:

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
```

Assume the new **empty** volume is `/dev/nvme1n1`. Check the actual device before using these commands: Nitro-based instances can assign different NVMe device names.

```bash
# Inspect existing filesystem signatures (non-destructive)
sudo wipefs -n /dev/nvme1n1

# ONLY format the verified new empty volume; this destroys existing data.
sudo mkfs -t ext4 /dev/nvme1n1
sudo mkdir -p /data
sudo mount /dev/nvme1n1 /data
df -h /data

echo 'ShopEasy persistent data' | sudo tee /data/demo.txt
cat /data/demo.txt
```

To persist mounting after reboot, obtain the UUID with `sudo blkid /dev/nvme1n1`, then edit `/etc/fstab` using `sudoedit /etc/fstab`. Add a line with the actual UUID:

```text
UUID=REPLACE_WITH_ACTUAL_UUID /data ext4 defaults,nofail 0 2
```

Validate using `sudo mount -a`; verify using `findmnt /data`. Incorrect fstab entries can cause boot issues.

### Snapshot and restore

A snapshot is a point-in-time backup of EBS data. Pause writes or use an application-consistent backup method for important data. Create through EC2 → Volumes → select volume → Actions → Create snapshot. Restore by creating a volume from the snapshot in the desired AZ.

Snapshots are incremental at the storage level. An EBS volume ordinarily attaches within its own AZ; certain io1/io2 volumes support Multi-Attach under specific conditions, not general shared-filesystem behavior.

### Cleanup for this lab

Remove the `/data` fstab entry if added, then `sudo umount /data`. Detach the extra volume through EC2 Console and delete it after confirming no data is needed. Delete any practice snapshots that are not required by an AMI.

### EBS vs S3 vs EFS

| Feature | EBS | S3 | EFS |
|---|---|---|---|
| Storage type | Block | Object | File |
| Access | Block device | API/HTTP | NFS |
| Use case | OS, databases | Images, backups, build artifacts | Shared filesystem |
| Typical scope | AZ | Region (standard classes) | Regional or One Zone |

**Interview points:** Data persists on stop; termination behavior depends on Delete on Termination; unused volumes still cost money; volumes can be resized, encrypted and backed up. EBS data is not automatically replicated between application servers.

Official reference: [Amazon EBS documentation](https://docs.aws.amazon.com/ebs/).

---

## 05 — Elastic Load Balancing and Auto Scaling

### ELB definition

Elastic Load Balancing distributes incoming traffic among registered backend targets. It improves availability and allows applications to scale horizontally.

| Type | Layer | Common protocols | Use case |
|---|---|---|---|
| ALB — Application Load Balancer | 7 | HTTP, HTTPS | Websites, REST APIs, microservices |
| NLB — Network Load Balancer | 4 | TCP, UDP, TLS, QUIC | High connection rates, network services, static IP needs |
| GWLB — Gateway Load Balancer | 3 | IP; GENEVE encapsulation | Firewall and inspection appliances |
| CLB — Classic Load Balancer | 4/7 | TCP, SSL, HTTP, HTTPS | Legacy deployments |

#### ALB example: application-aware routing

```mermaid
flowchart TD
    U[shopeasy.com] --> ALB[ALB - HTTP/HTTPS]
    ALB -->|/products| P[Product target group]
    ALB -->|/cart| C[Cart target group]
    ALB -->|/payment| M[Payment target group]
```

ALB can route based on host, URL path, headers and other request attributes. It is suitable for HTTP applications and supports TLS termination. Normally use its DNS name, not fixed IP addresses.

NLB routes transport-layer connections, can provide a static IP per enabled AZ, and is suitable for TCP/UDP services. GWLB transparently distributes traffic to virtual security appliances. CLB is previous-generation; prefer ALB/NLB for new workloads.

### Essential terminology

| Term | Meaning |
|---|---|
| Listener | Accepts connections on a configured protocol and port |
| Listener rule | Determines the forwarding action based on request attributes (ALB) |
| Target group | Logical collection of backend targets and health check configuration |
| Target | EC2 instance, IP address or another supported backend type |
| Health check | Periodic test of target health |
| Internet-facing | Public load balancer endpoint |
| Internal | Private load balancer endpoint |

### Practical — create an ALB for ShopEasy

**Cost warning:** ALB usage, public IPv4 and two EC2 instances can consume credits. Perform the lab in one session, only if your account supports it. No need to deploy all four LB types.

#### 1. Prepare two backends

Use the original EC2 from chapter 01 and a new EC2 from chapter 02's Launch Template. Select different public subnets in different AZs of the same VPC. Verify each runs Nginx. Make their website output distinct (replace on each server if needed):

```bash
printf '<h1>ShopEasy</h1>\n<p>Server: %s</p>\n' "$(hostname)" | \
  sudo tee /usr/share/nginx/html/index.html
curl http://localhost
```

#### 2. Security groups

| Security group | Inbound rule |
|---|---|
| ShopEasy-ALB-SG | TCP 80 from 0.0.0.0/0 |
| ShopEasy-Web-SG | TCP 80 from ShopEasy-ALB-SG; TCP 22 from My IP only if SSH needed |

Create the ALB security group in the VPC. Replace the web group's earlier public HTTP rule with the rule allowing only the ALB group. Allow ALB outbound traffic to backend port 80. Default outbound rules are sufficient for the lab. Production typically uses HTTPS with ACM and private application subnets.

#### 3. Target group

EC2 → Target Groups → Create target group.

| Setting | Value |
|---|---|
| Target type | Instances |
| Name | ShopEasy-TG |
| Protocol / port | HTTP / 80 |
| VPC | Default VPC |
| Health check | HTTP, path `/`, expected 200 |
| Targets | Register both EC2 instances |

#### 4. Application Load Balancer

EC2 → Load Balancers → Create → Application Load Balancer.

| Setting | Value |
|---|---|
| Name | ShopEasy-ALB |
| Scheme | Internet-facing |
| IP type | IPv4 |
| Network mapping | Same VPC; two public subnets in distinct AZs |
| Security group | ShopEasy-ALB-SG |
| Listener | HTTP:80 |
| Default action | Forward to ShopEasy-TG |

Wait for load balancer Active and registered targets Healthy. Open `http://ALB_DNS_NAME` (replace with console DNS name).

#### 5. Verify and simulate failure

```bash
for i in {1..8}; do curl -s http://ALB_DNS_NAME; echo; done
```

Different hostnames demonstrate traffic distribution. Round robin is the usual default ALB target-group algorithm; exact alternation is not guaranteed across connections and LB nodes.

On one backend:

```bash
sudo systemctl stop nginx
```

Wait for health checks to mark it unhealthy. Requests should go to the healthy target. If all targets are unhealthy, ALB can fail open and route to unhealthy targets. Restore the stopped service:

```bash
sudo systemctl start nginx
```

CLI verification:

```bash
aws elbv2 describe-load-balancers --names ShopEasy-ALB \
  --region ap-south-1 --query 'LoadBalancers[].DNSName'
aws elbv2 describe-target-groups --names ShopEasy-TG \
  --region ap-south-1 --query 'TargetGroups[].TargetGroupArn'
aws elbv2 describe-target-health --target-group-arn TARGET_GROUP_ARN \
  --region ap-south-1
```

### Auto Scaling Group (ASG)

ASG manages EC2 capacity and can replace unhealthy instances. It uses a Launch Template to provision servers.

```mermaid
flowchart TD
    LT[Launch Template] --> ASG[Auto Scaling Group]
    CW[CloudWatch CPU metric] --> ASG
    ASG --> A[EC2 A]
    ASG --> B[EC2 B]
    U[Users] --> ALB[ALB]
    ALB --> TG[Target group]
    TG --> A
    TG --> B
```

| Setting | Meaning | Production illustration | Low-credit lab |
|---|---|---:|---:|
| Min | Lowest allowed capacity | 1 | 1 |
| Desired | Target capacity | 2 | 1 |
| Max | Highest allowed capacity | 4 | 2 |

Example target-tracking policy: average CPU utilization of 60%.

#### Optional practical

Deregister and terminate the two manually launched EC2 instances after completing the ALB exercise, if no longer needed. Keep the custom AMI, template, security groups and ALB/target group for this continuous lab. Otherwise skip ASG and clean up everything.

EC2 → Auto Scaling Groups → Create → choose Launch Template and version → select two subnets in same VPC → attach existing target group ShopEasy-TG → set min/desired/max to lab values → enable ELB health checks if desired → configure target tracking or manually modify desired capacity to 2 and then back to 1. Do not generate heavy load on a burstable instance just to test scaling.

**ALB vs ASG:** ALB distributes requests; ASG changes capacity and replaces instances. With stateless web servers, store shared/session data outside the individual EC2 instances.

### Troubleshooting

- Unhealthy target: check service, port, path, HTTP status, security groups, AZ mapping and target registration.
- ALB 502: check backend protocol, resets and malformed responses.
- ALB 503: check whether the selected target group has usable registered targets.
- ALB 504: inspect backend response time and connection timeout.
- ASG launch failures: inspect Activity History, template, AMI, quotas, subnet, IAM and available capacity.

Official references: [ALB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) · [NLB](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html) · [ALB health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html) · [EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/).

---

## 06 — DevOps Interview Revision

### Quick definitions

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

### Scenario questions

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

### 45-second architecture explanation

For a website, I would create EC2 instances from a standardized AMI and Launch Template across multiple Availability Zones. An Application Load Balancer receives HTTP or HTTPS requests and forwards them to healthy instances in a target group. EBS provides persistent block storage, and an Auto Scaling Group adjusts server capacity. I would restrict security group access, use Session Manager for administration when possible, monitor application health through CloudWatch, and automate provisioning with Terraform. The website servers should be stateless to support horizontal scaling.

### Command cheat sheet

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

---

## 07 — Cost Control and Cleanup

### Before creating resources

- [ ] Check remaining credits and account plan in [AWS Billing](https://console.aws.amazon.com/billing/).
- [ ] Check [AWS Free Tier](https://aws.amazon.com/free/) and resource eligibility in your console.
- [ ] Check [AWS Pricing Calculator](https://calculator.aws/) for regional estimates.
- [ ] Use small, eligible On-Demand EC2 instances and minimal gp3 storage.
- [ ] Tag resources with `Project=ShopEasy` where supported.
- [ ] Avoid unnecessary NAT gateways, VPC endpoints, Elastic IPs, paid AMIs and long-term commitments.
- [ ] Consider a small budget alert if supported. Budgets/alerts are not a guaranteed spending cap.

Free account benefits vary by account creation date, plan, credit terms and resource eligibility. These labs are designed to minimize cost, not guarantee zero cost. Even if the instance is stopped, EBS, snapshots and other provisioned resources may continue consuming credits.

### Delete in dependency order

Only delete resources created for this lab. Confirm data is no longer required. Do not delete unrelated account infrastructure or default VPC resources.

- [ ] Delete ShopEasy Auto Scaling Group (if created). Wait for managed instances to terminate; otherwise it may recreate instances.
- [ ] Delete ShopEasy-ALB (disable deletion protection if previously enabled).
- [ ] Delete ShopEasy-TG after the ALB is removed.
- [ ] Terminate remaining manually launched ShopEasy EC2 instances.
- [ ] Delete ShopEasy Launch Template.
- [ ] Deregister ShopEasy custom AMI after confirming it is no longer needed.
- [ ] Delete associated snapshots if not automatically removed and not referenced by another required AMI.
- [ ] Delete unused ShopEasy EBS volumes. If an instance is still running, unmount the extra disk safely before detaching it.
- [ ] Release any separately allocated Elastic IPs created for the lab.
- [ ] Delete unused lab-specific EC2 Instance Connect Endpoints, VPC endpoints, log resources or IAM roles/profiles if created and not shared.
- [ ] Remove security group references between lab groups, then delete those groups.
- [ ] Optionally delete the lab-specific key pair and securely remove the local private key if no longer needed.
- [ ] Check AWS Billing, remaining credits and resources again (billing updates may be delayed).

### CLI resource inventory (read-only)

```bash
aws ec2 describe-instances --region ap-south-1 \
  --query 'Reservations[].Instances[].{ID:InstanceId,State:State.Name}' --output table
aws ec2 describe-volumes --region ap-south-1 --output table
aws ec2 describe-snapshots --owner-ids self --region ap-south-1 --output table
aws ec2 describe-addresses --region ap-south-1 --output table
aws elbv2 describe-load-balancers --region ap-south-1 --output table
aws autoscaling describe-auto-scaling-groups --region ap-south-1 --output table
aws ec2 describe-images --owners self --region ap-south-1 --output table
```

Review any remaining resources in the console. Terminated EC2 records may remain visible for a short period; that does not mean they are still running. Avoid bulk deletion commands against unfiltered resources.

### Next step

Recreate the same architecture in Terraform using variables, outputs, modules and a reviewed destroy plan. Do not mix Terraform management and manual deletion without understanding the state implications. Always keep secrets, private keys and state out of Git.
