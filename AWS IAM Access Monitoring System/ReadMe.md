Here is the complete summary in **Markdown (**`.md`**) format**, ready to copy into a file named `AWS-IAM-Access-Monitoring-System.md`.

# AWS IAM Access Monitoring System – Project Summary

## Project Objective

Build an AWS project to monitor:

- Who accessed an S3 bucket?
- Which file did they access?
- What action did they perform?
- When did they perform the action?
- Was the operation successful or unsuccessful?

---

## Step 1: Create Two IAM Users

Navigate to **AWS Console → IAM → Users → Create user**.

Created two users:

- `user-a`
- `user-b`

**Purpose:** Simulate two different employees accessing the same S3 bucket with different permissions.

---

## Step 2: Create Two IAM Policies

Navigate to **IAM → Policies → Create policy → JSON**.

### Policy 1 – S3 Read Access

Attached to `user-a`.

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::2026-cf-s3-bucket/*"
    }
  ]
}
```

**Purpose:** `user-a` can download/read objects from the bucket.

### Policy 2 – S3 Write Access

Attached to `user-b`.

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::2026-cf-s3-bucket/*"
    }
  ]
}
```

**Purpose:** `user-b` can upload objects to the bucket.

---

## Step 3: Create an S3 Bucket

Navigate to **AWS Console → S3 → Create bucket**.

Created bucket:

`2026-cf-s3-bucket`

Configuration:

- Region: `us-east-2` (Ohio).
- Default encryption: SSE-S3.
- Used this bucket to store and test files.

We also tested uploading and downloading files based on IAM permissions.

---

## Step 4: Create a CloudTrail Trail

Navigate to **AWS Console → CloudTrail → Trails → Create trail**.

Created trail:

`user-se-cloud-trail`

Configured an S3 bucket as the destination to store CloudTrail log files.

**Important:** CloudTrail records AWS activities and delivers log files to the configured destination S3 bucket.

---

## Step 5: Configure CloudTrail Event Selectors

We enabled two types of events.

### A. Management Events

These record actions related to AWS resource and account management.

Examples:

- CreateBucket
- DeleteBucket
- Update IAM policies
- Configure CloudTrail

### B. Data Events

These record activities performed on data inside AWS resources.

For our project, we configured:

| Configuration  | Value             |
| -------------- | ----------------- |
| Selector name  | `s3-user`         |
| Event category | `Data`            |
| Resource type  | `AWS::S3::Object` |

Examples:

- PutObject
- GetObject
- DeleteObject

We also kept the Management Events selector enabled.

---

## Step 6: Perform Practical Testing

We uploaded files into our S3 bucket.

For example:

`HOUSE 2.jpg`

We also tested access using IAM users and their respective policies.

**Objective:** Verify whether CloudTrail captures these activities.

---

## Step 7: Find CloudTrail Logs in S3

We navigated to the configured CloudTrail destination S3 bucket.

The folder structure was:

```
AWSLogs/
  198995743220/
    CloudTrail/
      us-east-2/
        2026/
          12/
            13/
              .json.gz
```

We downloaded the `.json.gz` file and extracted its JSON content.

**Important distinction:**

- Original S3 bucket: Stores our uploaded photos.
- CloudTrail destination S3 bucket: Stores audit log files.

---

## Step 8: Verify the Uploaded File Event

We found this actual CloudTrail event:

```
{
  "eventSource": "s3.amazonaws.com",
  "eventName": "PutObject",
  "eventCategory": "Data",
  "managementEvent": false,
  "requestParameters": {
    "bucketName": "2026-cf-s3-bucket",
    "key": "HOUSE 2.jpg"
  }
}
```

This confirmed that CloudTrail successfully captured the S3 upload.

### Important Observations

- `s3-user` is the event selector name.
- It does not appear in each individual event JSON.
- `requestParameters.key` identifies the uploaded file.
- `eventName` identifies the operation.
- `eventCategory: Data` identifies this as a data event.
- `managementEvent: false` means it is not a management event.

---

## Final Architecture

```
IAM Users
   |
   |-- user-a (Read Access)
   |
   |-- user-b (Write Access)
   |
   v
IAM Policies
   |
   v
Amazon S3
   |
   |-- Bucket: 2026-cf-s3-bucket
   |
   |-- Upload / Download / Delete Objects
   |
   v
AWS CloudTrail
   |
   |-- Trail: user-se-cloud-trail
   |
   |-- Management Events
   |
   |-- S3 Data Events
   |
   v
CloudTrail Destination S3 Bucket
   |
   |-- Stores compressed JSON (.json.gz) audit logs
   |
   v
Audit and Monitoring
   |
   |-- Who performed the action?
   |-- Which file was accessed?
   |-- What action was performed?
   |-- When did it happen?
   |-- Was it successful?
```

---

## What Have We Learned?

| AWS Service / Concept | What We Learned                 |
| --------------------- | ------------------------------- |
| IAM User              | Create users                    |
| IAM Policy            | Give specific permissions       |
| S3                    | Store objects/files             |
| CloudTrail            | Monitor AWS activities          |
| Management Events     | Monitor resource management     |
| Data Events           | Monitor object-level activities |
| CloudTrail Logs       | Identify who did what and when  |
| S3 Object Key         | Identify the exact file         |

---

## Next Steps to Complete the Project

- Upload a file using `user-b` and verify IAMUser identity in CloudTrail.
- Download a file using `user-a` and find the `GetObject` event.
- Attempt an unauthorized action and inspect the failed event.
- Identify the user, file, action, timestamp, IP address and result.
- Explore CloudWatch integration for monitoring and alerts.

---

## Final Project Goal

Build a practical AWS monitoring solution that can identify:

**WHO** accessed the resource.

**WHAT** action they performed.

**WHICH** resource or file they accessed.

**WHEN** the activity happened.

**WHERE** the request originated.

**RESULT** of the operation.

Before moving to CloudWatch, complete the remaining IAM user tests to verify successful and failed access attempts.

Add a clear project titleClarify user permissions and limitations
