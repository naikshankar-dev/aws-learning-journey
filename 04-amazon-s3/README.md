Chapter 4: Amazon S3 (Simple Storage Service)

1. What is Amazon S3?

Amazon S3 is an object storage service provided by AWS.

It is used to store:

* Images
* Documents
* Videos
* Application logs
* Backups
* Static files

Java Backend Example

In an Employee Management application:

* Spring Boot receives an employee’s profile picture.
* The application uploads the picture to S3.
* MySQL stores the S3 object key.
* The application retrieves the image when required.

S3 stores files, while MySQL stores application data and references.

⸻

2. Buckets and Objects

Bucket

A bucket is a container used to store objects in S3.

Object

An object consists of:

* Object data
* Object key
* Metadata

Example:

employee-management-files/
    employees/
        101/
            profile.jpg
        102/
            profile.jpg

Bucket name:
employee-management-files

Object key:
employees/101/profile.jpg

Important points:

* Bucket names must be globally unique within an AWS partition.
* Object keys identify objects inside a bucket.
* Folders are logical prefixes, not traditional physical directories.
* Different buckets can contain objects with the same key.

⸻

3. Bucket Naming and AWS Regions

Important bucket naming rules:

* 3–63 characters.
* Lowercase letters, numbers, periods and hyphens.
* Must start and end with a letter or number.
* Must be unique within the AWS partition.

Examples of AWS Regions:

* Mumbai: ap-south-1
* Hyderabad: ap-south-2

Important:

* An S3 bucket is created in a specific AWS Region.
* Standard S3 storage automatically provides redundancy across multiple Availability Zones in its Region.
* We do not select individual Availability Zones for a standard S3 bucket.

AWS Partitions

* aws – Standard commercial AWS Regions.
* aws-cn – China Regions.
* aws-us-gov – AWS GovCloud Regions.

⸻

4. S3 Storage Classes

Storage classes help optimize storage costs based on access patterns.

Storage Class	Use Case
S3 Standard	Frequently accessed data
S3 Intelligent-Tiering	Changing or unpredictable access patterns
S3 Standard-IA	Infrequently accessed data
S3 Glacier Flexible Retrieval	Archival data requiring retrieval
S3 Glacier Deep Archive	Long-term archival

Important points:

* Intelligent-Tiering automatically moves eligible objects between access tiers based on access patterns.
* Standard-IA is suitable for infrequently accessed files.
* Glacier classes are designed for archival storage.
* Retrieval charges and minimum storage duration charges may apply.

⸻

5. S3 Versioning

Versioning maintains multiple versions of an object in the same bucket.

Example:

An application uploads:
employees/101/profile.jpg

If another image is uploaded using the same key, S3 creates a new version when versioning is enabled.

Important concepts:

1. Previous versions remain available.
2. A normal GET request retrieves the latest version.
3. Deleting an object generally creates a Delete Marker.
4. Previous versions are not automatically permanently deleted.
5. Versioning can be enabled or suspended.
6. Once enabled, versioning cannot return to the never-versioned state.

Benefits

* Recover accidentally overwritten files.
* Recover deleted objects.
* Maintain historical versions.

Note: Versioning increases storage usage and cost. Lifecycle rules can manage old versions.

⸻

6. Bucket Policies and Access Control

S3 supports resource-based policies called Bucket Policies.

IAM Policy

* Attached to an IAM user, group or role.
* Controls what that identity can access.

Bucket Policy

* Attached directly to an S3 bucket.
* Controls access to that bucket and its objects.

Important Policy Fields

* Version
* Statement
* Effect
* Principal
* Action
* Resource

Example actions:

* s3:GetObject
* s3:PutObject
* s3:DeleteObject

Important:

* Explicit Deny overrides Allow.
* Block Public Access helps prevent unintended public exposure.
* Keep public access blocked unless there is a reviewed business requirement.

Java Backend Integration

When Spring Boot runs on EC2:

1. Attach an IAM Role to EC2.
2. Give the role only required S3 permissions.
3. AWS SDK obtains temporary credentials.
4. The application accesses S3 without hardcoded access keys.

⸻

7. S3 Lifecycle Policies

Lifecycle policies automate object management.

They support:

Transition

Move objects to cheaper storage classes after a specified period.

Expiration

Delete objects after a specified period.

Common Use Cases

* Move old documents to archival storage.
* Delete temporary application files.
* Remove old noncurrent object versions.

Lifecycle rules can target:

* Entire buckets
* Object prefixes
* Object tags
* Current and noncurrent versions

Important:
In a versioned bucket, expiration of a current object generally creates a Delete Marker. Previous versions may remain until separately expired or permanently deleted.

⸻

8. Spring Boot Integration with AWS S3

AWS SDK for Java 2.x allows Java applications to interact with AWS services.

Step 1: Add Dependency

Use the AWS SDK for Java 2.x BOM and S3 dependency in Gradle.

dependencies {
    implementation platform(
        "software.amazon.awssdk:bom:${awsSdkVersion}"
    )
    implementation "software.amazon.awssdk:s3"
}

Define awsSdkVersion using a current AWS SDK v2 release.

Step 2: Configure S3 Client

@Configuration
public class S3Config {
    @Bean
    public S3Client s3Client() {
        return S3Client.builder()
                .region(Region.AP_SOUTH_1)
                .build();
    }
}

The default credentials provider chain can obtain credentials from the EC2 IAM role.

Step 3: Upload an Object

public String uploadFile(MultipartFile file)
        throws IOException {
    String key = "employees/" + UUID.randomUUID()
            + "/" + file.getOriginalFilename();
    PutObjectRequest request = PutObjectRequest.builder()
            .bucket(bucketName)
            .key(key)
            .contentType(file.getContentType())
            .build();
    s3Client.putObject(
            request,
            RequestBody.fromInputStream(
                    file.getInputStream(),
                    file.getSize()
            )
    );
    return key;
}

Step 4: Download an Object

public byte[] downloadFile(String key) {
    GetObjectRequest request = GetObjectRequest.builder()
            .bucket(bucketName)
            .key(key)
            .build();
    return s3Client.getObjectAsBytes(request)
            .asByteArray();
}

Step 5: Delete an Object

public void deleteFile(String key) {
    DeleteObjectRequest request =
            DeleteObjectRequest.builder()
                    .bucket(bucketName)
                    .key(key)
                    .build();
    s3Client.deleteObject(request);
}

Note: Imports, dependency injection and supporting class fields are omitted from these examples.

⸻

9. Production Best Practices

1. Keep S3 buckets private by default.
2. Use IAM Roles instead of hardcoded access keys.
3. Apply least-privilege permissions.
4. Validate uploaded file types and sizes.
5. Generate safe, unique object keys.
6. Store S3 object keys in the database instead of permanent public URLs.
7. Use presigned URLs for temporary access when appropriate.
8. Handle AWS SDK exceptions properly.
9. Avoid loading very large files entirely into application memory.
10. Use lifecycle policies to manage storage costs.

⸻

10. Important Interview Questions

Q1. What is Amazon S3?

Amazon S3 is an object storage service used to store and retrieve files and other unstructured data.

Q2. What is the difference between S3 and EBS?

S3 provides object storage, whereas EBS provides block storage that can be attached to EC2 instances.

Q3. What is an S3 Bucket?

A bucket is a container used to store S3 objects.

Q4. What is S3 Versioning?

Versioning maintains multiple versions of an object and helps recover overwritten or deleted files.

Q5. What is a Bucket Policy?

A resource-based JSON policy attached to an S3 bucket to control access.

Q6. What is an S3 Lifecycle Policy?

A policy that automates object transitions between storage classes and expiration.

Q7. How does Spring Boot access S3 securely?

By using AWS SDK for Java and an IAM Role that provides temporary credentials.

Q8. Why store an S3 object key in MySQL?

It allows the application to reference the stored object without storing the actual file in the relational database.

⸻

Learning Status

* [x]	S3 Fundamentals
* [x]	Buckets and Objects
* [x]	Bucket Naming and Regions
* [x]	Storage Classes
* [x]	Versioning
* [x]	Bucket Policies and Access Control
* [x]	Lifecycle Policies
* [x]	Spring Boot Integration with AWS SDK

Chapter 4: Amazon S3 – Completed
