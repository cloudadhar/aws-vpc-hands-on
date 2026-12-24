# Architecture Exercise

Draw your own architecture. Use draw.io, Excalidraw or paper.

## Part 1 - Draw What You Built

- Region `ap-south-1` and two Availability Zones
- `aws-vpc-hands-on` `10.0.0.0/16` with its four `/24` subnets
- Internet Gateway, and NAT Gateway in `public-subnet-a`
- `public-rt` and `private-rt` with their routes
- `public-server`, `private-server` and their security group

Draw these traffic flows:

- `public-server` -> Internet Gateway -> internet
- `private-server` -> NAT Gateway -> Internet Gateway -> internet
- No path from the internet directly to `private-server`

## Part 2 - Design One of These

- College fest ticket website
- Hospital appointment system
- Food ordering app for your hostel

First answer the eight questions in [02-design-any-architecture.md](./02-design-any-architecture.md), then draw.

## Part 3 - Explain Your Decisions

Write one line for each pillar: what you did, or why you skipped it.

| Pillar | My decision |
|---|---|
| Operational Excellence | |
| Security | |
| Reliability | |
| Performance Efficiency | |
| Cost Optimization | |
| Sustainability | |

Do not show account IDs, access keys or public IPs in your diagram.
