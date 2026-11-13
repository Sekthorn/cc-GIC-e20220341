# Cloud Lab 4: Amazon VPC with Public and Private Subnets

| Item | Details |
|------|---------|
| Student ID | e20220341 |
| Learner Lab user | voclabs/user5623385=SEK_THORN |
| Region | US East (N. Virginia) `us-east-1` |
| Availability Zone | `us-east-1a` |
| Date | 13 November 2026 |

## Overview

In this lab I built a VPC (`10.0.0.0/24`) with a public subnet and a private subnet. The public subnet routes internet traffic through an internet gateway. The private subnet routes internet traffic through a NAT gateway placed in the public subnet. I launched one EC2 instance in each subnet and used AWS Systems Manager Run Command (`sudo yum update -y`) to test internet access.

## Resources Created

| Resource | Name | ID / Value |
|----------|------|------------|
| VPC | `lab4-vpc` | `vpc-0bdb60c5cb8d1f65f`, CIDR `10.0.0.0/24` |
| Internet gateway | `lab4-internet-gateway` | `igw-0e21dac5b1808fc17` |
| Public subnet | `lab4-public-subnet` | `subnet-07a5406cecbac6aae`, CIDR `10.0.0.0/25` |
| Main route table | (VPC main table) | `rtb-0ae1a6a24c9bb807c` |
| EC2 (public) | `lab4-ec2-01` | `i-06d568d59cace0531`, private IP `10.0.0.62`, public IP `44.203.87.175` |
| Private subnet | `lab4-private-subnet` | `subnet-0f3db557595c16620`, CIDR `10.0.0.128/25` |
| NAT gateway | `lab4-nat-gateway` | `nat-091eaa96fc66c93f7`, Elastic IP `107.22.59.164` |
| Custom route table | `lab4-custom-route-table` | `rtb-08b7c951229625fc2` |
| EC2 (private) | `lab4-ec2-02` | `i-04aab9ffb71a1accd`, private IP `10.0.0.243`, no public IP |

---

## Task 1: Create a VPC

I created `lab4-vpc` with the IPv4 CIDR `10.0.0.0/24` (manual input), no IPv6 CIDR block and default tenancy. The VPC state is Available.

![Task 1: VPC](images/01-vpc.png)

## Task 2: Create an Internet Gateway and Attach It to the VPC

I created `lab4-internet-gateway` and attached it to `lab4-vpc`. Its state is Attached.

![Task 2: Internet gateway](images/02-internet-gateway.png)

## Task 3: Create a Public Subnet

I created `lab4-public-subnet` in `lab4-vpc`, in `us-east-1a`, with CIDR `10.0.0.0/25`.

![Task 3: Public subnet](images/03-public-subnet.png)

## Task 4: Update Route Table and Subnet Associations

In the VPC's main route table I added the route `0.0.0.0/0` -> `lab4-internet-gateway`. I then explicitly associated `lab4-public-subnet` with this route table. This route is what makes the subnet public.

![Task 4: Public route table](images/04-public-route-table.png)

## Task 5: Create an EC2 Instance in the Public Subnet

I launched `lab4-ec2-01` (t2.micro, 8 GiB gp2, no key pair) in `lab4-public-subnet` with auto-assign public IP enabled. I removed the default inbound security group rule because Systems Manager does not need one, and attached the instance profile `LabInstanceProfile`. The instance is Running with the public IP `44.203.87.175`.

![Task 5: EC2 in public subnet](images/05-ec2-public.png)

## Task 6: Run a Command to Test the Internet (Public Subnet)

I ran `sudo yum update -y` on `lab4-ec2-01` (instance ID `i-06d568d59cace0531`) using Run Command with the `AWS-RunShellScript` document. Overall status and detailed status are both **Success**, so the public instance reaches the internet through the internet gateway.

![Task 6: Test public](images/06-test-public.png)

## Task 7: Create a Private Subnet

I created `lab4-private-subnet` in `lab4-vpc`, in `us-east-1a`, with CIDR `10.0.0.128/25`.

![Task 7: Private subnet](images/07-private-subnet.png)

## Task 8: Create a NAT Gateway

I created `lab4-nat-gateway` in `lab4-public-subnet` with connectivity type Public and a newly allocated Elastic IP (`107.22.59.164`). I waited until its state was Available.

![Task 8: NAT gateway](images/08-nat-gateway.png)

## Task 9: Create a Route Table and Update Routes and Subnet Associations

I created `lab4-custom-route-table` in `lab4-vpc` and added the route `0.0.0.0/0` -> `lab4-nat-gateway`. I associated it with `lab4-private-subnet`. The private subnet needs its own route table because its internet traffic goes to the NAT gateway, while the public subnet's traffic goes to the internet gateway.

![Task 9: Private route table](images/09-private-route-table.png)

## Task 10: Launch an EC2 Instance in the Private Subnet

I launched `lab4-ec2-02` with the same settings as `lab4-ec2-01`, but in `lab4-private-subnet` with auto-assign public IP disabled. The instance is Running and has no public IPv4 address (private IP `10.0.0.243`).

![Task 10: EC2 in private subnet](images/10-ec2-private.png)

## Task 11: Run a Command to Test the Internet (Private Subnet)

I ran `sudo yum update -y` on `lab4-ec2-02` (instance ID `i-04aab9ffb71a1accd`) using Run Command. Overall status and detailed status are both **Success**. The private instance reached the internet through the NAT gateway even though it has no public IP address.

![Task 11: Test private](images/11-test-private.png)

## Task 12: Clean Up

After taking all screenshots I deleted the lab resources in this order: terminated both EC2 instances, removed the `0.0.0.0/0` routes, deleted the NAT gateway, released the Elastic IP addresses, detached and deleted the internet gateway, and deleted `lab4-vpc` (which also removed its subnets, route tables and security groups).

---

## Conclusion

**Public vs private subnet.** A subnet is public when its route table has a route to an internet gateway (`0.0.0.0/0` -> IGW) and its instances have public IP addresses. A private subnet has no route to the internet gateway, and its instances have no public IPs.

**How the private instance reaches the internet.** `lab4-ec2-02` sends internet-bound traffic to the NAT gateway in the public subnet, which forwards it through the internet gateway. Internet hosts cannot start connections to the private instance.

## Notes and Deviations

- **AMI:** The lab specifies Amazon Linux 2, but the console offered Amazon Linux 2023 (`al2023-ami-2023.12.20261112.0-kernel-6.18-x86_64`, `ami-096ef200a877f36af`). I used it for both instances. `yum` is an alias for `dnf` on this AMI, so `sudo yum update -y` ran successfully.
- **Instance names in Run Command:** The Run Command page shows instance IDs and internal hostnames, not Name tags. `i-06d568d59cace0531` (`ip-10-0-0-62`) is `lab4-ec2-01`, and `i-04aab9ffb71a1accd` (`ip-10-0-0-243`) is `lab4-ec2-02`.
- **Learner Lab permissions:** Messages such as "Failed to load rule groups" on the VPC page are caused by limited Learner Lab permissions and were ignored, as the lab instructs.
