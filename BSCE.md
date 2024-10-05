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
<img width="1432" alt="Screenshot 2024-10-04 at 9 15 00 PM" src="https://github.com/user-attachments/assets/11fce5ba-e4d4-4cc4-896a-6e05f7de210d">

2. Download certificate in DER format

<img width="1432" alt="Screenshot 2024-10-04 at 9 18 45 PM" src="https://github.com/user-attachments/assets/fd6ae1b5-5f09-40ae-a077-6cccb380c1a6"><br>

3. install it in your browser's certificate manager<br>

<img width="1353" alt="Screenshot 2024-10-04 at 9 34 25 PM" src="https://github.com/user-attachments/assets/c9c455cb-c095-468c-bf32-00b37c9fa4fa"><br>

* In the Authorities tab, click Import, select the downloaded Burp CA Certificate, and choose Trust this certificate for identifying websites.<br>

<img width="1353" alt="Screenshot 2024-10-04 at 9 38 18 PM" src="https://github.com/user-attachments/assets/3f4aef55-d7fc-4b0e-9906-a676b9d8b1f6">


# Usage
## Intercept HTTP Requests
1. Navigate to a vulnerable website while Burp Suite is running and your browser is set to use Burp as a proxy.
2. View Intercepted Requests
* In Burp Suite, confirm the Proxy tab is active. Select the Intercept sub-tab. You should see a list of intercepted HTTP requests.
<img width="1353" alt="Screenshot 2024-10-04 at 9 40 13 PM" src="https://github.com/user-attachments/assets/c7b46512-4e7f-4fdd-8e53-0f7d9a8ab7c9">

## Send Requests to the Repeater
1. Select an intercepted HTTP request in the Proxy tab, right-click to choose Send to Repeater, then view and modify the request in the Repeater tab for further analysis.
<img width="1353" alt="Screenshot 2024-10-04 at 9 42 00 PM" src="https://github.com/user-attachments/assets/32078999-2b3c-48b5-bbc0-4361ad08f2b0">

## Modifying and Resending a Request
1. In the Repeater tab, locate the HTTP request to modify. Adjust parameters, headers, or the HTTP method as needed
<img width="1353" alt="Screenshot 2024-10-04 at 9 43 09 PM" src="https://github.com/user-attachments/assets/8a1e6b8d-8fd2-4d75-81d4-d652f7ac3ace"><br>

2. After making your modifications, click the Send button located on the right side of the request panel. The server's response will appear in the Response section, showing the status code, headers, and body.<br>

<img width="1353" alt="Screenshot 2024-10-04 at 9 45 44 PM" src="https://github.com/user-attachments/assets/0ea52e95-82ca-4f21-b1bc-ecb70ed0e3f5"><br>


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