
# AWS Cloud Fundamentals

## Chapter 1: Cloud Computing Fundamentals

1. What is Cloud Computing?

Cloud computing is the delivery of computing resources such as servers, storage, databases and networking over the internet.

Instead of maintaining physical servers, we can use cloud providers like AWS.

2. Cloud Service Models

Model	Meaning	AWS / Other Example
IaaS	Infrastructure as a Service	Amazon EC2
PaaS	Platform as a Service	AWS Elastic Beanstalk
SaaS	Software as a Service	Gmail

3. AWS Global Infrastructure

* Region: A geographical area where AWS has infrastructure.
* Availability Zone (AZ): An isolated location within an AWS Region.
* Multiple AZs help improve application availability and resilience.

Example:

* Mumbai: ap-south-1
* Singapore: ap-southeast-1

4. Scalability

Scalability is the ability of an application to handle increased workload.

Two types:

* Vertical Scaling: Increasing the capacity of an existing server.
* Horizontal Scaling: Adding more servers to handle increased traffic.

5. High Availability

High availability means designing an application to remain accessible even when some infrastructure components fail.

Deploying resources across multiple Availability Zones can help achieve this.

6. Practical Java Backend Example

Imagine deploying a Spring Boot application on AWS:

* EC2: Hosts the Spring Boot application.
* Load Balancer: Distributes incoming traffic.
* Auto Scaling: Automatically adjusts the number of EC2 instances.
* Multiple AZs: Help improve availability.

7. Key Takeaways

* Understand the basics of cloud computing.
* Know the difference between IaaS, PaaS and SaaS.
* Understand AWS Regions and Availability Zones.
* Know vertical and horizontal scaling.
* Understand scalability and high availability.

Learning Status

* [x]	Cloud Computing Fundamentals
* [ ]	AWS IAM
* [ ]	Amazon EC2
* [ ]	Amazon S3
* [ ]	Amazon RDS

Learning Resources

* AWS Skill Builder
* AWS Official YouTube Channel
* AWS Documentation
