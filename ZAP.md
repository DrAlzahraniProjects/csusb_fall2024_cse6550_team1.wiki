# **ZAP API Documentation**

**This wiki provides a guide to setting up and Testing Vulnerabilities using ZAP.**

# Contents
1. [Installation](#Installation)
2. [Configuration](#Configuration)
3. [Implementation](#Implementation)
5. [Usage](#Usage)
6. [Troubleshooting](#Troubleshooting)

# Installation

### On macOS and Windows
**1. Download the ZAP Installer**

* macOS: Visit the official [ZAP download page](https://www.zaproxy.org/download/) and select the appropriate version for your system:
   * Intel (amd64)
   * Apple Silicon (aarch64)
* Windows: Choose the correct Windows installer:
   * Windows (64-bit) Installer
   * Windows (32-bit) Installer
![win](https://github.com/user-attachments/assets/aa0165d8-8683-4a58-a182-d11c8c932f50)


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

   ![spi](https://github.com/user-attachments/assets/2702059c-8918-4e39-9a58-2ecefb80ae73)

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
### **Common Issues**
   **For Mac users** 
* **"ZAP" Not Opened**, Apple could not verify "ZAP" is free of malware that may harm your Mac or compromise your privacy.
   ![Screenshot 2024-09-28 at 4 09 16 PM](https://github.com/user-attachments/assets/45e88dbe-4968-4d16-b10b-11bd5fe8dd19)

   * Apple Menu>System Settings > Privacy & Security.
   * Click open and click Open Anyway.
   * Enter login password and click OK.
   ![Screenshot 2024-09-28 at 4 15 31 PM](https://github.com/user-attachments/assets/e710c99b-8dac-487f-b4f2-b6f074ce7a0e)

   
**For Windows users** 
* **Access Denied**, ZAP might not have the necessary rights to read/write files.
    * Run as Administrator: Start > Right-Click on ZAP > Run as Administrator.
    * Navigate to the folder where ZAP is installed. Right-click on the folder > Properties > Security > Full Control.
   
**Permission Errors**
   * If you encounter permission errors, run the installer with elevated privileges:


               sudo ./zap-installer.sh

   
**Zap Command Not Found**
   * If Zap isn’t recognized, add it to your PATH:
     * Linux/Mac:

               export PATH=$PATH:/path/to/zap
               source ~/.bashrc  # or ~/.zshrc

      * Windows: Add the Zap directory to your Environment Variables.
  * **Python Version**
      * If you receive an error about Python, update to Python 3.7+ from [python.org](https://www.python.org/downloads/) and verify:

               python --version


## Connection Issues
   * **API Key Problems**
       * Ensure the API key in `zap.config` is correct:

                 api.key=YOUR_API_KEY

   * **Port Conflicts**
       * If another service is using Zap’s default port (8080), check for conflicts:

                 sudo lsof -i :8080   # Linux/Mac
                 netstat -ano | find "8080"   # Windows

       * Change the port in `zap.config`:

                 server.port=NEW_PORT

   * **Firewall Blocking**
       * Ensure your firewall allows traffic on Zap’s port. For Linux:

                  sudo ufw allow 8080

## Performance Issues
 **Zap Running Slow or Crashing**
 * Ensure your system has at least 4GB of RAM. Close unnecessary programs.
 **High CPU Usage**
 * Monitor CPU usage:
    * Linux/Mac: Use `top` or `htop`.
    * Windows: Use Task Manager `(Ctrl + Shift + Esc)`.


## Reset Configurations
 **Restore Default Settings**
 * Reset Zap settings to default:

              cp /etc/zap/zap.config.default /etc/zap/zap.config   # Linux/Mac

## **Clear Cache**
 * Clear Zap cache:
    * Linux/Mac:`rm -rf /var/cache/zap/`
    * Windows: `Delete from C:\Program Files\Zap\cache`.

## Other Common Issues
 **Zap Not Responding**
 * Restart Zap:

               zap restart

 * Or force stop and restart:
    * Linux/Mac:

               sudo killall zap
               zap start

**API Call Errors**
   * Ensure the API endpoint and API key are correct.
   * For more help, visit the [ZAP API Troubleshoot](https://www.zaproxy.org/docs/api/#troubleshooting).

**Support**
   * If you face any other issues visit [ZAP FAQs](https://www.zaproxy.org/faq/somethings-not-working-what-should-i-do/).
***

### **Conclusion**

ZAP is an indispensable tool for web application security. By following these steps to install, configure, and use ZAP, you will be equipped to identify and address security vulnerabilities in your web applications. For more advanced usage, explore ZAP’s API to automate scans and integrate it into your CI/CD pipelines for continuous security testing.

