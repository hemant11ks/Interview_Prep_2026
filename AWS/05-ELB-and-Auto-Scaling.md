# 05 — Elastic Load Balancing and Auto Scaling

[Back to index](README.md) | [Next: interview revision](06-Interview-Revision.md)

## ELB definition

Elastic Load Balancing distributes incoming traffic among registered backend targets. It improves availability and allows applications to scale horizontally.

| Type | Layer | Common protocols | Use case |
|---|---|---|---|
| ALB — Application Load Balancer | 7 | HTTP, HTTPS | Websites, REST APIs, microservices |
| NLB — Network Load Balancer | 4 | TCP, UDP, TLS, QUIC | High connection rates, network services, static IP needs |
| GWLB — Gateway Load Balancer | 3 | IP; GENEVE encapsulation | Firewall and inspection appliances |
| CLB — Classic Load Balancer | 4/7 | TCP, SSL, HTTP, HTTPS | Legacy deployments |

### ALB example: application-aware routing

```mermaid
flowchart TD
    U[shopeasy.com] --> ALB[ALB - HTTP/HTTPS]
    ALB -->|/products| P[Product target group]
    ALB -->|/cart| C[Cart target group]
    ALB -->|/payment| M[Payment target group]
```

ALB can route based on host, URL path, headers and other request attributes. It is suitable for HTTP applications and supports TLS termination. Normally use its DNS name, not fixed IP addresses.

NLB routes transport-layer connections, can provide a static IP per enabled AZ, and is suitable for TCP/UDP services. GWLB transparently distributes traffic to virtual security appliances. CLB is previous-generation; prefer ALB/NLB for new workloads.

## Essential terminology

| Term | Meaning |
|---|---|
| Listener | Accepts connections on a configured protocol and port |
| Listener rule | Determines the forwarding action based on request attributes (ALB) |
| Target group | Logical collection of backend targets and health check configuration |
| Target | EC2 instance, IP address or another supported backend type |
| Health check | Periodic test of target health |
| Internet-facing | Public load balancer endpoint |
| Internal | Private load balancer endpoint |

## Practical — create an ALB for ShopEasy

**Cost warning:** ALB usage, public IPv4 and two EC2 instances can consume credits. Perform the lab in one session, only if your account supports it. No need to deploy all four LB types.

### 1. Prepare two backends

Use the original EC2 from chapter 01 and a new EC2 from chapter 02's Launch Template. Select different public subnets in different AZs of the same VPC. Verify each runs Nginx. Make their website output distinct (replace on each server if needed):

```bash
printf '<h1>ShopEasy</h1>\n<p>Server: %s</p>\n' "$(hostname)" | \
  sudo tee /usr/share/nginx/html/index.html
curl http://localhost
```

### 2. Security groups

| Security group | Inbound rule |
|---|---|
| ShopEasy-ALB-SG | TCP 80 from 0.0.0.0/0 |
| ShopEasy-Web-SG | TCP 80 from ShopEasy-ALB-SG; TCP 22 from My IP only if SSH needed |

Create the ALB security group in the VPC. Replace the web group's earlier public HTTP rule with the rule allowing only the ALB group. Allow ALB outbound traffic to backend port 80. Default outbound rules are sufficient for the lab. Production typically uses HTTPS with ACM and private application subnets.

### 3. Target group

EC2 → Target Groups → Create target group.

| Setting | Value |
|---|---|
| Target type | Instances |
| Name | ShopEasy-TG |
| Protocol / port | HTTP / 80 |
| VPC | Default VPC |
| Health check | HTTP, path `/`, expected 200 |
| Targets | Register both EC2 instances |

### 4. Application Load Balancer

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

### 5. Verify and simulate failure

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

## Auto Scaling Group (ASG)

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

### Optional practical

Deregister and terminate the two manually launched EC2 instances after completing the ALB exercise, if no longer needed. Keep the custom AMI, template, security groups and ALB/target group for this continuous lab. Otherwise skip ASG and clean up everything.

EC2 → Auto Scaling Groups → Create → choose Launch Template and version → select two subnets in same VPC → attach existing target group ShopEasy-TG → set min/desired/max to lab values → enable ELB health checks if desired → configure target tracking or manually modify desired capacity to 2 and then back to 1. Do not generate heavy load on a burstable instance just to test scaling.

**ALB vs ASG:** ALB distributes requests; ASG changes capacity and replaces instances. With stateless web servers, store shared/session data outside the individual EC2 instances.

## Troubleshooting

- Unhealthy target: check service, port, path, HTTP status, security groups, AZ mapping and target registration.
- ALB 502: check backend protocol, resets and malformed responses.
- ALB 503: check whether the selected target group has usable registered targets.
- ALB 504: inspect backend response time and connection timeout.
- ASG launch failures: inspect Activity History, template, AMI, quotas, subnet, IAM and available capacity.

Official references: [ALB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) · [NLB](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html) · [ALB health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html) · [EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/).
