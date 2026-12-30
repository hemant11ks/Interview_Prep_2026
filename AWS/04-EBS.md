# 04 — Amazon EBS (Elastic Block Store)

[Back to index](README.md) | [Next: ELB and Auto Scaling](05-ELB-and-Auto-Scaling.md)

## Definition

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

## Practical — attach a second volume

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

## Snapshot and restore

A snapshot is a point-in-time backup of EBS data. Pause writes or use an application-consistent backup method for important data. Create through EC2 → Volumes → select volume → Actions → Create snapshot. Restore by creating a volume from the snapshot in the desired AZ.

Snapshots are incremental at the storage level. An EBS volume ordinarily attaches within its own AZ; certain io1/io2 volumes support Multi-Attach under specific conditions, not general shared-filesystem behavior.

## Cleanup for this lab

Remove the `/data` fstab entry if added, then `sudo umount /data`. Detach the extra volume through EC2 Console and delete it after confirming no data is needed. Delete any practice snapshots that are not required by an AMI.

## EBS vs S3 vs EFS

| Feature | EBS | S3 | EFS |
|---|---|---|---|
| Storage type | Block | Object | File |
| Access | Block device | API/HTTP | NFS |
| Use case | OS, databases | Images, backups, build artifacts | Shared filesystem |
| Typical scope | AZ | Region (standard classes) | Regional or One Zone |

**Interview points:** Data persists on stop; termination behavior depends on Delete on Termination; unused volumes still cost money; volumes can be resized, encrypted and backed up. EBS data is not automatically replicated between application servers.

Official reference: [Amazon EBS documentation](https://docs.aws.amazon.com/ebs/).
