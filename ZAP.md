Welcome to ZAP API Documentation! 

# What is ZAP?

Zed Attack Proxy(ZAP) is world's most widely used free and open-source security scanner used to identify vulnerabilities in web applications.It simulates various attacks and helps security professionals in automation of security testing in development and deployment phases.

1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#troubleshooting)

# Installation

### On Mac OS

* Visit the official [ZAP download](https://www.zaproxy.org) page.
* You'll see two variants for Mac OS and choose whichever suits your system.
  * Intel-  amd64
  * Apple Silicon - aarch64
* If you're not sure about your system just follow the instructions in [Mac OS Support](https://support.apple.com/en-us/116943#:~:text=On%20Mac%20computers%20with%20Apple,name%20of%20an%20Intel%20processor.)
* Click on download button to download the .dmg file
* After the completion of download double click on the .dmg file.
* Drag the ZAP icon into the applications folder in the same window.
* Open finder and go to the applications folder.
* Double-click on the ZAP icon to launch it.
* At this point you might face some common issues.Visit [Troubleshooting](https://github.com/adinasurya/Practice/wiki/ZAP#troubleshooting) to resolve them.
* ZAP is installed successfully in your system.

### On Windows OS
* Visit the official [ZAP download](https://www.zaproxy.org) page.
* You'll see two variants for Mac OS and choose whichever suits your system.
  * Windows(64) Installer
  * Windows(32) Installer
* Click the download button to download an executable file like ZAP_Version_windows.exe.
* After the completion of download navigate to downloads folder double click on the .exe file.
* You can see the ZAP preparing install4Wizard for setup process.
* Now go to Start Menu > Search ZAP > Click Enter to launch it.
* You will see the Welcome page of page.
* ZAP is installed successfully in your system.

## **Download the Zap Software**
   * Go to the [Zap Official Website](https://www.zaproxy.org/download/)  to find the latest version.
   * Select the right version for your operating system:
   * For Windows, download the  `.exe` file.
   * For Mac, download the   `.dmg` file.
   * For Linux, download the relevant package (depending on your Linux distribution).

***


##  **Install Zap**

* Windows:
   * Double-click the `.exe` file you downloaded.
   * Follow the on-screen instructions to complete the installation. It will guide you through default or custom settings.
* Mac:
   * Open the `.dmg` file.
   * Drag the Zap icon into your Applications folder.
   * At this point you might face some errors.Visit [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#troubleshooting) to resolve them.
* ZAP is installed successfully in your system.You can verify by running the below command:
``` 
zap --version
```
   * Zap is now installed and ready to use.
* Linux:
 * Open the terminal and use the package manager for your distribution. Run the appropriate command
   * For Debian/Ubuntu-based systems:

         sudo apt install zap

   * For RedHat/Fedora-based systems:

         sudo yum install zap

  *  This will install Zap and any required dependencies.

***

## **Verify the Installation**

* After installing, you should verify that Zap is installed correctly:
  * Open Command Prompt (Windows) or Terminal (Mac/Linux).
  * Type the following command:

         zap --version

  * If the installation was successful, you will see a message showing the current version of Zap. This confirms that it is ready to use.

***

## **Ensure Your System Meets Requirements**

* **Memory:** Zap works best if your system has at least 4GB of RAM. While it can run on less, performance may be affected.
* **Python:** If you plan to write scripts with Zap or use it for automation, make sure Python 3.7 or higher is installed. You can check if Python is installed by running:

         python --version

 * If Python isn't installed, visit [Python's official website](https://www.python.org/downloads/) and download the latest version for your system.

***

## **Post-Installation: Configure Zap**

 * After installation, you’ll need to configure Zap to suit your needs. This includes:
    * Setting the correct port number **(default is 8080, but you can change it if needed)**.
    * Adding an API key for authentication if you plan to integrate with other services.
    * Configuring logging options for debugging purposes.
 * You can find instructions for configuration in the [Configuration Section](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP/_edit#configuration-of-zap).

***


## **Optional: Adding Zap to PATH (Linux/Mac)**

 * If Zap is not recognized as a command after installation, you may need to manually add it to your system's PATH:
    * Edit your `.bashrc` or `.zshrc` file and add the path to Zap:

           export PATH=$PATH:/path/to/zap

    * Save the file and run `source ~/.bashrc` (or `source ~/.zshrc`) to apply the changes.

***


## **Next Step: Start Using Zap**

 * Now that Zap is installed and verified, you can start using it to create automations, handle webhooks, or whatever tasks you need. If you run into issues during installation, check the [Troubleshooting Section](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#troubleshooting) for solutions.



# Configuration
This guide covers essential configuration steps for Zap, including setting up the API key, port, logging, webhooks, and resetting configurations.

**API Key Setup**
To enable API access, generate an API key from the Zap UI or retrieve it from the Zap API Documentation.

 * Configuration in `zap.config`:

   * **Windows**: `C:\Program Files\Zap\config\zap.config`
   * **Linux/Mac:**` /etc/zap/zap.config`
   * Add the API key:

            api.key=YOUR_API_KEY


# Implementation
# Usage
# Troubleshooting

## Common Installation Issues
   * For Mac users: **"ZAP" Not Opened**, Apple could not verify "ZAP" is free of malware that may harm your Mac or compromise your privacy.
       * Apple Menu>System Settings > Privacy & Security.
       * Click open and click Open Anyway.
       * Enter login password and click OK.
   * For Windows users: **Access Denied**, ZAP might not have the necessary rights to read/write files.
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
  **Python Version**
   * If you receive an error about Python, update to Python 3.7+ from [python.org](https://www.python.org/downloads/) and verify:

                python --version


## **Connection Issues**
  **API Key Problems**
   * Ensure the API key in `zap.config` is correct:

                 api.key=YOUR_API_KEY

 **Port Conflicts**
* If another service is using Zap’s default port (8080), check for conflicts:

                 sudo lsof -i :8080   # Linux/Mac
                 netstat -ano | find "8080"   # Windows

* Change the port in `zap.config`:

                 server.port=NEW_PORT

 **Firewall Blocking**
* Ensure your firewall allows traffic on Zap’s port. For Linux:

                  sudo ufw allow 8080

## Automation and Webhooks
 **Automation Not Working**
 * Check that automations are correctly set up:


                  zap.add_automation(
                    trigger="message_received",
                    action="reply",
                    message="Hello!"
                  )

 **Webhook Integration**
* Ensure webhook URL and event are correctly specified:

                  zap webhook --url "https://yourservice.com/hook" --event "message_sent"

## Performance Issues
 **Zap Running Slow or Crashing**
 * Ensure your system has at least 4GB of RAM. Close unnecessary programs.
 **High CPU Usage**
 * Monitor CPU usage:
    * Linux/Mac: Use `top` or `htop`.
    * Windows: Use Task Manager `(Ctrl + Shift + Esc)`.

## Logs for Error Diagnosis
 **Access Logs**
 * Find logs here:
    * **Windows:** `C:\Program Files\Zap\logs\zap.log`
    * **Linux/Mac:** `/var/log/zap.log`

 **View Logs in Real-Time**
 * Monitor logs:

             tail -f /var/log/zap.log    # Linux/Mac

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
   * For more help, visit the [ZAP API Troubleshoot](https://www.zaproxy.org/docs/api/#troubleshooting)

**Support**
   * If you face any other issues visit [ZAP FAQs](https://www.zaproxy.org/faq/somethings-not-working-what-should-i-do/).