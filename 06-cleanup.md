# Cleanup

The order matters, because some resources depend on others and some are billed by the hour.

1. **EC2** -> terminate `public-server` and `private-server` -> wait for **Terminated**
2. **NAT gateways** -> `aws-vpc-hands-on-nat` -> **Actions -> Delete** -> wait for **Deleted**
3. **Elastic IPs** -> select the Elastic IP of the NAT Gateway -> **Actions -> Release**
4. **Endpoints** -> `aws-vpc-hands-on-eice` -> **Actions -> Delete VPC endpoints** -> wait until it is gone
5. **Your VPCs** -> `aws-vpc-hands-on` -> **Actions -> Delete VPC** (also removes subnets, route tables, Internet Gateway and security groups)

## Check

- **Instances**, **NAT gateways**, **Elastic IPs** and **Endpoints** are empty in `ap-south-1`
- No lab resources in another Region
- A Zero spend budget is active for future practice

Never delete the default VPC or anything you did not create in this lab.
