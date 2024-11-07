# **ZAP API Documentation**

# What is ZAP?

ZAP, or the **Zed Attack Proxy**, is an open-source security tool developed by the OWASP Foundation. It enables users to detect vulnerabilities in web applications by simulating various attacks. Security professionals and developers can leverage ZAP for automated security testing in both development and production environments.
# Who is this Guide For?
This guide is designed for developers, testers, and security professionals who want to use ZAP to improve the security of their web applications. It includes installation, configuration, usage, and troubleshooting steps.

# **Table of Contents**

1. [Installation](#installation)
    - [On MacOS](#on-macos)
    - [On Windows](#on-windows)
    - [On Linux](#on-linux)
    - [Verify Installation](#verify-installation)
    - [Adding ZAP to PATH (Linux/macOS)](#optional-adding-zap-to-path-linuxmacos)
2. [Configuration](#configuration)
    - [Set up ZAP Proxy](#step-1-launch-zap)
    - [Configure Web Browser Proxy](#step-3-configure-web-browser-to-use-zap-as-a-proxy)
3. [Implementation](#implementation)
    - [Testing Proxy Connection](#testing-proxy-connection)
    - [Conducting Basic Scans](#conducting-basic-scans)
    - [Spidering](#spider-the-website)
    - [Active Scanning](#active-scanning)
4. [Usage](#usage)
    - [Passive Scanning](#passive-scanning)
    - [Active Scanning](#active-scanning)
5. [Glossary](#glossary)
6. [Troubleshooting](#troubleshooting)

***

# Installation
### On MacOS

1. Visit the official [ZAP download](https://www.zaproxy.org) and choose the appropriate variant for your system:
   * **Intel-  amd64**
   * **Apple Silicon - aarch64**
   ![windows 1](https://github.com/user-attachments/assets/30e35ca4-b8c7-40ed-a2bf-e39a58d39518)

**Caption:** Select the appropriate ZAP version (Intel or Apple Silicon) for MacOS installation.

2. Download the .dmg file for your system. If you're unsure which version to choose, follow the instructions on Apple's support page [here](https://support.apple.com/en-us/116943#:~:text=On%20Mac%20computers%20with%20Apple,name%20of%20an%20Intel%20processor).

### On Windows
1. Visit the official [ZAP download](https://www.zaproxy.org) and choose the Windows installer:
     * **Windows(64) Installer**
     * **Windows(32) Installer**
![windows](https://github.com/user-attachments/assets/c9438ef0-e516-4477-be30-9b5f9d53c4c4)

**Caption:** Download options for Windows (64-bit and 32-bit installers)

2. Download the executable file (e.g., `ZAP_Version_windows.exe`), run the installer, and follow the on-screen instructions.
3. After installation, go to the **Start Menu**, search for **ZAP**, and launch it.

### On Linux

1. **Update System Packages**

       sudo apt update && sudo apt upgrade -y

2. **Install Java**

       sudo apt install default-jre -y && java -version

3. **Download Zap**
   * Go to the [ZAP GitHub Releases Page] 
     (https://github.com/zaproxy/zaproxy/releases) and download the latest 
`.tar.gz` file for Linux. Example:

       wget https://github.com/zaproxy/zaproxy/releases/download/v2.13.0/ZAP_2.13.0_Linux.tar.gz

Replace <version> with the latest version number (e.g., `2.13.0`).

4. **Extract and Move**

       tar -xvzf ZAP_<version>_Linux.tar.gz && sudo mv ZAP_<version> /opt/ZAP

5. **Run Zap**

       cd /opt/ZAP && ./zap.sh
***

* **Ensure Your System Meets Requirements**

Before starting ZAP, make sure your system meets the following requirements:

 * **Memory:** At least 4GB of RAM recommended.
 * **Python:** Ensure Python 3.7 or higher is installed. Check with:

       python --version

If Python is not installed, you can download it from [Python's official website](https://www.python.org/downloads/) and download the latest version for your system.

   <img width="1710" alt="Screenshot 2024-11-02 at 12 32 13 AM" src="https://github.com/user-attachments/assets/aaddfe5b-80a5-4081-a630-6ff50565b87a">

### Verify **Installation**
Open **Command Prompt** (Windows) or **Terminal** (macOS/Linux) and run:

    zap --version

**Expected Outcome:** ZAP installation is successful, and the version number appears in the terminal.

### **Optional: Adding ZAP to PATH (Linux/macOS)**
If ZAP is not recognized as a command:
  1. Edit your .bashrc or .zshrc file to add ZAP to your PATH:
        
         export PATH=$PATH:/path/to/zap

  2. Save the file and apply changes:
         
         source ~/.bashrc  # or ~/.zshrc

***

# Configuration
> **Quick Tip:** Use default IP `127.0.0.1` and port `8080` for the easiest setup.

###  Step 1: Launch ZAP
1. Navigate to Launchpad and click on ZAP to launch the application.

   <img width="427" alt="Launching" src="https://github.com/user-attachments/assets/7d9a4e3e-1045-4ec4-a1b2-1803937f07f7">

**Caption:** ZAP Launchpad interface showing the ZAP application launch

2. You will see the homepage of ZAP.

   <img width="1710" alt="Onee" src="https://github.com/user-attachments/assets/cc557247-d99a-4d65-94d8-bdd6a0a6349f">
Caption: Main ZAP interface with primary navigation options upon first launch.

3. You will be asked to persist the session.Choose accordingly and click Start or just close it.

   ![Persist](https://github.com/user-attachments/assets/61430e27-47e3-4164-adb9-d5894195b1d8)

**Caption:** Session persistence prompt on first launch of ZAP

### Step 2: Set up ZAP Proxy
1. Click on the **Tools** menu and select **Options**.

   ![1 Options](https://github.com/user-attachments/assets/b594ae59-fecf-4914-aaa5-486d31568449)

Caption: Accessing "Options" in ZAP under the Tools menu

2. Under **Network Settings**, ensure the default proxy port is set to **8080**.

   ![2 Port](https://github.com/user-attachments/assets/6f882de8-a932-4432-9fec-62489fc0d939)

**Caption:** Network settings in ZAP, confirming proxy port 8080

### Step 3: Configure web browser to use ZAP as a Proxy
1. Open **Firefox** and navigate to **Settings**.

   ![3 Firefox](https://github.com/user-attachments/assets/3e4932ac-4d1b-41b8-9e29-123e7a334717)

**Caption:** Firefox settings page for configuring the network proxy

2. Search for **Network Settings** and click on **Settings**.

   ![4 Settings](https://github.com/user-attachments/assets/decbf838-ab91-43cb-9feb-08ad120133af)

**Caption:** Firefox Network settings interface

3. Change it to "Manual proxy configuration" and enter the proxy IP.
      * HTTP Proxy: localhost
      * Port: 8080

   ![7 Changed_checked](https://github.com/user-attachments/assets/5ffc8565-27c0-4025-a9c0-74542e4b614f)

**Caption:** Manual proxy configuration in Firefox for ZAP setup

4. Click on OK and apply the new settings.

***

# Implementation

## Setting Up Proxy Configuration

This section will guide you through setting up ZAP’s proxy and scanning features to start capturing and analyzing web traffic.

## Testing Proxy Connection
 * **Before:** Open the web browser and browse a sample URL (e.g., https://sec.cse.csusb.edu/team1).
* **After:**

**1.Test the Proxy Setup**

   * Open the web browser and browse a sample URL (e.g., https://sec.cse.csusb.edu/team1).

   ![ProUI](https://github.com/user-attachments/assets/fdd69ad8-c532-4f8b-bcc9-0894d8c6c8a0)

**Caption:** Browsing a test website to verify ZAP is capturing traffic

   * Expected Outcome: ZAP captures the web traffic and logs it under the Sites and History panels, confirming the setup is working correctly.
   ![Unt](https://github.com/user-attachments/assets/2b4739b4-0fec-4db3-9812-6f0efa1d152e)

**Caption:** ZAP capturing web traffic in the Sites and History sections

**2. Troubleshooting:** If ZAP isn’t capturing traffic, verify that the browser’s proxy settings match **localhost:8080** and that there are no VPNs or firewalls blocking the connection.

## Conducting Basic Scans
### Step 2: Scanning Target Website

### Spider the Website:
1. Open ZAP,click on Manual Explore.Paste URL of the website and click on Select to attack the website.

   ![EnterURL](https://github.com/user-attachments/assets/50e351d0-6316-4bcc-82a3-0cb1a53026ff)

**Caption:** Entering a website URL in ZAP's Manual Explore feature

2. ZAP will crawl the website and find all accessible pages.

   ![Crawling](https://github.com/user-attachments/assets/a531362b-370f-4166-9124-48420828249e)

**Caption:** ZAP crawling the website to discover accessible pages

3. Click on Spider and view the log.   

   ![Spider](https://github.com/user-attachments/assets/be58e108-4768-42c4-b0dd-5736c9f45e53)

**Caption:** Viewing the log of the spidering process in ZAP

***

# Usage

This section details ZAP's scanning capabilities, helping you identify and analyze vulnerabilities through passive and active methods.

### Scanning for Vulnerabilities

ZAP offers two primary types of scanning methods, each serving different purposes:

> **Quick Tip:** Always start with passive scanning to avoid impacting the site’s functionality during your initial tests.

## Passive Scanning

Passive scanning automatically monitors HTTP traffic between your browser and the application, helping detect potential security issues without impacting the site’s functionality.

 **Typical Vulnerabilities Detected:**
   * **Missing Security Headers:** e.g., `X-Content-Type-Options`, `Strict-Transport-Security`.
   * **Insecure Cookies:** Cookies lacking `HttpOnly` or `Secure` flags.
   * **Information Leakage:** e.g., revealing error messages that contain stack traces.
**How to Use:**
   * Passive scanning happens automatically in the background while browsing your site. You can view the findings in the Alerts tab in ZAP.

![PassScan](https://github.com/user-attachments/assets/d5321929-9ec6-4fb3-8ea8-b11318a9ea10)

## Active Scanning

Active scanning involves ZAP sending specific, intrusive requests to the application to uncover vulnerabilities by probing deeper into the site's functionality. This is a more aggressive scanning method that can impact the site's performance, so it should be used carefully, typically after passive scanning.
**Typical Vulnerabilities Detected:**

   * **SQL Injection:** Potential injection vulnerabilities in input fields or URLs.
   * **Cross-Site Scripting (XSS):** Malicious scripts injected into web pages that can compromise users' data.
   * **File Inclusion:** Unauthorized file access that can expose sensitive files on the server.

**How to Use:**
   * After the spidering process is complete, initiate an active scan on the identified pages by clicking the **Active Scan** button.

**Caution:** Active scanning may impact site performance. Use it in staging environments, and avoid testing on live sites without permission.

   ![ActScan](https://github.com/user-attachments/assets/bb501833-a2b8-4e5e-bf20-dc876cdfb718)

* ZAP will perform vulnerability tests on the website.
# Glossary

- **Spidering:** A process by which ZAP crawls through the website to discover pages.
- **Passive Scanning:** Monitoring HTTP traffic passively to detect issues.
- **Active Scanning:** A more intrusive scan that directly interacts with web pages to test for vulnerabilities.
- **Proxy:** A server setup that routes browser traffic through ZAP for analysis.


***

# Troubleshooting

## Common Issues

1. **ZAP Not Launching**
   * Ensure Java is installed by running 

         java -version

   * Reinstall Java if there are errors.

2. **Browser Not Capturing Traffic**
   * Confirm your proxy settings are set to **localhost:8080**.
   * Disable any VPNs or conflicting proxies.

3. **Linux Permission Issues**
   * For Linux, adjust permissions if encountering errors using ZAP: `chmod +x zap.sh`.

## Quick Fixes

1. **ZAP Won’t Open**
   * Try restarting your computer and reopening the program.

2. **Installation Errors**
   * Check your OS compatibility and re-download the installer if needed.

- **Additional Resources**: Check the [ZAP GitHub Repository](https://github.com/zaproxy/zaproxy) for the latest releases.


***

### **Conclusion**

ZAP is an indispensable tool for web application security. By following these steps to install, configure, and use ZAP, you will be equipped to identify and address security vulnerabilities in your web applications. For more advanced usage, explore ZAP’s API to automate scans and integrate it into your CI/CD pipelines for continuous security testing.

