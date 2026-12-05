# soc-detection-lab

## Day 1: Wazuh installed
Wazuh is installed and the dashboard is running. No agents are connected yet, so the next step is adding a Windows machine.

![Wazuh dashboard](/images/01-wazuh-dashboard.png)

## Day 2: Agent connected
Installed the Wazuh agent on my Windows 11 machine and enrolled it with the manager. The dashboard shows the agent as Active.

![Agent connected](/images/02-agent-connected.png)

Problem solved: the agent install failed silently at first because PowerShell wasn't running as Administrator.

## Day 3: Sysmon logs and first alerts
Sysmon was already running on my Windows 11 machine, so I configured the Wazuh agent to collect the Sysmon event channel. I then generated test activity and investigated what Wazuh detected.

![Collection of sysmon](/images/03-wazuh-threathunting-dashboard.png)

**Activity I ran:**
- Failed logins using `runas` with a wrong password
- Discovery commands: `whoami /all`, `net user`, `ipconfig /all`
- Created, edited and deleted a test folder (`C:\LabTest`)

**What Wazuh showed:**
- 238 total alerts in the first session
- 3 authentication failures, matching my failed login tests
- 3 alerts at level 12 or above: [rule description and what caused each]
- MITRE ATT&CK techniques tagged: Account Discovery, Command and Scripting Interpreter, File Deletion, Scheduled Task

**What I learned:**
- How to read rule level, rule ID and MITRE tags in an alert
- How to tell alerts from my own test activity apart from unexpected ones


### Detection 1: Repeated failed logins
I ran `runas` with a wrong password 3 times. Wazuh logged 3 matching alerts within about 10 seconds.

- **Rule:** 60122, "Logon Failure - Unknown user or bad password"
- **Level:** 5 (low severity on its own)
- **Pattern:** 3 failures in 10 seconds from the same agent, which is the kind of burst an analyst would check for brute force

![Failed logins in Wazuh](/images/04-failed-login.png)
