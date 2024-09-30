Welcome to ZAP API Documentation! 

# What is ZAP?

Zed Attack Proxy(ZAP) is world's most widely used free and open-source security scanner used to identify vulnerabilities in web applications.It simulates various attacks and helps security professionals in automation of security testing in development and deployment phases.

1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#confuguration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/ZAP#implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#troubleshooting)

# Installation

How to Install Zap: Important Steps

# **1. Download the Zap Software**
   * Go to the [Zap Official Website](https://www.zaproxy.org/download/)  to find the latest version.
   * Select the right version for your operating system:
   * For Windows, download the  `.exe` file.
   * For Mac, download the   `.dmg` file.
   * For Linux, download the relevant package (depending on your Linux distribution).

***


# **2. Install Zap**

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

# **3. Verify the Installation**

* After installing, you should verify that Zap is installed correctly:
  * Open Command Prompt (Windows) or Terminal (Mac/Linux).
  * Type the following command:

         zap --version

  * If the installation was successful, you will see a message showing the current version of Zap. This confirms that it is ready to use.

***

# **4. Ensure Your System Meets Requirements**

* **Memory:** Zap works best if your system has at least 4GB of RAM. While it can run on less, performance may be affected.
* **Python:** If you plan to write scripts with Zap or use it for automation, make sure Python 3.7 or higher is installed. You can check if Python is installed by running:

         python --version

 * If Python isn't installed, visit [Python's official website](https://www.python.org/downloads/) and download the latest version for your system.

***

# **5. **Post-Installation:** Configure Zap**

 * After installation, you’ll need to configure Zap to suit your needs. This includes:
    * Setting the correct port number **(default is 8080, but you can change it if needed)**.
    * Adding an API key for authentication if you plan to integrate with other services.
    * Configuring logging options for debugging purposes.
 * You can find instructions for configuration in the [Configuration Section](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP/_edit#configuration-of-zap).

***


# **6. **Optional: Adding Zap to PATH (Linux/Mac)****

 * If Zap is not recognized as a command after installation, you may need to manually add it to your system's PATH:
    * Edit your `.bashrc` or `.zshrc` file and add the path to Zap:

           export PATH=$PATH:/path/to/zap

    * Save the file and run `source ~/.bashrc` (or `source ~/.zshrc`) to apply the changes.

***


# **7. **Next Step: Start Using Zap****

 * Now that Zap is installed and verified, you can start using it to create automations, handle webhooks, or whatever tasks you need. If you run into issues during installation, check the [Troubleshooting Section](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/ZAP#troubleshooting) for solutions.





# Configuration
# Implementation
# Usage
# Troubleshooting
* For Mac users: **"ZAP" Not Opened**, Apple could not verify "ZAP" is free of malware that may harm your Mac or compromise your privacy.
   * Apple Menu>System Settings > Privacy & Security.
   * Click open and click Open Anyway.
   * Enter login password and click OK.
* For Windows users: **Access Denied**, ZAP might not have the necessary rights to read/write files.
   * Run as Administrator: Start > Right-Click on ZAP > Run as Administrator.
   * Navigate to the folder where ZAP is installed. Right-click on the folder > Properties > Security > Full Control.
* Support
   * If you face any other issues visit [ZAP FAQs](https://www.zaproxy.org/faq/somethings-not-working-what-should-i-do/).