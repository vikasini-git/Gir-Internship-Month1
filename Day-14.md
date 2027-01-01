# Day 14 – AWS NAT Gateway

## Introduction

A NAT (Network Address Translation) Gateway is an AWS networking service that allows instances running inside a private subnet to access the internet or other external services without exposing them directly to incoming internet traffic.

In Amazon Virtual Private Cloud (VPC), resources are generally organized into public and private subnets. Instances in a public subnet can communicate with the internet through an Internet Gateway, whereas instances in a private subnet do not have direct internet connectivity.

However, private instances may still require internet access for downloading software packages, installing updates, or communicating with external services. A NAT Gateway provides this functionality by allowing outbound internet communication while preventing unsolicited inbound connections from the internet.

In this practical, I learned how to create and configure an AWS NAT Gateway, associate it with a public subnet, update route tables, and enable internet connectivity for instances running in a private subnet.


## Table of Contents

| S.No | Topics |
|---|---|
| 1 | Understanding NAT Gateway |
| 2 | Difference Between Public and Private Subnets |
| 3 | Understanding the Network Architecture |
| 4 | Prerequisites |
| 5 | Step 1 – Open the AWS VPC Dashboard |
| 6 | Step 2 – Verify the VPC and Subnets |
| 7 | Step 3 – Allocate an Elastic IP Address |
| 8 | Step 4 – Create a NAT Gateway |
| 9 | Step 5 – Configure the Public Subnet Route Table |
| 10 | Step 6 – Configure the Private Subnet Route Table |
| 11 | Step 7 – Verify NAT Gateway Configuration |
| 12 | Step 8 – Test Internet Connectivity |
| 13 | Understanding the Traffic Flow |
| 14 | Observations |
| 15 | Learning Outcomes |
| 16 | Conclusion |

---

## 1. Understanding NAT Gateway

A NAT Gateway allows instances in a private subnet to initiate connections to the internet while preventing external internet users from directly initiating connections to those instances.

When a private EC2 instance sends a request to the internet, the NAT Gateway translates the source private IP address into its own address. The request is then forwarded through the Internet Gateway.

When the response arrives, the NAT Gateway translates the destination address back to the original private IP address and forwards the response to the requesting instance.

### Key Features

- Provides outbound internet connectivity to private instances.
- Prevents unsolicited inbound connections from the internet.
- Supports automatic network address translation.
- Uses an Elastic IP address for a public NAT Gateway.
- Is managed by AWS, reducing the need for manual maintenance.

### Types of NAT Gateway

AWS provides two types of NAT Gateways:

**1. Public NAT Gateway**

A public NAT Gateway allows instances in private subnets to access the internet through an Internet Gateway. It is created in a public subnet and requires an Elastic IP address.

**2. Private NAT Gateway**

A private NAT Gateway allows communication between private networks, such as other VPCs or on-premises networks, through a Transit Gateway or Virtual Private Gateway.

For this practical, I focused on configuring a Public NAT Gateway.

---

## 2. Difference Between Public and Private Subnets

| Public Subnet | Private Subnet |
|---|---|
| Has a route to an Internet Gateway. | Does not have a direct route to an Internet Gateway. |
| Can support direct internet connectivity. | Uses a NAT Gateway for outbound IPv4 internet access. |
| Can host internet-facing resources. | Commonly hosts backend applications and databases. |
| Instances may have public IP addresses. | Instances generally use private IP addresses. |
| Suitable for resources requiring direct internet access. | Suitable for resources that should not be directly exposed to the internet. |

---

## 3. Understanding the Network Architecture

The following architecture represents how a NAT Gateway provides internet connectivity to an EC2 instance inside a private subnet.

**Traffic Flow:**

Private EC2 Instance → Private Route Table → NAT Gateway → Public Route Table → Internet Gateway → Internet

The response follows the reverse path through the NAT Gateway.

### Components Used

| Component | Purpose |
|---|---|
| Amazon VPC | Provides an isolated virtual network. |
| Public Subnet | Hosts the NAT Gateway. |
| Private Subnet | Hosts EC2 instances without direct internet access. |
| Internet Gateway | Provides connectivity between the VPC and the internet. |
| NAT Gateway | Enables outbound internet communication. |
| Elastic IP | Provides a static public IPv4 address for the public NAT Gateway. |
| Route Table | Determines where network traffic should be forwarded. |

### Practical Implementation
## Step 1: Create a VPC

1. Open **VPC → Your VPCs → Create VPC**.
2. Select **VPC only**.
3. Enter the name `VPC-NAT` and IPv4 CIDR `10.0.0.0/16`.
4. Click **Create VPC**.
   <img width="1897" height="916" alt="image" src="https://github.com/user-attachments/assets/823253fa-1347-4e02-843b-602cb4209fad" />
   <img width="1917" height="802" alt="image" src="https://github.com/user-attachments/assets/adbc2786-0490-41cf-9572-522eac6112cc" />
   <img width="1861" height="671" alt="image" src="https://github.com/user-attachments/assets/6118d712-4593-4025-b4a7-9e905d1d8824" />
<img width="1862" height="627" alt="image" src="https://github.com/user-attachments/assets/582a4b18-0dc2-49a4-8d93-d072d20967f2" />


## Step 2: Create and Attach an Internet Gateway

1. Open **VPC → Internet Gateways → Create internet gateway**.
2. Enter the name `nat-igw` and create it.
3. Select **Actions → Attach to a VPC**.
4. Choose `Day14-NAT-VPC` and attach the Internet Gateway.

   <img width="1591" height="792" alt="image" src="https://github.com/user-attachments/assets/ac763b1f-5d9d-47d9-84ac-6e251be38a79" />
   <img width="1917" height="721" alt="image" src="https://github.com/user-attachments/assets/72a47c1c-6854-433c-9ff0-5fc20ca16c3d" />
   <img width="1907" height="770" alt="image" src="https://github.com/user-attachments/assets/b7b83e0d-348c-44a0-b079-019e18e76a78" />
   <img width="1907" height="840" alt="image" src="https://github.com/user-attachments/assets/63731f69-05c1-46e3-91e0-f5c8b1218d33" />
   <img width="1902" height="502" alt="image" src="https://github.com/user-attachments/assets/625ed2d0-a5f8-4a10-bf0a-a29e8dbf41ce" />


## Step 3: Create Public and Private Subnets

1. Open **VPC → Subnets → Create subnet** and select `Day14-NAT-VPC`.
2. Create the following subnets:

   | Subnet name | IPv4 CIDR |
   |---|---|
   | `Day14-Public-Subnet` | `10.0.0.0/25` |
   | `Day14-Private-Subnet` | `10.0.0.128/25` |

3. Select the Availability Zone specified for the lab.
4. Enable auto-assign public IPv4 for the public subnet if required. Keep it disabled for the private subnet.
<img width="1917" height="752" alt="image" src="https://github.com/user-attachments/assets/bd0fd300-b3fe-4627-b6b5-84309d647c72" />
<img width="1896" height="741" alt="image" src="https://github.com/user-attachments/assets/bd4960cb-ce61-485d-8bd8-0e053502a585" />
<img width="1907" height="675" alt="image" src="https://github.com/user-attachments/assets/39237b4a-a380-4994-98ce-67058857a7e6" />
<img width="1912" height="747" alt="image" src="https://github.com/user-attachments/assets/c387bbc0-95c8-42c8-a4e4-32a7782d6d2b" />




## Step 4: Create and Associate the Public Route Table

1. Open **VPC → Route Tables → Create route table**.
2. Name it 'Public-RT` and select the VPC.
3. Under **Routes**, add `0.0.0.0/0` with the Internet Gateway as the target.
4. Under **Subnet associations**, associate `Public-Subnet`.
<img width="1917" height="762" alt="image" src="https://github.com/user-attachments/assets/108696b3-ed77-4cbd-b406-e1899d10cf8e" />
<img width="1912" height="796" alt="image" src="https://github.com/user-attachments/assets/889d6b73-2c10-43cd-82a9-d81a023c2a8b" />
<img width="1917" height="871" alt="image" src="https://github.com/user-attachments/assets/1e0ccd25-6156-4a63-b4c5-e2e35d9140df" />
<img width="1917" height="732" alt="image" src="https://github.com/user-attachments/assets/84cb4507-ca39-4e79-a0ea-0fc8cea06b96" />
 <img width="1662" height="727" alt="image" src="https://github.com/user-attachments/assets/9ee75d2d-4342-4d28-9c0c-ae5dfcece4c1" />
<img width="1912" height="805" alt="image" src="https://github.com/user-attachments/assets/af0d7afb-8d00-4533-b2b4-47fbd1463ded" />
<img width="1897" height="697" alt="image" src="https://github.com/user-attachments/assets/cc20f5a6-7451-435b-a011-55b88c9804bf" />
5. Now create the private Route table
   <img width="1917" height="584" alt="image" src="https://github.com/user-attachments/assets/0f93b751-490a-435e-84bd-131df18ccb00" />
   <img width="1917" height="742" alt="image" src="https://github.com/user-attachments/assets/6b20722f-d5f7-4b79-aaee-dc6b90d30f9d" />
   <img width="1916" height="726" alt="image" src="https://github.com/user-attachments/assets/92540cba-53a1-4adc-b89c-bd5599048dc3" />
   <img width="1917" height="587" alt="image" src="https://github.com/user-attachments/assets/e333a9a5-a102-4812-b0b0-7f5eee90f918" />






## Step 5: Allocate an Elastic IP and Create the NAT Gateway

1. Open **VPC → Elastic IPs → Allocate Elastic IP address**.
2. Allocate an Elastic IP.
3. Open **VPC → NAT Gateways → Create NAT Gateway**.
4. Name it `NAT-Gateway`.
5. Select `Public-Subnet` and the allocated Elastic IP.
6. Create the NAT Gateway and wait until its status becomes **Available**.

The NAT Gateway is placed in the public subnet and uses the Elastic IP to provide outbound internet access to private subnet resources.
<img width="1917" height="692" alt="image" src="https://github.com/user-attachments/assets/209be83e-ad28-44b0-b210-e39d3296d9a1" />
<img width="1917" height="832" alt="image" src="https://github.com/user-attachments/assets/6a7b454e-ae35-4659-b88c-2be263bae6be" />
<img width="1926" height="670" alt="image" src="https://github.com/user-attachments/assets/ba00f557-3757-496f-ac1a-9d12e240ef62" />
<img width="1917" height="811" alt="image" src="https://github.com/user-attachments/assets/b14dfb74-f62a-4377-8f2c-6cf6e8c036fd" />
<img width="1907" height="467" alt="image" src="https://github.com/user-attachments/assets/eebdb06d-d828-48d7-8eaa-05d3db22ffef" />


## Step 6: Create and Associate the Private Route Table

1. Open **VPC → Route Tables → Create route table**.
2. Name it `Private-RT` and select the VPC.
3. Under **Routes**, add destination `0.0.0.0/0` and select `NAT-Gateway` as the target.
4. Under **Subnet associations**, associate `Private-Subnet`.

<img width="1917" height="742" alt="image" src="https://github.com/user-attachments/assets/f549a732-2829-4b5c-8a66-0c9c952e38f3" />
<img width="1917" height="562" alt="image" src="https://github.com/user-attachments/assets/7678a780-e0f0-4a2a-bc48-2a7113b4efc1" />


This route sends internet-bound traffic from the private subnet through the NAT Gateway.


## Step 7: Launch EC2 Instances

Launch two EC2 instances:

- **Public EC2:** Select `Day14-NAT-VPC` and `Day14-Public-Subnet`. Enable public IP assignment if required.
- **Private EC2:** Select `Day14-NAT-VPC` and `Day14-Private-Subnet`. Disable public IP assignment.

Choose the Linux AMI and instance type specified for the lab. Configure the security groups to allow only the required traffic.
<img width="1916" height="629" alt="image" src="https://github.com/user-attachments/assets/5dcef226-5d0a-413a-81f3-104fb055ee1d" />
<img width="1320" height="692" alt="image" src="https://github.com/user-attachments/assets/5b64970e-6ebe-4d82-99e8-3f6a726a47a5" />
<img width="1431" height="725" alt="image" src="https://github.com/user-attachments/assets/b39c7978-ccc5-4e08-ba21-44e6bb462d82" />
<img width="1530" height="686" alt="image" src="https://github.com/user-attachments/assets/c37c7556-0eaf-485f-bd76-9a063e042a8e" />
<img width="1362" height="817" alt="image" src="https://github.com/user-attachments/assets/4335cab2-a358-455f-9a03-18e1fee5bd77" />
<img width="1897" height="632" alt="image" src="https://github.com/user-attachments/assets/10652479-91d1-4662-9994-f3d75a7a5c91" />









## Step 8: Connect to the Public EC2 Instance

1. Open Git Bash.
2. Use the PEM key to connect to the public EC2 instance through SSH.
3. After connecting, verify the instance's private IP address.

The public EC2 instance was used to test internet access and connect to the private instance.
<img width="1205" height="945" alt="image" src="https://github.com/user-attachments/assets/e4b9cbc2-7fb8-476f-bed3-22ad17524630" />


## Step 9: Test Internet Connectivity from the Public EC2

Run:

```bash
ping -c 4 google.com
```

A successful response confirms that the public EC2 instance can access the internet.

<img width="1316" height="277" alt="image" src="https://github.com/user-attachments/assets/197ef5b6-d2c3-414e-a563-6730cbdfc557" />


## Step 10: Connect to the Private EC2 Instance

1. Open another Git Bash terminal.
2. Prepare the PEM key and set the required file permissions.
3. Connect to the private EC2 instance through the public EC2 instance (using SSH agent forwarding or the approved key-transfer method).
4. Verify the private instance's IP address.

The private EC2 instance does not have a public IP address.
<img width="1877" height="493" alt="image" src="https://github.com/user-attachments/assets/8bc00217-e999-4178-9b03-0bdd2642443f" />
<img width="1436" height="752" alt="image" src="https://github.com/user-attachments/assets/ceb94a4e-9958-4346-b298-ec1387c93380" />



## Step 11: Test Internet Connectivity from the Private EC2

Run:

```bash
ping -c 4 google.com
```
<img width="1462" height="727" alt="image" src="https://github.com/user-attachments/assets/4e195d76-5fb5-4520-8df1-dc3c8aae663f" />

A successful response confirms that the private EC2 instance can access the internet through the NAT Gateway.


## Conclusion

In this practical, I learned how to configure an AWS NAT Gateway to provide outbound internet connectivity to EC2 instances running inside a private subnet.

I allocated an Elastic IP address, created a public NAT Gateway, verified the public subnet's Internet Gateway route, and updated the private subnet's route table to forward internet-bound traffic through the NAT Gateway.

Finally, I understood how to verify connectivity using terminal commands such as `curl` and `ping`.

This practical helped me understand how AWS manages network communication between public and private resources while maintaining an additional layer of network isolation.
