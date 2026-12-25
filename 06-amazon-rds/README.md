Chapter 6 – Amazon RDS

1. What is Amazon RDS?

Amazon Relational Database Service (RDS) is a managed AWS service used to set up, operate, and scale relational databases.

AWS manages many infrastructure tasks, including:

* Database provisioning
* Automated backups
* Software patching
* Monitoring
* High availability options
* Database recovery

Supported Database Engines

* MySQL
* PostgreSQL
* MariaDB
* Oracle
* Microsoft SQL Server
* Amazon Aurora

RDS vs MySQL on EC2

MySQL on EC2	Amazon RDS
Manage database server yourself	AWS manages much of the infrastructure
Manual backups and maintenance	Managed backup options
Configure high availability yourself	Multi-AZ options
More infrastructure control	Less infrastructure management

Java Backend Example: A Spring Boot application can connect to an Amazon RDS MySQL database using JDBC.

⸻

2. DB Instances, Instance Classes and Storage

An RDS DB instance provides the compute and storage resources needed to run a database.

Instance Classes

Family	Purpose
T	Burstable general-purpose workloads
M	General-purpose workloads
R	Memory-intensive workloads

Instance class determines:

* CPU
* RAM
* Network performance

Storage Types

Storage	Purpose
General Purpose SSD (gp3)	General database workloads
Provisioned IOPS SSD (io2)	I/O-intensive workloads
Magnetic	Legacy storage option

Storage Auto Scaling

Automatically increases allocated database storage when configured thresholds are reached.

Important: Storage Auto Scaling increases storage capacity, not CPU or RAM.

⸻

3. Multi-AZ and High Availability

Multi-AZ improves database availability by maintaining a standby database in another Availability Zone.

How It Works

1. Application sends a database request.
2. Primary DB instance processes the request.
3. Changes are synchronously replicated to the standby.
4. If the primary becomes unavailable, RDS initiates failover.
5. The standby is promoted to primary.

Benefits

* High availability
* Automatic failover
* Improved infrastructure resilience

Important Points

* Traditional Multi-AZ DB instance standby is not intended for read traffic.
* Failover can temporarily interrupt database connections.
* Applications should implement connection retry and recovery handling.

Multi-AZ = High Availability

⸻

4. Read Replicas and Read Scaling

Read Replicas help scale read-heavy database workloads.

How They Work

* Primary database handles writes.
* Read Replicas handle read requests.
* Data is replicated asynchronously.
* Replication lag may occur.

Example

An e-commerce application:

* Place order → Primary database
* Update customer details → Primary database
* View product catalogue → Read Replica
* View order history → Read Replica, if eventual consistency is acceptable

Multi-AZ vs Read Replica

Multi-AZ	Read Replica
High availability	Read scaling
Standby for failover	Handles read requests
Synchronous replication in traditional Multi-AZ DB instances	Asynchronous replication
Not intended for normal read traffic	Supports read traffic

Remember: For immediately consistent reads after a write, read from the primary database.

⸻

5. Backups, Snapshots and Point-in-Time Recovery

Amazon RDS provides backup and recovery capabilities to protect database data.

Automated Backups

* Automatically performed by RDS.
* Support database recovery.
* Standard RDS DB instance backup retention can be configured up to 35 days.

Manual Snapshots

* Created manually by the user.
* Remain until explicitly deleted.
* Useful before major database changes or migrations.

Point-in-Time Recovery (PITR)

Allows restoration of a database to a selected time within its available backup recovery window.

Example

If an application accidentally deletes important employee records, PITR can help restore the database to a point before the deletion.

PITR creates a new DB instance rather than rolling the existing instance backward.

Important Terms

Term	Meaning
RPO	Maximum acceptable data loss
RTO	Maximum acceptable recovery time

⸻

6. RDS Security

Database security protects sensitive application and customer data.

Encryption at Rest

* Uses AWS Key Management Service (KMS).
* Protects stored database data.
* For standard RDS DB instances, encryption is generally selected during creation.
* An existing unencrypted instance usually requires a migration approach to become encrypted.

Encryption in Transit

* Uses TLS/SSL.
* Protects data travelling between Spring Boot and RDS.

Authentication

* Database username and password.
* IAM database authentication for supported engines and configurations.

Security Groups

Example architecture:

Spring Boot EC2 → RDS MySQL

RDS Security Group:

* Inbound protocol: TCP
* Port: 3306
* Source: EC2 application Security Group

Avoid allowing database access from 0.0.0.0/0.

Secrets Manager

Store database credentials securely instead of hardcoding them in application properties or source code.

Best Practices

* Keep RDS in private subnets.
* Use least-privilege permissions.
* Enable encryption.
* Use TLS.
* Store credentials in AWS Secrets Manager.
* Restrict inbound database traffic.

⸻

7. Monitoring and Performance

Amazon RDS integrates with Amazon CloudWatch for monitoring database health and performance.

Important CloudWatch Metrics

Metric	Purpose
CPUUtilization	CPU usage
FreeableMemory	Available memory
DatabaseConnections	Active database connections
FreeStorageSpace	Remaining storage
ReadIOPS	Read operations per second
WriteIOPS	Write operations per second
ReadLatency	Read operation latency
WriteLatency	Write operation latency

Performance Insights / Database Insights

Helps identify database load, expensive queries, and performance bottlenecks.

CloudWatch Alarms

Can monitor metrics and trigger notifications through Amazon SNS.

Common Performance Problems

Problem	Possible Solution
High CPU	Optimize SQL queries and indexes
High DB connections	Review connection pool configuration
Low storage	Increase storage capacity
High query latency	Investigate query plans and I/O
Connection exhaustion	Review pooling and consider RDS Proxy

⸻

8. Connecting RDS with Spring Boot

A Spring Boot application can connect to Amazon RDS using JDBC.

Architecture

Spring Boot Application (EC2)
↓
RDS MySQL Database

Both should communicate through private networking within the VPC.

Step 1: Add MySQL Dependency

Maven:

<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <scope>runtime</scope>
</dependency>

Step 2: Configure Database Connection

application.properties

spring.datasource.url=jdbc:mysql://YOUR_RDS_ENDPOINT:3306/employees
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=false

Never hardcode production database credentials.

Step 3: Configure Database Security

RDS Security Group:

* Allow inbound TCP 3306.
* Set the source to the EC2 application Security Group.
* Do not expose the database publicly.

Step 4: Use AWS Secrets Manager

* Store database credentials in Secrets Manager.
* Attach an IAM Role to EC2.
* Grant the required Secrets Manager permissions.
* Configure Spring Boot to retrieve credentials securely.

Step 5: Configure Connection Pooling

Spring Boot commonly uses HikariCP.

spring.datasource.hikari.maximum-pool-size=10
spring.datasource.hikari.minimum-idle=2
spring.datasource.hikari.connection-timeout=30000

Pool sizes should be chosen based on database capacity and the total number of application instances.

Step 6: Understand RDS Proxy

RDS Proxy manages and pools database connections.

Architecture:

Spring Boot Application
↓
Amazon RDS Proxy
↓
Amazon RDS

Benefits:

* Connection pooling
* Better handling of connection spikes
* Helps manage connections from multiple application instances
* Can improve database connection resilience

⸻

9. Important Revision Points

1. Amazon RDS is a managed relational database service.
2. RDS supports engines such as MySQL, PostgreSQL and Aurora.
3. DB instance class determines compute capacity.
4. Storage Auto Scaling increases storage, not CPU or RAM.
5. Multi-AZ improves high availability.
6. Read Replicas help scale read-heavy workloads.
7. Read Replica replication is asynchronous.
8. Automated backups support recovery within the retention period.
9. Manual snapshots remain until deleted.
10. PITR restores a database to a selected point in time.
11. KMS supports encryption at rest.
12. TLS protects data in transit.
13. CloudWatch monitors RDS performance.
14. Spring Boot connects to RDS using JDBC.
15. HikariCP manages database connection pooling.
16. RDS Proxy helps manage database connections.

⸻

10. Real-World Java Backend Architecture

Example: Employee Management Application

* Spring Boot runs on EC2.
* Amazon RDS MySQL stores employee records.
* IAM Role provides application access to AWS services.
* Secrets Manager stores database credentials.
* Security Groups restrict database access.
* CloudWatch monitors performance.
* Multi-AZ supports high availability.
* Read Replicas support read-heavy workloads.

Architecture Flow

             Users
               |
               v
       Application Load Balancer
               |
               v
       Spring Boot on EC2
          (Private Subnet)
               |
               v
          RDS MySQL
          (Private Subnet)
               |
       ------------------
       |                |
       v                v
   Multi-AZ         Read Replica
   Standby          (Read Scaling)
