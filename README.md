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

<img width="1078" height="667" alt="image" src="https://github.com/user-attachments/assets/21b29e26-5ef5-4a5c-ae01-8c721d07d2a5" />
*Verified workflow is working, received Onboarding email*





-Create two Conditional Access policies
- Configure eligible Global Administrator access
- Document mover and leaver processes

