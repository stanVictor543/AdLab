# Active Directory & IT Support Helpdesk Lab

## 📝 Objective
This project simulates a real-world corporate IT environment. The goal of this lab was to provision a Windows Server Domain Controller, configure Active Directory, join client machines to the domain, and simulate daily L1/L2 Helpdesk administration tasks including identity management, access control, and endpoint automation.

## 🛠️ Tools & Technologies Used
- **Hypervisor:** Oracle VirtualBox
- **Operating Systems:** Windows Server 2022 Desktop Experience, Windows 10 Pro
- **Core Services:** Active Directory Domain Services (AD DS), DNS, Group Policy Management (GPMC)
- **Networking:** Virtual NAT/Internal Networks, Static IP Configuration

## 💻 Configuration Highlights

### 1. Domain Controller & Network Setup
- Promoted a Windows Server 2022 VM to a primary Domain Controller.
- Configured a dedicated internal lab network and set up standard DNS routing so client machines could successfully resolve and join the domain.

### 2. Active Directory User Management
- Created Organizational Units (OUs) and populated them with simulated employee accounts using Active Directory Users and Computers (ADUC).
- Simulated routine Helpdesk tickets including password resets, account unlocking, and modifying user attributes.
- **[See Artifact: AD_Users.csv]**

### 3. File Server & NTFS Permissions
- Deployed a centralized network file share (`Company_Data`) mimicking a corporate file server structure.
- Applied strict NTFS Security permissions and Share permissions to explicitly grant and deny access based on departmental roles (e.g., HR vs. Finance).

### 4. Group Policy Automation (GPO)
- Authored and linked Group Policy Objects across the domain to automate client endpoint configurations.
- Automated the deployment of mapped network drives (`Z:` Drive) and enforced a standardized corporate desktop wallpaper.
- Enforced security compliance by configuring the Default Domain Policy to lock out accounts after 3 failed login attempts.
- **[See Artifact: GPO_Report.html]**

## 📸 Project Screenshots
*(Include your screenshots here by dragging and dropping them into the README editor!)*