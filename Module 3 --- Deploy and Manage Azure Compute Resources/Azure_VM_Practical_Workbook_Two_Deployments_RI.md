# Azure VM Practical Workbook

## Two Complete Deployment Labs for AZ-104, Interviews and Cloud/DevOps Engineering

**Language:** English + मराठी\
**Level:** Beginner to Junior Cloud / DevOps Engineer\
**Approach:** Plan → Deploy → Verify → Secure → Monitor → Estimate Cost
→ Document

> **Safety:** Lab 1 is a learning demo. Lab 2 is a client-style
> deployment exercise and must not be deployed in production until the
> client and internal teams approve the design, access, cost and change
> request. Azure prices and SKU availability change; validate current
> details in the Azure Pricing Calculator and the target region.

------------------------------------------------------------------------

# How to use this workbook

There are two deployment types:

  -----------------------------------------------------------------------
  Lab                     Deployment type         Goal
  ----------------------- ----------------------- -----------------------
  Practical 1             Sample demo deployment  Learn Azure Portal VM
                                                  creation using a small
                                                  test VM

  Practical 2             Requirement-based       Learn how to translate
                          client deployment       client requirements
                                                  into a secure, costed,
                                                  documented deployment
  -----------------------------------------------------------------------

**मराठी:** पहिल्या practical मध्ये स्वतःचा learning VM तयार करायचा आहे. दुसऱ्या
practical मध्ये client कडून requirements घेऊन architecture, VM sizing,
networking, security, backup आणि खर्चाचा अंदाज तयार करायचा आहे.

------------------------------------------------------------------------

# Part A -- Theory before deployment

## 1. Azure VM lifecycle

``` mermaid
flowchart TD
 A[Collect requirements] --> B[Choose region and VM size]
 B --> C[Design network and security]
 C --> D[Estimate cost]
 D --> E[Obtain approval]
 E --> F[Deploy VM]
 F --> G[Configure OS and access]
 G --> H[Configure backup and monitoring]
 H --> I[Test and validate]
 I --> J[Handover and operate]
```

### Explanation

1.  **Requirements:** Identify OS, workload, users, CPU, RAM, disk,
    network, backup and availability needs.
2.  **Sizing:** Select a VM family and size based on measured workload.
3.  **Network/security:** Plan VNet, subnet, NSG, private access and
    firewall rules.
4.  **Cost:** Include compute, disks, bandwidth, backup, monitoring and
    licensing.
5.  **Approval:** Obtain client and internal approvals before production
    changes.
6.  **Deployment:** Create resources using approved configuration.
7.  **Operations:** Patch, monitor, back up, troubleshoot and optimise.

**मराठी:** Deployment ही फक्त VM तयार करण्याची प्रक्रिया नाही. Requirement,
sizing, network, security, cost, approval, deployment, testing आणि
handover हे सर्व टप्पे महत्त्वाचे आहेत.

## 2. Important Azure VM concepts

  -----------------------------------------------------------------------
  Concept                 What it means           मराठी
  ----------------------- ----------------------- -----------------------
  IaaS                    Azure provides          Azure infrastructure
                          virtualised             देते; OS आणि application
                          infrastructure;         आपण manage करतो
                          customer manages OS and 
                          workload                

  Region                  Geographic Azure        Azure चे geographic
                          location                location

  Availability Zone       Physically separate     Region मधील वेगळी
                          location within a       physical location
                          region                  

  Resource Group          Logical container for   Resources साठी logical
                          resources               container

  VNet                    Private Azure network   Private Azure network

  Subnet                  Segment of a VNet       VNet मधील विभाग

  NIC                     VM network interface    VM चे network interface

  NSG                     Stateful network        Network traffic नियंत्रित
                          traffic filtering rules करणारे rules

  Managed Disk            Persistent VM storage   VM साठी कायमस्वरूपी
                                                  storage

  Azure Bastion           Managed RDP/SSH access  Portal मधून सुरक्षित
                          through portal          RDP/SSH

  Azure Backup            Backup and restore      Backup आणि restore
                          service                 

  Azure Monitor           Metrics, logs and       Monitoring
                          alerts                  
  -----------------------------------------------------------------------

## 3. VM families and sizing

  Family     Common use                   Example
  ---------- ---------------------------- ------------------------
  B-series   Burstable, low average CPU   Small lab
  D-series   General purpose              Web/application server
  E-series   Memory optimised             Memory-heavy workloads
  F-series   Compute optimised            CPU-heavy workloads
  L-series   Storage optimised            High disk throughput
  N-series   GPU workloads                AI / graphics

### Sizing rules

Do not choose a VM based only on vCPU. Collect:

-   CPU average and peak utilisation.
-   RAM average and peak utilisation.
-   Disk capacity, IOPS, throughput and latency.
-   Network throughput.
-   Application type and concurrent users.
-   Growth expectation and availability requirement.

**Example:** `Standard_E4as_v5` is an illustrative candidate with 4 vCPU
and 32 GiB RAM. Verify SKU availability, capabilities and price in the
target region before use.

## 4. Managed disk types

  -----------------------------------------------------------------------
  Disk type               General use             Notes
  ----------------------- ----------------------- -----------------------
  Standard HDD            Low-cost,               Not suitable for
                          low-performance         performance-sensitive
                          workloads               production workloads

  Standard SSD            General workloads       Balance of cost and
                          needing SSD             performance

  Premium SSD             Production workloads    Confirm
                          needing higher          size/IOPS/throughput
                          performance             limits

  Premium SSD v2          Flexible performance    Check regional and VM
                          configuration where     compatibility
                          supported               

  Ultra Disk              Very high-performance   Special compatibility
                          workloads               and configuration
                                                  requirements
  -----------------------------------------------------------------------

**मराठी:** Disk निवडताना फक्त capacity पाहू नका. IOPS, throughput,
latency, application requirement आणि monthly cost तपासा.

## 5. Stop, deallocate and delete

  -----------------------------------------------------------------------
  Action                  Meaning                 Billing consideration
  ----------------------- ----------------------- -----------------------
  Stop inside OS          Shuts down guest OS; VM Compute may continue to
                          may remain allocated    be billed

  Stop (deallocate)       Releases compute        Compute billing
                          allocation              generally stops; disks
                                                  and other resources can
                                                  still cost

  Delete VM               Deletes VM resource     Disks/NIC/Public IP may
                                                  remain depending on
                                                  delete options and
                                                  settings
  -----------------------------------------------------------------------

**Interview tip:** Always say that deallocation usually stops compute
charges, not every Azure charge.

## 6. Reserved Instances (RI) -- theory

### What is an Azure Reserved VM Instance?

**English:** An Azure Reserved Virtual Machine Instance is a commitment
to a specified VM usage for a one-year or three-year term in exchange
for a discounted price compared with pay-as-you-go rates, subject to the
reservation's scope and eligibility rules.

**मराठी:** Azure Reserved VM Instance म्हणजे ठराविक VM usage साठी 1 वर्ष
किंवा 3 वर्षांची commitment घेणे. पात्र configuration आणि usage असल्यास
Pay-as-you-go पेक्षा कमी दर मिळू शकतो.

### RI versus Pay-as-you-go

  -----------------------------------------------------------------------
  Point                   Pay-as-you-go           Reserved VM Instance
  ----------------------- ----------------------- -----------------------
  Commitment              No 1/3-year reservation 1-year or 3-year
                          commitment              commitment

  Pricing                 Standard usage-based    Discounted eligible
                          rate                    usage rate

  Flexibility             More flexible           Commitment and scope
                                                  conditions apply

  Best suited for         Temporary or uncertain  Stable, predictable
                          workloads               workloads

  Billing                 Based on actual billed  Reservation commitment
                          usage                   is billed according to
                                                  selected payment option
  -----------------------------------------------------------------------

### Critical RI facts

-   Reservation discounts apply to eligible compute usage; they do not
    automatically cover disks, bandwidth, backup, monitoring or every
    VM-related service.
-   A reservation is not the same as a VM being powered on continuously.
-   Reservation scope may be shared or restricted depending on selection
    and subscription/tenant configuration.
-   VM size flexibility may apply within eligible VM groups and regions;
    verify the current rules before purchase.
-   Reservations can have exchange/cancellation conditions and limits.
    Review current terms before committing.
-   A reservation does not replace right-sizing or cost monitoring.

**मराठी:** RI घेतल्याने सर्व Azure खर्च कमी होतात असे नाही. साधारणपणे पात्र
compute usage वर discount लागू होतो. Disk, backup, bandwidth आणि
monitoring खर्च वेगळे असू शकतात. Commitment करण्यापूर्वी usage आणि reservation
terms तपासा.

### When should a client consider RI?

Consider it only after: 1. Workload has been stable and measured over
time. 2. VM family, region and expected usage are predictable. 3. Client
approves the commitment and payment option. 4. The calculator comparison
shows a meaningful saving. 5. Finance and subscription owners approve
purchase.

For temporary, test or uncertain workloads, Pay-as-you-go may be more
appropriate.

------------------------------------------------------------------------

# Part B -- Practical 1: Sample Demo Deployment

## Lab objective

Create a small Windows VM for learning. Understand the Portal wizard,
networking, access, basic validation and cost.

**मराठी उद्दिष्ट:** Learning साठी छोटा Windows VM तयार करणे आणि Portal मधील
प्रत्येक configuration समजून घेणे.

## 1. Sample lab design

  -----------------------------------------------------------------------
  Field                               Sample value
  ----------------------------------- -----------------------------------
  Subscription                        Your authorised lab subscription

  Resource Group                      `rg-az104-vm-lab`

  Region                              Choose a region available to your
                                      subscription

  VM name                             `vm-az104-demo-01`

  OS                                  Windows Server image supported in
                                      the region

  Size                                Small B-series or D-series size
                                      suitable for the lab

  VNet                                `vnet-az104-lab`

  Address space                       `10.10.0.0/16`

  Subnet                              `snet-vm`

  Subnet prefix                       `10.10.1.0/24`

  Public IP                           Prefer no public IP if using
                                      Bastion/VPN; otherwise restrict
                                      access

  NSG                                 `nsg-az104-demo`

  OS disk                             Standard SSD for a basic lab, if
                                      suitable

  Backup                              Optional for a short-lived lab;
                                      enable if recovery is part of the
                                      exercise

  Tags                                `Environment=Lab`,
                                      `Owner=YourName`, `Purpose=AZ104`
  -----------------------------------------------------------------------

*Sample names and IP ranges are for practice only. Confirm they do not
overlap with an existing network.*

## 2. Before you click Create

-   Confirm subscription and permissions.
-   Check region quota and VM SKU availability.
-   Decide how you will connect.
-   Estimate the lab cost.
-   Set a budget alert if appropriate.
-   Do not leave the lab running unnecessarily.

## 3. Azure Portal deployment steps

1.  Sign in to [Azure Portal](https://portal.azure.com/).
2.  Search **Virtual machines**.
3.  Select **Create → Azure virtual machine**.
4.  In **Basics**, select subscription and `rg-az104-vm-lab`.
5.  Enter `vm-az104-demo-01`.
6.  Choose the region.
7.  Choose a supported Windows Server image.
8.  Select a suitable small VM size.
9.  Configure administrator authentication using a strong, unique
    credential or approved identity method.
10. In **Disks**, select a suitable OS disk type.
11. In **Networking**, select/create the VNet and subnet.
12. Prefer private access through Bastion or VPN. If using public RDP
    for a temporary lab, restrict source to your current trusted IP and
    remove exposure when finished.
13. Review management, monitoring and boot diagnostics options.
14. Add tags.
15. Review the estimate and validation.
16. Select **Create** only when ready.

## 4. Connect to the VM

**Option A -- Azure Bastion:** Open the VM in Azure Portal → Connect →
Bastion, if Bastion is deployed and configured.

**Option B -- RDP:** Use the VM's approved public IP or private IP
through VPN. Ensure NSG and Windows Firewall permit the connection from
the approved source.

**मराठी:** Bastion किंवा VPN ला प्राधान्य द्या. Internet वर RDP port
सर्वांसाठी उघडा ठेवू नका.

## 5. Verify the VM from inside Windows

Open PowerShell:

``` powershell
# Computer name
hostname

# OS information
Get-ComputerInfo |
Select-Object WindowsProductName, WindowsVersion, OsBuildNumber

# CPU
Get-CimInstance Win32_Processor |
Select-Object Name, NumberOfCores, NumberOfLogicalProcessors

# RAM in GB
Get-CimInstance Win32_ComputerSystem |
Select-Object @{Name="RAM_GB";Expression={[math]::Round($_.TotalPhysicalMemory/1GB,2)}}

# Disk capacity
Get-Volume |
Select-Object DriveLetter, Size, SizeRemaining

# IP information
Get-NetIPConfiguration

# Last reboot time
(Get-CimInstance Win32_OperatingSystem).LastBootUpTime
```

These are read-only checks.\
हे commands फक्त माहिती वाचतात; configuration बदलत नाहीत.

## 6. Demo cost calculation

Use the [Azure Pricing
Calculator](https://azure.microsoft.com/pricing/calculator/).

Enter: - Region. - Windows Server. - Exact VM size. - Expected runtime
hours. - OS disk type and size. - Public IP, if used. - Bandwidth
estimate. - Backup and monitoring, if enabled.

**Planning formula:**

`Compute estimate = hourly compute price × billed hours`

For a VM running 24×7, 730 hours/month is a common planning
approximation. Actual billing can vary.

### Demo cost exercise

  Cost component              Your calculator result
  ------------------------- ------------------------
  VM compute                       ₹\_\_\_\_\_\_\_\_
  OS disk                          ₹\_\_\_\_\_\_\_\_
  Public IP/network                ₹\_\_\_\_\_\_\_\_
  Backup                           ₹\_\_\_\_\_\_\_\_
  Monitoring                       ₹\_\_\_\_\_\_\_\_
  Estimated monthly total          ₹\_\_\_\_\_\_\_\_

**Important:** A short-lived lab usually does not justify a 1-year or
3-year RI commitment. Use Pay-as-you-go for the exercise unless you have
a separate, approved long-term usage case.

## 7. Demo cleanup

After completing the lab: 1. Save screenshots/notes needed for study. 2.
Confirm whether any resources must be retained. 3. Delete the lab
resource group only if you own it, it contains only lab resources, and
you are certain nothing needs to be retained. 4. Check for remaining
disks, snapshots, public IPs or other resources. 5. Confirm the
resources no longer incur unwanted charges.

**मराठी:** Lab पूर्ण झाल्यावर फक्त स्वतःचे आणि गरज नसलेले resources delete करा.
Resource Group मध्ये इतरांचे resources नाहीत याची खात्री करा.

------------------------------------------------------------------------

# Part C -- Practical 2: Requirement-Based Client Deployment

## Scenario

A client requests a Windows application VM for a production workload.
The VM must be privately accessible by the client team, backed up,
monitored and deployed within an approved budget.

**मराठी:** Client ला production application साठी Windows VM हवा आहे.
Client team ला private access, backup, monitoring आणि मंजूर budget मध्ये
deployment आवश्यक आहे.

## 1. Client requirement form

Complete this before designing the VM.

  Requirement           Client response
  --------------------- ---------------------------------------
  Client / project      `<CLIENT_NAME / PROJECT>`
  Environment           Production / UAT / Development
  Application purpose   `<APPLICATION_DETAILS>`
  OS and version        `<WINDOWS / LINUX + VERSION>`
  CPU / RAM             `<REQUIREMENT>`
  Current utilisation   `<CPU / MEMORY PEAK AND AVERAGE>`
  Disk capacity         `<OS AND DATA DISK>`
  IOPS / throughput     `<REQUIREMENT>`
  Region                `<APPROVED REGION>`
  Network               `<VNET / SUBNET / CIDR>`
  Private IP            `<REQUIRED / DHCP>`
  Public IP             `<YES / NO + REASON>`
  Access                Bastion / VPN / other approved method
  Required ports        `<PORT + SOURCE + PURPOSE>`
  Backup retention      `<DAYS / MONTHS>`
  RPO / RTO             `<CLIENT TARGET>`
  Monitoring            `<METRICS / ALERT CONTACTS>`
  Monthly budget        `₹<APPROVED BUDGET>`
  Owner / approver      `<NAME / TEAM>`
  Maintenance window    `<DATE / TIME / TIME ZONE>`

**मराठी:** Client requirement form पूर्ण नसेल तर production design final करू
नका. CPU/RAM साठी शक्य असल्यास current server monitoring report घ्या.

## 2. Example client architecture

The following is a sample proposal, not an approved production design.

  Item             Illustrative proposal
  ---------------- -------------------------------------------------
  Environment      Production
  Region           Central India, subject to client approval
  VM               `vm-client-app-prod-01`
  Candidate size   `Standard_E4as_v5`
  vCPU / RAM       4 vCPU / 32 GiB (verify SKU)
  OS               Client-approved Windows Server image
  Resource Group   `rg-client-prod-centralindia-01`
  VNet             Existing approved client VNet
  Subnet           Dedicated application subnet
  Private IP       From approved subnet
  Public IP        No, unless explicitly required
  Access           Azure Bastion or approved VPN
  NSG              Allow only approved source/destination ports
  OS disk          Select after capacity/performance review
  Data disk        Based on application data requirement
  Backup           Azure Backup with approved retention
  Monitoring       Azure Monitor / Log Analytics
  DR               Assess secondary-region requirement and RPO/RTO

### Conceptual architecture

``` mermaid
flowchart TD
 U[Client Administrators] --> A[VPN or Azure Bastion]
 A --> V[Approved Azure VNet]
 V --> S[Application Subnet]
 S --> N[NSG: Approved traffic only]
 N --> VM[Windows Application VM]
 VM --> OS[OS Managed Disk]
 VM --> DATA[Data Managed Disk]
 VM --> MON[Azure Monitor / Log Analytics]
 VM --> BAK[Azure Backup]
```

**मराठी:** Client administrator VPN/Bastion मधून private VNet मध्ये प्रवेश
करतो. NSG फक्त approved traffic allow करते. VM चे disks, backup आणि
monitoring स्वतंत्रपणे configure केले जातात.

## 3. Client deployment workflow

### Phase 1 -- Discovery

-   Collect application and infrastructure requirements.
-   Review existing server utilisation.
-   Confirm region, network and security requirements.
-   Identify dependencies such as DNS, domain, database, certificates
    and firewall.

### Phase 2 -- Design and cost

-   Select VM family and size.
-   Select OS and disk type.
-   Design VNet/subnet and NSG.
-   Define backup, monitoring, availability and DR.
-   Calculate monthly and annual costs.
-   Share architecture and estimate for approval.

### Phase 3 -- Approval

Obtain: - Client technical approval. - Application owner approval. -
Network/security approval. - Cost/billing approval. - Change request and
maintenance-window approval.

### Phase 4 -- Deployment

-   Create/verify resource group and network resources.
-   Deploy VM and disks.
-   Configure private access.
-   Apply approved NSG rules.
-   Configure OS, domain and required software.
-   Configure endpoint protection, patching and monitoring.
-   Apply backup policy.

### Phase 5 -- Validation and handover

-   Validate OS, CPU, RAM, disk and network.
-   Test application with application owner.
-   Confirm backup success and restore procedure.
-   Confirm alerts and escalation contacts.
-   Record configuration and cost assumptions.
-   Obtain client sign-off.

------------------------------------------------------------------------

# Part D -- RI / Reserved Instance: Theory and Practical Cost Comparison

## 1. Understand what RI covers

An Azure Reserved VM Instance is a 1-year or 3-year commitment for
eligible VM compute usage. It is not a reservation of a physical server
and it does not mean the VM must be running all the time.

**Usually separate cost items:** managed disks, snapshots, bandwidth,
backup, monitoring and other services. Confirm the current reservation
benefit rules for the exact VM and offer.

## 2. When RI makes sense

  -----------------------------------------------------------------------
  Workload                            Suggested approach
  ----------------------------------- -----------------------------------
  Short-term demo VM                  Pay-as-you-go

  Temporary migration/testing         Pay-as-you-go

  Stable 24×7 production VM           Evaluate 1-year / 3-year RI

  Workload likely to be resized or    Review commitment risk carefully
  removed                             

  Uncertain future usage              Pay-as-you-go until usage is
                                      understood
  -----------------------------------------------------------------------

**मराठी:** Stable आणि predictable production workload असल्यास RI evaluate
करा. Demo किंवा temporary VM साठी commitment घेऊ नका. Client approval
शिवाय RI खरेदी करू नका.

## 3. Practical RI cost comparison

Use the Azure Pricing Calculator or current Azure reservation pricing
information. Do not invent or reuse old prices as current quotes.

Record these inputs:

  Input                   Example / enter value
  ----------------------- ----------------------------
  Region                  Central India
  OS                      Windows Server
  VM SKU                  Exact approved SKU
  Usage                   Expected hours/month
  Pay-as-you-go compute   ₹`<P>` / month
  1-year RI compute       ₹`<R1>` / month equivalent
  3-year RI compute       ₹`<R3>` / month equivalent
  Disk cost               ₹`<D>` / month
  Backup                  ₹`<B>` / month
  Bandwidth/other         ₹`<O>` / month

### Savings formulas

`1-year estimated saving = (P - R1) × 12`

`3-year estimated saving = (P - R3) × 36`

`RI discount percentage = ((P - R) / P) × 100`

These are simplified comparisons of eligible compute only. Include
payment terms, scope, eligibility, taxes and non-compute costs in the
final business case.

## 4. Worked example with hypothetical numbers

**The following numbers are fictional for learning only. They are not
Azure prices.**

Assume: - Pay-as-you-go eligible compute: ₹10,000/month. - 1-year RI
equivalent compute: ₹7,500/month. - Disk + backup + monitoring +
network: ₹3,000/month.

  Item                         Pay-as-you-go   1-year RI equivalent
  -------------------------- --------------- ----------------------
  Eligible VM compute                ₹10,000                 ₹7,500
  Other services                      ₹3,000                 ₹3,000
  Total monthly equivalent           ₹13,000                ₹10,500
  Total annual equivalent          ₹1,56,000              ₹1,26,000

**Illustrative annual difference:** ₹30,000.

This example assumes the eligible compute is fully matched by the
reservation for the relevant period. Actual reservation billing and
utilisation can differ.

**मराठी:** या काल्पनिक उदाहरणात compute खर्च कमी होतो; पण disk, backup आणि
monitoring खर्च तसाच राहतो. Actual saving reservation eligibility आणि
usage वर अवलंबून असते.

## 5. How to evaluate RI in a real client case

1.  Review at least several weeks of actual VM usage; use a longer
    period for seasonal workloads.
2.  Confirm the VM family, region, OS and expected size.
3.  Check if the workload will remain for the commitment term.
4.  Compare Pay-as-you-go and RI in the current calculator/portal.
5.  Check reservation scope, payment option, exchange/cancellation terms
    and eligibility.
6.  Prepare a cost comparison including non-compute costs.
7.  Get client and finance approval.
8.  Purchase only through the authorised billing process.
9.  Monitor reservation utilisation and matching usage.

**Interview answer:** "I would not recommend an RI based only on a VM
size. I first check stable usage, region, VM family, commitment period,
eligibility and the client's approval. Then I compare the eligible
compute saving with the full workload cost."

------------------------------------------------------------------------

# Part E -- Interview and Practical Viva

## Questions

1.  What is Azure VM and which cloud service model does it use?
2.  Explain Resource Group, VNet, subnet, NIC and NSG.
3.  What is the difference between Stop and Stop (deallocate)?
4.  How do you select a VM size?
5.  Compare D-series and E-series.
6.  What are OS disk and data disk?
7.  What is Azure Bastion and why is it safer than exposing RDP?
8.  How do you back up an Azure VM?
9.  How do you monitor CPU, memory and disk?
10. What cost remains after VM deallocation?
11. What is an Azure Reserved VM Instance?
12. Which workload is a good candidate for RI?
13. Does RI cover disks and backup automatically?
14. What information do you collect before client deployment?
15. What checks do you perform before client handover?

## Suggested answer structure

For practical interview questions, answer in this order:

1.  **Definition** -- What is it?
2.  **Purpose** -- Why do we use it?
3.  **Example** -- Give a real scenario.
4.  **Practical** -- Explain the steps or checks.
5.  **Safety** -- Mention approval/security/cost considerations.

------------------------------------------------------------------------

# Part F -- Final Checklists

## Sample demo checklist

-   [ ] Subscription and region confirmed.
-   [ ] Lab resource group selected.
-   [ ] VM size and image selected.
-   [ ] Network and access configured safely.
-   [ ] Cost checked.
-   [ ] VM deployed.
-   [ ] OS, CPU, RAM, disk and IP verified.
-   [ ] Lab cleaned up safely.

## Client production checklist

-   [ ] Client requirements documented.
-   [ ] Workload sizing evidence reviewed.
-   [ ] Architecture and region approved.
-   [ ] Cost estimate approved.
-   [ ] Network and security approvals received.
-   [ ] Change request and maintenance window approved.
-   [ ] VM deployed from approved design.
-   [ ] Backup and monitoring configured.
-   [ ] Application validated by client.
-   [ ] Handover and sign-off completed.

## RI decision checklist

-   [ ] Stable usage history available.
-   [ ] VM family and region confirmed.
-   [ ] Commitment term approved.
-   [ ] Reservation eligibility checked.
-   [ ] Full cost compared, including non-compute services.
-   [ ] Finance/client approval received.
-   [ ] Utilisation monitoring planned.

------------------------------------------------------------------------

# Official Microsoft learning references

-   [AZ-104 Study
    Guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/az-104)
-   [Azure Virtual
    Machines](https://learn.microsoft.com/azure/virtual-machines/)
-   [Azure VM
    Sizes](https://learn.microsoft.com/azure/virtual-machines/sizes/overview)
-   [Azure Pricing
    Calculator](https://azure.microsoft.com/pricing/calculator/)
-   [Azure
    Reservations](https://learn.microsoft.com/azure/cost-management-billing/reservations/)
-   [Azure Backup](https://learn.microsoft.com/azure/backup/)
-   [Azure Monitor](https://learn.microsoft.com/azure/azure-monitor/)
-   [Azure Bastion](https://learn.microsoft.com/azure/bastion/)

------------------------------------------------------------------------

## Teacher's closing note

Do not memorise the Portal clicks only. Understand why each setting is
selected. In AZ-104, you need to know the Azure service and its purpose.
In interviews, explain your decision. In a Cloud/DevOps role,
demonstrate safe deployment, automation, monitoring, troubleshooting and
cost control.

**मराठी:** फक्त Portal मधील clicks पाठ करू नका. प्रत्येक setting का निवडली हे
समजून घ्या. AZ-104 साठी service आणि purpose समजवा; interview मध्ये decision
explain करा; Cloud/DevOps कामात safe deployment, automation, monitoring,
troubleshooting आणि cost control दाखवा.
