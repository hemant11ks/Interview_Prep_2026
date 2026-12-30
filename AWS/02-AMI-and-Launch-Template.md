# 02 — AMI and Launch Template

[Back to index](README.md) | [Next: EC2 access](03-EC2-Access.md)

## AMI — Amazon Machine Image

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

### Practical: Create an AMI

1. Verify the website on your EC2 instance from chapter 01.
2. EC2 → Instances → select server → Actions → Image and templates → Create image.
3. Name: `ShopEasy-AMI-v1`.
4. Keep the default reboot behavior for a more consistent disk image. A reboot interrupts the lab website briefly.
5. Create image; open EC2 → AMIs → wait for `Available`.
6. Launch an instance from the AMI, using the same network/security settings, and verify Nginx works without manually installing it again.

**Important:** Do not bake credentials, SSH private keys or sensitive application data into images. AMIs are regional; copy an AMI for use in another region. The associated snapshots consume storage.

## Launch Template

A Launch Template stores reusable EC2 launch settings. It can specify an AMI, instance type, key pair, security groups, storage, user data, tags, IAM instance profile and network configuration. It supports versions.

### Practical: Create a Launch Template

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

## AMI vs Launch Template vs Snapshot vs EC2

| Resource | Question answered |
|---|---|
| AMI | What operating system and software should be installed? |
| Launch Template | How should the instance be configured and launched? |
| Snapshot | What point-in-time volume data is backed up? |
| EC2 | Where does the application actually run? |

A new launch template version does not automatically update existing instances. For ASG deployments, select the required version and use a controlled instance refresh when appropriate.

**Interview answer:** AMI standardizes software; Launch Template standardizes infrastructure configuration. Together they provide repeatable EC2 provisioning.

Official references: [Create an EBS-backed AMI](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/creating-an-ami-ebs.html) · [Create a Launch Template](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/create-launch-template.html).
