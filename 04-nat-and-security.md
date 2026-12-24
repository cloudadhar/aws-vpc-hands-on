# NAT Gateway, Security Groups and NACLs

Goal: Understand how a private server goes out safely, and how traffic is filtered.

> Routes decide where traffic can go. Security Groups decide what traffic is allowed.

## NAT Gateway

A private server sometimes needs the internet, for example to download patches. It should still not be reachable from the internet. A public NAT Gateway lives in a public subnet, uses an Elastic IP, and the private route table sends `0.0.0.0/0` to it.

```text
private-server -> private-rt -> NAT Gateway (public subnet) -> public-rt -> Internet Gateway -> internet
```

| | Internet Gateway | NAT Gateway |
|---|---|---|
| Direction | Two-way | Outbound only |
| Used by | Public subnets | Private subnets |
| Where it lives | Attached to the VPC | In a public subnet |
| Charge | No hourly charge | Per hour and per GB |

| Design | Result |
|---|---|
| No NAT | Private subnets have no internet access |
| One NAT in AZ A (this lab) | Lower cost, but all private subnets depend on one AZ |
| One NAT per AZ, same-AZ routing | Production design, higher cost |

AWS also has a regional NAT Gateway that does not need a public subnet. This lab uses the zonal type because the routing is easier to see.

## Security Groups vs Network ACLs

| Characteristic | Security Group | Network ACL |
|---|---|---|
| Scope | Instance or ENI | Subnet |
| Rules | Allow only | Allow and deny |
| State | Stateful | Stateless |
| Return traffic | Automatically allowed | Must be allowed explicitly |
| Evaluation | All attached rules combine | Lowest matching rule number wins |
| Default behavior | New group: no inbound, all outbound | Default NACL allows all; a custom one starts with deny |
| Best use | Main firewall | Subnet guardrail or explicit deny |

This lab keeps the default NACL and uses Security Groups.

## Security Groups in a Real Application

| Security Group | Inbound rule | Source |
|---|---|---|
| Load balancer | TCP 443 | `0.0.0.0/0` |
| App servers | App port | Load balancer security group |
| Database | TCP 3306 | App security group |

Use a security group as the source, not an IP range. When the app grows from one server to ten, no rule changes.

## Check Your Understanding

1. Where does a public NAT Gateway live, and why there?
2. Why can nobody on the internet start a connection to `private-server`?
3. What happens to the private subnets in AZ B if the only NAT Gateway is in AZ A and AZ A fails?

Next: build it with the steps in [README.md](./README.md)
