# Microsoft Entra ID Identity Lifecycle and Access Management Lab  (LAB NOT COMPLETE)

## Objective
Welcome to the Microsoft Entra ID Identity Lifecycle and Access Management Lab! This project provides hands-on examples of creating users and groups, managing access, and configuring security policies.


## Skills Practiced

- Preparing lab environment
- Set up a tenant and basic configuration
- Implement a joiner process with advanced security
- Create two Conditional Access policies
- Configure eligible Global Administrator access
- Document mover and leaver processes

## Tools and Data

- Microsoft Entra ID P1 - Trial
- Microsoft 365 admin center

## Lab Setup



<img width="1917" height="1073" alt="image" src="https://github.com/user-attachments/assets/71f89f44-07f0-4693-abe7-6358b5559728" />

<br><br><br><br>

*Go to https://www.microsoft.com/en-us/security/microsoft-entra-pricing#tabs-pill-bar-oc26b4_tab2, click on "Try for free" for Microsoft Entra ID P1.*

<img width="999" height="896" alt="image" src="https://github.com/user-attachments/assets/2297e42b-2ec8-4404-9ca2-d60f6373db93" />

*Leave default settings alone for Try free for one month, click next*

<img width="1012" height="672" alt="image" src="https://github.com/user-attachments/assets/83f8ce3c-8315-4dc0-93d6-1d347be528b3" />

*Enter email address that will be used for trail*

<img width="883" height="593" alt="image" src="https://github.com/user-attachments/assets/98786e03-843a-417f-a765-c04988e40790" />

*Verify email and click set up account*

<img width="1112" height="658" alt="image" src="https://github.com/user-attachments/assets/4fb85c96-e2a6-418d-bd7d-84da1803b70a" />

*Enter verification code* 

<img width="886" height="1079" alt="image" src="https://github.com/user-attachments/assets/774d2cee-0963-4229-91f9-2c1708420615" />

*Enter information about a fake company and click next*

<img width="875" height="930" alt="Account Creation1 " src="https://github.com/user-attachments/assets/fc32f49c-56d7-4026-9287-a8e8dce3beee" />

*Enter a username and password you will use to access Microsoft apps*  

<img width="686" height="798" alt="image" src="https://github.com/user-attachments/assets/c97cd86d-9838-4333-8f21-096d5bdf4825" />

*Enable MFA for secure access*

<img width="913" height="792" alt="image" src="https://github.com/user-attachments/assets/c0aeadb0-1c3c-4be3-be05-4a3cd8843f3c" />

*Save product creation informaiton via a screenshot and click "Start using Microsoft Enra ID P1 Trail*

<img width="1910" height="801" alt="image" src="https://github.com/user-attachments/assets/177f9990-946b-4672-bdf9-990a4c9acf49" />

*Once you reach the Microsoft 365 admin center search for identity and click on the app under navigation, it will redirect you to entra.microsoft.com* 

<img width="3734" height="1764" alt="image" src="https://github.com/user-attachments/assets/8fa609e5-2c6b-4341-a278-3c1185fdbfd0" />

*Now I am going to create 6 users for my tenant, once you are at entra.microsoft.com head to Users - New Users - Create New Users* 

<img width="2628" height="1725" alt="image" src="https://github.com/user-attachments/assets/a0acd692-47b8-4d8b-a471-ce637e2e4e98" />

*User created*

<img width="1242" height="717" alt="image" src="https://github.com/user-attachments/assets/88441a43-9e8e-4e5d-ae3e-d5c847216262" />

*Ensure user information is set accordingly* 

<img width="3755" height="1542" alt="image" src="https://github.com/user-attachments/assets/ac159f44-4ae7-4cda-91a4-90e7ceb2a0ea" />

*7 users created*

<img width="3262" height="1683" alt="image" src="https://github.com/user-attachments/assets/07d012e4-2575-47f6-b3e4-ae426af17633" />

*Now I am going to create 3 groups (Marketing, Sales & IT Admin)

<img width="2695" height="1431" alt="image" src="https://github.com/user-attachments/assets/8092f5a5-9e20-4e79-8bd8-6f838ca76439" />

*IT Admins group created*

<img width="1672" height="713" alt="image" src="https://github.com/user-attachments/assets/db80caa3-24e2-448d-bf9e-4550818aea7e" />

*3 security groups created*

<img width="1903" height="903" alt="image" src="https://github.com/user-attachments/assets/ad18b9b5-3327-408c-8359-97c8d6568d30" />

*Assign users to groups acrodingly*
*Sales (Avery Chen, Cameron Blake, Riley Patel)*
*Marketing (Casey Morgan, Jordan Reed, Taylor Brooks)*
*It Admins (John Doe)*

<img width="3246" height="1240" alt="image" src="https://github.com/user-attachments/assets/92739d2c-2a91-4f85-8949-b6444690731d" />

*Add two enterprise applications for Marketing & Sales*
*Navigate to Microsoft Entra admin center.
Go to Entra ID → Enterprise applications → All applications.
Select New application.
Select Create your own application.*
Adobe: Marketing 
Salesforce: Sales 
Select Adobe - Assign Users and groups - Ass user/group - select Marketing
Select Salesforce - Assign Users and groups - Ass user/group - select Sales/Standart User




*Implement a joiner process with advanced security*

<img width="1912" height="913" alt="image" src="https://github.com/user-attachments/assets/659f280a-35c4-439f-b764-3c14907bc09a" />


Click on ID Governance - Lifecycle Workflows - Create Workflow 

<img width="1916" height="863" alt="image" src="https://github.com/user-attachments/assets/90fce753-c415-4a33-a2d9-b09969f63f9f" />

Select Onboard new hire employee

<img width="1914" height="864" alt="image" src="https://github.com/user-attachments/assets/9422e2bc-acb7-48e4-b388-602370674fea" />

*Fill out name and description with the above info, ensure trigger details are set to time based attribute, equal to, 2, before, employeehireadate. Enabling this will allow new hire to receive email before start date*


<img width="662" height="42" alt="image" src="https://github.com/user-attachments/assets/f7002caa-d49a-4906-871e-227947658e3c" />

*Edit "Review Tasks"*

<img width="638" height="506" alt="image" src="https://github.com/user-attachments/assets/f2f44384-99d7-4189-b0b7-5ab89f89de19" />

*Customize Subject and Message Body with correct attributes, to ensure employee name and manager are correctly set.

<img width="1906" height="953" alt="image" src="https://github.com/user-attachments/assets/3319bdb4-00dc-4042-a183-d1bd3cc4bb63" />

*Ensure all groups are selected and all tasks are enabled*

<img width="1918" height="876" alt="image" src="https://github.com/user-attachments/assets/281147e9-b5d8-4c67-8568-b3f6ba12d9d3" />

*Review settings for Onboarding workflow look correctly and hit create*

<img width="1485" height="680" alt="image" src="https://github.com/user-attachments/assets/cfba94d8-c70b-4e3a-b88b-e4a98ef4feb4" />

*Created new user to test workflow*

<img width="1916" height="918" alt="image" src="https://github.com/user-attachments/assets/f0a2d99b-aca2-413b-9b0d-1942b3b7810f" />

*Under workflows - Pre-Hire Onboarding - run on demand - select user(s) - click on Run workflow*

<img width="1078" height  ="667" alt="image" src="https://github.com/user-attachments/assets/21b29e26-5ef5-4a5c-ae01-8c721d07d2a5" />
*Verified workflow is working, received Onboarding email*


-Create two Conditional Access policies 
*Create breakglass account*
**Block legacy authentication:** Prevent sign-ins that use older, less secure authentication protocols.
- **Require MFA for administrators:** Target the IT Admins group.
- Both polocies must be set to report only, run test login to ensure login is logged and breakglass account still has access

<img width="1908" height="906" alt="image" src="https://github.com/user-attachments/assets/278bd5c1-4187-4def-ba82-d2dadb29c083" />

*Create BreakGlass account*
*User role is set to Global Administrator and is excluded from IT admin group, im doing this to prevent policies affecting this account.  
-  
<img width="1914" height="893" alt="image" src="https://github.com/user-attachments/assets/31b336df-788f-496d-9ba7-de2c82f6a9dd" />

*Go to Entra ID - Conditional Access - Policies - New Policy 

<img width="1912" height="966" alt="image" src="https://github.com/user-attachments/assets/04c5b800-db8c-4707-acda-1c75d1f13d5c" />

*1. Block legacy authentication
Name: CA - Block legacy authentication
Users: Include All users. Exclude your emergency access/break-glass account so you have a recovery path.
Target resources: All resources
Conditions → Client apps: Set Configure to Yes; select only Exchange ActiveSync clients and Other clients.
Grant: Block access
Enable policy: Report-only, then select Create.*


*Now create  Require MFA for IT Admins*

<img width="1909" height="911" alt="image" src="https://github.com/user-attachments/assets/c1a58a93-517e-4268-bc94-50760f2947c8" />
*2. Require MFA for the IT Admins group
Name: CA - Require MFA - IT Admins
Users: Include Users and groups, then select IT Admins. Exclude your emergency access/break-glass account if it’s in that group.
Target resources: All resources
Grant: Grant access → Require multifactor authentication
Enable policy: Report-only, then select Create*

<img width="1901" height="893" alt="image" src="https://github.com/user-attachments/assets/95d650e3-d719-4a03-a5ae-f3ecf574e955" />

*Verify loggin is working correctly before enabling polocies* 

<img width="1909" height="920" alt="image" src="https://github.com/user-attachments/assets/5d2a10e0-43c9-45d5-a075-bb68e5c03a14" />
<img width="1916" height="941" alt="image" src="https://github.com/user-attachments/assets/6c8e53d9-8791-4098-b31b-3297f1caf40b" />


*Enable Policies*
<img width="1914" height="938" alt="image" src="https://github.com/user-attachments/assets/01a64865-9a9c-468d-998c-c2e5a4366c53" />
<img width="1916" height="916" alt="image" src="https://github.com/user-attachments/assets/7f8e7211-5676-40f0-a683-3bf2b6857dd3" />

*Verify I am still able to login with breakglass account*


- Configure eligible Global Administrator access to a temp user with a limited duration*

<img width="1913" height="914" alt="image" src="https://github.com/user-attachments/assets/97b3dd02-7851-4ed5-ac2c-e08225312e08" />

*Creating a temp user* 

<img width="1914" height="905" alt="image" src="https://github.com/user-attachments/assets/9ddd6cd4-f94e-4b0e-abe0-3b70620f31f3" />
*Global Administrator is assigned as eligible rather than permanently active. The administrator must request activation, provide a business reason, and receive access only for the configured activation period. Just-in-time, time-limited access reduces the window in which a compromised account or mistaken action could use powerful permissions. When activation expires or is deactivated, the active assignment is removed.*
- Document mover and leaver processes

<img width="1915" height="913" alt="image" src="https://github.com/user-attachments/assets/aa467b92-1a8c-464b-abec-3b0ba80af4cd" />
*Add assignment - select role: global administrator - select temp user "billy Jean"  

<img width="1909" height="903" alt="image" src="https://github.com/user-attachments/assets/c7a8a4a1-30a3-4a0d-bc78-fd6c34260729" />

*Uncheck permanently eligible, set dates for 12/14/2026 8AM - 12/18/26 6PM, this is the amount of time Billy will be covering as it admin replacement  


Document Mover and Leaver Processes
Scenario: Casey Morgan is transferring from Marketing to Sales.

Currently, Casey belongs to the Marketing security group. After the transfer, Casey should lose access to Marketing-specific applications and receive access to Sales applications.

I'm going to use Microsoft Entra ID Governance → Lifecycle Workflows → Real-time employee job change to automate the Mover process.

<img width="3834" height="1750" alt="image" src="https://github.com/user-attachments/assets/1c8bd127-128b-4216-88c3-a67d9c25e47d" />

Navigate to ID Governance → Lifecycle workflows.

Select Create workflow.

Choose Real-time employee job change (shown as Real-time employee change in Microsoft's documentation).

Configure the workflow name:

Mover - Marketing to Sales

Description:

Automates employee department transfers by updating security group memberships and ensuring appropriate access permissions.
Select the following workflow tasks 
Send email to notify manager of user move

Remove user from selected groups (Marketing) 

Add user to groups (Sales)

Select User (Casey Morgan)






<img width="3124" height="622" alt="image" src="https://github.com/user-attachments/assets/4a7c0644-ad89-465e-b9a3-c557b6c58c3b" />


Hit create and verify casey is in the sales group now


Leaver Process
Now we are going to offboard an employee immediately from the sales group

<img width="3814" height="1656" alt="image" src="https://github.com/user-attachments/assets/96c6175f-0406-45d5-b95e-7d213a30698e" />


Navigate to ID Governance → Lifecycle workflows.

Select Create workflow.

Choose Offboard an employee

For Basics 
Name: Leaver - Employee Offboarding
Description: Automates employee offboarding by disabling accounts, revoking sessions, and removing access to organizational resources.
Trigger Type: Time Based Attribute
Operator: Equal to
Event Timing: On
Event Attribute: employeeLeaveDateTime

Configure Scope
Property: UserPrincipleName
Operator: Equal
Value: Tbrooks@DuckMan.onmicrosoft.com

Review Tasks
Add tasks 
Disable User Account
Remove user from all Teams
Remove user from all groups

Hit create then select Leaver - Employee Offboarding


<img width="3032" height="1526" alt="image" src="https://github.com/user-attachments/assets/750088a1-6ec0-4d40-b35d-f1e339219074" />

Verify 

select Leaver - Employee Offboarding and run on demand
Select user Tbrooks@DuckMan.onmicrosoft.com
Run workflow 

Confirmed account is disabled 
