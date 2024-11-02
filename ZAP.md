**ZAP API Documentation**

# What is ZAP?

Zed Attack Proxy (ZAP) is the world's most widely used free and open-source security scanner for identifying vulnerabilities in web applications. It simulates various attacks and aids security professionals in automating security testing during development and deployment phases.

1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#troubleshooting)

# Installation

### On MacOS

* Visit the official [ZAP download](https://www.zaproxy.org) page.
* Choose the appropriate variant for your system:
  * **Intel-  amd64**
  * **Apple Silicon - aarch64**
   <img width="1710" alt="Screenshot 2024-11-02 at 12 29 42 AM" src="https://github.com/user-attachments/assets/a3fd80d0-b96e-40a7-b147-62988e5d1886">

* If you are unsure about the variant get some help from [here](https://support.apple.com/en-us/116943#:~:text=On%20Mac%20computers%20with%20Apple,name%20of%20an%20Intel%20processor.).
* Download the .dmg file.
* Open the .dmg file and drag the ZAP icon into the Applications folder.
Open Finder, go to the Applications folder, and double-click the ZAP icon to launch it.

Note: You might face some common installation issues, see the [Troubleshooting section](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#troubleshooting).


### On Windows
* Visit the official [ZAP download](https://www.zaproxy.org) page.
* Choose the Windows installer:
  * **Windows(64) Installer**
  * **Windows(32) Installer**

* Download the executable file (e.g., `ZAP_Version_windows.exe`).
* Navigate to your Downloads folder and double-click the `.exe` file to start the installation.
* After installation, go to the Start Menu, search for ZAP, and launch it.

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

  * Open Command Prompt (Windows) or Terminal (macOS/Linux).

  * Run the following command:

        zap --version

  * If successful, you will see the current version of ZAP.

***

### **Ensure Your System Meets Requirements**

* **Memory:** At least 4GB of RAM recommended.
* **Python:** For scripting, ensure Python 3.7 or higher is installed. Check with

         python --version

 * If Python isn't installed, visit [Python's official website](https://www.python.org/downloads/) and download the latest version for your system.

   <img width="1710" alt="Screenshot 2024-11-02 at 12 32 13 AM" src="https://github.com/user-attachments/assets/aaddfe5b-80a5-4081-a630-6ff50565b87a">


### **Optional: Adding ZAP to PATH (Linux/macOS)**
If ZAP is not recognized as a command:
  1. Edit your `.bashrc` or `.zshrc` file to add ZAP to your PATH:
        
          export PATH=$PATH:/path/to/zap

  2. Save the file and apply changes:
         
          source ~/.bashrc  # or ~/.zshrc

***

# Configuration
## Step 1: Launch ZAP
* Navigate to Launchad and click on ZAP.It will launch ZAP.

   <img width="427" alt="Launching" src="https://github.com/user-attachments/assets/7d9a4e3e-1045-4ec4-a1b2-1803937f07f7">
* You will see the homepage of ZAP.
   <img width="1710" alt="Onee" src="https://github.com/user-attachments/assets/cc557247-d99a-4d65-94d8-bdd6a0a6349f">
* You will be asked to persist the session.Choose accordingly and click Start or just close it.
   ![Persist](https://github.com/user-attachments/assets/61430e27-47e3-4164-adb9-d5894195b1d8)
* Now you will see a list of Add-ons for update.You can update all or just update the ones you need for now or just click Cancel.
   ![Add Ons](https://github.com/user-attachments/assets/fb9e9e8b-f941-4b2a-8ce7-41b9e9e11c71)
## Step 2: Set up ZAP Proxy
* Click on the **Tools** menu and select **Options**.
   ![1 Options](https://github.com/user-attachments/assets/b594ae59-fecf-4914-aaa5-486d31568449)
* Under **Network Settings**, ensure the default proxy port is set to **8080**.

   ![2 Port](https://github.com/user-attachments/assets/6f882de8-a932-4432-9fec-62489fc0d939)

## Step 3: Configure web browser to use ZAP as a Proxy
* Open Firefox and navigate to Settings.
   ![3 Firefox](https://github.com/user-attachments/assets/3e4932ac-4d1b-41b8-9e29-123e7a334717)

* Search for Network Settings and click on Settings.
   ![4 Settings](https://github.com/user-attachments/assets/decbf838-ab91-43cb-9feb-08ad120133af)

* You can see the default is set to "Use system proxy settings".
   ![5 Port change](https://github.com/user-attachments/assets/a084e1a2-2436-45b6-a685-d79ffd3ee584)

* Now change it to "Manual proxy configuration"and enter the proxy IP.
   ![7 Changed_checked](https://github.com/user-attachments/assets/5ffc8565-27c0-4025-a9c0-74542e4b614f)
* Click on OK and apply the new settings.

# Implementation
## Step 1: Test the Proxy Setup 
* Open the web browser and browse a sample URL (e.g., https://sec.cse.csusb.edu/team1).
   ![ProUI](https://github.com/user-attachments/assets/fdd69ad8-c532-4f8b-bcc9-0894d8c6c8a0)


* Open ZAP and verify that traffic is captured in the **Sites** and **History** logs.
   ![Traffic](https://github.com/user-attachments/assets/429b2570-3d51-46c4-baed-ae3a54e81eb5)


## Step 2: Scanning Target Website

### Spider the Website:
* Open ZAP,click on Manual Explore.Paste URL of the website and click on Select to attack the website.
   ![EnterURL](https://github.com/user-attachments/assets/50e351d0-6316-4bcc-82a3-0cb1a53026ff)

* We can see ZAP crawling the website and finding all accessible pages.
   ![Crawling](https://github.com/user-attachments/assets/a531362b-370f-4166-9124-48420828249e)

* Click on Spider and we can see the below log.
   ![Spider](https://github.com/user-attachments/assets/be58e108-4768-42c4-b0dd-5736c9f45e53)

# Usage
## Step 1: Scanning
* Scanning helps identify security vulnerabilities in web applications.
* ZAP provides two main types of scanning methods.
### Passive Scanning
* Passive scanning is an automatic, non-intrusive process that analyzes HTTP traffic without interacting directly with the target application.
* Passive scanning doesn't need any explicit initiation but we can set rules.
   * Tools > Options > Passive Scanner.
   ![PassScan](https://github.com/user-attachments/assets/d5321929-9ec6-4fb3-8ea8-b11318a9ea10)


* Passive Scanning runs in the background as you browse or use the application and helps detect issues such as:
   * Weak HTTP headers (e.g., missing security headers)
   * Insecure cookie attributes
   * Information leakage in responses
* Since passive scanning doesn't send additional requests, it's a safe method for gathering preliminary information in production environments.
### Active Scanning
* Active scanning is a manual, intrusive process where OWASP ZAP sends additional requests to probe for deeper vulnerabilities. This scan method is useful for detecting high-risk issues such as:
   * SQL Injection
   * Cross-Site Scripting (XSS)
   * File inclusion vulnerabilities
* Active scanning should be used after passive scanning, especially in testing or staging environments, as it can affect the target system's performance or trigger security alerts.

* Back to ZAP, after Spider completing its task, click on "+" and click on Active Scan to initiate an active scan.
   ![ActScan](https://github.com/user-attachments/assets/bb501833-a2b8-4e5e-bf20-dc876cdfb718)

* We can see ZAP performing vulnerability tests on our website.
   ![Vulns](https://github.com/user-attachments/assets/f84323ea-3ce6-49d9-a43c-69fe68ae21a7)

### Results
* After scanning, ZAP logs any security issue in the Alerts tab.
* We can also view in detail information regarding each alert which includes level of risk and also a solution.
   ![Alerts](https://github.com/user-attachments/assets/ab7fd52d-0f3b-4053-8142-ecc7fadc3aa2)

## Step 2: Analyzing Results
### Generating a Report:
* Click on Report menu and select Generate Rep
   ![GenRep](https://github.com/user-attachments/assets/472653ea-f316-4d7e-9c7a-7c710b66af2b)
ort.
* Specify the Report Name and Directory where you want to save it.Click Generate Report.
   ![RepSave](https://github.com/user-attachments/assets/f21c26bb-ce19-4525-af08-aa728d4b49c0)
### Review Alerts:
* The report gives every possible information about the alert.
   ![Report1](https://github.com/user-attachments/assets/aea1af8b-eb18-4897-9525-a8091bd008ff)
* ZAP will categorize the vulnerabilities detected in the website.
   ![VulnCat](https://github.com/user-attachments/assets/a68d2340-ef37-4d95-a5d2-2bac0bdef577)
* It also specifies the API call that caused the vulnerability.
   ![Rep2](https://github.com/user-attachments/assets/eae7cdb0-db50-4368-a4d2-3e84d0bbea86)
* Wanna have a look how a report looks like? You can access it [here](////).
# Troubleshooting

## **Common Installation Issues**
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