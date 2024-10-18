Welcome to ZAP API documentation! 

# What is ZAP?

Zed attack proxy(ZAP) is world's most widely used free and open-source security scanner used to identify vulnerabilities in web applications.It simulates various attacks and helps security professionals in automation of security testing in development and deployment phases.

1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#troubleshooting)

# Installation

### On MacOS

* Visit the official [ZAP download](https://www.zaproxy.org) page.
* You'll see two variants for Mac OS and choose whichever suits your system.
  * Intel-  amd64
  * Apple Silicon - aarch64
* If you're not sure about your system just follow the instructions in [Mac OS Support](https://support.apple.com/en-us/116943#:~:text=On%20Mac%20computers%20with%20Apple,name%20of%20an%20Intel%20processor).
* Click on download button to download the `.dmg` file
* After the completion of download double click on the `.dmg` file.
* Drag the ZAP icon into the applications folder in the same window.
* Open finder and go to the applications folder.
* Double-click on the ZAP icon to launch it.
* At this point you might face some common issues.Visit [Troubleshooting](https://github.com/adinasurya/Practice/wiki/ZAP#troubleshooting) to resolve them.
* ZAP is installed successfully in your system.

### On Windows
* Visit the official [ZAP download](https://www.zaproxy.org) page.
* You'll see two variants for Mac OS and choose whichever suits your system.
  * Windows(64) Installer
  * Windows(32) Installer

![Screenshot 2024-10-14 120342](https://github.com/user-attachments/assets/cdc87565-2fba-441b-a9fd-8a1c69ea163c)

* Click the download button to download an executable file like ZAP_Version_windows`.exe.`
* After the completion of download navigate to downloads folder double click on the `.exe` file.
* You can see the ZAP preparing install4Wizard for setup process.
* Now go to Start Menu > Search ZAP > Click Enter to launch it.
* You will see the Welcome page of ZAP.
* ZAP is installed successfully in your system.


### On Linux

**Update System Packages**

Update your system to ensure all packages are up to date:

             sudo apt update && sudo apt upgrade -y


**Install Java**

Zap requires Java. Install it if not already installed:

              sudo apt install default-jre -y && java -version


**Download Zap**

Download the latest version of Zap:

               wget https://github.com/zaproxy/zaproxy/releases/download/v<version>/ZAP_<version>_Linux.tar.gz


Replace `<version>` with the actual latest version number (e.g., `2.13.0`).

**Extract and Move**

Extract the downloaded file and move it to `/opt` for easy access:


                tar -xvzf ZAP_<version>_Linux.tar.gz && sudo mv ZAP_<version> /opt/ZAP


**Run Zap**

To start Zap, navigate to the installation directory and run the script:


                 cd /opt/ZAP && ./zap.sh

For additional details, refer to the [Zap Download Page](https://www.zaproxy.org/download/).




***

### **Verify the Installation**

* After installing, you should verify that Zap is installed correctly:
  * Open Command Prompt **(Windows)** or Terminal **(Mac/Linux)**.
  * Type the following command:

         zap --version

  * If the installation was successful, you will see a message showing the current version of Zap. This confirms that it is ready to use.

***

### **Ensure Your System Meets Requirements**

* **Memory:** Zap works best if your system has at least **4GB of RAM**. While it can run on less, performance may be affected.
* **Python:** If you plan to write scripts with Zap or use it for automation, make sure `Python 3.7` or higher is installed. You can check if Python is installed by running:

         python --version

 * If Python isn't installed, visit [Python's official website](https://www.python.org/downloads/) and download the latest version for your system.

![Screenshot 2024-10-17 225545](https://github.com/user-attachments/assets/ebd1f0bf-0e21-4b23-9aa1-d6b074582437)


***

### **Optional: Adding Zap to PATH (Linux/Mac)**

 * If Zap is not recognized as a command after installation, you may need to manually add it to your system's PATH:
    * Edit your `.bashrc` or `.zshrc` file and add the path to Zap:

           export PATH=$PATH:/path/to/zap

    * Save the file and run `source ~/.bashrc` (or `source ~/.zshrc`) to apply the changes.

***


### **Start Using Zap**

 * Now that Zap is installed and verified, you can start using it to create automations, handle webhooks, or whatever tasks you need. If you run into issues during installation, check the [Troubleshooting Section](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#troubleshooting) for solutions.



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
* Click on Tools menu and select Options.
   ![1 Options](https://github.com/user-attachments/assets/b594ae59-fecf-4914-aaa5-486d31568449)
* Under Network settings, click on Local Servers/Proxies and make sure that the default proxy port is set.Here we use 8080.

   ![2 Port](https://github.com/user-attachments/assets/6f882de8-a932-4432-9fec-62489fc0d939)

## Step 3: Configure web browser to use ZAP as a Proxy
* Open Firefox and open settings.
   ![3 Firefox](https://github.com/user-attachments/assets/3e4932ac-4d1b-41b8-9e29-123e7a334717)

* Search for Network Settings and click on Settings.
   ![4 Settings](https://github.com/user-attachments/assets/decbf838-ab91-43cb-9feb-08ad120133af)

* You can see the default is set to "Use system proxy settings".
   ![5 Port change](https://github.com/user-attachments/assets/a084e1a2-2436-45b6-a685-d79ffd3ee584)

* Now change it to "Manual proxy configuration"and enter the proxy IP.
   ![7 Changed_checked](https://github.com/user-attachments/assets/5ffc8565-27c0-4025-a9c0-74542e4b614f)
* Don't forget to take a note of entered Proxy IP.
* Check the box that says: Also use this proxy for HTTPS.
* Click on OK and apply the new settings.

# Implementation
## Step 1: Test the Proxy Setup 
* Open Firefox, enter URL of a website as a sample to check whether the traffic is routed through ZAP.Here we used [http://testfire.net/](http://testfire.net/).
   ![8 Website](https://github.com/user-attachments/assets/4abc2986-db64-4c04-b5be-c4c075e5d430)


* Open ZAP and you can see that the traffic is captured in Sites and History log.
   ![9 ZAPsite](https://github.com/user-attachments/assets/a54e1246-beaa-4d30-b959-f084902f5fae)

## Step 2: Scanning Target Website

### Spider the Website:
* Open ZAP,click on Automated Scan.Paste the URL of our website and click on Attack to attack the website.
   ![11 URLChecked](https://github.com/user-attachments/assets/af06ae7a-64da-4dd0-93e0-1d4bee230b22)


* We can see ZAP crawling the website and finding all accessible pages.
   ![14 Active Scan](https://github.com/user-attachments/assets/99ee46f4-76b4-4031-95da-2d194a01413a)

* Click on Spider and we can see the below log.
   <img width="1710" alt="Screenshot 2024-10-04 at 11 24 10 PM" src="https://github.com/user-attachments/assets/cdd9a24e-3ba0-40e5-9d07-deb6e0a84044">

# Usage
## Step 1: Scanning
* Scanning helps identify security vulnerabilities in web applications.
* ZAP provides two main types of scanning methods.
### Passive Scanning
* Passive scanning is an automatic, non-intrusive process that analyzes HTTP traffic without interacting directly with the target application.
* Passive scanning doesn't need any explicit initiation but we can set rules.
   * Tools > Options > Passive Scanner.
   <img width="753" alt="Passive Scanner" src="https://github.com/user-attachments/assets/8dda70d4-7d91-46bf-8d52-35b004f4c597">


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
   <img width="1710" alt="Screenshot 2024-10-04 at 11 28 28 PM" src="https://github.com/user-attachments/assets/ac3679d8-7ede-45ea-b641-a92bd3a79d80">

* We can see ZAP performing vulnerability tests on our website.
   <img width="1710" alt="Screenshot 2024-10-04 at 11 34 48 PM" src="https://github.com/user-attachments/assets/328152c2-3a17-4576-ac41-c9faa93977c5">

### Results
* After scanning, ZAP logs any security issue in the Alerts tab.
* We can also view in detail information regarding each alert which includes level of risk and also a solution.

   <img width="1709" alt="Screenshot 2024-10-04 at 11 41 43 PM" src="https://github.com/user-attachments/assets/836df6b1-f104-42a8-a54e-347a4a0a2f50">

## Step 2: Analyzing Results
### Generating a Report:
* Click on Report menu and select Generate Report.
   ![Screenshot 2024-10-04 at 7 56 16 PM](https://github.com/user-attachments/assets/546e4b99-2521-402d-8f8a-ce9957ff4b06)

* Specify the Report Name and Directory where you want to save it.Click Generate Report.
   ![Report Labelled](https://github.com/user-attachments/assets/68fbe239-a224-425d-b056-be909bb21d0e)


### Review Alerts:
* The report gives every possible information about the alert.
   <img width="910" alt="Screenshot 2024-10-05 at 12 01 43 AM" src="https://github.com/user-attachments/assets/abb1f139-0f08-494b-9cbb-9864a5b74d47">

* ZAP will categorize the vulnerabilities detected in the website.
   <img width="1709" alt="Screenshot 2024-10-04 at 11 41 43 PM" src="https://github.com/user-attachments/assets/836df6b1-f104-42a8-a54e-347a4a0a2f50">
* It also specifies the API call that caused the vulnerability.
   <img width="911" alt="Screenshot 2024-10-05 at 12 02 37 AM" src="https://github.com/user-attachments/assets/ea3620f6-2a1f-49b5-b7d2-bdef7931b4fc">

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