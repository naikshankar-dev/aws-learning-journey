Chapter 2: AWS Identity and Access Management (IAM)

1. What is IAM?

IAM stands for Identity and Access Management.

AWS IAM is a service used to manage access to AWS resources.

It controls:

* Who can access AWS resources.
* What resources they can access.
* What actions they can perform.
* Under what conditions access is allowed.

Example

In a development team:

* Developers need permission to deploy applications.
* Testers need permission to view application logs.
* Administrators need permission to manage infrastructure.

IAM helps assign appropriate permissions to each person.

2. IAM Components

IAM User

Represents an individual identity in AWS.

Example: A developer who needs access to AWS.

IAM Group

A collection of IAM users with common permissions.

Example: Developers group containing multiple developers.

IAM Role

An identity that provides temporary credentials to trusted users or AWS services.

Example: An EC2 instance accessing an S3 bucket using an IAM Role.

IAM Policy

A JSON document defining permissions.

Example: Allowing an application to read objects from an S3 bucket.

3. Principle of Least Privilege

The Principle of Least Privilege means providing only the permissions necessary to perform a particular task.

Example:

* A developer who only needs to view S3 files should not receive permission to delete them.
* An application that only uploads files should not receive full S3 administrator access.

This reduces security risks.

4. IAM Policy Structure

IAM policies are JSON documents.

Example: Allow reading objects from a specific S3 bucket.

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-app-bucket/*"
    }
  ]
}

Important fields

* Version: Policy language version.
* Effect: Allow or Deny.
* Action: Operation permitted or denied.
* Resource: AWS resource to which the permission applies.

In this example, the policy allows reading objects from the specified bucket. It does not grant upload or delete permissions.

5. Root User vs IAM User

Root User	IAM User
Created when AWS account is created	Created within the AWS account
Has full account access	Has assigned permissions
Should be protected carefully	Used for permitted individual access
Avoid routine usage	Can be used for appropriate tasks

AWS Security Best Practices

* Enable MFA on the root user.
* Avoid using root credentials for daily activities.
* Prefer IAM Roles and temporary credentials for AWS workloads.
* Follow the Principle of Least Privilege.

6. IAM Role with EC2 and S3 – Concept

Scenario

A Spring Boot application running on an EC2 instance needs to upload customer documents to an S3 bucket.

Implementation Flow

1. Create an IAM Role with EC2 as its trusted entity.
2. Attach an IAM policy granting s3:PutObject permission to the required S3 bucket.
3. Associate the IAM Role with the EC2 instance through an instance profile.
4. The EC2 instance receives temporary security credentials through the Instance Metadata Service (IMDS).
5. The Java application uses the AWS SDK for Java Default Credentials Provider Chain.
6. AWS SDK retrieves temporary credentials automatically.
7. The application uploads customer documents to the permitted S3 bucket.

Why use IAM Roles?

* Avoid hardcoding AWS access keys and secret keys.
* Reduce the risk of credential exposure.
* Use temporary security credentials.
* Automatically refresh credentials through the SDK.
* Manage permissions centrally without changing application code.

Important AWS Concepts

* IAM Role: Defines permissions and trusted entities.
* IAM Policy: Defines allowed or denied actions.
* Instance Profile: Makes the IAM Role available to EC2.
* IMDS: Provides instance metadata and temporary role credentials.
* AWS SDK: Uses credentials to communicate with AWS services.

Key Takeaway

IAM Roles provide a secure way for AWS services such as EC2 to access other AWS services such as S3 without storing long-term access keys in application code.

7. Learning Status

* [x]	IAM fundamentals
* [x]	IAM Users, Groups, Roles and Policies
* [x]	Principle of Least Privilege
* [x]	IAM Policy structure
* [x]	Root user vs IAM user
* [x]	EC2 to S3 IAM Role concept

Learning Resources

* AWS IAM Documentation: https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html
* AWS IAM Best Practices: https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html
