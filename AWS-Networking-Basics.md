

## 🛠️ Section 1: AWS 3-Tier Custom VPC Creation Guide

This guide walks through the exact setup using the modern **"VPC and more"** wizard on AWS.

### 📐 Architectural Blueprint
* **IPv4 CIDR Block:** `10.0.0.0/16` (Enterprise Corporate Standard)
* **Availability Zones (AZs):** 3 (For High Availability & Multi-AZ Redundancy)
* **Public Subnets:** 3 (For Internet-facing resources like ALBs & NAT Gateways)
* **Private Subnets:** 3 (For secure Application and Database servers)
* **Internet Gateway (IGW):** 1 
* **NAT Gateway (NGW):** 1 (Deployed in 1 AZ to balance cost and lab functionality)

### Step-by-Step Deployment

#### Step 1: Open the VPC Wizard
1. Log in to your AWS Management Console.
2. In the top search bar, type **VPC** and select the VPC service.
3. Verify you are in your preferred region (e.g., `eu-north-1`).
4. Click the orange **`Create VPC`** button.

#### Step 2: Configure VPC Base Settings
1. Under **VPC settings**, select the radio button for **`VPC and more`**. *(This automated wizard ensures all subnets, gateways, and route tables are mapped together dynamically).*
2. **Name tag auto-generation:** * Check the box for **`Auto-generate`**.
   * In the text box, type your prefix: **`Main`** *(This automatically names your resources as `Main-public-subnet-1`, `Main-private-subnet-1`, etc.).*
3. **IPv4 CIDR block:** Leave it as **`10.0.0.0/16`**.
4. **IPv6 CIDR block:** Choose **`No IPv6 CIDR block`**.
5. **Tenancy:** Leave it as **`Default`**.

#### Step 3: Subnet & Availability Zone Layout
1. **Number of Availability Zones (AZs):** Choose **`3`**. 
   * Manually select 3 specific zones from the dropdown (e.g., `eu-north-1a`, `eu-north-1b`, `eu-north-1c`).
2. **Number of Public subnets:** Choose **`3`**.
3. **Number of Private subnets:** Choose **`3`**.
4. **Subnet CIDR blocks:** Expand this section to verify AWS has automatically assigned clean `/24` blocks (e.g., `10.0.0.0/24`, `10.0.1.0/24`, etc.). Leave them as default.

#### Step 4: NAT Gateway & DNS Options
1. **NAT gateways ($):** Choose **`In 1 AZ`**.
   * ⚠️ **Crucial Cost-Saving Tip:** Do **NOT** choose *1 per AZ* for normal lab practice. A single NAT Gateway is perfectly sufficient for learning and prevents unnecessary hourly billing.
2. **VPC endpoints:** Choose **`None`** *(Keeps the resource map clean and simple).*
3. **DNS options:**
   * ✅ Check **`Enable DNS hostnames`** *(Required so EC2 instances receive public DNS names).*
   * ✅ Check **`Enable DNS resolution`** *(Checked by default).*

#### Step 5: Review and Build
1. Review the dynamic **Preview / Resource Map** on the right side of the screen. Ensure your 6 subnets successfully route to their respective Route Tables, the Internet Gateway, and the NAT Gateway.
2. Click the orange **`Create VPC`** button at the very bottom.
3. Wait for all background tasks to display a green success checkmark.
4. Click **`View VPC`**.

---  

# 🧹 AWS Lab Clean-up Mind Map

```
AWS Lab Clean-up
│
├── 1️⃣ Delete NAT Gateway (Most Important)
│   │
│   ├─ VPC Dashboard → NAT Gateways
│   ├─ Select Main-NGW
│   ├─ Actions → Delete NAT Gateway
│   ├─ Confirm deletion
│   └─ Wait until status = Deleted
│
│   💡 Reason:
│   NAT Gateway incurs hourly charges.
│
├── 2️⃣ Release Elastic IP (EIP)
│   │
│   ├─ VPC Dashboard → Elastic IPs
│   ├─ Select NAT Gateway EIP
│   ├─ Actions → Release Elastic IP
│   └─ Confirm Release
│
│   💡 Reason:
│   Unused Elastic IPs may incur charges.
│
├── 3️⃣ Delete Custom VPC
│   │
│   ├─ VPC Dashboard → Your VPCs
│   ├─ Select Main-VPC
│   ├─ Actions → Delete VPC
│   ├─ Type "delete"
│   └─ Confirm
│
│   💡 Result:
│   Automatically removes:
│   • Subnets
│   • Route Tables
│   • Internet Gateway
│   • Security Groups
│
└── ⚠️ Important Warning
    │
    ├─ Delete ONLY Custom VPCs
    ├─ Keep AWS Default VPC
    └─ Default VPC costs $0 when no resources are running

```

## Quick Rule

✅ Delete NAT Gateway First

✅ Release Elastic IP Second

✅ Delete Custom VPC Last

> 📌 **Instructor Note for Students:**
> Do **NOT** delete the **Default VPC** provided automatically by AWS. Leaving the Default VPC sitting empty in your account costs **$0.00** (completely free). Only delete the custom VPCs you build yourself for hands-on practice.

```

❌ Never Delete the Default VPC




Example for students
# 🌐 AWS Custom VPC Resource Mapping Architecture

This section contains the official network architecture blueprint, including detailed naming conventions, subnet division, and routing rules for the 3-Tier VPC setup.

---

### 🌐 1. VPC & Gateways Setup

| Resource Name | Type | CIDR / IP Planning | AWS Resource ID (Auto-Generated) |
| :--- | :--- | :--- | :--- |
| **`Main-VPC`** | Custom VPC | `10.0.0.0/16` | `vpc-` |
| **`Main-IGW`** | Internet Gateway | Attached to Main-VPC | `igw-` |
| **`Main-NGW`** | NAT Gateway | Deployed in Public AZ-1 | `nat-` |
| **`Main-NGW-EIP`**| Elastic IP | Bound to Main-NGW | `eipalloc-` |

---

### 📍 2. Subnets Configuration (3 Availability Zones)

For a professional enterprise layout, Public Subnets are allocated from the **`10.0.0.0` to `10.0.2.0`** range, and Private Subnets are allocated from the **`10.0.101.0` to `10.0.103.0`** range.

#### 🌤️ Public Subnets (Internet Facing Zone)
| Subnet Name | Availability Zone | IPv4 CIDR Block | AWS Subnet ID |
| :--- | :--- | :--- | :--- |
| **`Main-Pub-Subnet-01`** | `eu-north-1a` (AZ 1) | `10.0.0.0/24` | `subnet-` |
| **`Main-Pub-Subnet-02`** | `eu-north-1b` (AZ 2) | `10.0.1.0/24` | `subnet-` |
| **`Main-Pub-Subnet-03`** | `eu-north-1c` (AZ 3) | `10.0.2.0/24` | `subnet-` |

#### 🔒 Private Subnets (Secure Infrastructure Zone)
| Subnet Name | Availability Zone | IPv4 CIDR Block | AWS Subnet ID |
| :--- | :--- | :--- | :--- |
| **`Main-Pvt-Subnet-01`** | `eu-north-1a` (AZ 1) | `10.0.101.0/24` | `subnet-` |
| **`Main-Pvt-Subnet-02`** | `eu-north-1b` (AZ 2) | `10.0.1.02.0/24` | `subnet-` |
| **`Main-Pvt-Subnet-03`** | `eu-north-1c` (AZ 3) | `10.0.103.0/24` | `subnet-` |

---

### 🗺️ 3. Route Tables Routing Logic

| Route Table Name | Type (`Main` Column) | Associated Subnets | Target Route (Where traffic goes) |
| :--- | :--- | :--- | :--- |
| **`Main-Pub-RT`** | **`No`** (Custom) | All 3 Public Subnets | `0.0.0.0/0` ➡️ **`Main-IGW`** (Internet Access) |
| **`Main-Pvt-RT`** | **`No`** (Custom) | All 3 Private Subnets | `0.0.0.0/0` ➡️ **`Main-NGW`** (Secure Outbound) |
| **`Main-Default-RT`**| **`Yes`** (Default) | None (Explicitly) | `Local` Only (Internal VPC traffic) |

---

> 💡 **Instructor Tip for Students:**
> Keep the `AWS Subnet ID` and `AWS Resource ID` column cells blank during the initial documentation. Once AWS successfully provisions the infrastructure via the console, copy the live dynamic IDs and update this table for production reference.



### ❓ Why do we use 10.0.0.0/16? (Quick Student FAQ)
 * **10.0.0.0 (The Private IP Standard):** This belongs to **Class A Private IP space** (RFC 1918). It is the global corporate standard for building safe, internal cloud networks that cannot be accessed directly from the public internet.
 * **/16 (The Massive Scale):** This notation tells us that the network can hold up to **65,536 unique IP addresses**.
 * **The Benefit:** It gives us a massive pool of IPs, allowing us to easily slice it down into smaller subnets (/24 blocks with 256 IPs each) for our public, application, and database tiers without ever running out of space.
This breakdown gives them the exact technical "why" in under 10 seconds!


### ❓ Why do we use /24 for Subnets? (Quick Student FAQ)
 * **The Standard Size:** A /24 subnet masks the first 24 bits for the network, leaving 8 bits for host devices. This creates a standard pool of **256 unique IP addresses** per subnet (with 251 actually usable after AWS reserves its standard 5 IPs).
 * **The Benefit:** It is the ideal size for corporate tiers (Public, App, and DB). It gives the infrastructure team enough room to scale up dozens of EC2 instances, load balancers, or containers within a single Availability Zone without wasting huge chunks of the main 10.0.0.0/16 IP pool.
