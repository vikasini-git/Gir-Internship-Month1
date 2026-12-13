# Day 3 — Amazon S3: Creating a Bucket

> **Learning goals:** Understand S3 buckets and objects, create a bucket, upload a file, and learn how bucket-level and object-level permissions affect access.

**In this guide:** [S3 overview](#1-what-is-amazon-s3) · [Create a bucket](#2-create-an-s3-bucket) · [Upload an object](#uploading-and-accessing-an-s3-object) · [Understand permissions](#understanding-s3-permissions)

---

## 1. What is Amazon S3?

**Amazon Simple Storage Service (Amazon S3)** is an object-storage service. It is used to store and retrieve data such as images, documents, backups, logs, and application files.

Think of S3 as online storage organised into containers called **buckets**.

### Important S3 terms

| Term | Meaning |
|---|---|
| Bucket | A container used to store objects |
| Object | A file and its associated metadata stored in S3 |
| Bucket name | A globally unique name within the S3 partition |
| Region | The AWS geographic Region where the bucket is created |
| Object key | The name/path used to identify an object inside a bucket |
| Permissions | Rules that determine who can access a bucket or object |
| Versioning | Keeps multiple versions of an object when it is overwritten |
| Encryption | Protects stored data by making it unreadable without the appropriate key |

## 2. Create an S3 bucket

### Step 1 — Open S3

1. Sign in to the AWS Management Console.
2. Search for **S3**.
3. Open Amazon S3.

![S3 console](../assets/images/day-03/image_20.png)

### Step 2 — Select Create bucket

Choose **Create bucket**.

![Create bucket page](../assets/images/day-03/image_21.png)

### Step 3 — Enter a bucket name and Region

1. Choose the AWS Region.
2. Enter a globally unique bucket name.
3. Keep the bucket type as **General purpose** for this exercise.

Bucket names must follow AWS naming rules. If the name is already in use, choose another unique name.

![Bucket name and Region](../assets/images/day-03/image_22.png)

### Step 4 — Object Ownership

The original exercise keeps **ACLs disabled (recommended)**.

An **Access Control List (ACL)** is an older S3 mechanism for granting access to buckets and objects. With ACLs disabled, access is managed through policies and other supported permission mechanisms.

![Object ownership settings](../assets/images/day-03/image_23.png)

### Step 5 — Block Public Access

The original exercise initially keeps **Block all public access** enabled.

This is the safer default. It prevents public access settings from making bucket content available to everyone.

![Block public access settings](../assets/images/day-03/image_24.png)

### Step 6 — Bucket Versioning

Choose whether to enable or disable versioning for the exercise.

**Versioning** keeps multiple versions of an object in the same bucket. If a file is overwritten or deleted, earlier versions may be recoverable, subject to the bucket's configuration and permissions.

![Bucket versioning](../assets/images/day-03/image_25.png)

### Step 7 — Default encryption

The exercise keeps the default encryption as **SSE-S3**.

SSE-S3 means server-side encryption with Amazon S3-managed keys. S3 automatically encrypts objects at rest using keys managed by S3.

![Default encryption](../assets/images/day-03/image_26.png)

### Step 8 — Create the bucket

Review the settings and select **Create bucket**.

![Create bucket confirmation](../assets/images/day-03/image_27.png)

---

# Uploading and accessing an S3 object

## 1. Upload a file

1. Open the bucket you created.
2. Select **Upload**.
3. Select **Add files**.
4. Choose a file from your computer.
5. Select **Upload**.

![S3 upload page](../assets/images/day-03/image_28.png)

## 2. Verify the uploaded object

Open the **Objects** tab and confirm that the uploaded file appears in the list.

![Uploaded object](../assets/images/day-03/image_29.png)

An uploaded file is called an **object** in S3.

## 3. Inspect object permissions

Open the object and select its **Permissions** tab. Review the access-control information shown there.

![Object permissions tab](../assets/images/day-03/image_30.png)

---

# Understanding S3 permissions

This exercise demonstrates why changing a bucket's public-access settings does not automatically make every object publicly readable.

## 1. Bucket-level access

Bucket-level settings control access at the bucket level. In the original exercise, the steps are:

1. Open the bucket.
2. Select **Permissions**.
3. Find **Block public access (bucket settings)**.
4. Select **Edit**.
5. Change the relevant public-access settings.
6. Save the changes.

![Bucket public access settings](../assets/images/day-03/image_31.png)

> **Security warning:** Disabling Block Public Access can expose data if a public bucket policy or other public permission is present. Do not do this for real or sensitive data. For learning, use a test bucket containing only a harmless sample file, and restore the protective settings afterwards.

## 2. Copy the Object URL

1. Open the object.
2. Go to **Properties**.
3. Find and copy the **Object URL**.
4. Paste it into a browser to test access.

![Object properties and URL](../assets/images/day-03/image_32.png)

## 3. Understand the Access Denied response

The original exercise shows an **Access Denied** response after opening the Object URL.

This is an important concept:

- A bucket's public-access configuration is not the same as a grant of public read permission.
- The object must also be accessible under the effective permissions that apply to it.
- Bucket policies, IAM policies, ACL settings (if enabled), and Block Public Access settings can all affect the result.

In the original exercise, the bucket was configured with ACLs disabled. With ACLs disabled, you cannot use the old object-ACL workflow described in the later screenshots. The recommended modern approach is to manage access using IAM and bucket policies, and to keep public access blocked unless there is a clear, approved reason to make content public.

![Access Denied example](../assets/images/day-03/image_33.png)

## 4. About the ACL steps shown in the original exercise

The source document next demonstrates enabling ACLs and changing object ACL permissions. Those screenshots illustrate the **ACL-enabled** workflow, but they conflict with the earlier choice to keep ACLs disabled.

For clarity:
- If you keep **ACLs disabled**, do not follow the ACL-editing steps. Use a bucket policy or IAM permissions where appropriate.
- If you deliberately switch to **ACLs enabled** in a disposable practice bucket, AWS may allow ACL-based permissions. This is a different configuration and should not be mixed up with the ACLs-disabled setup.
- AWS recommends keeping ACLs disabled for most modern use cases.

The following screenshots are retained from the original assignment as a record of the ACL demonstration, not as a recommendation to make a bucket public.

![Original object ownership and ACL demonstration](../assets/images/day-03/image_34.png)

![Original ACL permissions screen](../assets/images/day-03/image_35.png)

![Original object-level ACL screen](../assets/images/day-03/image_36.png)

![Original object URL](../assets/images/day-03/image_37.png)

![Original public object result](../assets/images/day-03/image_38.png)

**Result:** An S3 bucket was created and a file was uploaded. The exercise also demonstrated how access settings affect whether an object can be opened through its Object URL.

---
