# Day 4 — Amazon VPC & Networking Fundamentals

> **Learning goals:** Understand how devices are identified on a network, learn the basics of IPv4, IPv6 and CIDR, create an Amazon VPC, divide it into public and private subnets, configure an Internet Gateway and route tables, and verify internet connectivity using an EC2 instance.

**In this guide:** [Networking basics](#1-networking-fundamentals) · [IP addresses and CIDR](#2-ip-addressing-and-cidr) · [VPC overview](#3-what-is-an-amazon-vpc) · [Create a VPC](#4-create-the-vpc) · [Internet Gateway](#5-create-and-attach-an-internet-gateway) · [Subnets](#6-create-four-subnets) · [Route tables](#7-create-and-configure-route-tables) · [EC2 connectivity test](#8-test-the-network-using-an-ec2-instance) · [Revision](#quick-revision)

---

# Day 4 — Creating an Amazon VPC

## 1. Networking fundamentals

A **computer network** is a group of devices connected so that they can communicate and share information. Devices may include computers, mobile phones, servers, printers and network equipment.

When one device sends data to another, the network needs a way to identify the source and destination.

### How are devices identified?

Devices communicate using addresses. Two important concepts are:

| Identifier | Purpose |
|---|---|
| IP address | Identifies a device or network interface at the network layer so data can be routed to the correct destination |
| MAC address | Identifies a network interface on a local network segment |

An **IP address** is similar to a postal address: it helps data reach the correct destination. A device can have different IP addresses on different networks, and its address may change.

### What happens when you open a website?

For example, when you open `google.com`:

1. Your device uses DNS to find the IP address associated with the domain name.
2. Your device sends network packets towards that destination.
3. Routers forward packets across networks.
4. The destination server responds.
5. Your browser displays the website.

![Network communication overview](../assets/images/day-04/image_01.png)

> **Screenshot 1:** Insert a screenshot or diagram showing basic network communication, if provided by the instructor.

## 2. IP addressing and CIDR

An **IP address (Internet Protocol address)** is a numerical address assigned to a network interface. It helps devices communicate across IP networks.

### IPv4

- IPv4 uses **32 bits**.
- It is written as four decimal numbers separated by dots.
- Each number ranges from `0` to `255`.
- Example: `192.168.1.10`

An IPv4 address contains a network portion and a host portion. The subnet mask or prefix length indicates how those portions are divided.

### IPv6

- IPv6 uses **128 bits**.
- It is written using hexadecimal groups separated by colons.
- Example: `2001:db8:1234::10`
- It provides a much larger address space than IPv4.

| Feature | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bits | 128 bits |
| Format | Decimal, dotted notation | Hexadecimal, colon-separated |
| Example | `192.168.1.10` | `2001:db8::10` |
| Address capacity | Smaller | Extremely large |

### What is CIDR?

**CIDR (Classless Inter-Domain Routing)** is a method of representing IP network ranges using an IP address followed by a prefix length.

Example:

```text
10.0.0.0/24
```

- `10.0.0.0` is the network address.
- `/24` means the first 24 bits identify the network.
- The remaining 8 bits are available for addresses within that IPv4 range.
- A `/24` contains 256 total IPv4 addresses.

### Common CIDR ranges

| CIDR | Total IPv4 addresses | General use |
|---|---:|---|
| `10.0.0.0/8` | 16,777,216 | Private network range |
| `172.16.0.0/12` | 1,048,576 | Private network range |
| `192.168.0.0/16` | 65,536 | Private network range |
| `10.0.0.0/24` | 256 | Small network |
| `10.0.0.0/26` | 64 | Smaller subnet |

> **Important:** For this practical, use the private IPv4 range `10.0.0.0/24`. Do not use `108.0.0.0/24` as a made-up private network range; it is not part of the RFC 1918 private IPv4 ranges and may overlap with publicly routed address space.

### Subnetting the VPC range

We will divide `10.0.0.0/24` into four `/26` subnet ranges.

| Subnet | CIDR block | Address range |
|---|---|---|
| Public subnet 1 | `10.0.0.0/26` | `10.0.0.0` – `10.0.0.63` |
| Public subnet 2 | `10.0.0.64/26` | `10.0.0.64` – `10.0.0.127` |
| Private subnet 1 | `10.0.0.128/26` | `10.0.0.128` – `10.0.0.191` |
| Private subnet 2 | `10.0.0.192/26` | `10.0.0.192` – `10.0.0.255` |

The four ranges are contiguous, do not overlap, and together cover the VPC's `/24` range.

---

## 3. What is an Amazon VPC?

**Amazon Virtual Private Cloud (Amazon VPC)** lets you create a logically isolated virtual network in AWS. You control its IP address range, subnets, routing and network connectivity.

Think of a VPC as your own private network space inside AWS.

### Main VPC components

| Component | Beginner-friendly meaning |
|---|---|
| VPC | The main isolated virtual network |
| Subnet | A smaller IP network range inside a VPC |
| Route table | Contains rules that decide where network traffic is sent |
| Internet Gateway (IGW) | Allows communication between a VPC and the internet when routing and other requirements are configured |
| EC2 instance | A virtual server that can be launched inside a subnet |

### Public subnet vs private subnet

- **Public subnet:** A subnet whose associated route table has a route to an Internet Gateway. An instance also needs a public IPv4 address (or another suitable public addressing method) and suitable security rules to communicate directly with the internet.
- **Private subnet:** A subnet that does not have a direct route to an Internet Gateway. It can still communicate within the VPC and may be given outbound internet access through a NAT Gateway or another controlled network path.

> A subnet is not public simply because its name contains the word “public”. Its route table and connectivity configuration determine whether it is public.

### Planned VPC architecture

```text
                         Internet
                            |
                     Internet Gateway
                            |
                    Public Route Table
                       /          \
              Public Subnet 1   Public Subnet 2
                  10.0.0.0/26     10.0.0.64/26
                       \          /
                         My VPC
                       10.0.0.0/24
                       /          \
              Private Subnet 1  Private Subnet 2
                 10.0.0.128/26   10.0.0.192/26
                       \          /
                    Private Route Table
                 (no direct internet route)
```

![VPC architecture](../assets/images/day-04/image_02.png)

**Practical configuration**

| Resource | Name | Configuration |
|---|---|---|
| VPC | `my-vpc` | `10.0.0.0/24` |
| Internet Gateway | `my-internet-gateway` | Attached to `my-vpc` |
| Public subnet 1 | `public-subnet-1` | `10.0.0.0/26` |
| Public subnet 2 | `public-subnet-2` | `10.0.0.64/26` |
| Private subnet 1 | `private-subnet-1` | `10.0.0.128/26` |
| Private subnet 2 | `private-subnet-2` | `10.0.0.192/26` |
| Public route table | `my-public-rt` | Default route to the Internet Gateway |
| Private route table | `my-private-rt` | Local VPC route only |

---

## 4. Create the VPC

### Step 1 — Open the VPC service

1. Sign in to the **AWS Management Console**.
2. Search for **VPC**.
3. Open the **VPC** service.

![AWS VPC console](../assets/images/day-04/image_03.png)

### Step 2 — Create a VPC

1. Select **Your VPCs** from the left navigation panel.
2. Click **Create VPC**.
3. Under **Resources to create**, select **VPC only**.
4. Enter the name tag: `my-vpc`.
5. Under **IPv4 CIDR block**, select **Manual input**.
6. Enter `10.0.0.0/24`.
7. Leave the IPv6 CIDR block as **No IPv6 CIDR block** for this exercise.
8. Keep the tenancy setting at its default.
9. Click **Create VPC**.

![Create VPC form](../assets/images/day-04/image_04.png)

### Step 3 — Verify the VPC

After creation, AWS displays a success message. Open **Your VPCs** and confirm that `my-vpc` is listed and its state is **Available**.

![VPC created successfully](../assets/images/day-04/image_05.png)

**Result:** The VPC `my-vpc` was created with the IPv4 CIDR block `10.0.0.0/24`.

---

## 5. Create and attach an Internet Gateway

An **Internet Gateway (IGW)** is a VPC component that enables communication between resources in a VPC and the internet when the subnet route table, IP addressing and security rules are configured correctly.

### Step 1 — Create an Internet Gateway

1. In the VPC dashboard, select **Internet Gateways**.
2. Click **Create internet gateway**.
3. Enter the name tag: `my-internet-gateway`.
4. Click **Create internet gateway**.

![Create Internet Gateway](../assets/images/day-04/image_06.png)

### Step 2 — Attach the Internet Gateway to the VPC

1. Select `my-internet-gateway`.
2. Open **Actions**.
3. Select **Attach to a VPC**.
4. Choose `my-vpc`.
5. Click **Attach internet gateway**.

![Attach Internet Gateway](../assets/images/day-04/image_07.png)

### Step 3 — Verify the attachment

Confirm that the Internet Gateway is attached to `my-vpc`. Its state should show **Attached**.

![Internet Gateway attached](../assets/images/day-04/image_08.png)

**Result:** The Internet Gateway was created and attached to `my-vpc`.

---

## 6. Create four subnets

A **subnet** divides a VPC into smaller network segments. Each subnet belongs to one Availability Zone in a Region.

For this practical, create two public subnets and two private subnets. Choose Availability Zones available in your selected AWS Region. For a realistic multi-AZ layout, place the two public subnets in different Availability Zones and do the same for the two private subnets.

> AWS reserves five IPv4 addresses in every subnet. Therefore, a `/26` subnet has 64 total addresses, but 59 are usable by resources.

### Step 1 — Open the subnet creation page

1. In the VPC dashboard, select **Subnets**.
2. Click **Create subnet**.
3. Under **VPC ID**, select `my-vpc`.

![Create subnet page](../assets/images/day-04/image_09.png)

### Step 2 — Create public subnet 1

1. Enter the subnet name: `public-subnet-1`.
2. Select an Availability Zone.
3. Keep the VPC CIDR block as `10.0.0.0/24`.
4. Enter the IPv4 subnet CIDR block: `10.0.0.0/26`.
5. Click **Create subnet**.

![Public subnet 1 configuration](../assets/images/day-04/image_10.png)

### Step 3 — Create public subnet 2

Repeat the process with these values:

- **Subnet name:** `public-subnet-2`
- **VPC:** `my-vpc`
- **Availability Zone:** Choose a different AZ from public subnet 1, if available.
- **IPv4 subnet CIDR block:** `10.0.0.64/26`

![Public subnet 2 configuration](../assets/images/day-04/image_11.png)

### Step 4 — Create private subnet 1

Repeat the process with:

- **Subnet name:** `private-subnet-1`
- **VPC:** `my-vpc`
- **Availability Zone:** Choose an available AZ.
- **IPv4 subnet CIDR block:** `10.0.0.128/26`

![Private subnet 1 configuration](../assets/images/day-04/image_12.png)

### Step 5 — Create private subnet 2

Repeat the process with:

- **Subnet name:** `private-subnet-2`
- **VPC:** `my-vpc`
- **Availability Zone:** Choose a different AZ from private subnet 1, if available.
- **IPv4 subnet CIDR block:** `10.0.0.192/26`

![Private subnet 2 configuration](../assets/images/day-04/image_13.png)

### Step 6 — Verify all four subnets

Open **Subnets** and confirm that all four subnets are listed under `my-vpc` with the correct CIDR blocks.

![Four subnets created](../assets/images/day-04/image_14.png)

**Result:** Four non-overlapping subnets were created inside the VPC: two intended for public resources and two intended for private resources.

---

## 7. Create and configure route tables

A **route table** contains rules called routes. Each route tells AWS where to send network traffic based on its destination IP range.

A subnet must be associated with a route table. If no explicit association is made, it uses the VPC's main route table.

We will create two route tables:

- `my-public-rt`
- `my-private-rt`

### Step 1 — Create the public route table

1. In the VPC dashboard, select **Route Tables**.
2. Click **Create route table**.
3. Enter the name: `my-public-rt`.
4. Select `my-vpc`.
5. Click **Create route table**.

![Create public route table](../assets/images/day-04/image_15.png)

### Step 2 — Create the private route table

Repeat the process:

1. Click **Create route table**.
2. Enter the name: `my-private-rt`.
3. Select `my-vpc`.
4. Click **Create route table**.

![Create private route table](../assets/images/day-04/image_16.png)

### Step 3 — Add an Internet Gateway route to the public route table

1. Select `my-public-rt`.
2. Open the **Routes** tab.
3. Click **Edit routes**.
4. Click **Add route**.
5. Enter the destination: `0.0.0.0/0`.
6. Under **Target**, select **Internet Gateway**.
7. Choose `my-internet-gateway`.
8. Click **Save changes**.

![Add default route](../assets/images/day-04/image_17.png)

### What does `0.0.0.0/0` mean?

`0.0.0.0/0` is the IPv4 default route. It matches any IPv4 destination that is not matched by a more specific route. In this public route table, matching traffic is sent to the Internet Gateway.

The VPC's local route remains in the route table, allowing communication within the VPC.

![Public route table routes](../assets/images/day-04/image_18.png)

### Step 4 — Associate the public subnets with the public route table

1. Keep `my-public-rt` selected.
2. Open **Subnet associations**.
3. Under **Explicit subnet associations**, click **Edit subnet associations**.
4. Select `public-subnet-1` and `public-subnet-2`.
5. Click **Save associations**.

![Associate public subnets](../assets/images/day-04/image_19.png)

### Step 5 — Associate the private subnets with the private route table

1. Select `my-private-rt`.
2. Open **Subnet associations**.
3. Click **Edit subnet associations**.
4. Select `private-subnet-1` and `private-subnet-2`.
5. Click **Save associations**.

![Associate private subnets](../assets/images/day-04/image_20.png)

> **Private subnet note:** The private route table should have the VPC's local route, but no `0.0.0.0/0` route to the Internet Gateway. This keeps the private subnets from having direct internet routing. If private resources later need outbound internet access, a NAT Gateway or another appropriate egress design can be added.

### Route table summary

| Route table | Subnet associations | Important route |
|---|---|---|
| `my-public-rt` | `public-subnet-1`, `public-subnet-2` | `0.0.0.0/0` → Internet Gateway |
| `my-private-rt` | `private-subnet-1`, `private-subnet-2` | Local VPC route only |

![Route table associations overview](../assets/images/day-04/image_21.png)

**Result:** The public subnets use a route table that sends internet-bound IPv4 traffic to the Internet Gateway. The private subnets use a route table without a direct Internet Gateway route.

---

## 8. Test the network using an EC2 instance

We will launch an EC2 instance in one of the public subnets and test whether it can reach the internet.

### Step 1 — Open EC2

1. Return to the AWS Management Console.
2. Search for **EC2**.
3. Open the EC2 service.
4. Click **Launch instance**.

![Open EC2 launch page](../assets/images/day-04/image_22.png)

### Step 2 — Configure the instance

1. Enter an instance name, such as `vpc-network-test`.
2. Select an Ubuntu AMI.
3. Choose an instance type suitable for the lab.
4. Select an existing key pair or create a new key pair and download it safely.
5. Under **Network settings**, click **Edit**.

![EC2 network settings](../assets/images/day-04/image_23.png)

### Step 3 — Select the VPC and public subnet

Under **Network settings**:

- **VPC:** Select `my-vpc`.
- **Subnet:** Select `public-subnet-1` or `public-subnet-2`.
- **Auto-assign public IP:** Enable it.

![Select VPC and public subnet](../assets/images/day-04/image_24.png)

### Step 4 — Configure the security group

A **security group** acts as a virtual firewall for an EC2 instance.

For SSH access:

- Add an inbound rule for **SSH**.
- Protocol/port: TCP `22`.
- Source: **My IP** (your current public IP address), rather than allowing SSH from everyone.

For this outbound connectivity test, retain the default outbound rule that allows outbound traffic, unless your lab has a different required policy.

![Configure security group](../assets/images/day-04/image_25.png)

> **Security reminder:** Avoid `0.0.0.0/0` as the source for SSH in a real environment. Restrict SSH access to your own IP address or use a more secure access method.

### Step 5 — Launch the instance

Review the configuration and click **Launch instance**.

Wait until the instance is running and its status checks have passed. Open the instance details and copy its **Public IPv4 address**.

![EC2 instance launched](../assets/images/day-04/image_26.png)

### Step 6 — Connect to the instance using Git Bash

Open Git Bash on your local computer and move to the directory containing your `.pem` key file.

Example:

```bash
cd ~/Downloads
```

Restrict access to the private key:

```bash
chmod 400 your-key.pem
```

Connect to the instance:

```bash
ssh -i "your-key.pem" ubuntu@YOUR_PUBLIC_IP
```

Replace `your-key.pem` with your actual key filename and `YOUR_PUBLIC_IP` with the EC2 instance's public IPv4 address.

![SSH connection to EC2](../assets/images/day-04/image_27.png)

### Step 7 — Test internet connectivity

After successfully connecting to the Ubuntu instance, run:

```bash
ping -c 4 google.com
```

**What does this command do?**

| Part | Meaning |
|---|---|
| `ping` | Tests whether a destination can be reached using ICMP Echo messages |
| `-c 4` | Sends four requests and then stops |
| `google.com` | Domain name used as the destination |

A successful test should show replies and packet statistics. The exact response times and packet-loss values may vary.

![Ping test output](../assets/images/day-04/image_28.png)

> **Troubleshooting:** If the ping test fails, check that the instance is in the intended public subnet, has a public IPv4 address, the subnet is associated with `my-public-rt`, the route `0.0.0.0/0` points to the attached Internet Gateway, and outbound security-group rules allow the traffic. Also check the network ACL and VPC DNS settings. Some destinations or networks may not respond to ICMP, so a failed ping alone does not prove that all internet connectivity is unavailable.

### Step 8 — Exit the SSH session

When the test is complete, run:

```bash
exit
```

This closes the remote SSH session and returns you to your local terminal.

![Exit SSH session](../assets/images/day-04/image_29.png)

**Result:** An EC2 instance was launched in a public subnet, connected using SSH, and used to test outbound network connectivity.

---

## 9. Important concepts to remember

| Concept | Key point |
|---|---|
| VPC | A logically isolated virtual network in AWS |
| IPv4 | A 32-bit IP addressing system |
| IPv6 | A 128-bit IP addressing system |
| CIDR | Represents an IP network range using a prefix length |
| Subnet | A smaller network range inside a VPC and a single Availability Zone |
| Public subnet | Has a route to an Internet Gateway; instances need suitable public addressing and security rules too |
| Private subnet | Has no direct route to an Internet Gateway |
| Internet Gateway | Enables internet connectivity for a VPC when routing and addressing are configured |
| Route table | Controls where network traffic is directed |
| `0.0.0.0/0` | IPv4 default route |
| Security group | Stateful virtual firewall associated with network interfaces/resources |
| `ping` | Uses ICMP to test reachability |

## Quick revision

### Common questions

**1. What is a VPC?**

A VPC is a logically isolated virtual network in AWS where we can launch resources and control IP addressing, subnets and routing.

**2. What is CIDR?**

CIDR stands for Classless Inter-Domain Routing. It represents an IP address range using a prefix length, such as `10.0.0.0/24`.

**3. What is the difference between IPv4 and IPv6?**

IPv4 uses 32-bit addresses, while IPv6 uses 128-bit addresses.

**4. What is a subnet?**

A subnet is a smaller IP network range created inside a VPC. Each subnet belongs to one Availability Zone.

**5. What makes a subnet public?**

A subnet is public when its associated route table has a route to an Internet Gateway. A resource also needs suitable public addressing and security rules to communicate directly with the internet.

**6. What is an Internet Gateway?**

An Internet Gateway is a VPC component that enables communication between the VPC and the internet when the required routes and resource configuration are in place.

**7. What is a route table?**

A route table contains rules that determine where network traffic is directed.

**8. What does `0.0.0.0/0` represent?**

It is the IPv4 default route and matches all IPv4 destinations not matched by a more specific route.

**9. Can a private subnet access the internet?**

Not directly through an Internet Gateway. Outbound access can be provided using a NAT Gateway or another suitable network design.

**10. What does `ping -c 4 google.com` do?**

It sends four ICMP Echo requests to the destination resolved from `google.com` and displays the results.

---

## Completion checklist

- [ ] Opened the Amazon VPC service.
- [ ] Created `my-vpc` with CIDR `10.0.0.0/24`.
- [ ] Created `my-internet-gateway`.
- [ ] Attached the Internet Gateway to `my-vpc`.
- [ ] Created two public subnets.
- [ ] Created two private subnets.
- [ ] Created `my-public-rt`.
- [ ] Created `my-private-rt`.
- [ ] Added `0.0.0.0/0` → Internet Gateway to the public route table.
- [ ] Associated both public subnets with the public route table.
- [ ] Associated both private subnets with the private route table.
- [ ] Launched an EC2 instance in a public subnet.
- [ ] Enabled auto-assign public IPv4 for the test instance.
- [ ] Configured SSH access securely.
- [ ] Connected to the EC2 instance using Git Bash.
- [ ] Ran `ping -c 4 google.com`.
- [ ] Exited the SSH session.

## Lab cleanup and cost reminder

When the practical is complete:

1. Terminate the test EC2 instance if it is no longer required.
2. Check for any EBS volumes, Elastic IP addresses, NAT Gateways or other resources created during the lab.
3. Delete resources that are no longer needed, following the correct dependency order.
4. Review the AWS Billing and Cost Management dashboard.

> **Cost note:** A VPC, subnets, route tables and an Internet Gateway generally do not have hourly charges by themselves, but resources such as EC2 instances, NAT Gateways, public IPv4 addresses and data transfer may incur charges. Check current AWS pricing for your Region.

---

**End of Day 4 — Amazon VPC & Networking Fundamentals.**
