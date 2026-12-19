# Wazuh SIEM – Security Monitoring and Threat Detection

## Project Overview

This project demonstrates the implementation of Wazuh, an open-source Security Information and Event Management (SIEM) platform, to monitor endpoint activity, detect security events, and investigate suspicious behavior.

The project uses an Ubuntu virtual machine as the Wazuh server and a Windows virtual machine as the monitored endpoint.

## Objectives

- Understand SIEM architecture and security monitoring.
- Monitor Windows endpoint activity.
- Detect unauthorized file changes.
- Identify failed login attempts.
- Monitor Windows user account changes.
- Investigate security events through the Wazuh dashboard.

## System Architecture

The project consists of four main Wazuh components:

1. **Wazuh Agent:** Collects security events from the Windows endpoint.
2. **Wazuh Manager:** Analyzes incoming events and applies detection rules.
3. **Wazuh Indexer:** Stores and indexes security data.
4. **Wazuh Dashboard:** Provides a visual interface for monitoring and investigation.

## Practical Demonstrations

### 1. File Integrity Monitoring (FIM)

Tested file creation and modification on the Windows endpoint.

Wazuh successfully detected changes to the monitored file.

### 2. Failed Login Detection

Examined Windows failed-login security events using Event ID 4625.

### 3. Windows Account Monitoring

Demonstrated the detection of:

- Event ID 4720 – User account creation.
- Event ID 4732 – User added to a security-enabled group.
- Event ID 4726 – User account deletion.

## Tools and Technologies

- Wazuh SIEM
- Ubuntu Linux
- Windows
- VMware Workstation
- Windows PowerShell

## Learning Outcomes

Through this project, I gained practical experience in SIEM implementation, endpoint monitoring, file integrity monitoring, Windows security event analysis, and security investigation.

## Project Evidence

Screenshots and demonstration results are included in the repository.

## Disclaimer

This project was conducted in a controlled virtual lab environment for educational purposes. All security tests were performed on systems used for this project.

## Author

Wazuh SIEM Security Monitoring Project
