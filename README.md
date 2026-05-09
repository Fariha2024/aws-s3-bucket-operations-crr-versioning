
`README.md`.

````md id="readme1"
# ☁️ AWS S3 Hands-On Lab

## 🎯 Objective of the Lab

The objective of this lab was to gain hands-on experience with **Amazon S3** and its core and advanced features by performing real-world storage operations using AWS CLI and AWS Management Console.

The lab focused on understanding how to create, manage, secure, and clean up S3 buckets across multiple regions.

### Key Objectives

- Create and manage S3 buckets in different AWS regions
- Upload, copy, and retrieve objects using AWS CLI
- Understand and apply S3 bucket versioning (enable, suspend, and verify states)
- Perform bucket operations such as emptying and deleting buckets safely
- Apply bucket tagging for resource identification and management
- Control public access using S3 Block Public Access settings
- Understand and configure bucket ownership controls (ACL management concepts)
- Implement Cross-Region Replication (CRR) setup by creating source and destination buckets with versioning enabled
- Verify configurations using AWS CLI commands and AWS Management Console
- Perform complete post-lab cleanup to ensure no unused resources remain in the AWS account

---

# ⚠️ Important Rules for Bucket Creation

- Bucket names must be globally unique
- No two AWS users can have the same bucket name
- If the name already exists, AWS returns:
  `BucketAlreadyExists`

---

# 🪣 Create S3 Bucket

```bash
aws s3 mb s3://fariha-2026-karachi-project-98421
````

## 🧠 What this command does

* `mb` means **make bucket**
* Creates a new S3 bucket
* Uses the default AWS region configured in AWS CLI

### ✅ Expected Output

```text
make_bucket: fariha-2026-karachi-project-98421
```

![create bucket](screenshots/create-bucket.png)

---

# 🔍 Verify Bucket Creation

```bash
aws s3 ls
```

![ls bucket](screenshots/ls-bucket.png)

---

# 📝 Create a Local File

```bash
echo "Hello S3" > test.txt
```

## 🧠 What it does

* Creates a local file named `test.txt`
* Adds the text `Hello S3`

---

# ⬆️ Upload File to S3

```bash
aws s3 cp test.txt s3://ali-2026-karachi-project-98421
```

![upload a file](screenshots/upload-a-file.png)

## 🧠 What it does

* `cp` means copy
* Uploads local file to S3 bucket

### ✅ Output

```text
upload: ./test.txt to s3://ali-2026-karachi-project-98421/test.txt
```

---

# 🔁 Copy File Between Buckets

```bash
aws s3 cp s3://ali-2026-karachi-project-98421/test.txt s3://fariha-2026-karachi-project-98421
```

![copy from one s3 to another](screenshots/cp-from-one-s3-to-another.png)

## 🧠 What it does

* Performs S3-to-S3 copy
* No local download required
* AWS copies directly between buckets

### ✅ Output

```text
copy: s3://ali-2026-karachi-project-98421/test.txt to s3://fariha-2026-karachi-project-98421/test.txt
```

---

# ✅ Verify File Exists in Both Buckets

![verify](screenshots/verified-test-txt.png)

---

# 📄 Print File Content in Terminal

```bash
aws s3 cp s3://ali-2026-karachi-project-98421/test.txt -
```

### ✅ Output

```text
Hello S3
```

![print file content](screenshots/print-file-content.png)

---

# 🗑️ Delete Bucket

```bash
aws s3 rb s3://ali-2026-karachi-project-98421
```

![bucket removed](screenshots/remove-bucket.png)

## 🧠 Important Notes

* `rb` means remove bucket
* Bucket must be empty before deletion

### Easy Reminder

* `rm` = remove files
* `rb` = remove bucket

---

# 🔍 Verify Bucket Deletion

```bash
aws s3 ls
```

![verify bucket removed successfully](screenshots/verify-bucket-removed-successfully.png)

---

# 🧠 S3 Versioning

Versioning keeps multiple versions of the same object.

Example:

* Version 1
* Version 2
* Version 3

This helps recover older files if needed.

---

# 🔍 Check Versioning Status

```bash
aws s3api get-bucket-versioning --bucket fariha-2026-karachi-project-98421
```

No output means:

👉 Versioning is OFF

![versioning off](screenshots/versioning-on-or-off-check.png)

---

# 🔁 Enable Versioning

```bash
aws s3api put-bucket-versioning \
--bucket fariha-2026-karachi-project-98421 \
--versioning-configuration Status=Enabled
```

## ✅ Verify

```bash
aws s3api get-bucket-versioning --bucket fariha-2026-karachi-project-98421
```

### Expected Output

```json
{
  "Status": "Enabled"
}
```

![versioning enabled](screenshots/versioning-enabled.png)

---

# ⏸️ Suspend Versioning

```bash
aws s3api put-bucket-versioning \
--bucket fariha-2026-karachi-project-98421 \
--versioning-configuration Status=Suspended
```

### Expected Output

```json
{
  "Status": "Suspended"
}
```

![versioning suspended](screenshots/versioning-suspended-verified-successfully.png)

---

# 🧹 TASK 1: Empty S3 Bucket

```bash
aws s3 rm s3://fariha-2026-karachi-project-98421 --recursive
```

## ✅ Verify

```bash
aws s3 ls s3://fariha-2026-karachi-project-98421
```

![task1](screenshots/task1.png)

---

# 🏷️ TASK 2: Add Bucket Tags

```bash
aws s3api put-bucket-tagging \
--bucket fariha-2026-karachi-project-98421 \
--tagging 'TagSet=[{Key=Project,Value=AWS},{Key=Owner,Value=Fariha}]'
```

## ✅ Verify

```bash
aws s3api get-bucket-tagging --bucket fariha-2026-karachi-project-98421
```

![task2](screenshots/task2.png)

---

# 🔓 TASK 3: Block Public Access

```bash
aws s3api put-public-access-block \
--bucket fariha-2026-karachi-project-98421 \
--public-access-block-configuration \
BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

![task3 block](screenshots/task3-block-public-access.png)

---

# 🌐 Unblock Public Access

```bash
aws s3api put-public-access-block \
--bucket fariha-2026-karachi-project-98421 \
--public-access-block-configuration \
BlockPublicAcls=false,IgnorePublicAcls=false,BlockPublicPolicy=false,RestrictPublicBuckets=false
```

![task3 unblock](screenshots/task3-unblock-public-access.png)

---

# 🔐 TASK 4: ACL / Ownership Controls

## Disable ACLs

```bash
aws s3api put-bucket-ownership-controls \
--bucket fariha-2026-karachi-project-98421 \
--ownership-controls Rules=[{ObjectOwnership=BucketOwnerEnforced}]
```

![ACL disabled](screenshots/ACL-disabled.png)

---

## Enable ACL Behavior

```bash
aws s3api put-bucket-ownership-controls \
--bucket fariha-2026-karachi-project-98421 \
--ownership-controls Rules=[{ObjectOwnership=BucketOwnerPreferred}]
```

![ACL enabled](screenshots/ACL-enabled.png)

---

# 🌍 TASK 5: Cross-Region Replication (CRR)

## Create Source Bucket (Mumbai)

```bash
aws s3api create-bucket \
--bucket fariha-crr-source-2026-001 \
--region ap-south-1 \
--create-bucket-configuration LocationConstraint=ap-south-1
```

![task5 bucket1](screenshots/task5-create-bucket1.png)

---

## Create Destination Bucket (N. Virginia)

```bash
aws s3api create-bucket \
--bucket fariha-crr-destination-2026-001 \
--region us-east-1
```

![task5 bucket2](screenshots/task5-bucket2.png)

---

# 🔍 Verify Versioning Before Enabling

```bash
aws s3api get-bucket-versioning --bucket fariha-crr-source-2026-001

aws s3api get-bucket-versioning --bucket fariha-crr-destination-2026-001
```

![verify before enabling](screenshots/verify-before-enabling.png)

---

# 🔁 Enable Versioning on Source Bucket

```bash
aws s3api put-bucket-versioning \
--bucket fariha-crr-source-2026-001 \
--versioning-configuration Status=Enabled
```

![source bucket versioning](screenshots/task5-src-bucket-versioning-enabled.png)

---

# 🔁 Enable Versioning on Destination Bucket

```bash
aws s3api put-bucket-versioning \
--bucket fariha-crr-destination-2026-001 \
--versioning-configuration Status=Enabled
```

![destination bucket versioning](screenshots/task5-destination-bucket-versioning-enabled.png)

---

# 🧠 Important Note About CRR

Cross-Region Replication requires:

* Two buckets in different regions
* Versioning enabled on both buckets
* Replication rule and IAM role configuration

---

# 🧹 Post-Lab Cleanup

Verified all buckets were removed successfully:

```bash
aws s3api list-buckets --query "Buckets[].Name"
```

### ✅ Output

```json
[]
```

This confirms:

* All buckets deleted
* CRR resources removed
* AWS account cleaned successfully

---

# 🧠 Outcome

By the end of this lab, practical understanding was gained in:

* Amazon S3 operations
* Bucket versioning
* Public access management
* ACL and ownership controls
* Cross-region architecture concepts
* AWS CLI usage
* Resource cleanup best practices

```
```

