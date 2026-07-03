# AWS S3 File Upload Notification System

## Project Introduction

The AWS S3 File Upload Notification System is a serverless cloud automation project designed to monitor file uploads to an Amazon S3 bucket and send automatic notifications using AWS Lambda and Amazon SNS.

Whenever a user uploads a file to the S3 bucket, an S3 event triggers a Lambda function. The Lambda function processes the uploaded file information and sends an email notification through Amazon SNS. EventBridge can also be configured to schedule automated executions for monitoring and maintenance tasks.

This project demonstrates event-driven architecture using AWS serverless services and helps reduce manual monitoring efforts.

---

## Tools & Services Used

* Amazon S3
* AWS Lambda
* Amazon SNS
* Amazon EventBridge
* AWS IAM
* Amazon CloudWatch
* Python (Boto3 SDK)

---

## Architecture Diagram

![alt text](img/AD.jpg)

---

## Project Steps

### Step 1: Create an S3 Bucket

1. Login to AWS Console.
2. Navigate to Amazon S3.
3. Click Create Bucket.
4. Enter a unique bucket name.
5. Create the bucket.
![alt text](img/s3.png)

---

### Step 2: Create an SNS Topic

1. Open Amazon SNS.
2. Create a Standard Topic.
3. Enter topic name:

```text
file-upload-notification
```

4. Create an Email Subscription.
5. Confirm the subscription from your email inbox.
![alt text](img/sns.png)

---

### Step 3: Create IAM Role for Lambda

Create an IAM role with the following permissions:

```text
AmazonS3ReadOnlyAccess
AmazonSNSFullAccess
AWSLambdaBasicExecutionRole
```

Role Name:

```text
Lambda-S3-SNS-Role
```
![alt text](<img/IAM role.png>)

---

### Step 4: Create Lambda Function

1. Open AWS Lambda.
2. Create Function.
3. Select Runtime:

```text
Python 3.x
```

4. Attach the IAM role created earlier.

Function Name:

```text
s3-upload-trigger
```
![alt text](<img/lambda function.png>)

---

### Step 5: Add Python Code

The Lambda function reads S3 upload events and sends notifications through SNS using the Boto3 SDK.
![alt text](img/py-code.png)

---

### Step 6: Configure S3 Trigger

1. Open Lambda Function.
2. Click Add Trigger.
3. Select Amazon S3.
4. Choose your bucket.
5. Select Event Type:

```text
ObjectCreated (PUT)
```

6. Save configuration.
![alt text](img/configure.png)

---

### Step 7: Test the Project

1. Upload a file to the S3 bucket.
2. S3 triggers Lambda automatically.
3. Lambda sends notification to SNS.
4. SNS delivers email notification.

Workflow:

```text
User Uploads File
       ↓
    S3 Bucket
       ↓
 S3 Event Trigger
       ↓
 AWS Lambda
       ↓
   Amazon SNS
       ↓
 Email Notification
```
![alt text](img/email.png)

---

### Step 8: Configure EventBridge (Optional)

1. Open Amazon EventBridge.
2. Create a Rule.
3. Select Schedule.
4. Configure schedule:

```text
rate(1 day)
```

5. Select Lambda as Target.
6. Save the Rule.

EventBridge can now invoke the Lambda function automatically based on the configured schedule.
![alt text](img/AE.png)

---

## Project Summary

This project implements a fully serverless and event-driven architecture using AWS cloud services. It automatically detects file uploads to an Amazon S3 bucket, processes the event using AWS Lambda, and sends real-time email notifications through Amazon SNS. EventBridge provides optional scheduling capabilities for automated monitoring tasks. The solution is scalable, cost-effective, and requires no server management.

---

## Author

**Sanket Mhetre**

Cloud & DevOps Engineer

