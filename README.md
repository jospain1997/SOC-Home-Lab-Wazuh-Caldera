# SOC Home Lab – Wazuh, MITRE Caldera & Windows Agent

## Project Overview

This project demonstrates the deployment of a Security Operations Center (SOC) home lab for endpoint monitoring, security event collection, threat detection and adversary simulation.

The environment uses Wazuh as a Security Information and Event Management (SIEM) platform, MITRE Caldera for adversary emulation, and a Windows endpoint monitored by a Wazuh agent.

## Objectives

- Deploy and configure a Wazuh SIEM environment.
- Connect and monitor a Windows endpoint.
- Collect and analyze security events.
- Explore adversary simulation using MITRE Caldera.
- Understand threat detection and incident investigation.
- Map observed activities to the MITRE ATT&CK framework.

## Technologies Used

| Technology | Purpose |
|---|---|
| Wazuh | SIEM and security monitoring |
| MITRE Caldera | Adversary emulation |
| Windows 10/11 | Monitored endpoint |
| Ubuntu Linux | Linux server environment |
| Sysmon | Windows event monitoring |
| MITRE ATT&CK | Adversary tactics and techniques |

## Lab Architecture

The laboratory includes:

- Wazuh Manager: 10.10.3.14
- Windows Agent: 10.10.3.10
- Ubuntu Linux environment
- MITRE Caldera server

*Note: Private IP addresses are used in this laboratory.*

## Project Structure

- `Architecture/` – Network and lab architecture.
- `Wazuh/` – SIEM installation and configuration.
- `Windows-Agent/` – Windows endpoint monitoring.
- `MITRE-Caldera/` – Adversary simulation.
- `Detection-Analysis/` – Security event investigation.
- `Lessons-Learned/` – Troubleshooting and lessons learned.

## Skills Demonstrated

- SIEM administration
- Endpoint monitoring
- Log analysis
- Security event investigation
- Adversary emulation
- Threat detection
- MITRE ATT&CK framework

## Project Status

This project is being documented progressively. Installation, configuration, testing and detection results will be added with technical documentation and screenshots.

## Disclaimer

This laboratory is intended for educational and defensive cybersecurity purposes. All security tests are conducted in a controlled environment.
