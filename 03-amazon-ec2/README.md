Chapter 3 – Amazon EC2 (Elastic Compute Cloud)

1. What is Amazon EC2?

Amazon EC2 (Elastic Compute Cloud) is an AWS service that provides virtual servers called EC2 instances.

These instances can be used to:

* Host backend applications.
* Run Java and Spring Boot applications.
* Deploy REST APIs and microservices.
* Run databases and other workloads.

Example:

Instead of purchasing and maintaining a physical server, we can launch an EC2 instance on AWS and deploy our Spring Boot application on it.

2. EC2 Instance Types

An EC2 instance type determines the hardware capacity available to the virtual server.

It mainly defines:

* CPU
* RAM
* Network performance

Common instance families

Family	Purpose
T	Burstable general-purpose workloads
M	General-purpose workloads
C	Compute-intensive workloads
R	Memory-intensive workloads
G / P	Graphics and accelerated computing

Example:

t3.medium provides:

* 2 vCPUs
* 4 GiB RAM

For a typical Spring Boot backend application, a general-purpose instance can be a starting point. Actual sizing depends on workload, traffic and resource usage.

3. What is an AMI?

AMI stands for Amazon Machine Image.

An AMI is a template used to launch EC2 instances.

It contains information such as:

* Operating system.
* Pre-installed software.
* Configuration.
* Storage volume mappings.

Types of AMIs

1. AWS-provided AMIs.
2. Marketplace AMIs.
3. Custom AMIs.

Example:

If we select an Amazon Linux AMI while launching EC2, AWS uses that image as the blueprint for creating the instance.

Remember:

* AMI = Blueprint/template.
* EC2 instance = Actual running virtual server.

One AMI can be used to launch multiple EC2 instances.

4. What are EC2 Key Pairs?

Key pairs are used to securely authenticate when connecting to an EC2 instance.

A key pair consists of:

* Public key: Stored on the EC2 instance.
* Private key: Kept securely by the user.

For Linux instances, SSH commonly uses the private key file (.pem) to authenticate.

Example SSH command:

ssh -i my-key.pem ec2-user@<PUBLIC_IP>

Important security practices

* Never share your private key.
* Never upload .pem files to GitHub.
* Restrict access to private keys.
* Losing the private key can make access difficult unless another recovery method is configured.

Windows instances commonly use Remote Desktop Protocol (RDP); key pairs can be used to retrieve the initial administrator password.

5. What are Security Groups?

A Security Group acts as a virtual firewall for EC2 instances.

It controls:

* Inbound traffic: Traffic coming into the instance.
* Outbound traffic: Traffic going out from the instance.

Common ports

Port	Purpose
22	SSH
80	HTTP
443	HTTPS
8080	Common Spring Boot application port

Example:

Suppose a Spring Boot application runs on port 8080.

To access it directly from an external client, the EC2 Security Group must allow inbound TCP traffic on port 8080 from the intended source.

Important characteristics

* Security Groups are stateful.
* If inbound traffic is allowed, response traffic is automatically allowed.
* Rules should follow the Principle of Least Privilege.

Production practice: Prefer exposing HTTPS through an Application Load Balancer or reverse proxy instead of exposing the application port directly to the internet.

6. What is EBS?

EBS stands for Elastic Block Store.

It provides persistent block storage volumes that can be attached to EC2 instances.

It can store:

* Operating system files.
* Application files.
* Logs.
* Other persistent data.

EBS vs S3

EBS	S3
Block storage	Object storage
Attached to EC2 instances	Accessed through APIs/HTTP
Suitable for disks and filesystems	Suitable for files, documents and backups
Commonly used as EC2 storage	Commonly used for application file storage

Important:

* EBS data normally persists when an EC2 instance is stopped.
* When an instance is terminated, the EBS volume may be deleted depending on its Delete on Termination setting.
* Instance Store is temporary storage tied to the physical host.

7. Public IP vs Private IP

Public IP

* Used for communication over the internet.
* Can be accessed externally when network routing and security rules allow it.
* A public IPv4 address is not automatically assigned to every EC2 instance.
* A standard public IPv4 address can change after stopping and starting an instance.

Private IP

* Used for communication within private networks, such as a VPC.
* Commonly used for internal communication between backend services and databases.
* Not directly reachable from the public internet.

Elastic IP

An Elastic IP is a static public IPv4 address that can be associated with an EC2 instance.

Backend example:

A Spring Boot application hosted on EC2 can communicate with an RDS database using private networking. The database should generally not be exposed directly to the public internet.

8. Deploying a Spring Boot Application on EC2

Consider a Java backend application packaged as a JAR file.

Deployment steps

1. Launch an EC2 instance.
2. Select an appropriate AMI and instance type.
3. Configure a key pair.
4. Configure the Security Group.
5. Connect to the instance using SSH or another supported access method.
6. Install a compatible Java version.
7. Transfer the Spring Boot JAR file.
8. Start the application.
9. Allow the required application traffic.
10. Test the application endpoint.

Example commands

Install Java 21 on a compatible Amazon Linux image:

sudo dnf install java-21-amazon-corretto -y

Transfer the JAR from a local machine:

scp -i my-key.pem target/myapp.jar ec2-user@<PUBLIC_IP>:/home/ec2-user/

Run the application:

java -jar myapp.jar

The application will start on the port configured in Spring Boot, commonly 8080.

Production considerations

For production deployments, consider:

* Running the application as a managed Linux service.
* Using an Application Load Balancer.
* Enabling HTTPS.
* Using IAM Roles instead of hardcoded AWS credentials.
* Monitoring application logs and metrics using CloudWatch.
* Storing secrets securely using AWS Secrets Manager.

⸻

9. Key Takeaways

* EC2 provides virtual servers in AWS.
* Instance types determine CPU, RAM and networking capacity.
* AMIs are templates used to launch instances.
* Key pairs help securely authenticate to EC2.
* Security Groups control inbound and outbound traffic.
* EBS provides persistent block storage.
* S3 provides object storage.
* Public IPs support internet communication; private IPs support internal communication.
* Spring Boot applications can be deployed on EC2 as executable JAR files.

10. Interview Questions to Practice

1. What is Amazon EC2?
2. What is the difference between an AMI and an EC2 instance?
3. How do you choose an EC2 instance type?
4. What is the purpose of an EC2 key pair?
5. What is a Security Group? Is it stateful or stateless?
6. What is the difference between EBS and S3?
7. What is the difference between public and private IP addresses?
8. How would you deploy a Spring Boot application on EC2?

Learning Status

* [x]	EC2 Fundamentals
* [x]	EC2 Instance Types
* [x]	AMIs
* [x]	Key Pairs
* [x]	Security Groups
* [x]	EBS Storage
* [x]	Public vs Private IP
* [x]	Spring Boot Deployment on EC2

Chapter 3: Completed 🚀

