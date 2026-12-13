# Day 3 — Amazon S3: Creating a Bucket


**Contents**

| Topic | Navigate |
|---|---|
| S3 overview | [What is Amazon S3?](#1-what-is-amazon-s3) |
| Create a bucket | [Create an S3 bucket](#2-create-an-s3-bucket) |
| Upload an object | [Uploading and accessing an S3 object](#uploading-and-accessing-an-s3-object) |
| Understand permissions | [Understanding S3 permissions](#understanding-s3-permissions) |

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

<img width="940" height="366" alt="image" src="https://github.com/user-attachments/assets/2a39bfea-4393-4cf3-b1ed-589f4bbd8fce" />


### Step 2 — Select Create bucket

Choose **Create bucket**.

<img width="940" height="495" alt="image" src="https://github.com/user-attachments/assets/850c90ab-8162-4f14-ada5-b1bf3f73eb22" />


### Step 3 — Enter a bucket name and Region

1. Choose the AWS Region.
2. Enter a globally unique bucket name.
3. Keep the bucket type as **General purpose** for this exercise.

Bucket names must follow AWS naming rules. If the name is already in use, choose another unique name.

<img width="940" height="391" alt="image" src="https://github.com/user-attachments/assets/597d27df-11a4-49e9-8eb7-ff2d84bf0460" />


### Step 4 — Object Ownership

The original exercise keeps **ACLs disabled (recommended)**.

An **Access Control List (ACL)** is an older S3 mechanism for granting access to buckets and objects. With ACLs disabled, access is managed through policies and other supported permission mechanisms.

<img width="940" height="211" alt="image" src="https://github.com/user-attachments/assets/0c4aad5b-9398-4ea7-a87b-22f281ba74df" />


### Step 5 — Block Public Access

The original exercise initially keeps **Block all public access** enabled.

This is the safer default. It prevents public access settings from making bucket content available to everyone.

<img width="940" height="342" alt="image" src="https://github.com/user-attachments/assets/e773e3c0-9829-4b36-aa30-81aface226ee" />


### Step 6 — Bucket Versioning

Choose whether to enable or disable versioning for the exercise.

**Versioning** keeps multiple versions of an object in the same bucket. If a file is overwritten or deleted, earlier versions may be recoverable, subject to the bucket's configuration and permissions.

<img width="940" height="158" alt="image" src="https://github.com/user-attachments/assets/03db4585-e214-4a40-a413-b5cfa3e934d0" />

### Step 7 — Default encryption

The exercise keeps the default encryption as **SSE-S3**.

SSE-S3 means server-side encryption with Amazon S3-managed keys. S3 automatically encrypts objects at rest using keys managed by S3.

<img width="940" height="289" alt="image" src="https://github.com/user-attachments/assets/a29e47be-64f3-4154-8078-1f380ff44e0a" />


### Step 8 — Create the bucket

Review the settings and select **Create bucket**.

<img width="940" height="220" alt="image" src="https://github.com/user-attachments/assets/3b182f4b-12c6-4e28-9ffd-d5033825ad16" />


---

# Uploading and accessing an S3 object

## 1. Upload a file

1. Open the bucket you created.
2. Select **Upload**.
3. Select **Add files**.
4. Choose a file from your computer.
5. Select **Upload**.

<img width="940" height="412" alt="image" src="https://github.com/user-attachments/assets/ab1247dd-19c3-4cdb-9cd6-f14900ef7a82" />


## 2. Verify the uploaded object

Open the **Objects** tab and confirm that the uploaded file appears in the list.

<img width="940" height="291" alt="image" src="https://github.com/user-attachments/assets/4a5b3f69-9665-45ff-9f24-1cf5e2b83b77" />


An uploaded file is called an **object** in S3.

## 3. Inspect object permissions

Open the object and select its **Permissions** tab. Review the access-control information shown there.

<img width="940" height="400" alt="image" src="https://github.com/user-attachments/assets/6dbf2396-f0af-439d-b4c5-a2de811e4ca8" />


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

<img width="940" height="397" alt="image" src="https://github.com/user-attachments/assets/d069f284-4429-4eea-8871-3ffa02666391" />

<img width="940" height="449" alt="image" src="https://github.com/user-attachments/assets/85fda69d-9a95-4ac9-9012-3429a18ab6da" />



> **Security warning:** Disabling Block Public Access can expose data if a public bucket policy or other public permission is present. Do not do this for real or sensitive data. For learning, use a test bucket containing only a harmless sample file, and restore the protective settings afterwards.

## 2. Copy the Object URL

1. Open the object.
2. Go to **Properties**.
3. Find and copy the **Object URL**.
4. Paste it into a browser to test access.

<img width="940" height="382" alt="image" src="https://github.com/user-attachments/assets/7abe5a1a-6a6e-4076-ab85-8f72976b0ef2" />



## 3. Understand the Access Denied response

The original exercise shows an **Access Denied** response after opening the Object URL.

This is an important concept:

- A bucket's public-access configuration is not the same as a grant of public read permission.
- The object must also be accessible under the effective permissions that apply to it.
- Bucket policies, IAM policies, ACL settings (if enabled), and Block Public Access settings can all affect the result.

In the original exercise, the bucket was configured with ACLs disabled. With ACLs disabled, you cannot use the old object-ACL workflow described in the later screenshots. The recommended modern approach is to manage access using IAM and bucket policies, and to keep public access blocked unless there is a clear, approved reason to make content public.

<img width="940" height="301" alt="image" src="https://github.com/user-attachments/assets/d213c913-d3a0-4d78-9bea-dc58edc0c5bb" />

## 4. About the ACL steps shown in the original exercise

The source document next demonstrates enabling ACLs and changing object ACL permissions. Those screenshots illustrate the **ACL-enabled** workflow, but they conflict with the earlier choice to keep ACLs disabled.

For clarity:
- If you keep **ACLs disabled**, do not follow the ACL-editing steps. Use a bucket policy or IAM permissions where appropriate.
- If you deliberately switch to **ACLs enabled** in a disposable practice bucket, AWS may allow ACL-based permissions. This is a different configuration and should not be mixed up with the ACLs-disabled setup.
- AWS recommends keeping ACLs disabled for most modern use cases.

The following screenshots are retained from the original assignment as a record of the ACL demonstration, not as a recommendation to make a bucket public.
### Grant Permissions at the Object Level

1. Navigate to the **S3 bucket** and select the required object.
2. Open the **Permissions** tab.
3. Under **Access Control List (ACL)**, click **Edit**.

<img width="940" height="454" alt="image" src="https://github.com/user-attachments/assets/94050fbc-efdb-4c55-b0fa-80c42513ab2b" />


<img width="940" height="521" alt="image" src="https://github.com/user-attachments/assets/9254859d-9a4d-4264-a710-a2013abcc267" />


<img width="940" height="361" alt="image" src="https://github.com/user-attachments/assets/f2de965c-520a-4df7-91fb-e16a30b6fe4e" />


<img width="940" height="470" alt="image" src="https://github.com/user-attachments/assets/328d129c-89e0-4fcf-ba2d-4e530159feb8" />


<img width="648" height="459" alt="image" src="https://github.com/user-attachments/assets/8c914bab-3f26-481c-8885-afd510d28c24" />



**Result:** An S3 bucket was created and a file was uploaded. The exercise also demonstrated how access settings affect whether an object can be opened through its Object URL.

---
