# AWS Well-Architected 6 Pillars

Goal: Know what a good architecture looks like before you build one.

The AWS Well-Architected Framework has six pillars. Treat each one as a question about your design.

| Pillar | Question to ask | In this VPC |
|---|---|---|
| Operational Excellence | Can we run it, watch it and change it safely? | Clear names and tags, VPC Flow Logs, build it again with Terraform or CloudFormation |
| Security | Who can reach what? | App and database in private subnets, Security Groups allow only what is needed, no SSH from the internet |
| Reliability | What happens when something fails? | Subnets in two Availability Zones, one NAT Gateway per AZ in production |
| Performance Efficiency | Is this the right service and size? | Keep traffic in the same AZ, CloudFront close to the users |
| Cost Optimization | Are we paying for something we do not use? | Delete the idle NAT Gateway, use the free S3 Gateway Endpoint instead of sending S3 traffic through NAT |
| Sustainability | Are we running more than we need? | Right-size servers, switch off test resources |

## The Pillars Pull Against Each Other

You cannot get the maximum of all six. Architecture is choosing.

| Choice | You gain | You pay with |
|---|---|---|
| One NAT Gateway for all AZs | Lower cost | If that AZ fails, private subnets lose internet access |
| One NAT Gateway per AZ | Reliability | More hourly charges |
| Second Region | Survives a Region failure | Much higher cost and more work to operate |

For a college project, one NAT Gateway is fine. For a payment system, it is not. Write down why you chose it.

## Check Your Understanding

1. Which pillar is the reason for two Availability Zones?
2. Which two pillars pull against each other in the NAT Gateway decision?
3. Take your last project. Which pillar did you ignore?

Next: [02-design-any-architecture.md](./02-design-any-architecture.md)
