# Network Infrastructure SOP:

## Purpose:

The purpose of this Standard Operating Procedure (SOP) is to establish guidelines and procedures for the management and maintenance of network infrastructure within a remote organization, including the integration of Cloudflare services. It aims to ensure a secure, efficient, and reliable network that supports the organization's business operations. This SOP serves as a reference for the organization's IT personnel in charge of network infrastructure management.

## Scope:

This SOP applies to all aspects of the organization's network infrastructure, including but not limited to routers, switches, firewalls, VPNs, and Cloudflare integration. It encompasses both local and remote network configurations.

## Responsibilities:

- **Implementation:** IT Infrastructure Team
- **Follow-up:** Network Administrators
- **Review:** IT Manager
- **Maintenance and Update:** IT Infrastructure Team

## Prerequisites:

- Access to network devices (routers, switches, firewalls, etc.)
- Permissions to configure network settings
- Knowledge of the organization's network topology
- Understanding of security protocols and policies
- Cloudflare account credentials

## Procedure:

1. **Overview:**
   - This procedure outlines the steps for managing and maintaining the network infrastructure of the remote organization, integrating Cloudflare services. It involves tasks related to the configuration, monitoring, and troubleshooting of network components and Cloudflare settings.

2. **Flow Chart:**
   - Identify key components: Routers, Switches, Firewalls, VPNs, and Cloudflare.
   - Establish connections and configurations.
   - Implement security measures using Windows Security.
   - Integrate Cloudflare services.
   - Monitor network performance.
   - Troubleshoot and resolve issues.

3. **Tasks:**
   1. **Identify Key Components:**
      - Review the organization's network topology.
      - Identify the roles of routers, switches, firewalls, VPNs, and Cloudflare.
      - Document the current configuration and connections.

   2. **Establish Connections and Configurations:**
      - Configure routers to establish WAN and LAN connections.
      - Set up switches for optimal network traffic management.
      - Configure firewalls to enforce security policies.
      - Establish and manage VPN connections for remote access.

   3. **Implement Security Measures:**
      - Ensure all network devices have updated firmware and security patches.
![Screenshot 2023-11-16 094512](https://github.com/Ops-201-Team-Name/Ops-201-Team-Name/assets/94998630/e846126e-cb7f-4e18-ace4-873fc71005e7)
      - Configure access control lists (ACLs) on routers and firewalls.
      - Enable encryption protocols for VPN connections.
      - Regularly review and update security configurations.
![Screenshot 2023-11-16 132150](https://github.com/Ops-201-Team-Name/Ops-201-Team-Name/assets/94998630/8b6bcd95-6a9d-4303-835b-534cb1d1e434)
      - Ensure Windows Security is on (Firewall, Virus & Threat, Account Protection, App & Browser control, Device Security)
![Screenshot 2023-11-16 093553](https://github.com/Ops-201-Team-Name/Ops-201-Team-Name/assets/94998630/04182d22-5d24-4b59-94e1-d26fd685606b)

   4. **Integrate Cloudflare Services:**
      - Log in to the Cloudflare account.
      - Configure DNS settings for domains.\
![Screenshot 2023-11-16 093901](https://github.com/Ops-201-Team-Name/Ops-201-Team-Name/assets/94998630/8791cb2d-d634-45d1-a81d-406db788520b)
![Screenshot 2023-11-16 093307](https://github.com/Ops-201-Team-Name/Ops-201-Team-Name/assets/94998630/baa90124-d2b5-4f71-959f-63dc387a672d)
![Screenshot 2023-11-16 093344](https://github.com/Ops-201-Team-Name/Ops-201-Team-Name/assets/94998630/82c6d078-4fa7-4ff3-a035-e15b8cbe33c0)
      - Implement DDoS protection and web application firewall (WAF) rules.\
![Screenshot 2023-11-16 093850](https://github.com/Ops-201-Team-Name/Ops-201-Team-Name/assets/94998630/f573837b-0d27-4ec2-a98d-f27d205308ae)

   5. **Monitor Network Performance: Cloudflare**
![Screenshot 2023-11-16 094746](https://github.com/Ops-201-Team-Name/Ops-201-Team-Name/assets/94998630/0341f811-cd29-46ab-951d-45062ba1c1ef)
      - Utilize network monitoring tools to track bandwidth usage.
      - Monitor latency, packet loss, and other performance metrics.
      - Set up alerts for unusual network activity.
      - Regularly review logs for security incidents.

   6. **Troubleshoot and Resolve Issues:**
      - Investigate and diagnose network issues promptly.
      - Collaborate with relevant teams to address connectivity problems.
      - Document troubleshooting steps and resolutions.
      - Implement preventive measures to avoid recurring issues.

## References:
[Cloudflare Documentation](https://developers.cloudflare.com/)
[Windows Security Documentation](https://support.microsoft.com/en-us/windows/stay-protected-with-windows-security-2ae0363d-0ada-c064-8b56-6a39afb6a963)

## Definitions:

- **Policy:** "Why?"; broad, overarching guidance.
- **SOP:** Standard Operating Procedures "What, when, why"; could be multiple SOPs to support a specific policy.
- **Procedures:** "How"; in-depth, step-by-step directions for a particular task.
- **Cloudflare:** Domain hosting provider, has multiple tiers, high levels of security.

## Brought to you by:
### Zachariah Woodbridge 16-Nov-2023