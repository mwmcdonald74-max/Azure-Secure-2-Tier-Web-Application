# Perplexity ReadMe File - Azure Lab 02: Secure 2-Tier Web Application (IaaS)

A hands-on, repeatable lab that builds a segmented 2-tier network in Microsoft Azure: an internet-facing web server in a public subnet and a database server in a private subnet with no public IP, reachable only from the web tier. Every phase includes both Azure Portal and Azure CLI instructions.

**Skills demonstrated:** Azure VNet design and CIDR planning, subnet segmentation, Network Security Groups, defense-in-depth, SSH key handling, CLI automation, and production-hardening analysis.

## Table of Contents

1. [Objective & Scope](#1-objective--scope)
2. [Architecture & Traffic Flow](#2-architecture--traffic-flow)
3. [Architectural Decision Record](#3-architectural-decision-record-the-why)
4. [Prerequisites & RBAC](#4-strict-prerequisites--rbac)
5. [Execution Steps](#5-deterministic-execution-steps)
6. [Verification & Smoke Testing](#6-verification--smoke-testing)
7. [Rollback & Decommissioning](#7-rollback--decommissioning)
8. [Troubleshooting](#8-troubleshooting-matrix)
9. [Lessons Learned](#9-key-lessons-learned-lab-retrospective)
10. [Production Readiness](#10-production-readiness--what-i-would-do-differently)

> **Note:** Ubuntu 20.04 LTS has reached end of standard support. It is used here to match the original lab. For a new deployment, substitute a currently supported Ubuntu LTS image.

| **Metadata Field**           | **Value**                                                                                       |
| ---------------------------- | ----------------------------------------------------------------------------------------------- |
| **Document ID**              | `SOP-AZ-002`                                                                                    |
| **Document Title**           | Lab 02: Building a Secure 2-Tier Web Application                                                |
| **Author & Owner**           | Mathew McDonald                                                                                 |
| **Target Environment**       | Microsoft Azure (Sandbox / Non-Production) — Region: `East US`                                  |
| **Estimated Execution Time** | 45–60 Minutes                                                                                   |
| **Risk / Impact Level**      | **Low** (Isolated Sandbox Resource Group; incurs minimal compute/IP spend until decommissioned) |

---

## 1. Objective & Scope

This procedure (SOP-AZ-002) details the deterministic deployment of a classic 2-tier Infrastructure-as-a-Service (IaaS) network architecture in Microsoft Azure. You will provision a segmented Virtual Network (`vnet-lab02`) containing a **Public Subnet** (`snet-web`) for an internet-facing Web Server (`vm-web-01`) and a **Private Subnet** (`snet-db`) for an isolated Database Server (`vm-db-01`). Network Security Groups (NSGs) and IP allocation policies are enforced to ensure the database tier has zero direct internet exposure and accepts internal traffic exclusively from the web tier.

---

## 2. Architecture & Traffic Flow

### Topology Diagram

![Image.tiff](Perplexity%20ReadMe%20File%20-%20Azure%20Lab%2002%3A%20Secure%202-Tier%20Web%20Application%20(IaaS).assets/Image.tiff)

### Request & Data Flow Summary

1. **External Ingress:** Administrative traffic (SSH/22) and web traffic (HTTP/80) originate from the public internet and hit the Standard Public IP attached to `vm-web-01` in `snet-web`.
2. **Tier-to-Tier Communication (The "Jump"):** `vm-web-01` communicates with `vm-db-01` (`10.0.2.4`) over the private Azure VNet backbone (`10.0.0.0/16`).
3. **Database Isolation:** `vm-db-01` resides in `snet-db` with **no Public IP address**, eliminating direct internet reachability. Its attached NSG (`vm-db-01-nsg`) explicitly permits traffic originating from the `10.0.1.0/24` CIDR block via a high-priority custom rule (`Priority 100`).

---

## 3. Architectural Decision Record (The "Why")

| **Component / Decision** | **Selection**                          | **Rationale (Blast Radius, Cost & Trade-offs)**                                                                                                                           |
| ------------------------ | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **VNet Address Space**   | `10.0.0.0/16` split into `/24` subnets | Provides 65,536 total IPs with 251 usable IPs per subnet (Azure reserves 5 IPs per subnet). Prevents IP exhaustion while maintaining clean CIDR boundaries for NSG rules. |
| **Compute SKU**          | `Standard_B1s` (1 vCPU, 1 GiB RAM)     | Burstable B-series VM minimizes sandbox burn rate (~$0.01/hr) while providing sufficient resources for OS boot, SSH, and network validation.                              |
| **OS Image**             | Ubuntu Server 20.04 LTS                | Lightweight, deterministic Linux image with native OpenSSH support and predictable network tooling (`ping`, `ip`, `ss`).                                                  |
| **DB Public IP**         | `None`                                 | **Defense-in-Depth:** Removing the public IP guarantees zero direct internet ingress to the data tier, reducing the attack surface to internal VNet traffic only.         |
| **Web Public IP SKU**    | `Standard`                             | Basic SKU Public IPs are deprecated in Azure. Standard SKU is secure-by-default (closed to inbound traffic unless explicitly allowed by an NSG).                          |
| **NSG Rule Priority**    | `100` (`Allow-Web-Subnet`)             | Evaluates before lower-priority default Azure rules (65000+). Explicitly documents and enforces intent for web-to-db traffic.                                             |

---

## 4. Strict Prerequisites & RBAC

### IAM / RBAC Requirements

Your Azure identity must hold one of the following role assignments at the **Subscription** or target **Resource Group** scope:

- `Contributor` (Recommended for sandbox execution)
- **OR** Least-Privilege Combination: `Virtual Machine Contributor` + `Network Contributor`

### Tooling & Network Access

- **Azure Portal Access:** Active Azure Subscription with permissions to deploy in `East US`.
- **Local Terminal:** OpenSSH client installed (macOS/Linux native terminal, Windows PowerShell, or WSL2).
- **Azure CLI (Optional for CLI execution path):** `az` version `>= 2.50.0` (`az --version`).
- **Outbound Firewall:** Your local workstation must allow outbound TCP port `22` (SSH) to Azure `East US` public IP ranges.

### Standardized Naming Conventions & Variables

Replace `<yourname>` with your lowercase initials or name (alphanumeric only, no spaces).

| **Resource Type**   | **Variable Name** | **Value**                    |
| ------------------- | ----------------- | ---------------------------- |
| **Resource Group**  | `RG_NAME`         | `rg-lab02-<yourname>`        |
| **Region**          | `LOCATION`        | `eastus` (`East US`)         |
| **Virtual Network** | `VNET_NAME`       | `vnet-lab02` (`10.0.0.0/16`) |
| **Public Subnet**   | `WEB_SUBNET`      | `snet-web` (`10.0.1.0/24`)   |
| **Private Subnet**  | `DB_SUBNET`       | `snet-db` (`10.0.2.0/24`)    |
| **Web VM**          | `WEB_VM`          | `vm-web-01`                  |
| **Database VM**     | `DB_VM`           | `vm-db-01`                   |
| **SSH Key Pair**    | `SSH_KEY_NAME`    | `key-lab02`                  |
| **Admin Username**  | `ADMIN_USER`      | `azureuser`                  |

---

## 5. Deterministic Execution Steps

> **Note:** Each phase includes both the **Azure Portal (Manual)** steps from the lab specification and the **Azure CLI (Automated)** equivalent. Execute one method consistently. If using the CLI, export your environment variables first:

```bash
export RG_NAME="rg-lab02-<yourname>"
export LOCATION="eastus"
export VNET_NAME="vnet-lab02"
export WEB_SUBNET="snet-web"
export DB_SUBNET="snet-db"
export WEB_VM="vm-web-01"
export DB_VM="vm-db-01"
export SSH_KEY_NAME="key-lab02"
export ADMIN_USER="azureuser"
```

---

### Phase 1: The Network Foundation

#### Option A: Azure Portal (Manual)

1. In the Azure Portal search bar, search for **Virtual networks** and click **+ Create**.
2. On the **Basics** tab:
    - **Resource group:** Click **Create new**, enter `rg-lab02-<yourname>`, and click **OK**.
    - **Virtual network name:** `vnet-lab02`
    - **Region:** `East US`
1. Click **Next** to navigate to the **IP addresses** tab:
    - Ensure the IPv4 address space is set to `10.0.0.0/16`.
    - Edit or delete the `default` subnet, then add two subnets:
        - **Subnet 1:** Name: `snet-web` | Address range: `10.0.1.0/24`
        - **Subnet 2:** Name: `snet-db` | Address range: `10.0.2.0/24`
1. Click **Review + create** -> **Create**. Wait for deployment to complete.

#### Option B: Azure CLI

```bash
# 1. Create the Resource Group
az group create \
  --name "$RG_NAME" \
  --location "$LOCATION"

# 2. Create the VNet and Public Web Subnet
az network vnet create \
  --resource-group "$RG_NAME" \
  --name "$VNET_NAME" \
  --address-prefix 10.0.0.0/16 \
  --subnet-name "$WEB_SUBNET" \
  --subnet-prefix 10.0.1.0/24

# 3. Create the Private Database Subnet
az network vnet subnet create \
  --resource-group "$RG_NAME" \
  --vnet-name "$VNET_NAME" \
  --name "$DB_SUBNET" \
  --address-prefix 10.0.2.0/24
```

---

### Phase 2: Deploying the Web Server (The Front End)

#### Option A: Azure Portal (Manual)

1. Search for **Virtual machines** -> click **+ Create** -> **Azure virtual machine**.
2. On the **Basics** tab:
    - **Resource group:** `rg-lab02-<yourname>`
    - **Virtual machine name:** `vm-web-01`
    - **Region:** `East US`
    - **Image:** `Ubuntu Server 20.04 LTS - x64 Gen2`
    - **Size:** `Standard_B1s`
    - **Authentication type:** `SSH public key`
    - **Username:** `azureuser`
    - **SSH public key source:** `Generate new key pair`
    - **Key pair name:** `key-lab02`
    - **Public inbound ports:** `Allow selected ports` -> Select **HTTP (80)** and **SSH (22)**.
1. Click **Next** to navigate to the **Networking** tab:
    - **Virtual network:** `vnet-lab02`
    - **Subnet:** Ensure `snet-web (10.0.1.0/24)` is selected.
    - **Public IP:** Create new (ensure SKU is **Standard**).
1. Click **Review + create** -> **Create**.
2. When prompted, click **Download private key and create resource**. Save `key-lab02.pem` to a secure local directory (e.g., `~/.ssh/key-lab02.pem`).

#### Option B: Azure CLI

```bash
# 1. Generate local SSH key pair (if not already created)
ssh-keygen -t rsa -b 4096 -f ~/.ssh/${SSH_KEY_NAME}.pem -N ""

# 2. Deploy the Web Server VM
az vm create \
  --resource-group "$RG_NAME" \
  --name "$WEB_VM" \
  --image Canonical:0001-com-ubuntu-server-focal:20_04-lts-gen2:latest \
  --size Standard_B1s \
  --admin-username "$ADMIN_USER" \
  --ssh-key-values ~/.ssh/${SSH_KEY_NAME}.pem.pub \
  --vnet-name "$VNET_NAME" \
  --subnet "$WEB_SUBNET" \
  --public-ip-sku Standard

# 3. Open HTTP (80) on the Web VM NSG (SSH 22 is opened by default)
az vm open-port \
  --resource-group "$RG_NAME" \
  --name "$WEB_VM" \
  --port 80 \
  --priority 1010
```

---

### Phase 3: Deploying the Database Server (The Back End)

#### Option A: Azure Portal (Manual)

1. Search for **Virtual machines** -> click **+ Create** -> **Azure virtual machine**.
2. On the **Basics** tab:
    - **Resource group:** `rg-lab02-<yourname>`
    - **Virtual machine name:** `vm-db-01`
    - **Region:** `East US`
    - **Image:** `Ubuntu Server 20.04 LTS - x64 Gen2`
    - **Size:** `Standard_B1s`
    - **Authentication type:** `SSH public key`
    - **Username:** `azureuser`
    - **SSH public key source:** `Use existing key stored in Azure` -> Select `key-lab02`.
    - **Public inbound ports:** `Allow selected ports` -> Select **SSH (22)**.
1. Click **Next** to navigate to the **Networking** tab (**CRITICAL STEP**):
    - **Virtual network:** `vnet-lab02`
    - **Subnet:** Change to `snet-db (10.0.2.0/24)`.
    - **Public IP:** Select **None**.
1. Click **Review + create** -> **Create**.

> **Why:** Setting Public IP to `None` guarantees that `vm-db-01` cannot be addressed from the public internet, even if an overly permissive NSG rule is accidentally configured later.

#### Option B: Azure CLI

```bash
# Deploy the Database Server VM with NO Public IP
az vm create \
  --resource-group "$RG_NAME" \
  --name "$DB_VM" \
  --image Canonical:0001-com-ubuntu-server-focal:20_04-lts-gen2:latest \
  --size Standard_B1s \
  --admin-username "$ADMIN_USER" \
  --ssh-key-values ~/.ssh/${SSH_KEY_NAME}.pem.pub \
  --vnet-name "$VNET_NAME" \
  --subnet "$DB_SUBNET" \
  --public-ip-address ""
```

---

### Phase 4: Configuring the Firewall (NSG)

#### Option A: Azure Portal (Manual)

1. Navigate to the `vm-db-01` resource in the Azure Portal.
2. In the left navigation blade, expand **Networking** -> click **Network settings**.
3. Click on the attached Network Security Group name (e.g., `vm-db-01-nsg` or `vm-db-01NSG`).
4. Under **Settings**, select **Inbound security rules** -> click **+ Add**.
5. Configure the rule with the following exact parameters:
    - **Source:** `IP Addresses`
    - **Source IP addresses/CIDR ranges:** `10.0.1.0/24`
    - **Source port ranges:** `*`
    - **Destination:** `Any`
    - **Service:** `Custom`
    - **Destination port ranges:** `*` *(Note: In production, restrict strictly to `3306` for MySQL or `5432` for PostgreSQL)*
    - **Protocol:** `Any`
    - **Action:** `Allow`
    - **Priority:** `100`
    - **Name:** `Allow-Web-Subnet`
1. Click **Add**.

#### Option B: Azure CLI

```bash
# Dynamically retrieve the NSG name attached to vm-db-01
DB_NSG=$(az network nsg list \
  --resource-group "$RG_NAME" \
  --query "[?contains(name, '${DB_VM}')].name" \
  --output tsv)

# Create the Allow-Web-Subnet inbound rule
az network nsg rule create \
  --resource-group "$RG_NAME" \
  --nsg-name "$DB_NSG" \
  --name "Allow-Web-Subnet" \
  --priority 100 \
  --direction Inbound \
  --access Allow \
  --protocol "*" \
  --source-address-prefixes "10.0.1.0/24" \
  --source-port-ranges "*" \
  --destination-address-prefixes "*" \
  --destination-port-ranges "*"
```

---

## 6. Verification & Smoke Testing

Execute the following checks to prove that the topology, isolation boundaries, and internal routing are functioning as designed.

### Step 1: Verify IP Allocations

Retrieve the Public IP of `vm-web-01` and confirm `vm-db-01` has **only** a Private IP (`10.0.2.4`).

```bash
# Query IP addresses for both VMs
az vm list-ip-addresses \
  --resource-group "$RG_NAME" \
  --output table
```

**Expected Output:**

```other
VirtualMachine    PublicIPAddresses    PrivateIPAddresses
----------------  -------------------  --------------------
vm-db-01                               10.0.2.4
vm-web-01         <WEB_PUBLIC_IP>      10.0.1.4
```

*Acceptance Criteria:* `vm-db-01` **must** have an empty `PublicIPAddresses` column.

### Step 2: Lock Down Key Permissions & SSH into Web Server

OpenSSH rejects private keys with overly broad permissions. Set `400` permissions before connecting.

```bash
chmod 400 ~/.ssh/key-lab02.pem
ssh -i ~/.ssh/key-lab02.pem azureuser@<WEB_PUBLIC_IP>
```

*Acceptance Criteria:* You receive a bash prompt: `azureuser@vm-web-01:~$`.

### Step 3: Validate Internal VNet Connectivity (The "Jump" Test)

From inside the `vm-web-01` SSH session, send 4 ICMP echo requests to `vm-db-01`:

```bash
ping -c 4 10.0.2.4
```

**Expected Output:**

```other
PING 10.0.2.4 (10.0.2.4) 56(84) bytes of data.
64 bytes from 10.0.2.4: icmp_seq=1 ttl=64 time=1.12 ms
64 bytes from 10.0.2.4: icmp_seq=2 ttl=64 time=0.95 ms
64 bytes from 10.0.2.4: icmp_seq=3 ttl=64 time=0.89 ms
64 bytes from 10.0.2.4: icmp_seq=4 ttl=64 time=0.91 ms

--- 10.0.2.4 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
```

*Acceptance Criteria:* `0% packet loss`. Exit the SSH session by typing `exit`.

---

## 7. Rollback & Decommissioning

To eliminate ongoing compute and Standard Public IP charges, delete the entire Resource Group. This performs a clean, single-step teardown of all VMs, NICs, Disks, NSGs, Public IPs, and the VNet.

#### Option A: Azure Portal (Manual)

1. Navigate to **Resource groups** in the Azure Portal.
2. Select `rg-lab02-<yourname>`.
3. Click **Delete resource group** in the top action bar.
4. Type `rg-lab02-<yourname>` to confirm, then click **Delete**.

#### Option B: Azure CLI

```bash
az group delete \
  --name "$RG_NAME" \
  --yes \
  --no-wait
```

---

## 8. Troubleshooting Matrix

| **Symptom**                                                 | **Root Cause**                                                                                                     | **Resolution**                                                                                                                                                                   |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`ping 10.0.2.4` hangs or returns `100% packet loss`**     | VMs were deployed into different VNets, `vm-db-01` is in the wrong subnet, or a custom Deny rule is blocking ICMP. | Verify both VMs reside in `vnet-lab02` via `az vm show`. Confirm `vm-db-01` is in `snet-db` (`10.0.2.0/24`) and that `Allow-Web-Subnet` (Priority `100`) allows `Protocol: Any`. |
| **Cannot SSH directly into `vm-db-01` from local terminal** | **Expected Behavior.** `vm-db-01` has no Public IP and is unreachable from the internet.                           | SSH into `vm-web-01` first. *(Note: Do not copy your `.pem` key onto `vm-web-01`; use SSH Agent Forwarding `ssh -A` or Azure Bastion in production).*                            |
| **`WARNING: UNPROTECTED PRIVATE KEY FILE!` on SSH**         | Local `.pem` file permissions are too permissive (readable by group/others).                                       | Run `chmod 400 ~/.ssh/key-lab02.pem` (macOS/Linux) or restrict file ACLs via `icacls` on Windows.                                                                                |
| **`Connection timed out` when SSHing to `vm-web-01`**       | Corporate/home firewall blocking outbound TCP 22, or NSG on `vm-web-01` missing SSH (22) inbound rule.             | Verify `vm-web-01-nsg` allows TCP `22`. Test from a non-restricted network or check local firewall rules.                                                                        |
| **VM Creation fails with `SkuNotAvailable`**                | `Standard_B1s` capacity is temporarily exhausted in `East US`.                                                     | Select an alternative region (e.g., `East US 2` or `Central US`) or use `Standard_B1ms`.                                                                                         |

---

## 9. Key Lessons Learned (Lab Retrospective)

1. **Azure's Implicit `AllowVnetInBound` Rule (Priority 65000):** By default, Azure automatically injects a system rule (`AllowVnetInBound`) into every NSG that permits all traffic within the `VirtualNetwork` service tag. This is why `ping 10.0.2.4` succeeds *even before* adding the `Allow-Web-Subnet` rule. To truly enforce zero-trust micro-segmentation between subnets, you must pair your explicit `Allow` rule (Priority 100) with a lower-priority `Deny` rule (e.g., Priority 4000) that overrides `AllowVnetInBound`.
2. **NIC-Level vs. Subnet-Level NSGs:** By default, the Azure Portal creates and attaches an NSG directly to each VM's Network Interface (NIC). While functional for a 2-VM lab, managing security rules at the **Subnet level** is far more scalable and prevents configuration drift as more VMs are added to a tier.
3. **SSH Key Hygiene:** Storing private `.pem` keys on a jump box (`vm-web-01`) to hop to `vm-db-01` is a severe security anti-pattern—if the web server is compromised, the attacker immediately gains the private key to the database tier.

---

## 10. Production Readiness & What I Would Do Differently

This lab intentionally uses sandbox shortcuts for educational clarity. Before deploying a 2-tier architecture to an enterprise production environment, implement the following hardening and operational upgrades:

- **Eliminate Public SSH (Port 22) & Jump Boxes:** Remove the Public IP from `vm-web-01` for administrative access. Deploy **Azure Bastion** (managed PaaS jump service over TLS/443) or **Just-In-Time (JIT) VM Access** via Microsoft Defender for Cloud. Place an **Azure Application Gateway (with WAF)** or **Azure Load Balancer** in front of the web tier to handle public HTTPS (443) ingress.
- **Strict Least-Privilege NSGs:** Replace `Destination port ranges: *` on `Allow-Web-Subnet` with the exact database port (e.g., TCP `5432` for PostgreSQL or `3306` for MySQL), and add an explicit `Deny-All-VNet` rule at Priority `4000` to block unauthorized lateral movement from other subnets.
- **Managed PaaS over Self-Managed IaaS DB:** Running a database on a single Linux VM introduces high operational overhead (OS patching, backups, failover). In production, replace `vm-db-01` with **Azure Database for PostgreSQL/MySQL Flexible Server** integrated via **Private Link / Private Endpoint**.
- **Infrastructure as Code (IaC) & CI/CD:** Never provision production infrastructure manually via ClickOps. Codify the VNet, Subnets, NSGs, and Compute in **Terraform** or **Bicep**, store state remotely (Azure Storage Account with state locking), and automate plan/apply workflows through **GitHub Actions** with OIDC federation (no static service principal secrets).
- **High Availability & Redundancy:** Deploy the web tier across multiple **Availability Zones** using **Virtual Machine Scale Sets (VMSS)** with autoscaling rules rather than a single `Standard_B1s` instance.
- **Observability & Auditing:** Enable **VNet Flow Logs** (replacing legacy NSG Flow Logs) routed to an **Azure Log Analytics Workspace**, configure **Azure Monitor** alerts for CPU/memory/network anomalies, and enforce **Azure Policy** to audit and block deployments that attach Public IPs to private subnets.