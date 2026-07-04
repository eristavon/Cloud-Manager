# Linode RDP Cluster Management Automation

This project is designed to automate the deployment, scaling, and monitoring of multiple Windows/Linux RDP instances on Linode VPS infrastructure using the Linode APIv4.

## Purpose
Managing 20+ RDP instances manually is inefficient. This tool allows for:
- Automated provisioning of Linode instances.
- Automated post-installation configuration (RDP setup, user management, and security firewall policies).
- Real-time status monitoring of active RDP nodes.

## Tech Stack
- Language: Python 3.10+
- API Wrapper: linode_api4
- Automation: Bash / PowerShell automation scripts for RDP initialization.

## How It Works
1. The script reads a configuration file specifying the number of nodes needed.
2. It calls the Linode API to deploy standard or high-memory instances.
3. It applies a strict Linode Firewall Cloud Policy (restricting RDP port 3389 to specific IPs for security).
