# Burp Suite Community Edition
# Contents
1. [Installation](#Installation)
2. [Configuration](#Configuration)
3. [Implementation](#Implementation)
5. [Usage](#Usage)
6. [Troubleshooting](#Troubleshooting)
# Installation
  Further installation instructions can be found on the [PortSwigger website](https://portswigger.net/burp/communitydownload)
## Installing Burp Suite on Mac
1. ### Download Burp Suite
   Download the Burp Suite Community Edition from the PortSwigger website.
   ```bash
   https://portswigger.net/burp/releases/download?product=community&version=2023.x.x&type=MacOsX -O burpsuite_community_installer.sh
2. ### Run the Installer
   Run the installer script to set up Burp Suite.
   ```bash
   burpsuite_community_installer.sh
3. ### Move Burp Suite to Applications
   Move Burp Suite to the Applications folder.
   ```bash
   mv /path/to/downloaded/BurpSuite /Applications/
4. ### Delete Installer
   Remove the installer file.
   ```bash
   rm burpsuite_community_installer.sh
# Configuration
## Setting Up Burp Suite
1. ### Launch Burp Suite Run the Burp Suite app from the Applications folder.
   ```bash
   open /Applications/BurpSuite.app
2. ### Configure Browser Proxy
   * Set the browser (e.g., Chrome or Firefox) to use Burp as a proxy
     * Proxy IP:`127.0.0.1`
     * Port:`8080`
   * Install the Burp CA certificate to prevent HTTPS warnings.
3. ### Configure Extensions
   * Use the "Extender" tab to add extensions.
   * Install extensions from the BApp Store.
# Implementation
## Using Burp Suite with Docker on Mac
1. ### Set Proxy for Docker
   Configure Docker containers to use Burp Suite as a proxy.
   ```bash
   docker run -e http_proxy=http://127.0.0.1:8080 -e https_proxy=http://127.0.0.1:8080 <image_name>
2. ### Add Target to Burp Suite
   Go to the "Target" tab, add the application's URL for testing.
   ```bash
   http://your-application-url.com
3. ### Intercept Traffic
   Burp Suite intercepts traffic from the browser or Docker container. Use the "Proxy" tab to view and manipulate HTTP requests.
# Usage
1. ### Manual Testing
   * Use the "Proxy" tab to intercept requests.
   * Use the "Repeater" tab to modify and resend requests.
2. ### Saving Projects
   * Save project data to the following path:
   ```bash
   /Users/<YourUsername>/BurpSuiteProjects/
3. ### Logging
   Export logs for further analysis from the "Logger" tab.
   ```bash
   Export -> Select file format (XML/HTML)
# Troubleshooting
1. ### Traffic Not Captured
   * Verify browser proxy settings `127.0.0.1:8080`.
   * Ensure Burp's "Intercept" is enabled.
   * Check if the Burp CA certificate is installed.
2. ### Unable to Launch Burp Suite
   * Verify Java is installed.
   ```bash
   java -version
3. ### If not installed, use Homebrew to install Java:
   ```bash
   brew install openjdk
4. ### Run Burp Suite:
   ```bash
   open -a "Burp Suite"
5. ### High CPU Usage
   * Reduce threads in Burp Suite settings:
     * Go to Settings > Project Options > Connections > Reduce threads.