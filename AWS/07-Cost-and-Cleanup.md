# 07 — Cost Control and Cleanup

[Back to index](README.md)

## Before creating resources

- [ ] Check remaining credits and account plan in [AWS Billing](https://console.aws.amazon.com/billing/).
- [ ] Check [AWS Free Tier](https://aws.amazon.com/free/) and resource eligibility in your console.
- [ ] Check [AWS Pricing Calculator](https://calculator.aws/) for regional estimates.
- [ ] Use small, eligible On-Demand EC2 instances and minimal gp3 storage.
- [ ] Tag resources with `Project=ShopEasy` where supported.
- [ ] Avoid unnecessary NAT gateways, VPC endpoints, Elastic IPs, paid AMIs and long-term commitments.
- [ ] Consider a small budget alert if supported. Budgets/alerts are not a guaranteed spending cap.

Free account benefits vary by account creation date, plan, credit terms and resource eligibility. These labs are designed to minimize cost, not guarantee zero cost. Even if the instance is stopped, EBS, snapshots and other provisioned resources may continue consuming credits.

## Delete in dependency order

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

## CLI resource inventory (read-only)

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

## Next step

Recreate the same architecture in Terraform using variables, outputs, modules and a reviewed destroy plan. Do not mix Terraform management and manual deletion without understanding the state implications. Always keep secrets, private keys and state out of Git.
