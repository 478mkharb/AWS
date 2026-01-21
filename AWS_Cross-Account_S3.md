# AWS Cross-Account S3 Access Using IAM Role

This document explains a **real-world, production-ready demo** of providing **cross-account S3 access using IAM Roles**. These steps are corrected, structured, and suitable for hands-on labs, README.md, blogs, or interviews.

---

## Scenario Overview

* **Account A (Chhaya – Source Account)**

  * Contains IAM users
  * Users will assume a role in another account

* **Account B (Naksh – Target Account)**

  * Owns the S3 bucket
  * Contains IAM Role with S3 permissions

Access is provided **securely using STS AssumeRole**, without sharing credentials.

---

## Architecture Flow

IAM User (Account A)
→ STS AssumeRole
→ IAM Role (Account B)
→ S3 Bucket (Account B)

---

## STEP 1: Login to Account A (Chhaya)

* Login to AWS Management Console
* This account will contain IAM users

---

## STEP 2: Create IAM Group and Users (Account A)

1. Create IAM Group

   * Name: `CrossAccountUsers`

2. Create IAM Users

   * `user1` (allowed access)
   * `user2` (will be denied)

3. Add both users to the group

---

## STEP 3: Attach Base Policy to Group (Optional)

Attach a basic read-only policy such as:

* `EC2ReadOnlyAccess` or `IAMReadOnlyAccess`

> This does NOT give S3 access yet

---

## STEP 4: Login to Account B (Naksh)

* This account owns the S3 bucket
* IAM Role will be created here

---

## STEP 5: Create S3 Bucket (Account B)

* Bucket name: `naksh-cross-account-demo-bucket`
* Region: Any
* Block Public Access: Enabled

---

## STEP 6: Create IAM Role (Account B)

1. Go to **IAM → Roles → Create Role**
2. Trusted entity: **Another AWS Account**
3. Enter **Account A ID (Chhaya Account ID)**

### Initial Trust Relationship

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "AWS": "arn:aws:iam::<CHHAYA_ACCOUNT_ID>:root"
    },
    "Action": "sts:AssumeRole"
  }]
}
```

---

## STEP 7: Attach S3 Permission Policy to Role

Role name:

```
S3ReadRole
```

Recommended least-privilege policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "s3:ListBucket",
      "s3:GetObject"
    ],
    "Resource": [
      "arn:aws:s3:::naksh-cross-account-demo-bucket",
      "arn:aws:s3:::naksh-cross-account-demo-bucket/*"
    ]
  }]
}
```

---

## STEP 8: Allow AssumeRole in Account A

Login to **Account A (Chhaya)**

1. IAM → Groups → `CrossAccountUsers`
2. Permissions → Add Inline Policy
3. Service: **STS**
4. Action: `AssumeRole`
5. Resource:

```
arn:aws:iam::<NAKSH_ACCOUNT_ID>:role/S3ReadRole
```

### Inline Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "sts:AssumeRole",
    "Resource": "arn:aws:iam::<NAKSH_ACCOUNT_ID>:role/S3ReadRole"
  }]
}
```

---

## STEP 9: Test Access with user1 (Expected Success)

1. Login as `user1`
2. Click **Switch Role**
3. Enter:

   * Account ID: Naksh Account ID
   * Role name: `S3ReadRole`
4. Switch role
5. Open S3
6. Bucket is visible and readable

---

## STEP 10: Test Access with user2 (Expected Failure Later)

* Login as `user2`
* Try switching role
* Initially may work (before restriction)

---

## STEP 11: Restrict Role Trust Policy (Security Hardening)

Login to **Account B → IAM → Role → S3ReadRole**

Edit **Trust Relationship** to allow only `user1`

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "AWS": "arn:aws:iam::<CHHAYA_ACCOUNT_ID>:user/user1"
    },
    "Action": "sts:AssumeRole"
  }]
}
```

---

## STEP 12: Re-Test user1

* Login as `user1`
* Switch role
* S3 access works successfully

---

## STEP 13: Re-Test user2

* Login as `user2`
* Switch role
* Access denied

---

## Security Best Practices

* Use IAM Roles instead of access keys
* Follow least privilege
* Restrict trust policy to specific IAM users
* Avoid S3 ACLs
* Enable CloudTrail and S3 access logging
* Use External ID for third-party access

---

## Types of Trusted Entities for IAM Roles

* Another AWS Account
* AWS Services (EC2, Lambda, ECS)
* Web Identity (OIDC)
* SAML 2.0 Federation

---

## Final Outcome

* Secure cross-account S3 access
* No credential sharing
* Auditable and production-ready
* Clear success and failure demonstration
