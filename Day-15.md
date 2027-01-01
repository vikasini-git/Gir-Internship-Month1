# AWS Identity and Access Management (IAM)

## Introduction

AWS Identity and Access Management (IAM) is a web service that helps
securely control access to AWS resources. It allows administrators to
manage **who can access AWS**, **which resources they can access**, and
**what actions they are permitted to perform**.

IAM is a global service and is used to manage authentication and
authorization within an AWS account. By applying IAM, organizations can
provide users and applications with only the permissions required to
perform their tasks.

IAM is an important part of cloud security and DevSecOps because it
helps prevent unauthorized access, reduces security risks, and supports
controlled access to AWS services.

## Objectives

The objectives of this practical are:

-   To understand the purpose and importance of AWS IAM.
-   To learn about IAM users, groups, roles, and policies.
-   To understand the principle of least privilege.
-   To create an IAM group and attach permissions.
-   To create an IAM user and add the user to a group.
-   To create an IAM role and understand how it can be assigned to an
    EC2 instance.
-   To verify access permissions and understand how IAM controls access
    to AWS resources.

## Contents
 Introduction to AWS IAM
Core Components of IAM
Principle of Least Privilege
IAM Policy Structure
Practical Implementation
Creating an IAM Group
Creating an IAM User
Creating an IAM Role for EC2
Verifying IAM Permissions
IAM Security Best Practices
Conclusion

## 1. Core Components of IAM

AWS IAM provides different components to organize identities and
permissions.
<img width="800" height="709" alt="image" src="https://github.com/user-attachments/assets/b8ac47d8-8401-44b7-9d2c-6125cbeef2ef" />


### 1.1 IAM Users

An IAM user represents an identity in an AWS account. A user can
represent an individual who needs access to AWS services or an
application that requires long-term credentials.

An IAM user may have:

-   A console password for signing in to the AWS Management Console.
-   Access keys for programmatic access through the AWS CLI, SDKs, or
    API calls.
-   Permissions assigned directly or inherited through group membership.

**Example:** A developer may have an IAM user account with permission to
access selected S3 resources.

### 1.2 IAM Groups

An IAM group is a collection of IAM users. Permissions can be assigned
to a group so that all its members receive the permissions attached to
that group.

Groups make permission management easier, especially when several users
perform similar responsibilities.

**Example:** A group named `Developers` can be created and assigned
permissions required by development team members.

**Important:** IAM groups contain users, not other groups. IAM roles
cannot be added to groups.

### 1.3 IAM Roles

An IAM role is an identity with a set of permissions that can be assumed
by a trusted entity. Unlike an IAM user, a role is not associated with
one permanent person or set of long-term credentials. When a role is
assumed, AWS provides temporary security credentials.

Roles can be used by:

-   AWS services such as EC2 and Lambda.
-   Users who need temporary access.
-   Applications running outside AWS that use supported identity
    federation methods.
-   Cross-account access scenarios.

**Example:** An EC2 instance can use an IAM role to access an S3 bucket
without storing AWS access keys on the instance.

### 1.4 IAM Policies

An IAM policy is a document that defines permissions. Policies specify
which actions are allowed or denied on which AWS resources, and may
include conditions that further restrict access.

Policies are written in JSON format and can be attached to users,
groups, or roles.

Common policy types include:

-   **AWS managed policies:** Created and maintained by AWS.
-   **Customer managed policies:** Created and managed by the AWS
    account administrator.
-   **Inline policies:** Embedded directly into a single user, group, or
    role.

**Example:** An S3 read-only policy can allow a user or role to list and
download permitted objects without allowing uploads or deletion.

## 2. Principle of Least Privilege

The principle of least privilege means providing an identity only the
permissions required to complete its assigned tasks, and no additional
permissions.

For example, if a team member only needs to view objects in an S3
bucket, they should receive read-only access rather than full S3
administrative access.

### Why is least privilege important?

-   Reduces the impact of compromised credentials.
-   Prevents accidental deletion or modification of resources.
-   Limits unauthorized access to sensitive information.
-   Helps maintain better control over cloud resources.
-   Supports security and compliance requirements.

### Example

| User or Role | Required Task | Suitable Permission |
|---|---|---|
| Developer | View objects in a specific S3 bucket | S3 read-only access to that bucket |
| Deployment Role | Upload application files to a specific bucket | Required S3 upload permissions |
| EC2 Instance Role | Read application configuration from S3 | Read access to the required objects |
| Administrator | Manage IAM and AWS resources | Administrative permissions, only where necessary |

Avoid assigning broad policies such as `AdministratorAccess` or
`AmazonS3FullAccess` when narrower permissions are sufficient.

## 3. IAM Policy Structure

IAM policies are JSON documents. A policy statement generally contains
the following elements:

| Element | Description |
|---|---|
| `Version` | Specifies the policy language version. |
| `Statement` | Contains one or more permission statements. |
| `Effect` | Specifies whether the statement allows or denies an action. |
| `Action` | Specifies the AWS actions covered by the statement. |
| `Resource` | Specifies the AWS resources to which the statement applies. |
| `Condition` | Optional rules that determine when the statement applies. |

### Sample IAM Policy

The following example allows read-only access to objects in a particular
S3 bucket. Replace `example-bucket-name` with the actual bucket name
before using the policy.

``` json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowReadObjectsFromSpecificBucket",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::example-bucket-name/*"
    },
    {
      "Sid": "AllowListSpecificBucket",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::example-bucket-name"
    }
  ]
}
```

This policy allows listing the specified bucket and reading its objects.
It does not grant permission to upload, modify, or delete objects.

## 4. Practical Implementation

### Practical 1: Open the AWS IAM Service

1.  Sign in to the AWS Management Console using an authorized account.
2.  Use the search bar at the top of the console.
3.  Search for **IAM**.
4.  Select **Identity and Access Management (IAM)**.
5.  The IAM dashboard displays information and options for managing
    users, groups, roles, and policies.
    <img width="1917" height="677" alt="image" src="https://github.com/user-attachments/assets/9225e5b4-c1bc-4cff-a058-b373dc42ad28" />
    <img width="1917" height="867" alt="image" src="https://github.com/user-attachments/assets/3fa578ba-341d-42b7-a0b7-29ae335f5c03" 
      

<img width="1915" height="887" alt="image" src="https://github.com/user-attachments/assets/4921fa4b-a658-4ba3-90c8-88025e7a72f5" />
<img width="1917" height="792" alt="image" src="https://github.com/user-attachments/assets/fb660c3a-ba63-4e9b-bd05-a2206f4ae5c1" />
<img width="1631" height="677" alt="image" src="https://github.com/user-attachments/assets/d13005ee-e7f3-45ea-a450-b6fb91331651" />
<img width="1917" height="612" alt="image" src="https://github.com/user-attachments/assets/005e6fe2-30d0-493a-b8dd-912ce7d7d1ec" />
<img width="1832" height="667" alt="image" src="https://github.com/user-attachments/assets/4c567cfa-58c1-4353-abac-41c26e07fd9b" />
<img width="1896" height="867" alt="image" src="https://github.com/user-attachments/assets/13aa5812-84c1-46d9-a006-6de1b411dd46" />
<img width="1911" height="792" alt="image" src="https://github.com/user-attachments/assets/98ca0336-2354-4be6-9c2e-bb66c5755521" />

## TEST USER:
<img width="1917" height="716" alt="image" src="https://github.com/user-attachments/assets/9512d76f-fdaa-4247-8d6e-33f9e310687a" />

Now Create Role to the created IAM user
<img width="1902" height="616" alt="image" src="https://github.com/user-attachments/assets/91d2496c-5049-48c4-8a3c-bdca573add18" />
<img width="1917" height="782" alt="image" src="https://github.com/user-attachments/assets/ec0c0896-8a8d-4c8c-b432-eefb0fd75d42" />
<img width="1901" height="705" alt="image" src="https://github.com/user-attachments/assets/884374c5-68ad-480c-930e-3fdbb6c01a72" />
<img width="1915" height="796" alt="image" src="https://github.com/user-attachments/assets/07957a81-aced-4ba9-8d4c-31935a8e2308" />
<img width="1907" height="767" alt="image" src="https://github.com/user-attachments/assets/ecb77de2-15e7-4a8b-8576-03dabbd49e95" />
<img width="1917" height="787" alt="image" src="https://github.com/user-attachments/assets/26ee4a88-0d27-49fb-89c9-ba1f9757b0ea" />

Now adding the Role and Policy to the IAM User
<img width="1920" height="777" alt="image" src="https://github.com/user-attachments/assets/30ba82a0-6761-4e81-b21b-d0787fc4b371" />
<img width="1917" height="787" alt="image" src="https://github.com/user-attachments/assets/321cc262-a306-4949-8569-13259382782c" />
<img width="1917" height="725" alt="image" src="https://github.com/user-attachments/assets/a3491d52-02ba-4ccb-9aa2-53936f8df2bf" />
<img width="1917" height="787" alt="image" src="https://github.com/user-attachments/assets/a01237ce-b8e6-4572-90de-248e0c400ca7" />

<img width="1917" height="687" alt="image" src="https://github.com/user-attachments/assets/b9f0f5e2-f83f-4acb-bba0-d3d402e86d0b" />
<img width="847" height="472" alt="image" src="https://github.com/user-attachments/assets/7d47a0f4-1bd6-4dfb-a564-fd0ae475a8b1" />
ARN is copied when we have created the Roles of the user test.
<img width="1888" height="517" alt="image" src="https://github.com/user-attachments/assets/3e25af9f-fae8-4a62-9b19-e694de2dc9fa" />
<img width="1917" height="797" alt="image" src="https://github.com/user-attachments/assets/298a5a1e-59e9-4fe6-ad84-c801c489fc8d" />
<img width="1917" height="785" alt="image" src="https://github.com/user-attachments/assets/667c2a68-1ba1-42ea-b57c-fa7b3c475f74" />
Successfully Created the User and assigned a role to it.


## Conclusion

AWS Identity and Access Management (IAM) is an essential AWS security
service used to manage identities and control access to cloud resources.
Through IAM users, groups, roles, and policies, administrators can
define permissions according to individual and application requirements.

In this practical, the IAM dashboard was explored, an IAM group and user
were created, and an IAM role was configured for an EC2 instance. The
role-based access method demonstrated how an EC2 instance can access AWS
services using temporary credentials instead of storing long-term access
keys.

The practical also demonstrated the importance of the principle of least
privilege, which helps reduce security risks by ensuring that each
identity receives only the permissions required to perform its tasks.
