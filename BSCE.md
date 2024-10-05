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
## Launch Burp Suite
1.  Launch Burp Suite from the Applications folder and choose "Temporary Project" from the Startup Wizard, then click "Next." 
<img width="1429" alt="Screenshot 2024-10-04 at 12 54 46 PM" src="https://github.com/user-attachments/assets/2a002186-6036-4d64-a6da-d13293e0c17f">

2.  Select "Use Burp Defaults" and click "Start Burp" to access the main dashboard with tabs like Proxy, Target, and Repeater.

<img width="1428" alt="Screenshot 2024-10-04 at 12 55 57 PM" src="https://github.com/user-attachments/assets/5869103d-605b-42b4-b6ca-107f742bfba7">

## Setting Up the Proxy
1. Go to the Proxy tab in Burp Suite, ensure that Intercept is On
<img width="1427" alt="Screenshot 2024-10-04 at 1 09 25 PM" src="https://github.com/user-attachments/assets/b980471b-3252-4a86-9813-67a368da115d">

2. Under the Options tab, verify the proxy listener is set to 127.0.0.1:8080 to capture traffic between your browser and the web server. This enables Burp Suite to intercept and modify HTTP/HTTPS requests.
<img width="1427" alt="Screenshot 2024-10-04 at 1 10 13 PM" src="https://github.com/user-attachments/assets/56ba0887-3ba1-4c5e-9bff-5f0c9558c2d0">

## Configuring Browser Proxy
1. Open your browser's proxy settings and configure the HTTP Proxy to 127.0.0.1 and Port to 8080.
<img width="1426" alt="Screenshot 2024-10-04 at 1 16 42 PM" src="https://github.com/user-attachments/assets/b4857733-cbc9-4bc2-8062-ff5619ecc104"> 
<img width="1424" alt="Screenshot 2024-10-04 at 5 51 02 PM" src="https://github.com/user-attachments/assets/8a996430-1da9-43bd-82a4-b451dc4fe363">

# Implementation
## Installing Burp's CA Certificate
1. Download the Burp CA Certificate from the Proxy tab in Burp Suite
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