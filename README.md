# Microsoft Entra ID Identity Lifecycle and Access Management Lab

**Project Status: Work in Progress**

<br>

## Objective

Welcome to the Microsoft Entra ID Identity Lifecycle and Access Management Lab! This hands-on project demonstrates tenant configuration, user and security group management, enterprise application assignments, Conditional Access, Privileged Identity Management (PIM), and automated employee lifecycle workflows in a simulated business environment.

<br>

## Skills Practiced

- Prepare and configure a Microsoft Entra ID tenant.
- Create and manage users and departmental security groups.
- Configure group-based enterprise application access.
- Implement joiner, mover, and leaver workflows.
- Create and test Conditional Access policies.
- Configure emergency access and eligible Global Administrator access through PIM.

<br>

## Tools and Technologies

- Microsoft Entra ID P1 Trial
- Microsoft 365 Admin Center
- Microsoft Entra Admin Center
- Microsoft Entra Identity Governance
- Microsoft Entra Conditional Access
- Microsoft Entra Privileged Identity Management (PIM)

> **Note:** Some Identity Governance and PIM features require additional licensing.



---

<br>

## Phase 1: Tenant Configuration (Lab Setup)

### Objective

Create a Microsoft Entra ID tenant to serve as the foundation for the lab.


### Step 1: Start the Microsoft Entra ID Trial

Navigate to the [Microsoft Entra ID pricing page](https://www.microsoft.com/en-us/security/microsoft-entra-pricing#tabs-pill-bar-oc26b4_tab2) and select **Try for free** under Microsoft Entra ID P1.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/71f89f44-07f0-4693-abe7-6358b5559728" alt="Lab setup" width="850" />
</p>

<br>



<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/2297e42b-2ec8-4404-9ca2-d60f6373db93" alt="Trial selection" width="850" />
</p>

<br>


Keep the default settings for the one-month trial and select **Next**.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/83f8ce3c-8315-4dc0-93d6-1d347be528b3" alt="Trial settings" width="850" />
</p>

<br>


### Step 2: Configure the Trial Account

Enter the email address you will use to register the trial.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/98786e03-843a-417f-a765-c04988e40790" alt="Email registration" width="850" />
</p>

<br>


Verify your email address and select **Set up account**.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/4fb85c96-e2a6-418d-bd7d-84da1803b70a" alt="Email verification" width="850" />
</p>

<br>


Enter the verification code.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/774d2cee-0963-4229-91f9-2c1708420615" alt="Verification code" width="850" />
</p>

<br>


### Step 3: Create the Organization

Enter information for a fictional company and select **Next**.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/fc32f49c-56d7-4026-9287-a8e8dce3beee" alt="Company information" width="850" />
</p>

<br>


Create a username and password for accessing Microsoft services.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/c97cd86d-9838-4333-8f21-096d5bdf4825" alt="Account creation" width="850" />
</p>

<br>


### Step 4: Enable Multifactor Authentication

Enable MFA to secure administrative access.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/c0aeadb0-1c3c-4be3-be05-4a3cd8843f3c" alt="MFA setup" width="850" />
</p>

<br>


Save the product setup information securely and select **Start using Microsoft Entra ID P1 Trial**.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/177f9990-946b-4672-bdf9-990a4c9acf49" alt="Trial confirmation" width="850" />
</p>

<br>


### Step 5: Access Microsoft Entra ID

In the Microsoft 365 Admin Center, search for **Identity** and select the application under Navigation. This opens the [Microsoft Entra Admin Center](https://entra.microsoft.com/).

**Validation Result:** Tenant created and administrative MFA configured.


---

<br>

## Phase 2: User and Group Management

### Objective

Create departmental users and security groups to demonstrate group-based identity and access management.


### Step 1: Create Users

Navigate to **Entra ID → Users → New user → Create new user**. For this lab, I created six departmental users and one IT administrator.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/8fa609e5-2c6b-4341-a278-3c1185fdbfd0" alt="Users page" width="850" />
</p>

<br>


Complete the required user information and select **Create**.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/a0acd692-47b8-4d8b-a471-ce637e2e4e98" alt="New user form" width="850" />
</p>

<br>


The first user was successfully created.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/88441a43-9e8e-4e5d-ae3e-d5c847216262" alt="User created" width="850" />
</p>

<br>


Verify that each user’s profile information is configured correctly.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/ac159f44-4ae7-4cda-91a4-90e7ceb2a0ea" alt="User details" width="850" />
</p>

<br>


**Validation Result:** Seven users were created in the tenant.

### Step 2: Create Security Groups

Navigate to **Entra ID → Groups → New group** and create **Marketing**, **Sales**, and **IT Admins**.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/07d012e4-2575-47f6-b3e4-ae426af17633" alt="Group management" width="850" />
</p>

<br>


Create the IT Admins security group.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/8092f5a5-9e20-4e79-8bd8-6f838ca76439" alt="IT Admins creation" width="850" />
</p>

<br>


The IT Admins group was created.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/db80caa3-24e2-448d-bf9e-4550818aea7e" alt="IT Admins confirmation" width="850" />
</p>

<br>


Verify that all three security groups exist.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/ad18b9b5-3327-408c-8359-97c8d6568d30" alt="Three security groups" width="850" />
</p>

<br>


### Step 3: Assign Users to Security Groups

- **Sales:** Avery Chen, Cameron Blake, Riley Patel
- **Marketing:** Casey Morgan, Jordan Reed, Taylor Brooks
- **IT Admins:** John Doe

**Validation Result:** Seven users are organized into three departmental security groups.


---

<br>

## Phase 3: Enterprise Application Access

### Objective

Demonstrate how departmental security groups can control enterprise application assignments.


### Step 1: Create Enterprise Applications

Navigate to **Entra ID → Enterprise applications → All applications → New application → Create your own application**. Create two applications: **Adobe** for Marketing and **Salesforce** for Sales.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/92739d2c-2a91-4f85-8949-b6444690731d" alt="Enterprise application assignment" width="850" />
</p>

<br>


### Step 2: Assign Marketing to Adobe

Open **Adobe → Users and groups → Add user/group**, select **Marketing**, and save the assignment.

### Step 3: Assign Sales to Salesforce

Open **Salesforce → Users and groups → Add user/group**, select **Sales**, choose **Standard User** if available, and save.

**Security Benefit:** Group-based access reduces the need for individual application assignments and supports automated access changes.

> **Note:** Specify whether these are simulated enterprise applications or connected live services.


---

<br>

## Phase 4: Joiner Workflow with Advanced Security

### Objective

Automate employee onboarding tasks using Microsoft Entra ID Lifecycle Workflows.


### Step 1: Create the Onboarding Workflow

Navigate to **ID Governance → Lifecycle workflows → Create workflow**.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/659f280a-35c4-439f-b764-3c14907bc09a" alt="Lifecycle workflows" width="850" />
</p>

<br>


Select **Onboard new hire employee**.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/90fce753-c415-4a33-a2d9-b09969f63f9f" alt="Onboarding template" width="850" />
</p>

<br>


### Step 2: Configure the Workflow Trigger

Enter the workflow name and description. Set the trigger to **Time-based attribute**, operator **Equal to**, timing **2 days before**, and event attribute `employeeHireDate`. This is intended to trigger onboarding tasks before the employee’s start date.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/9422e2bc-acb7-48e4-b388-602370674fea" alt="Onboarding trigger" width="850" />
</p>

<br>


### Step 3: Configure Onboarding Tasks

Select **Review tasks**.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/f7002caa-d49a-4906-871e-227947658e3c" alt="Review tasks" width="850" />
</p>

<br>


Customize the email subject and message body with the correct attributes so the employee’s name and manager information populate correctly.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/f2f44384-99d7-4189-b0b7-5ab89f89de19" alt="Onboarding email" width="850" />
</p>

<br>


Select the appropriate groups and enable all required tasks.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/3319bdb4-00dc-4042-a183-d1bd3cc4bb63" alt="Enabled onboarding tasks" width="850" />
</p>

<br>


### Step 4: Review and Create the Workflow

Review the onboarding settings and select **Create**.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/281147e9-b5d8-4c67-8568-b3f6ba12d9d3" alt="Workflow review" width="850" />
</p>

<br>


### Step 5: Test the Workflow

Create a new user to test the onboarding workflow.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/cfba94d8-c70b-4e3a-b88b-e4a98ef4feb4" alt="Onboarding test user" width="850" />
</p>

<br>


Navigate to **Lifecycle workflows → Pre-Hire Onboarding → Run on demand**. Select the test user and choose **Run workflow**.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/f0a2d99b-aca2-413b-9b0d-1942b3b7810f" alt="Run on demand" width="850" />
</p>

<br>


### Step 6: Verify the Onboarding Email

Confirm that the onboarding email was received.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/21b29e26-5ef5-4a5c-ae01-8c721d07d2a5" alt="Onboarding email received" width="850" />
</p>

<br>


**Validation Result: Successful.** The workflow ran on demand and the onboarding email was received. This verifies manual execution; scheduled execution based on `employeeHireDate` requires separate testing.


---

<br>

## Phase 5: Conditional Access

### Objective

Protect identities by blocking legacy authentication and requiring MFA for the IT Admins security group.


### Step 1: Create an Emergency Access Account

Create a dedicated break-glass account with the **Global Administrator** role. Keep it outside the IT Admins group and explicitly exclude it from relevant Conditional Access policies. Group nonmembership alone does not bypass policies targeting all users.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/278bd5c1-4187-4def-ba82-d2dadb29c083" alt="Emergency access account" width="850" />
</p>

<br>


### Step 2: Open Conditional Access

Navigate to **Entra ID → Conditional Access → Policies → New policy**.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/31b336df-788f-496d-9ba7-de2c82f6a9dd" alt="Conditional Access policies" width="850" />
</p>

<br>


### Step 3: Block Legacy Authentication

Configure the policy:

| Setting | Configuration |
|---|---|
| Name | CA - Block legacy authentication |
| Users | All users; exclude emergency access account |
| Target resources | All resources |
| Client apps | Exchange ActiveSync clients and Other clients |
| Grant | Block access |
| Policy state | Report-only |

Select **Create**.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/04c5b800-db8c-4707-acda-1c75d1f13d5c" alt="Block legacy authentication" width="850" />
</p>

<br>


### Step 4: Require MFA for IT Admins

Configure the policy:

| Setting | Configuration |
|---|---|
| Name | CA - Require MFA - IT Admins |
| Users | IT Admins group; exclude emergency access account where applicable |
| Target resources | All resources |
| Grant | Require multifactor authentication |
| Policy state | Report-only |

Select **Create**.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/c1a58a93-517e-4268-bc94-50760f2947c8" alt="MFA policy" width="850" />
</p>

<br>


### Step 5: Test Conditional Access Policies

Before enabling enforcement, review the sign-in logs and Conditional Access evaluation results.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/95d650e3-d719-4a03-a5ae-f3ecf574e955" alt="Conditional Access test" width="850" />
</p>

<br>



<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/5d2a10e0-43c9-45d5-a075-bb68e5c03a14" alt="Sign-in logs" width="850" />
</p>

<br>



<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/6c8e53d9-8791-4098-b31b-3297f1caf40b" alt="Conditional Access evaluation" width="850" />
</p>

<br>


### Step 6: Enable the Policies

After reviewing the results, enable both policies.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/01a64865-9a9c-468d-998c-c2e5a4366c53" alt="Enabled policy" width="850" />
</p>

<br>



<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/7f8e7211-5676-40f0-a683-3bf2b6857dd3" alt="Policies enabled" width="850" />
</p>

<br>


**Validation:** Verify that both policies are enabled, intended users are targeted, and the emergency access account can still sign in.


---

<br>

## Phase 6: Privileged Identity Management (PIM)

### Objective

Demonstrate just-in-time privileged access by making a temporary administrator eligible for Global Administrator.


### Step 1: Create a Temporary Administrator

Create a temporary user to provide IT administrator coverage.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/97b3dd02-7851-4ed5-ac2c-e08225312e08" alt="Temporary user" width="850" />
</p>

<br>


### Step 2: Configure Eligible Access

Assign **Global Administrator** as **Eligible**, not permanently active. Depending on PIM settings, activation may require MFA, justification, approval, and a limited activation duration.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/9ddd6cd4-f94e-4b0e-abe0-3b70620f31f3" alt="PIM eligibility" width="850" />
</p>

<br>


### Step 3: Assign the Role

Select **Add assignment**, choose **Global Administrator**, and select **Billy Jean**.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/aa467b92-1a8c-464b-abec-3b0ba80af4cd" alt="PIM role assignment" width="850" />
</p>

<br>


### Step 4: Configure Eligibility Dates

Uncheck **Permanently eligible**. Set the start to **December 14, 2026, 8:00 AM** and the end to **December 18, 2026, 6:00 PM**. This represents Billy’s temporary IT administrator coverage.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/c7a8a4a1-30a3-4a0d-bc78-fd6c34260729" alt="PIM eligibility window" width="850" />
</p>

<br>


**Security Benefit:** Time-limited eligibility reduces standing privileged access. The eligibility window is separate from the maximum duration of an individual activation.


---

<br>

## Phase 7: Mover Workflow

### Objective

Automate access changes when an employee transfers from Marketing to Sales.


### Scenario

**Casey Morgan** is transferring from Marketing to Sales. Casey should be removed from the Marketing group, lose Marketing-specific access, join the Sales group, and receive Sales-related access.

### Step 1: Create the Mover Workflow

Navigate to **ID Governance → Lifecycle workflows → Create workflow** and choose **Real-time employee job change**.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/1c8bd127-128b-4216-88c3-a67d9c25e47d" alt="Mover workflow" width="850" />
</p>

<br>


### Step 2: Configure the Workflow

- **Name:** Mover - Marketing to Sales
- **Description:** Automates employee department transfers by updating security group memberships and ensuring appropriate access permissions.

### Step 3: Configure Tasks

1. Send email to notify the manager of the user move.
2. Remove the user from **Marketing**.
3. Add the user to **Sales**.
4. Select **Casey Morgan** and create the workflow.

### Step 4: Validate the Move

Run the workflow and verify Casey’s group membership.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/4a7c0644-ad89-465e-b9a3-c557b6c58c3b" alt="Mover validation" width="850" />
</p>

<br>


**Expected Result:** Casey is no longer in Marketing and is now in Sales. Verify application access separately to confirm the intended permission changes.


---

<br>

## Phase 8: Leaver Workflow

### Objective

Automate employee offboarding by disabling accounts and removing access to organizational resources.


### Scenario

Immediately offboard an employee from the Sales department.

### Step 1: Create the Leaver Workflow

Navigate to **ID Governance → Lifecycle workflows → Create workflow → Offboard an employee**.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/96c6175f-0406-45d5-b95e-7d213a30698e" alt="Leaver workflow" width="850" />
</p>

<br>


### Step 2: Configure Basic Settings

- **Name:** Leaver - Employee Offboarding
- **Description:** Automates employee offboarding by disabling accounts and removing Teams and group access.
- **Trigger type:** Time-based attribute
- **Operator:** Equal to
- **Event timing:** On
- **Event attribute:** `employeeLeaveDateTime`

### Step 3: Configure Scope

- **Property:** `UserPrincipalName`
- **Operator:** Equal
- **Value:** `Tbrooks@DuckMan.onmicrosoft.com`

### Step 4: Configure Workflow Tasks

1. Disable user account.
2. Remove user from all Teams.
3. Remove user from all groups.

Select **Create**, then open **Leaver - Employee Offboarding**.

### Step 5: Test the Workflow

Select **Run on demand**, choose `Tbrooks@DuckMan.onmicrosoft.com`, and run the workflow.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/750088a1-6ec0-4d40-b35d-f1e339219074" alt="Offboarding validation" width="850" />
</p>

<br>


### Step 6: Verify Account Disablement

**Validation Result: Successful.** The target account was confirmed disabled in Microsoft Entra ID. Group and Teams removal tasks should be verified separately. Session revocation is not included in the documented tasks.

**Security Outcome:** Disabling the account prevents new authentication attempts and supports timely deprovisioning.


---

<br>

## Project Status

**Work in Progress**

This lab demonstrates hands-on experience with identity lifecycle management, group-based access control, Conditional Access, privileged access, and onboarding/offboarding automation.

## Future Improvements

- Expand security validation documentation.
- Document troubleshooting scenarios.
- Add Microsoft Entra ID access reviews.
- Analyze audit and sign-in logs.
- Explore Microsoft Graph or PowerShell automation.

## Key Takeaways

Combining security groups, Conditional Access, Lifecycle Workflows, and PIM supports stronger access controls and reduces unnecessary privileged access. Validating configurations before production deployment is an essential part of secure identity administration.
