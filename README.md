# soc-detection-lab

## Day 1: Wazuh installed
Wazuh is installed and the dashboard is running. No agents are connected yet, so the next step is adding a Windows machine.

![Wazuh dashboard](/01-wazuh-dashboard.png)

## Day 2: Agent connected
Installed the Wazuh agent on my Windows 11 machine and enrolled it with the manager. The dashboard shows the agent as Active.

![Agent connected](/02-agent-connected.png)

Problem solved: the agent install failed silently at first because PowerShell wasn't running as Administrator.
