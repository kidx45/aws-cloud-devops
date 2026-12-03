# Network plan

Complete this before you create any resources, and send it to your mentor with your diagram.

- **Region:** eu-north-1
- **VPC CIDR (10.N.0.0/16):** 10.15.0.0/16

## Subnets

AWS reserves 5 addresses in every subnet. Show how you worked out each range.

| Subnet | CIDR | Usable range | Usable IPs | AZ | Purpose |
| --- | --- | --- | --- | --- | --- |
| public | 10.15.1.0/24 | 10.15.1.4/24 - 10.15.1.255/24 | 251 | eu-north-1a | Hosts the EC2 instance |
| private-a | 10.15.2.0/24 | 10.15.2.4/24 - 10.15.2.255/24 | 251 | eu-north-1a | RDS subnet group (part 1) |
| private-b | 10.15.3.0/24 | 10.15.3.4/24 - 10.15.3.255/24 | 251 | eu-north-1b | RDS subnet group (part 2) |

## Route tables

| Route table | Routes | Associated subnets |
| --- | --- | --- |
| main | local only | none (left untouched) |
| public-rt | local + 0.0.0.0/0 | public |
| private-rt | local only | private network for RDS |

## Questions

Answer each in one or two sentences, in your own words.

1. What is a VPC, and how is it different from a subnet?
2. What does /16 mean?
3. What makes a subnet public?
4. Why do we separate public and private subnets?
5. Why does RDS need a DB subnet group that covers two Availability Zones?
6. Why must the database not be publicly accessible?

Answer

1. A VPC is your own isolated virtual network in AWS, defined by one big IP range (here 10.15.0.0/16). A subnet is a smaller slice of that range that lives in a single Availability Zone, and it's where you actually place resources like EC2 and RDS.
2. The first 16 bits of the address are fixed as the network part (10.15), and the remaining 16 bits are for hosts. That gives 2¹⁶ = 65,536 addresses.
3. Its route table has a route sending 0.0.0.0/0 to an Internet Gateway. Without that route the subnet is private, even if it sits in the same VPC. (An instance also needs a public IP to be reachable from the internet.)
4. Public subnets hold only what must be reachable from the internet (the web server), while private subnets hold things that should never be exposed (the database). If one layer is compromised or misconfigured, the private one still has no direct route from the internet.
5. RDS requires subnets in at least two Availability Zones, even for a Single-AZ database. That lets AWS place or move the database in another AZ if one has a problem, and it keeps Multi-AZ possible later without rebuilding the network.
6. A public database is reachable by anyone on the internet, who could try to guess the password or exploit a vulnerability. Keeping it private, with a security group that only allows the app server, means the only path to the data goes through your application.
