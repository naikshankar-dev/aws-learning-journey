Chapter 5 – Amazon VPC

1. What is Amazon VPC?

Amazon Virtual Private Cloud (VPC) is an isolated virtual network in AWS where we can launch resources such as EC2 instances, RDS databases and Load Balancers.

Key points:

* Provides network isolation.
* Allows control over IP addressing and routing.
* Supports public and private subnets.
* Controls communication between resources.

Example:
A Spring Boot application can run on EC2 in a private subnet while users access it through a public Application Load Balancer.

2. CIDR Blocks and IP Addressing

CIDR defines the IP address range of a network.

Examples:

CIDR	Total IPv4 addresses
10.0.0.0/16	65,536
10.0.1.0/24	256
10.0.1.0/28	16

Important:

* IPv4 uses 32 bits.
* A smaller CIDR prefix number represents a larger address range.
* AWS reserves 5 IPv4 addresses in every subnet.

Example VPC:

* VPC: 10.0.0.0/16
* Public subnet: 10.0.1.0/24
* Private subnet: 10.0.2.0/24

3. Public and Private Subnets

A subnet is a smaller IP address range inside a VPC.

Public Subnet

* Has a route to an Internet Gateway.
* Can host internet-facing resources such as an Application Load Balancer.

Private Subnet

* Does not have a direct route to an Internet Gateway.
* Commonly hosts application servers and databases.

Important:
A public IP alone does not make an EC2 instance publicly reachable. Routing and security rules must also permit access.

4. Internet Gateway (IGW)

An Internet Gateway enables communication between a VPC and the internet.

Key points:

* Attached to a VPC.
* A VPC can have one attached Internet Gateway at a time.
* Public subnet route tables need a route to the IGW.
* Internet-facing resources also need suitable public addressing and security rules.

Example route:

Destination: 0.0.0.0/0
Target: Internet Gateway

0.0.0.0/0 represents all IPv4 destinations.

5. NAT Gateway

A NAT Gateway allows resources in private subnets to initiate outbound internet connections.

Example:
A private EC2 instance needs to download software updates or call an external API.

Traffic flow:

Private EC2 → NAT Gateway → Internet Gateway → Internet

Key points:

* NAT Gateway is deployed in a public subnet.
* A public NAT Gateway uses an Elastic IP.
* Private subnet route table points to the NAT Gateway.
* It does not allow unsolicited inbound internet connections.
* NAT Gateway has hourly and data-processing charges.

6. Route Tables and Routing

Route tables determine where network traffic is directed.

A route contains:

* Destination: Where traffic is going.
* Target: Where traffic should be sent.

Examples:

VPC local route:
10.0.0.0/16 → local

Public subnet:
0.0.0.0/0 → Internet Gateway

Private subnet:
0.0.0.0/0 → NAT Gateway

Important concepts:

* Every VPC has a main route table.
* A subnet without an explicit route-table association uses the main route table.
* Longest prefix match selects the most specific matching route.

7. Security Groups vs Network ACLs

Security Groups

* Operate at the resource/network-interface level.
* Stateful firewall.
* Support Allow rules only.
* Return traffic is automatically allowed for permitted connections.

Network ACLs (NACLs)

* Operate at the subnet level.
* Stateless firewall.
* Support both Allow and Deny rules.
* Rules are evaluated in ascending numerical order.
* Return traffic must be explicitly allowed.

Feature	Security Group	NACL
Level	Resource/ENI	Subnet
Stateful	Yes	No
Rules	Allow only	Allow and Deny
Evaluation	All applicable rules	Lowest numbered matching rule

Java backend example:
Allow the application EC2 security group to access the RDS security group on MySQL port 3306. Avoid opening database access to everyone.

8. VPC Peering

VPC Peering creates a private network connection between two VPCs.

Example:

* VPC A hosts a Spring Boot application.
* VPC B hosts an internal service.
* Peering allows private communication between them.

Key points:

* CIDR ranges must not overlap.
* Both VPCs need appropriate route-table entries.
* Security rules must permit communication.
* VPC Peering is not transitive.

If VPC A is peered with B, and B is peered with C, A cannot automatically communicate with C through B.

9. VPC Endpoints

VPC Endpoints allow private connectivity from a VPC to supported AWS services without requiring public internet access.

Gateway Endpoint

Supports:

* Amazon S3
* Amazon DynamoDB

Example:
A private EC2 instance uploads files to S3 using a Gateway Endpoint without requiring NAT Gateway access for that S3 traffic.

Interface Endpoint

* Uses AWS PrivateLink.
* Creates private network interfaces in subnets.
* Supports many AWS services, including Secrets Manager and SQS.

Example:
A private Spring Boot application retrieves secrets from AWS Secrets Manager using an Interface Endpoint.

10. Practical Java Backend Architecture

A secure AWS architecture for a Spring Boot application:

1. Users access the application through an internet-facing Application Load Balancer.
2. Spring Boot application runs on EC2 in a private subnet.
3. RDS database runs in a private database subnet.
4. NAT Gateway provides required outbound internet connectivity.
5. S3 Gateway Endpoint enables private S3 access.
6. Interface Endpoints can provide private access to services such as Secrets Manager.

Chapter 5 – Key Takeaways

* VPC provides an isolated network in AWS.
* CIDR defines IP address ranges.
* Subnets divide a VPC into smaller networks.
* Internet Gateway enables internet connectivity.
* NAT Gateway provides outbound internet access for private resources.
* Route tables control traffic direction.
* Security Groups are stateful; NACLs are stateless.
* VPC Peering connects two VPCs privately.
* VPC Endpoints provide private access to supported AWS services.

Learning Status

Chapter 5 – Amazon VPC: Completed.

Next Chapter: Amazon RDS.
