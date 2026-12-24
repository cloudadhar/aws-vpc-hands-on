# How to Design Any Architecture

Goal: Ask the right questions first. The services come later.

Example used here: a ticket website for a college fest.

## Before You Draw Anything, Ask

| No | Question | Example answer | What it decides |
|---:|---|---|---|
| 1 | Who will use it? | Students, mostly on mobile | Region, CloudFront |
| 2 | How many at the same time? | 5,000 when tickets open at 10 AM | Load balancer, Auto Scaling |
| 3 | What must never go wrong? | The same seat sold twice | Relational database with transactions |
| 4 | What data do we keep? | Name, phone, payment status | Encryption, private subnet |
| 5 | What should be public? | Only the website, never the database | Public and private subnets |
| 6 | How long can it be down? | 5 minutes is okay, one day is not | Two Availability Zones |
| 7 | What can happen later? | Sending the ticket email | Queue (SQS) |
| 8 | What is the budget? | Busy one day, quiet all year | Scale down after the rush |

## Then Draw in This Order

1. **Region and Availability Zones** - close to your users, at least two AZs
2. **VPC and CIDR** - big enough to grow, not overlapping with other networks
3. **Subnets** - public for the load balancer and NAT, private for app and database
4. **Routes** - what goes to the Internet Gateway, what goes to NAT, what stays local
5. **Security Groups** - each layer accepts traffic only from the layer in front of it
6. **Services** - the simplest one that does the job
7. **Failure** - cross out one box at a time and ask what still works
8. **Review** - check the design against the [6 pillars](./01-aws-6-pillars.md)

## The Fest Website, Designed

```mermaid
flowchart LR
    u((Students)) --> cf[CloudFront + WAF]
    cf --> s3[(S3 photos)]
    cf --> alb
    subgraph vpc[VPC]
        subgraph pub[Public subnets, 2 AZs]
            alb[Load balancer]
        end
        subgraph app[Private app subnets, 2 AZs]
            srv[App servers, Auto Scaling]
        end
        subgraph data[Private data subnets, 2 AZs]
            db[(RDS Multi-AZ)]
        end
    end
    alb --> srv --> db
    srv --> q[SQS] --> l[Lambda sends email]
```

## Check Your Understanding

1. Why does picking services come at step 6 and not step 1?
2. Which question decides whether you need a second Region?
3. Answer the eight questions for a hospital appointment system. What changes?

Next: [03-vpc-cidr-subnets-routing.md](./03-vpc-cidr-subnets-routing.md)
