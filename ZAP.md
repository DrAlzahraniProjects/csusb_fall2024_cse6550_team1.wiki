# **ZAP API Documentation**

# What is ZAP?

**Zed Attack Proxy (ZAP)** is the world's most widely used free and open-source security scanner for identifying vulnerabilities in web applications. It simulates various attacks and aids security professionals in automating security testing during development and deployment phases.

# **Table of Contents**

1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#troubleshooting)
***


# Installation
### On MacOS

1. Visit the official [ZAP download](https://www.zaproxy.org) and choose the appropriate variant for your system:
   * **Intel-  amd64**
   * **Apple Silicon - aarch64**
   ![windows 1](https://github.com/user-attachments/assets/30e35ca4-b8c7-40ed-a2bf-e39a58d39518)
Caption: Download options for MacOS (Intel and Apple Silicon versions)
2. Download the .dmg file for your system. If you're unsure which version to choose, follow the instructions on Apple's support page [here](https://support.apple.com/en-us/116943#:~:text=On%20Mac%20computers%20with%20Apple,name%20of%20an%20Intel%20processor).

### On Windows
1. Visit the official [ZAP download](https://www.zaproxy.org) and choose the Windows installer:
     * **Windows(64) Installer**
     * **Windows(32) Installer**
![windows](https://github.com/user-attachments/assets/c9438ef0-e516-4477-be30-9b5f9d53c4c4)

Caption: Download options for Windows (64-bit and 32-bit installers)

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

       wget https://github.com/zaproxy/zaproxy/releases/download/v<version>/ZAP_<version>_Linux.tar.gz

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

### **Verify the Installation**

  1. Open **Command Prompt** (Windows) or **Terminal** (macOS/Linux).
  2. Run:

    zap --version

**If the installation was successful, the terminal should return the installed version of ZAP.**

### **Optional: Adding ZAP to PATH (Linux/macOS)**
If ZAP is not recognized as a command:
  1. Edit your .bashrc or .zshrc file to add ZAP to your PATH:
        
         export PATH=$PATH:/path/to/zap

  2. Save the file and apply changes:
         
         source ~/.bashrc  # or ~/.zshrc

***

# Configuration
###  Step 1: Launch ZAP
1. Navigate to Launchpad and click on ZAP to launch the application.

   <img width="427" alt="Launching" src="https://github.com/user-attachments/assets/7d9a4e3e-1045-4ec4-a1b2-1803937f07f7">

Caption: ZAP Launchpad interface showing the ZAP application launch

2. You will see the homepage of ZAP.

   <img width="1710" alt="Onee" src="https://github.com/user-attachments/assets/cc557247-d99a-4d65-94d8-bdd6a0a6349f">
Caption: ZAP homepage upon first launch

3. You will be asked to persist the session.Choose accordingly and click Start or just close it.

   ![Persist](https://github.com/user-attachments/assets/61430e27-47e3-4164-adb9-d5894195b1d8)


### Step 2: Set up ZAP Proxy
1. Click on the **Tools** menu and select **Options**.

   ![1 Options](https://github.com/user-attachments/assets/b594ae59-fecf-4914-aaa5-486d31568449)

2. Under **Network Settings**, ensure the default proxy port is set to **8080**.

   ![2 Port](https://github.com/user-attachments/assets/6f882de8-a932-4432-9fec-62489fc0d939)

### Step 3: Configure web browser to use ZAP as a Proxy
1. Open **Firefox** and navigate to **Settings**.

   ![3 Firefox](https://github.com/user-attachments/assets/3e4932ac-4d1b-41b8-9e29-123e7a334717)

2. Search for **Network Settings** and click on **Settings**.

   ![4 Settings](https://github.com/user-attachments/assets/decbf838-ab91-43cb-9feb-08ad120133af)

3. Change it to "Manual proxy configuration" and enter the proxy IP.
      * HTTP Proxy: localhost
      * Port: 8080

   ![7 Changed_checked](https://github.com/user-attachments/assets/5ffc8565-27c0-4025-a9c0-74542e4b614f)

4. Click on OK and apply the new settings.

***

# Implementation

This section will guide you through setting up ZAP’s proxy and scanning features to start capturing and analyzing web traffic.

###  Step 1: Test the Proxy Setup 
1. Open the web browser and browse a sample URL (e.g., https://sec.cse.csusb.edu/team1).

   ![ProUI](https://github.com/user-attachments/assets/fdd69ad8-c532-4f8b-bcc9-0894d8c6c8a0)

2. Open ZAP and verify that traffic is captured in the **Sites** and **History** logs.

   ![Unt](https://github.com/user-attachments/assets/2b4739b4-0fec-4db3-9812-6f0efa1d152e)

### Step 2: Scanning Target Website

### Spider the Website:
1. Open ZAP,click on Manual Explore.Paste URL of the website and click on Select to attack the website.

   ![EnterURL](https://github.com/user-attachments/assets/50e351d0-6316-4bcc-82a3-0cb1a53026ff)

2. ZAP will crawl the website and find all accessible pages.

   ![Crawling](https://github.com/user-attachments/assets/a531362b-370f-4166-9124-48420828249e)

3. Click on Spider and view the log.   

   ![Spider](https://github.com/user-attachments/assets/be58e108-4768-42c4-b0dd-5736c9f45e53)

***

# Usage

This section details ZAP's scanning capabilities, helping you identify and analyze vulnerabilities through passive and active methods.

### Scanning for Vulnerabilities
ZAP offers two primary types of scanning methods, each serving different purposes:

1. **Passive Scanning**

Passive scanning monitors HTTP traffic between your browser and the application without directly interacting with the application. It helps detect potential security issues without risking the integrity or functionality of the site.

 **Typical Vulnerabilities Detected:**
   * **Missing Security Headers:** e.g., `X-Content-Type-Options`, `Strict-Transport-Security`.
   * **Insecure Cookies:** Cookies lacking `HttpOnly` or `Secure` flags.
   * **Information Leakage:** e.g., revealing error messages that contain stack traces.
**How to Use:**
   * Passive scanning happens automatically in the background while browsing your site. You can view the findings in the Alerts tab in ZAP.

![PassScan](https://github.com/user-attachments/assets/d5321929-9ec6-4fb3-8ea8-b11318a9ea10)

2. **Active Scanning**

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

***

# Troubleshooting
### **Common Issues**
1. ZAP Not Launching
   * Ensure Java is installed and updated. Check your installation by running:  

         java -version

   * If you receive an error, reinstall Java.
2. Browser Not Capturing Traffic: ZAP relies on correctly configured proxy settings. Misconfiguration or interference from other proxies/VPNs can disrupt traffic flow.
   * Ensure the proxy settings in your browser are set to **localhost** and **port 8080**.
   * Disable any VPNs or proxies that may interfere.

3. Proxy Connection Refused
   * Verify ZAP is running and the proxy port is correctly set in both ZAP and your browser.

### Additional Resources
  * ZAP GitHub Repository (https://github.com/zaproxy/zaproxy)

***

### **Conclusion**

ZAP is an indispensable tool for web application security. By following these steps to install, configure, and use ZAP, you will be equipped to identify and address security vulnerabilities in your web applications. For more advanced usage, explore ZAP’s API to automate scans and integrate it into your CI/CD pipelines for continuous security testing.

