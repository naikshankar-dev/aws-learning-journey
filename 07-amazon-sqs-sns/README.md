Chapter 7: Amazon SQS and SNS

1. Introduction

AWS provides two messaging services for building event-driven and loosely coupled applications.

Amazon SQS (Simple Queue Service)

* Fully managed message queuing service.
* Stores messages until consumers process and delete them.
* Consumers poll the queue to retrieve messages.
* Helps decouple microservices.

Amazon SNS (Simple Notification Service)

* Fully managed publish-subscribe messaging service.
* Publishers send messages to SNS topics.
* SNS delivers messages to subscribed endpoints.
* Supports SQS, Lambda, HTTP/S, email and SMS subscribers.

Key difference:

* SQS = Message Queue (consumers pull).
* SNS = Publish/Subscribe (SNS pushes to subscribers).

2. SQS Queues and Messages

Basic message flow:

1. Producer sends a message.
2. SQS stores the message.
3. Consumer receives the message.
4. Consumer processes it.
5. Consumer deletes it after successful processing.

Important concepts:

* Visibility Timeout: Hides a received message temporarily while it is being processed.
* Message Retention: Default retention is 4 days; configurable from 1 minute to 14 days.
* At-least-once delivery: Standard queues can deliver duplicate messages.
* Messages should be deleted only after successful processing.

3. Standard vs FIFO Queues

Standard Queue

* High throughput.
* Ordering is not guaranteed.
* Duplicate message delivery is possible.
* Suitable for high-volume asynchronous processing.

FIFO Queue

* Preserves message ordering within a message group.
* Supports deduplication.
* Suitable when ordering is important.
* Uses MessageGroupId and MessageDeduplicationId.

FIFO deduplication has a 5-minute deduplication interval. It does not replace application-level idempotency.

4. Visibility Timeout, Long Polling and DLQ

Visibility Timeout

After a consumer receives a message, SQS temporarily hides it.

If the consumer does not delete the message before the timeout expires, it becomes available again.

Long Polling

* Waits for messages instead of returning immediately.
* Can wait up to 20 seconds.
* Reduces empty responses and unnecessary polling.

Dead Letter Queue (DLQ)

A DLQ stores messages that repeatedly fail processing.

A redrive policy defines the maximum receive count before messages are moved to the DLQ.

DLQs help investigate failed messages without repeatedly blocking normal processing.

5. Amazon SNS Topics and Subscribers

SNS follows the Publish/Subscribe model.

Flow:

Publisher → SNS Topic → Subscribers

Supported subscribers include:

* SQS
* AWS Lambda
* HTTP/HTTPS endpoints
* Email
* SMS

One published message can be delivered to multiple subscribers.

6. SNS Fanout with Multiple SQS Queues

Example: An e-commerce application.

An Order Service publishes an ORDER_CREATED event to an SNS topic.

SNS distributes the event to:

* Payment SQS Queue
* Inventory SQS Queue
* Notification SQS Queue

Each service independently consumes its queue.

Benefits:

* Independent processing.
* Loose coupling.
* Better scalability.
* Failure isolation.
* Independent retry mechanisms.

The SQS queue policy must allow the SNS topic to send messages.

Important: One shared SQS queue distributes work among competing consumers. SNS with multiple SQS queues broadcasts copies to independent services.

7. Spring Boot Integration with AWS SDK for Java 2.x

Maven dependencies

Use the AWS SDK for Java 2.x BOM and define its current version in your Maven properties.

Required modules:

* software.amazon.awssdk:sqs
* software.amazon.awssdk:sns

Configure SQS Client

@Bean
public SqsClient sqsClient() {
    return SqsClient.builder()
        .region(Region.AP_SOUTH_1)
        .credentialsProvider(
            DefaultCredentialsProvider.create()
        )
        .build();
}

Send an SQS Message

SendMessageRequest request =
    SendMessageRequest.builder()
        .queueUrl(queueUrl)
        .messageBody("Order created")
        .build();
sqsClient.sendMessage(request);

Receive and Delete an SQS Message

ReceiveMessageRequest request =
    ReceiveMessageRequest.builder()
        .queueUrl(queueUrl)
        .maxNumberOfMessages(10)
        .waitTimeSeconds(20)
        .build();
List<Message> messages =
    sqsClient.receiveMessage(request).messages();
for (Message message : messages) {
    try {
        processOrder(message.body());
        sqsClient.deleteMessage(
            DeleteMessageRequest.builder()
                .queueUrl(queueUrl)
                .receiptHandle(message.receiptHandle())
                .build()
        );
    } catch (Exception e) {
        // Do not delete.
        // Message can become visible again.
    }
}

This is an illustrative example. Production consumers also need managed polling, appropriate visibility timeouts, retry handling, idempotency and monitoring.

Publish an SNS Message

PublishRequest request =
    PublishRequest.builder()
        .topicArn(topicArn)
        .message("ORDER_CREATED")
        .build();
snsClient.publish(request);

IAM Permissions

Typical permissions:

Application	IAM Permission
SQS Producer	sqs:SendMessage
SQS Consumer	sqs:ReceiveMessage
SQS Consumer	sqs:DeleteMessage
SNS Publisher	sns:Publish

Use IAM Roles instead of hardcoded AWS access keys.

8. Real-world Architecture

Example: E-commerce order processing.

             Customer
                 |
                 v
          Order Service
           (Spring Boot)
                 |
                 v
             SNS Topic
                 |
        +--------+--------+
        |        |        |
        v        v        v
     Payment Inventory Notification
      Queue    Queue      Queue
        |        |         |
        v        v         v
     Payment  Inventory Notification
     Service   Service    Service

Failure Handling

1. Consumer receives a message.
2. Processing fails.
3. Message becomes visible again after the visibility timeout.
4. Retries occur.
5. After the configured maximum receive count, the message moves to the DLQ.

Idempotency

Standard SQS can deliver duplicate messages.

For payment processing, use an idempotency key such as orderId or paymentRequestId.

Before processing, check whether the business operation has already been completed. Use reliable database constraints or records to prevent duplicate charges.

9. SQS/SNS vs RabbitMQ

AWS	RabbitMQ Equivalent
SNS Topic	Exchange
SQS Queue	Queue
SNS Subscription	Binding
SQS Consumer	RabbitMQ Consumer

Both support asynchronous messaging, but AWS provides managed messaging services.

10. Best Practices

* Use IAM Roles and least-privilege permissions.
* Enable long polling.
* Configure appropriate visibility timeouts.
* Configure DLQs and redrive policies.
* Implement idempotent consumers.
* Monitor queue depth and message age.
* Use FIFO when message ordering is required.
* Use SNS fanout for independent service processing.
* Avoid deleting messages before successful processing.

Chapter 7 Summary

Learned:

* SQS fundamentals and message processing.
* Standard vs FIFO queues.
* Visibility Timeout and Long Polling.
* Dead Letter Queues.
* SNS topics and subscribers.
* SNS fanout architecture.
* Spring Boot integration using AWS SDK for Java 2.x.
* Event-driven microservices architecture.
