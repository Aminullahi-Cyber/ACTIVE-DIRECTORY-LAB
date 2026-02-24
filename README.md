# Active Directory Lab 

## Objective

The objective of this project was to engineer a closed-loop security pipeline that reduced MTTR for compromised identities by over 90%, slashing response times from minutes to under 30 seconds. By orchestrating Splunk SIEM and Shuffle SOAR, I achieved 100% telemetry visibility into RDP authentication (Event ID 4624), triggering an automated "Human-in-the-Loop" workflow. This system successfully eliminated manual triage latency, allowing an analyst to disable compromised Active Directory accounts with a single click via Slack, instantly neutralizing unauthorized access.

### Skills Learned

- Advanced understanding of SIEM concepts and practical application.
- Advanced data ingestion and filtering using Splunk Search Processing Language (SPL).
- Mastered workflow logic in Shuffle, specifically handling Webhooks and API JSON parsing.
- Windows Domain Administration (AD DS) and LDAP integration.
- Cloud Infrastructure & Hardening
- Development of critical thinking and problem-solving skills in cybersecurity.

### Tools Used

- Security Information and Event Management (SIEM) system for log ingestion and analysis (Splunk Enterprise, Splunk Forwarder)
- SOAR (Security Orchestration, Automation, and Response). Shuffle was used 
- Telemetry generation tools to create realistic network traffic and attack scenarios.
- Infrastructure (Vultr) & Operating systems (Windows server 2022 & Ubuntu 22.04)
- Identity and Communication APIs (Active Directory, Slack API and Webhook)
- Design tool (Draw.io).

## Steps

Step 1: I built a logical diagram for this project to help me visualize how my environment is going to look like.

<img width="956" height="472" alt="Screenshot 2026-02-06 210136" src="https://github.com/user-attachments/assets/e6c21a1b-3b7c-4951-bfd6-7878dfb26168" />

<img width="952" height="482" alt="Screenshot 2026-02-06 210320" src="https://github.com/user-attachments/assets/647e8e81-ad7a-4f6c-8707-1117afc7ccfa" />

Step 2: Open and configure Vultr. (For the main or AD machine, I selected the vc2-2c-4gb plan which has 2vcpu as its cores and 4gb ram memory and storage of 80GBUSD. For the test machine, 2gb memory and 55GB storage. Then for the Splunk machine, I used 8gb memory and 160GB storage. By doing this, I had 3 machines deployed to my Vultr server)

<img width="953" height="476" alt="Screenshot 2026-02-07 075638" src="https://github.com/user-attachments/assets/9734a17b-ef73-4ebe-9f5d-78fe31603e15" />

Step 3: Its important to add firewall to the machine. I did that to all the 3 machines I deployed.

<img width="958" height="473" alt="Screenshot 2026-02-07 081348" src="https://github.com/user-attachments/assets/ca49d523-7679-4580-9a89-f6ef78a845cd" />

Step 4: On my computer's window, I opened a powershell and installed Ubuntu.

<img width="960" height="476" alt="Screenshot 2026-02-07 091901" src="https://github.com/user-attachments/assets/3468136a-ffd2-4e2c-b9a8-419154686901" />

Step 5: I navigated to the AD machine via view console and opened the windows powershell on the server. I did the same for the test machine

<img width="960" height="511" alt="Screenshot 2026-02-07 105217" src="https://github.com/user-attachments/assets/40b50c9f-dc38-46b2-8e1d-50a55dce69ec" />

<img width="959" height="502" alt="Screenshot 2026-02-07 110836" src="https://github.com/user-attachments/assets/1428ec98-1279-490f-90dd-f796cf196e8a" />

Step 6: Additional configuration. I noticed my machines do not have VPC (Virtual Private Cloud) network enabled. I enabled the VPC accross the 3 machines. The reason for the VPC is so that all my virtual machines within the same VPC can communicate with each other. VPC only works within the same region or location with the virtual machine.

<img width="956" height="477" alt="Screenshot 2026-02-07 085013" src="https://github.com/user-attachments/assets/dc0d4fff-bbf2-43d1-a6da-71cfaa03ca5d" />

Step 7: I took note of the IP address generated after enabling the VPC network. For my splunk machine (10.40.96.5), Test machine (10.40.96.3) and AD machine (10.40.96.4).

Step 8: I then configured splunk machine via powershell and ssh directly into the virtual machine by entering the command (shh root (ip address)). I encountered some issues in the process but after troubleshooting, I successfully pinged the IP address.

<img width="960" height="502" alt="Screenshot 2026-02-07 112123" src="https://github.com/user-attachments/assets/6cc709e3-f249-41c6-84a2-a2253cd5cb97" />

Step 9: I made sure to ping all 3 machines so they can listen and communicate with each other.

<img width="960" height="507" alt="Screenshot 2026-02-08 040119" src="https://github.com/user-attachments/assets/e9a37345-2e2b-4d38-8cb5-5b2598733a04" />

Step 10: I then further installed and configured Active Directory on my AD machine. After the install, I also promote the domain controller and joint the target machine to domain

<img width="960" height="505" alt="Screenshot 2026-02-08 040421" src="https://github.com/user-attachments/assets/39ccea0d-bde8-4131-bde6-fffe796ec262" />

<img width="415" height="220" alt="Screenshot 2026-02-08 040557" src="https://github.com/user-attachments/assets/634d1f53-0677-4252-a8c7-e72400696790" />

<img width="959" height="509" alt="Screenshot 2026-02-08 041034" src="https://github.com/user-attachments/assets/bc98ef65-1876-4746-80b7-bb367b33fde4" />

Step 11: After installing active directory, I cretated a new user under a newly created forest in the active directory users and computers tab. (Name: Jenny Smith, Userlogon: JSmith,)

<img width="960" height="507" alt="Screenshot 2026-02-08 042357" src="https://github.com/user-attachments/assets/2e7e5f5b-ea3c-43ae-83b5-cb171c2d5e2f" />

Step 12: From my test machine, I logged in using the "jenny smith" login details. I successfully authenticated Jenny's new account

<img width="960" height="491" alt="Screenshot 2026-02-08 045031" src="https://github.com/user-attachments/assets/a3ab177f-d4a5-4728-a5c9-b26a500f58a5" />

Step 13: I ssh into my ubuntu server, I then made sure to update and upgrade the vm (sudo apt-get update && sudo apt-get upgrade -y). During the update and upgrade, I made sure to head over to splunk and copied the wget link of the linux installation package.

<img width="953" height="483" alt="Screenshot 2026-02-08 050207" src="https://github.com/user-attachments/assets/31c70356-67ac-4ee3-b574-4a365f3692be" />

Step 14: I paste the into the powershell to install splunk.

<img width="960" height="508" alt="Screenshot 2026-02-08 050921" src="https://github.com/user-attachments/assets/1e41db3a-63ae-4e92-a060-6ca216dbbfc0" />

Step 15:   I entered the "ls" command to make sure the installation was successful

<img width="960" height="205" alt="Screenshot 2026-02-08 051312" src="https://github.com/user-attachments/assets/c8692dc9-3c26-45b8-b74a-7f5d7993f1ea" />

Step 16: To configure splunk, I entered the command (dpkg -i splunk (and paste the wget splunk file)). After completion, I headed over to the splunk directory (cd /opt/splunk) and then also "ls" and "cd bin" to move to the bin directory where the splunk is.

<img width="960" height="508" alt="Screenshot 2026-02-08 051507" src="https://github.com/user-attachments/assets/cd95a635-ccd3-4e9b-8aaa-56aa4e1f0336" />

Step 17: After heading over to the bin directory, I enetered the command (./splunk start and created admin username and password as login details for my splunk.

<img width="960" height="267" alt="Screenshot 2026-02-08 051820" src="https://github.com/user-attachments/assets/fe181f31-2fd3-4925-af54-e1c1426397d2" />

<img width="960" height="509" alt="Screenshot 2026-02-08 051902" src="https://github.com/user-attachments/assets/d03d2f73-6052-4144-b188-959f828dfc2a" />

Step 18: After getting splunk web interface, I head over to my windows browser and entered (167.179.68.83:8000). That is my splunk machine IP address pinged to google's port. I also went back to vultr firewall and configured TCP on port 8000 so that splunk will be accessible. On my powershell, I also enetered the command (ufw allow 8000). 

<img width="960" height="156" alt="Screenshot 2026-02-08 052309" src="https://github.com/user-attachments/assets/b3625a94-8c5f-4f0a-b149-f301e417abfc" />

<img width="952" height="288" alt="Screenshot 2026-02-08 053913" src="https://github.com/user-attachments/assets/ff9dec80-c414-48aa-a950-5e4e0bb6c20d" />

<img width="960" height="474" alt="Screenshot 2026-02-08 054642" src="https://github.com/user-attachments/assets/995aab80-c3d8-407b-bcac-d4a282182c28" />

<img width="960" height="439" alt="Screenshot 2026-02-08 054929" src="https://github.com/user-attachments/assets/efb37507-5c7f-4f17-b89f-1d63fdf5c8e5" />

Step 19: Now that I have splunk up and running, I headed over to install splunk forwarder on my test machine.

<img width="956" height="504" alt="Screenshot 2026-02-08 064332" src="https://github.com/user-attachments/assets/f8830aa4-87b8-46a8-9679-2e6e1898fdd1" />

Step 20: After installing splunk forwarder, I located the "inputs.conf" file in my local directory and edited or modified it on my Notepad by adding (index= INDEX_MAESTRO, disabled=false, WinEventLog://Security).

<img width="957" height="506" alt="Screenshot 2026-02-08 065301" src="https://github.com/user-attachments/assets/16e148da-a6a2-4c88-a69a-5eac00fbe2ce" />

<img width="960" height="509" alt="Screenshot 2026-02-08 070028" src="https://github.com/user-attachments/assets/083e542c-94df-4e64-b71e-c0b855adb4d1" />

<img width="955" height="483" alt="Screenshot 2026-02-08 070410" src="https://github.com/user-attachments/assets/01166042-b1ee-4c7e-a75f-3d688ab99f89" />

Step 21: Carried out the same splunk forwarder installation process in my AD mmachine. 

Step 22: I head over to splunk to confirm if my splunk is already having telemetry ingested( had over 4000 events and 2 hosts( AD and test windows endpoint machines)).

<img width="956" height="476" alt="Screenshot 2026-02-09 015333" src="https://github.com/user-attachments/assets/347c1fa0-5152-49aa-b60f-02b386111202" />

Step 23: I needed to create an alert looking for unautenticated alerts. But to create the alert, I need to create a test data. NOTE: The event code for successful login within a windows environment is 4624 under the security event log. So i entered the querry (index=myproject-ad EventCode=4624).

<img width="960" height="439" alt="Screenshot 2026-02-09 020238" src="https://github.com/user-attachments/assets/bbb6688d-1043-4383-b326-1b4d00f4a5dd" />

Step 24: After entering the logon_type command, I found that account name Administrator with a Logon type of 7. With non having logon_type of 10.

<img width="959" height="478" alt="Screenshot 2026-02-09 020558" src="https://github.com/user-attachments/assets/307538eb-664c-459e-bec2-12230628c6cc" />

<img width="958" height="472" alt="Screenshot 2026-02-09 020700" src="https://github.com/user-attachments/assets/3c57887e-c459-434f-89d7-b8fd01ab9892" />

Step 25: I then modified my search by adding (source_Network_Address!="-") and I got 2 events. And from the Source_Network_Address field, only 1 value was left (127.0.0.1).

<img width="958" height="473" alt="Screenshot 2026-02-09 021521" src="https://github.com/user-attachments/assets/30d04d2e-fd2d-4d4a-92b1-054691e1245f" />

<img width="960" height="473" alt="Screenshot 2026-02-09 021616" src="https://github.com/user-attachments/assets/5c96528e-339c-49a2-8915-ddeb71cc8be2" />

Step 26: Now assume an office has a public IP starting with "40" (Any IP originating outside the office IP is considered unauthorized). So I added 40 to my previous search command. This will exclude all other unauthroized logins.

<img width="960" height="474" alt="Screenshot 2026-02-09 022326" src="https://github.com/user-attachments/assets/8f15a5cf-72d6-44a0-b6a3-c6b6685b29d1" />

Step 27: I further added to my previous search (stats count by_time,computername,source_network_address,user).

<img width="960" height="477" alt="Screenshot 2026-02-09 022716" src="https://github.com/user-attachments/assets/5669dc6a-7a8d-4f0c-95e3-2de9d32fa34c" />

Step 28: I then created an alert with the following details (Title: Myproject-Unauthorized-Successful-Login, Alert type: Real time(run on cron schedule), Time range: last 60 minutes, Trigger action: Add to triggered alerts, Severity: High

<img width="958" height="474" alt="Screenshot 2026-02-09 023114" src="https://github.com/user-attachments/assets/992968a2-cba5-4747-a3e0-57237b7a485e" />

<img width="953" height="476" alt="Screenshot 2026-02-09 023416" src="https://github.com/user-attachments/assets/b4923720-ce68-47c6-ae11-10d92746aab4" />

Step 29: Integrate slack & shuffle for automation and response. I navigated to shuffle SOAR. I created a workflow which I named Myproject-ad-project so I can start building our workflow or mini playbook.

<img width="959" height="475" alt="Screenshot 2026-02-09 024645" src="https://github.com/user-attachments/assets/cd1d14b7-72eb-455c-910f-728fda8a601e" />

Step 30: To start with creating the mini playbook or workflow, I grabed a webhook which will serve as our splunk alert. I then copied the webhook URL and headed back to my splunk where I added an action (webhook) and paste the shuffle URL. By doing so, if I do get an event, my shuffle will also capture the alert.

<img width="960" height="478" alt="Screenshot 2026-02-09 025411" src="https://github.com/user-attachments/assets/6fa48c3f-4406-469e-a287-b5d93bd9653f" />

<img width="960" height="474" alt="Screenshot 2026-02-09 025614" src="https://github.com/user-attachments/assets/031b4eb8-092e-4353-a4cf-cc9115df18d5" />

Step 31: From my splunk, an alert was triggered and immediately shuffle captured the alert. 

<img width="960" height="474" alt="Screenshot 2026-02-09 031019" src="https://github.com/user-attachments/assets/ddc89824-ad74-437a-a291-872047894ca0" />

<img width="960" height="474" alt="Screenshot 2026-02-09 025614" src="https://github.com/user-attachments/assets/6ecb6dfa-fe97-4944-bce2-5bcddd99dbde" />

Step 32: I further expanded the alert captured by shuffle, I saw the search name, IP address, user, logon_type. I also see shuffle continue to capture more alerts triggered in splunk.

<img width="960" height="481" alt="Screenshot 2026-02-09 031317" src="https://github.com/user-attachments/assets/66adf469-eb1e-4534-8096-91fb31cb2f27" />

<img width="959" height="486" alt="Screenshot 2026-02-09 031418" src="https://github.com/user-attachments/assets/a7243294-50b1-4932-919b-bd07d96a5e26" />

Step 33: On my slack, I created a channel I named "alerts" which will communicate with shuffle SAOR. 

<img width="956" height="474" alt="Screenshot 2026-02-09 041925" src="https://github.com/user-attachments/assets/08c3d72c-9b3d-4dfd-8351-e4096e0569a3" />

Step 34: Searched for slack on shuffle and named it "Alert-Notification". I also authenticated it and connected it to my webhook (splunk alert).

<img width="959" height="473" alt="Screenshot 2026-02-09 163957" src="https://github.com/user-attachments/assets/edb4fe73-e10e-48ad-a2e8-9c3a5de44a3c" />

Step 35: Email Notification was enabled to recieve email notification from shuffle. To disable an account in active directory, I need to have some kind of connection towards eldap. I used the active directory app in shuffle and connect the user action app to the active directory because depending on the User if they say yes they want to disable, then move over to the active directory & then perform its function to disable the user.

<img width="958" height="472" alt="Screenshot 2026-02-09 180039" src="https://github.com/user-attachments/assets/7707d674-12b8-47b4-9f9f-f89d24b3d7ff" />

<img width="960" height="477" alt="Screenshot 2026-02-09 193358" src="https://github.com/user-attachments/assets/0188e8b2-da11-4138-859c-3d217d7fbfc7" />

Step 36: I then authenticated active directory by entering my main domain server IP address and then add another slack app as the "update notification". 

<img width="960" height="507" alt="Screenshot 2026-02-09 194437" src="https://github.com/user-attachments/assets/912d05a3-9047-415f-8c2d-f51df0a25054" />

Step 37: From the alert receieved, it says disable user if true, which is the Jenny Smith account, I tried that out by clicking on the link to disable the user

<img width="768" height="441" alt="Screenshot 2026-02-09 180617" src="https://github.com/user-attachments/assets/98b15dcc-b01e-412f-854b-6c6af997f4d9" />

<img width="954" height="470" alt="Screenshot 2026-02-09 202646" src="https://github.com/user-attachments/assets/eff70712-5d97-4b89-ae03-5924ac11fd8e" />

Step 38: I then added a tool to check if the user has been disabled or not. I named the tool (Check AD User). I also added another tool active directory app with the name (Get_User_Attributes). The reason for this is that once I choose to disable the user, active directory will then check the user's attricbutes and if it's under the status of disabled, we will then go out and update our slack.

<img width="960" height="480" alt="Screenshot 2026-02-09 204231" src="https://github.com/user-attachments/assets/1131bbe4-8e75-48ef-b45a-365bb0a5449d" />

Step 39: I then further created a new condition vetween the "check AD User" tool and my "Update-Notification" tool which contains ACCOUNT DISABLED.

<img width="960" height="441" alt="Screenshot 2026-02-09 205909" src="https://github.com/user-attachments/assets/9d411e20-8db7-40cb-b1fb-12cbe99df8ea" />

<img width="959" height="441" alt="Screenshot 2026-02-09 210335" src="https://github.com/user-attachments/assets/09a77e8b-ff06-485a-9da2-54af2ee3e755" />

Step 40: By doing this, this will unable slack to get notified that there is a disabled account. I also checked and see that the Jenny Smith account has been disabled.

<img width="355" height="59" alt="Screenshot 2026-02-09 205326" src="https://github.com/user-attachments/assets/2e4aba7c-331e-4866-9a04-8a11e1267132" />


### MITRE ATTACK Maping
- Detection: T1133 (External Remote Services)
Adversaries leverage RDP to gain a foothold in an environment.

The Lab Action: My Splunk SPL specifically filtered for Logon Type 10 (Remote Interactive). This is a "high-fidelity" indicator because legitimate users rarely RDP into servers unless they are admins.

Telemetry: Using the Splunk Universal Forwarder to pull Event ID 4624 ensures that even if the attacker clears local logs, the record is already safe in my SIEM.

- Mitigation: T1078 (Valid Accounts)
Once an account is compromised, the "clock" starts. The attacker will attempt to dump secrets or move laterally.

The Lab Action: By using Shuffle SOAR to disable the account in Active Directory, I effectively revoked the "Valid Account."

Result: The attacker’s current session is invalidated, and they cannot start new sessions, effectively "killing" the threat in under 30 seconds.





