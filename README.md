# VMware Cloud Foundation Specialist (5V0-31.20) Free Sample Questions

Prepare for the **VMware Cloud Foundation Specialist** exam with these **free practice questions** covering key topics tested on the real exam.
*Need more? [Get the full question bank](https://mockingowl.com/exams/vmware/5v0-31-20/).*

## Sample Questions

### Question 1

An administrator has imaged the servers with ESXi and VIBs and must now perform some post-imaging tasks.
What is the most common task that needs to be completed after the bring-up process?

- A) Making a cluster image available in VMware Cloud Foundation
- B) Uploading ISO and VIB files to the VMware Imaging Appliance service
- C) Configuring the Management Network and the VM Network port groups with the same VLAN ID
- D) Sizing compute and storage resources for VMware Cloud Foundation with Tanzu

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Configuring the Management Network and the VM Network port groups with the same VLAN ID**
</details>

---

### Question 2

What is a prerequisite to support a migration of workload VMs from a consolidated architecture to a standard architecture?

- A) Extend the existing workload networking into the new VI Workload Domain
- B) Migrate using VMware Lifecycle Manager to the new VI Workload Domain
- C) Migrate the Resource Pools from Management Domain to the Workload Domain
- D) Commission a minimum of four hosts per domain

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Extend the existing workload networking into the new VI Workload Domain**
</details>

---

### Question 3

During the management domain bring-up process two AVN networks (NY-xRegion01-SEG01 and NY-RegionA01-SEG01) are created.
What is NY-RegionA01-SEG01 used for?

- A) Only for vRealize Log Insight guided deployment
- B) For vRealize Suite components which require portability across regions or failover capability
- C) Only for vRealize Automation Proxy Servers guided deployment
- D) For vRealize Suite components that do not require portability between regions

<details>
<summary>Click to reveal answer</summary>

**Answer: D) For vRealize Suite components that do not require portability between regions**
</details>

---

### Question 4

Which two statements are true regarding VMware NSX Manager backup configuration in VMware SDDC Manager? (Choose two.)

- A) The backup server configuration can be edited to change the backup location, but previous backups must be manually copied from the old location to the new location
- B) Only NSX Manager VMs are backed up
- C) separate external backup server must be registered for each NSX Manager instance
- D) The file transfer protocol used for NSX backups is insecure, so the administrator must create a secure network tunnel for backup traffic
- E) Only a user with the ADMIN role can configure the NSX backup server details in SDDC Manager

<details>
<summary>Click to reveal answer</summary>

**Answer: A) The backup server configuration can be edited to change the backup location, but previous backups must be manually copied from the old location to the new location and E) Only a user with the ADMIN role can configure the NSX backup server details in SDDC Manager**
</details>

---

### Question 5

Which MTU range should be entered when a network pool is created?

- A) 1496 and 4096
- B) 1500 and 9000
- C) 1 and 4096
- D) 1480 and 9000

<details>
<summary>Click to reveal answer</summary>

**Answer: B) 1500 and 9000**
</details>

---

### Question 6

An administrator is tasked with deploying the management domain for a new VMware Cloud Foundation deployment.
Which storage option is a supported?

- A) VMFS on FC
- B) NFS v3
- C) vSAN
- D) VMFS on iSCSI

<details>
<summary>Click to reveal answer</summary>

**Answer: C) vSAN**
</details>

---

### Question 7

Which solution should be considered when designing the management cluster?

- A) VMware Cloud Director
- B) vRealize Suite Lifecycle Manager Cluster
- C) vRealize Suite components
- D) vCenter High Availability

<details>
<summary>Click to reveal answer</summary>

**Answer: C) vRealize Suite components**
</details>

---

### Question 8

Which network type must be added to Network Pools within SDDC Manager to support the deployment of a Workload Domain with VMFS on Fibre Channel storage?

- A) vMotion only
- B) vSAN and NFS only
- C) vMotion, NFS, and vSAN
- D) vSAN and vMotion only

<details>
<summary>Click to reveal answer</summary>

**Answer: A) vMotion only**
</details>

---

### Question 9

An administrator has been tasked with deploying an NSX Edge Cluster within a VI Workload Domain to support container workloads on VMware Cloud Foundation with Tanzu.
Which use case option should be selected during the Add Edge Cluster Wizard to ensure that the correct settings are applied and cannot be edited?

- A) Default
- B) Workload Management
- C) Active-Active
- D) Custom

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Workload Management**
</details>

---

### Question 10

During initial assessment workshops, a customer expressed that capacity management was one of the major pain points when looking at their geographically spread data centers.
How can VMware Cloud Foundation help to achieve this requirement?

- A) VMware HCX Integration
- B) Joining all sites into a Federation
- C) 3rd party Capacity Management
- D) Creating a SDDC Manager Cluster

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Joining all sites into a Federation**
</details>

---

### Question 11

Is it possible to expand a consolidated architecture to a standard architecture?

- A) Yes, deploy a new Cloud Foundation environment and migrate workloads
- B) Yes, add an additional workload domain
- C) No, once deployed, the architecture cannot be changed
- D) Yes, deploy a new Cloud Foundation management cluster, and then change the mode of the existing to workload cluster

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Yes, add an additional workload domain**
</details>

---

### Question 12

An administrator needs to install certificates for the VMware Cloud Foundation components. They need to be fully automated and not require additional configuration.
Which two certificate authority types meet these requirements? (Choose two.)

- A) DV SSL CA
- B) UCC CA
- C) MDC CA
- D) Microsoft CA
- E) OpenSSL CA

<details>
<summary>Click to reveal answer</summary>

**Answer: D) Microsoft CA and E) OpenSSL CA**
</details>

---

### Question 13

What is the number of SDDC Manager controller instances that can fail in a highly available VMware Cloud Foundation federation?

- A) 2
- B) 1
- C) 0
- D) 3

<details>
<summary>Click to reveal answer</summary>

**Answer: B) 1**
</details>

---

### Question 14

Which role is required to commission new hosts in SDDC Manager following the principle of least privilege?

- A) POWER USER
- B) OPERATOR
- C) SUPER ADMIN
- D) ADMIN

<details>
<summary>Click to reveal answer</summary>

**Answer: D) ADMIN**
</details>

---

### Question 15

During a design discussion around VMware Cloud Foundation, the customer said they would like to use vSphere with Tanzu in a dedicated workload domain.
How can this be addressed when planning for VMware Cloud Foundation NSX Edge deployment?

- A) Use Workload Management, and specify the workload cluster
- B) Use the Custom option, and specify the workload cluster
- C) Deploy Bare Metal Edges for that specific workload cluster
- D) Use NSX-T API calls to specify the workload cluster

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Use Workload Management, and specify the workload cluster**
</details>

---

## Practice Simulation

Test yourself under real exam conditions with a timed practice test:

▶️ [**Launch 5V0-31.20 Practice Simulator**](https://mockingowl.com/exams/vmware/5v0-31-20/practice-test/)

## Full Question Bank

Ready to pass? Get the complete exam with hundreds of questions, detailed explanations, and performance tracking:

📦 [**Purchase Full 5V0-31.20 Exam**](https://mockingowl.com/exams/vmware/5v0-31-20/)

---

*5V0-31.20 practice test, VCF specialist, 5V0-31.20, Cloud Foundation specialist, VCF exam*
