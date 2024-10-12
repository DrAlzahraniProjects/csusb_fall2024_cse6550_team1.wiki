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
# Configuration
## Launch Burp Suite
1.  Launch Burp Suite from the Applications folder and choose "Temporary Project" from the Startup Wizard, then click "Next." 
<img width="1429" alt="Screenshot 2024-10-04 at 12 54 46 PM" src="https://github.com/user-attachments/assets/2a002186-6036-4d64-a6da-d13293e0c17f">

2.  Select "Use Burp Defaults" and click "Start Burp" to access the main dashboard with tabs like Proxy, Target, and Repeater.

<img width="1428" alt="Screenshot 2024-10-04 at 12 55 57 PM" src="https://github.com/user-attachments/assets/5869103d-605b-42b4-b6ca-107f742bfba7">

3. Select the proxy tab and turn on intercept, to intercept the HTTP request as you load the page

![Screenshot 2024-10-12 002816](https://github.com/user-attachments/assets/76a33e91-c82f-422d-aff2-0cc5ed490ce2)


# Implementation
## Capturing HTTP Requests
1. click on the open browser inside the proxy tab
![Screenshot 2024-10-12 002845](https://github.com/user-attachments/assets/9a757d1d-bbba-4d06-92d3-2070577ee74a)

2. In burp browser search with the team project url

![Screenshot 2024-10-12 002927](https://github.com/user-attachments/assets/000dd012-096a-43d9-af9a-222cd2c8a6c2)


3. Burp Suite intercepted the HTTP requests

![Screenshot 2024-10-12 002940](https://github.com/user-attachments/assets/836380e5-84d9-4628-91a8-96ca16b93e58)

4. Click Forward to allow the requests to pass through while monitoring the traffic and select http history option

![Screenshot 2024-10-12 003439](https://github.com/user-attachments/assets/9dc859d6-3490-4807-ad47-255941c5430f)



# Usage
## Using Repeater for Testing
1. Selected WebSocket request to test for vulnerabilities in a WebSocket request, send this to repeater and view the request in the repeater tab

![Screenshot 2024-10-12 005241](https://github.com/user-attachments/assets/689873b2-2b34-42b6-9a70-355831b35372)


* The request is attempting to upgrade the connection to a WebSocket.
* We focus on testing how the server responds to unexpected modifications in Host, Connection, Sec-WebSocket-Key, Sec-WebSocket-Version and Origin


2. View Request in repeater tab

![Screenshot 2024-10-12 010039](https://github.com/user-attachments/assets/6e283942-976c-4fba-acfc-fcdf2f06f03e)


3. In the Repeater tab, changed the Origin header to another domain, changed cookie header, Changed the value of Sec-WebSocket-Key, Removed Sec-WebSocket-Protocol header
* To perform the test, send the request and observe if the connection upgrade is successful or if the server denies the request

![Screenshot 2024-10-12 010136](https://github.com/user-attachments/assets/cdd62caf-5bb4-450d-a60b-e53861d405f4)

4. Response from the server will be displayed at the right side

![Screenshot 2024-10-12 005857](https://github.com/user-attachments/assets/c45389cc-463d-4b2a-9c57-642805dda3e7)

* The response we received is "Cross origin websockets not allowed", indicates that the server has protection mechanisms in place to prevent Cross-Origin WebSocket connections. It prevents WebSocket connections from unauthorized origins.
* The server is rejecting WebSocket requests that come from origins other than the expected one (in this case, http://evil.com is considered unauthorized).
* This is a form of protection against Cross-Site WebSocket Hijacking (CSWSH), ensuring that only WebSocket requests from allowed origins can establish a connection.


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