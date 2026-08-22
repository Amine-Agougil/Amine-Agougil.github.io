# Portfolio & Security Lab Reports

Source code and lab documentation for my personal website hosted on GitHub Pages: [amine-agougil.github.io](https://amine-agougil.github.io/).

I recently finished my Bachelor's degree (Licence) in Cybersecurity at FSSM (Marrakech) and am currently preparing for the ISC2 CC certification. This repository hosts my portfolio page along with technical reports from security labs I built and documented during my studies.

## Contents

- `index.html` - Single-page portfolio built with Tailwind CSS (includes an EN/FR toggle).
- `Ahmed_Amine_Agougil_CV_EN.pdf` - English CV.
- `Ahmed_Amine_Agougil_CV_FR.pdf` - French CV.
- `reports/` - Detailed PDF write-ups for specific network and system security labs.

## Lab Reports Summary

1. **High Availability pfSense Cluster (`reports/High_Availability_pfSense_Cluster_Report.pdf`)**
   Configuration of an active/passive pfSense firewall setup using CARP virtual IPs, pfsync for state table replication, and XMLRPC for configuration sync across nodes. Includes packet loss test results during simulated failover.

2. **Internal Security Audit & Pentest (`reports/Security_Audit_and_Penetration_Testing_Report.pdf`)**
   Lab report covering network mapping with Nmap, ARP spoofing and credential sniffing (Arpspoof, Ettercap), Metasploit exploitation of vsftpd 2.3.4, password cracking (John the Ripper, Aircrack-ng), and active defense testing with PortSentry.

3. **Multi-Layer VPNs & OpenPGP (`reports/VPN_IPsec_OpenVPN_OpenPGP_Report.pdf`)**
   Implementation of a Site-to-Site IPsec tunnel (IKEv2/ESP) between two pfSense routers, a point-to-point OpenVPN tunnel on Linux, and file encryption using GnuPG RSA-4096 keys.

4. **Captive Portal & RADIUS Authentication (`reports/Captive_Portal_RADIUS_pfSense_Report.pdf`)**
   Setup of a pfSense captive portal integrated with FreeRADIUS and MariaDB on Ubuntu Server, administered via Daloradius, including RSA-based temporary guest vouchers.

5. **PKI & Kerberos SSO (`reports/Public_Key_Infrastructure_PKI_Report.pdf`)**
   Building a local OpenSSL Certificate Authority to sign HTTPS certificates for IIS / Active Directory, generating PKCS#12 containers for PDF signatures, and setting up a Kerberos KDC for passwordless SSH authentication (GSSAPI).

## Contact

- Email: agougilamine@gmail.com
- LinkedIn: [linkedin.com/in/amine-agougil-715422317](https://linkedin.com/in/amine-agougil-715422317)
- GitHub: [github.com/Amine-Agougil](https://github.com/Amine-Agougil)
