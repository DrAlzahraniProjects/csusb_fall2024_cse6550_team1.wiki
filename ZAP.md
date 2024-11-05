**ZAP API Documentation**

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
   <img width="1710" alt="Screenshot 2024-11-02 at 12 29 42 AM" src="https://github.com/user-attachments/assets/a3fd80d0-b96e-40a7-b147-62988e5d1886">
  * If you are unsure about the variant get some help from [here](https://support.apple.com/en-us/116943#:~:text=On%20Mac%20computers%20with%20Apple,name%20of%20an%20Intel%20processor.).
2. Download the `.dmg` file.
3. Open the `.dmg` file and drag the ZAP icon into the Applications folder.

Note: You might face some common installation issues; see the [Troubleshooting section](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#troubleshooting).

### On Windows
1. Visit the official [ZAP download](https://www.zaproxy.org) and choose the Windows installer:
  * **Windows(64) Installer**
  * **Windows(32) Installer**

2. Download the executable file (e.g., `ZAP_Version_windows.exe`).
3. Navigate to your Downloads folder and double-click the `.exe` file to start the installation.
4. After installation, go to the Start Menu, search for ZAP, and launch it.

### On Linux

**Update System Packages**

    sudo apt update && sudo apt upgrade -y

**Install Java**

    sudo apt install default-jre -y && java -version

**Download Zap**

    wget https://github.com/zaproxy/zaproxy/releases/download/v<version>/ZAP_<version>_Linux.tar.gz

Replace `<version>` with the latest version number (`e.g., 2.13.0`).

**Extract and Move**

    tar -xvzf ZAP_<version>_Linux.tar.gz && sudo mv ZAP_<version> /opt/ZAP

**Run Zap**

    cd /opt/ZAP && ./zap.sh
***
### **Verify the Installation**

  1. Open **Command Prompt** (Windows) or **Terminal** (macOS/Linux).
  2. Run:

    zap --version

**If successful, you will see the current version of ZAP.**

### **Ensure Your System Meets Requirements**

 * **Memory:** At least 4GB of RAM recommended.
 * **Python:** Ensure Python 3.7 or higher is installed. Check with:

       python --version

If Python isn't installed, visit [Python's official website](https://www.python.org/downloads/) and download the latest version for your system.

   <img width="1710" alt="Screenshot 2024-11-02 at 12 32 13 AM" src="https://github.com/user-attachments/assets/aaddfe5b-80a5-4081-a630-6ff50565b87a">

### **Optional: Adding ZAP to PATH (Linux/macOS)**
If ZAP is not recognized as a command:
  1. Edit your `.bashrc` or `.zshrc` file to add ZAP to your PATH:
        
         export PATH=$PATH:/path/to/zap

  2. Save the file and apply changes:
         
         source ~/.bashrc  # or ~/.zshrc

***

# Configuration
###  Step 1: Launch ZAP
1. Navigate to Launchad and click on ZAP.It will launch ZAP.

   <img width="427" alt="Launching" src="https://github.com/user-attachments/assets/7d9a4e3e-1045-4ec4-a1b2-1803937f07f7">

2. You will see the homepage of ZAP.

   <img width="1710" alt="Onee" src="https://github.com/user-attachments/assets/cc557247-d99a-4d65-94d8-bdd6a0a6349f">

3. You will be asked to persist the session.Choose accordingly and click Start or just close it.

   ![Persist](https://github.com/user-attachments/assets/61430e27-47e3-4164-adb9-d5894195b1d8)

4. Now you will see a list of Add-ons for update. You can update all or just the ones you need for now, or just click Cancel.

   ![Add Ons](https://github.com/user-attachments/assets/fb9e9e8b-f941-4b2a-8ce7-41b9e9e11c71)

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
      * HTTP Proxy: `localhost`
      * Port: `8080`

   ![7 Changed_checked](https://github.com/user-attachments/assets/5ffc8565-27c0-4025-a9c0-74542e4b614f)

4. Click on OK and apply the new settings.
### **Google Chrome**
1. Open **Chrome** and go to **Settings**.
2. Scroll down and click **Advanced**.
3. Under the S**ystem** section, click **Open your computer’s proxy settings**.
4. In the proxy settings, set the **HTTP Proxy** to `localhost` and **Port** to `8080`.

***

# Implementation
###  Step 1: Test the Proxy Setup 
1. Open the web browser and browse a sample URL (e.g., https://sec.cse.csusb.edu/team1).

   ![ProUI](https://github.com/user-attachments/assets/fdd69ad8-c532-4f8b-bcc9-0894d8c6c8a0)

2. In ZAP, verify that traffic is captured in the **Sites** and **History** logs.

   ![Traffic](https://github.com/user-attachments/assets/429b2570-3d51-46c4-baed-ae3a54e81eb5)

### Step 2: Scanning Target Website

### Spider the Website:
1. Click on Manual Explore, enter the target URL, and click **Select**.

   ![EnterURL](https://github.com/user-attachments/assets/50e351d0-6316-4bcc-82a3-0cb1a53026ff)

2. ZAP will crawl the website and identify accessible pages.

   ![Crawling](https://github.com/user-attachments/assets/a531362b-370f-4166-9124-48420828249e)

3. You can also initiate the **Spider** tool and review logs to track the crawling process.
   ![Spider](https://github.com/user-attachments/assets/be58e108-4768-42c4-b0dd-5736c9f45e53)

***

# Usage
### Step 1: Scanning Types
Scanning helps identify security vulnerabilities in web applications. ZAP provides two main scanning methods:

### Passive Scanning
* Passive scanning is an automatic, Non-intrusive process that analyzes HTTP traffic without interacting directly with the target application. 
* It detects issues like:
   * Weak HTTP headers (e.g., missing security headers)
   * Insecure cookie attributes
   * Information leakage

![PassScan](https://github.com/user-attachments/assets/d5321929-9ec6-4fb3-8ea8-b11318a9ea10)

### Active Scanning
* Active scanning is a manual, intrusive process where ZAP sends additional requests to probe for deeper vulnerabilities.
* Ideal for detecting high-risk issues such as:
   * Cross-Site Scripting (XSS)
   * File inclusion vulnerabilities
   * SQL Injection

**Caution:Use **Active Scanning** after Passive Scanning, especially in testing or staging environments, as it can impact system performance.
### Step 2: Running Active Scan

1. Once the Spider has completed crawling, click on the target site, then click Active Scan to begin scanning.

   ![ActScan](https://github.com/user-attachments/assets/bb501833-a2b8-4e5e-bf20-dc876cdfb718)

* ZAP will perform vulnerability tests on the website.

**Example of Results:** ZAP will generate a report identifying vulnerabilities like XSS, SQL Injection, etc. For each identified vulnerability, ZAP will give details about its severity, and offer guidance on how to mitigate it.

***

# Troubleshooting
### **Common Issues**
1. ZAP Not Launching
   * Ensure Java is installed and updated. Check your installation by running:  

         java -version

   * Reinstall Java if necessary.
2. Browser Not Capturing Traffic
   * Ensure the proxy settings in your browser are set to **localhost** and **port 8080**.
   * Disable any VPNs or proxies that may interfere.

3. Proxy Connection Refused
   * Verify ZAP is running and the proxy port is correctly set in both ZAP and your browser.
4. SSL(Secure Sockets Layers)/TLS(Transport Layer Security) Issues (for HTTPS websites)
   * Install ZAP's root certificate into your browser to avoid SSL/TLS errors when proxying HTTPS traffic.

### Additional Resources
  * ZAP GitHub Repository (https://github.com/zaproxy/zaproxy)

***

### **Conclusion**

ZAP is a powerful tool for web application security testing. By following the installation, configuration, and usage steps in this documentation, you can effectively set up ZAP to enhance your security practices. For further exploration, delve into ZAP's advanced features and community resources.

