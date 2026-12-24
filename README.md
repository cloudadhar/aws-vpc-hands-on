# aws-vpc-hands-on - Cloud Architecture and a Real-World VPC

CloudAdhar<br>

Learn the AWS 6 pillars, learn how to think before you draw an architecture, then build a VPC with public and private subnets, an Internet Gateway, route tables and a NAT Gateway. At the end you prove that a private server can go out to the internet, but nobody can come in.

## Read First

| File | Topic |
|---|---|
| [01-aws-6-pillars.md](./01-aws-6-pillars.md) | AWS Well-Architected 6 pillars, with VPC examples |
| [02-design-any-architecture.md](./02-design-any-architecture.md) | Questions to ask before you design anything |
| [03-vpc-cidr-subnets-routing.md](./03-vpc-cidr-subnets-routing.md) | VPC, CIDR, subnets and route tables |
| [04-nat-and-security.md](./04-nat-and-security.md) | NAT Gateway, Security Groups and NACLs |
| [05-architecture-exercise.md](./05-architecture-exercise.md) | Draw your own architecture |
| [06-cleanup.md](./06-cleanup.md) | Delete everything so you are not billed |

## What You Will Build

```mermaid
flowchart LR
    net((Internet))
    subgraph vpc["aws-vpc-hands-on 10.0.0.0/16"]
        igw[Internet Gateway]
        subgraph pub["public-subnet-a 10.0.1.0/24"]
            ps[public-server]
            nat[NAT Gateway]
        end
        subgraph pri["private-subnet-a 10.0.11.0/24"]
            pv[private-server]
        end
    end
    net <--> igw
    igw <--> ps
    pv -- outbound only --> nat
    nat --> igw
```

The second Availability Zone has the same two subnets, ready for high availability.

## Before You Start

- AWS account
- Region: **Asia Pacific (Mumbai) `ap-south-1`** (top-right corner of the console)
- Create a budget first: **Billing -> Budgets -> Zero spend budget**
- No SSH keys or software needed - only a browser

## IP Plan

| Resource | Name | CIDR | AZ |
|---|---|---|---|
| VPC | `aws-vpc-hands-on` | `10.0.0.0/16` | - |
| Public subnet | `public-subnet-a` | `10.0.1.0/24` | ap-south-1a |
| Public subnet | `public-subnet-b` | `10.0.2.0/24` | ap-south-1b |
| Private subnet | `private-subnet-a` | `10.0.11.0/24` | ap-south-1a |
| Private subnet | `private-subnet-b` | `10.0.12.0/24` | ap-south-1b |

A `/24` subnet has 256 addresses; AWS reserves 5, so 251 are usable.

## All Steps at a Glance

| Step | What you do |
|---:|---|
| 1 | Create the VPC |
| 2 | Create the subnets (2 public, 2 private) |
| 3 | Enable auto-assign public IP on the public subnets |
| 4 | Create and attach the Internet Gateway |
| 5 | Create the route tables and associate the subnets |
| 6 | Create the security groups |
| 7 | Launch two test servers |
| 8 | Create the EC2 Instance Connect Endpoint |
| 9 | Test without NAT |
| 10 | Create the NAT Gateway and add the route |
| 11 | Test again |
| 12 | Cleanup |

---

## Step 1 - Create the VPC

1. Console -> **VPC** -> **Your VPCs** -> **Create VPC**
2. Resources to create: **VPC only**
3. Name tag: `aws-vpc-hands-on`
4. IPv4 CIDR: `10.0.0.0/16`
5. **Create VPC**
6. Select the VPC -> **Actions -> Edit VPC settings** -> tick **Enable DNS hostnames** -> **Save**

## Step 2 - Create the Subnets

1. **Subnets** -> **Create subnet** -> VPC ID: `aws-vpc-hands-on`
2. Add all 4 subnets (use **Add new subnet** for each):

| Subnet name | Availability Zone | IPv4 subnet CIDR |
|---|---|---|
| `public-subnet-a` | ap-south-1a | `10.0.1.0/24` |
| `public-subnet-b` | ap-south-1b | `10.0.2.0/24` |
| `private-subnet-a` | ap-south-1a | `10.0.11.0/24` |
| `private-subnet-b` | ap-south-1b | `10.0.12.0/24` |

3. **Create subnet**

## Step 3 - Enable Auto-Assign Public IP (Public Subnets Only)

For `public-subnet-a` and `public-subnet-b`:

1. Select the subnet -> **Actions -> Edit subnet settings**
2. Tick **Enable auto-assign public IPv4 address** -> **Save**

Do **not** do this for the private subnets.

## Step 4 - Create and Attach the Internet Gateway

1. **Internet gateways** -> **Create internet gateway**
2. Name tag: `aws-vpc-hands-on-igw` -> **Create**
3. **Actions -> Attach to VPC** -> `aws-vpc-hands-on` -> **Attach internet gateway**

## Step 5 - Create Route Tables and Associate Subnets

### Public route table

1. **Route tables** -> **Create route table**
2. Name: `public-rt` - VPC: `aws-vpc-hands-on` -> **Create**
3. **Routes** tab -> **Edit routes** -> **Add route**: Destination `0.0.0.0/0` -> Target **Internet Gateway** -> `aws-vpc-hands-on-igw` -> **Save**
4. **Subnet associations** tab -> **Edit subnet associations** -> tick `public-subnet-a` and `public-subnet-b` -> **Save**

### Private route table

1. **Route tables** -> **Create route table**
2. Name: `private-rt` - VPC: `aws-vpc-hands-on` -> **Create**
3. Do not add any route yet. Only the `local` route should be there.
4. **Subnet associations** tab -> **Edit subnet associations** -> tick `private-subnet-a` and `private-subnet-b` -> **Save**

Check: open `aws-vpc-hands-on` -> **Resource map** tab.

> A subnet is public **only** because its route table points to the Internet Gateway - not because of its name.

## Step 6 - Create the Security Groups

**Security groups** -> **Create security group**, VPC: `aws-vpc-hands-on`. Create them in this order:

| Name | Inbound rule | Outbound rule |
|---|---|---|
| `endpoint-sg` | None | SSH (22) to `10.0.0.0/16` (remove the default rule) |
| `server-sg` | SSH (22) from `endpoint-sg` | Leave the default (all traffic) |

SSH is never open to the internet. Only the endpoint from Step 8 can connect to the servers.

## Step 7 - Launch Two Test Servers

These servers are only for testing the network. Nothing is installed on them.

**EC2** -> **Launch instances**, two times:

| Setting | First server | Second server |
|---|---|---|
| Name | `public-server` | `private-server` |
| AMI | Amazon Linux 2023 | Amazon Linux 2023 |
| Instance type | `t3.micro` | `t3.micro` |
| Key pair | Proceed without a key pair | Proceed without a key pair |
| Network settings -> **Edit** -> VPC | `aws-vpc-hands-on` | `aws-vpc-hands-on` |
| Subnet | `public-subnet-a` | `private-subnet-a` |
| Auto-assign public IP | **Enable** | **Disable** |
| Existing security group | `server-sg` | `server-sg` |

Wait until both are **Running**. `private-server` has no public IPv4 address.

## Step 8 - Create the EC2 Instance Connect Endpoint

This lets you open a terminal on a server that has no public IP, from the browser.

1. **VPC** -> **Endpoints** -> **Create endpoint**
2. Name tag: `aws-vpc-hands-on-eice`
3. Type: **EC2 Instance Connect Endpoint**
4. VPC: `aws-vpc-hands-on` - Security group: `endpoint-sg` - Subnet: `private-subnet-a`
5. **Create endpoint** -> wait until the state is **Available** (a few minutes)

To connect: select the server -> **Connect** -> **EC2 Instance Connect** -> **Connect using a private IP** (EC2 Instance Connect Endpoint) -> pick the endpoint -> **Connect**.

## Step 9 - Test Without NAT

Connect to each server and run:

```bash
curl -m 5 https://checkip.amazonaws.com
```

| Server | Result | Why |
|---|---|---|
| `public-server` | Prints its own public IP | `public-rt` has `0.0.0.0/0 -> IGW` |
| `private-server` | Times out | `private-rt` has only the `local` route |

## Step 10 - Create the NAT Gateway and Add the Route

> NAT Gateway is **not free** (charged per hour + per GB, plus its public IP). Delete it at the end (Step 12).

1. **NAT gateways** -> **Create NAT gateway**
2. Name: `aws-vpc-hands-on-nat`
3. If you see **Availability mode**, choose **Zonal**
4. Subnet: **`public-subnet-a`** (not the private one)
5. Connectivity type: **Public** -> **Allocate Elastic IP**
6. **Create NAT gateway** -> wait until the state is **Available**
7. **Route tables** -> `private-rt` -> **Routes** -> **Edit routes** -> **Add route**: Destination `0.0.0.0/0` -> Target **NAT Gateway** -> `aws-vpc-hands-on-nat` -> **Save**

| Route table | Routes | Subnets |
|---|---|---|
| `public-rt` | `10.0.0.0/16 -> local`, `0.0.0.0/0 -> IGW` | public-subnet-a, public-subnet-b |
| `private-rt` | `10.0.0.0/16 -> local`, `0.0.0.0/0 -> NAT Gateway` | private-subnet-a, private-subnet-b |

## Step 11 - Test Again

Run the same command on `private-server`:

```bash
curl -m 5 https://checkip.amazonaws.com
```

Now it prints an IP address. Compare it with the Elastic IP of the NAT Gateway - they are the same. The internet sees the NAT Gateway, never the private server.

The private server can go out, but it still has no public IP, so nobody on the internet can start a connection to it.

## Step 12 - Cleanup

Follow [06-cleanup.md](./06-cleanup.md). Do it the same day.

## Troubleshooting

| Problem | Check |
|---|---|
| `public-server` cannot reach the internet | Public IP assigned? Subnet associated with `public-rt`? IGW attached? |
| Cannot connect to a server | Endpoint **Available**? `server-sg` allows 22 from `endpoint-sg`? `endpoint-sg` allows 22 outbound to `10.0.0.0/16`? |
| `private-server` still times out after NAT | NAT **Available**? NAT in the public subnet? Route added in `private-rt`? |
| Resources missing | Wrong Region - switch to Mumbai `ap-south-1` |

## Learn More

- [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/)
- [What is Amazon VPC?](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)

<div align="center">

[YouTube](https://youtube.com/@cloudadhar) | [Instagram](https://instagram.com/cloudadhar) | [LinkedIn](https://linkedin.com/in/gangadharure)

CloudAdhar - Building Cloud Futures

</div>
