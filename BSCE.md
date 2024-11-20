# Burp Suite Community Edition
This guide provides detailed instructions on installing, setting up, configuring, implementing, and troubleshooting Burp Suite API for web application security testing of this project. It covers all necessary steps, including how to interact with Burp Suite's API for automated testing and vulnerability scanning, with relevant screenshots and examples.

# Contents
1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/BSCE#Installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/BSCE#Configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/BSCE#Implementation)
5. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/BSCE#Usage)
6. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/BSCE#Troubleshooting)

***

# Installation
  Further installation instructions can be found on the [PortSwigger website](https://portswigger.net/burp/communitydownload)
## Installing Burp Suite on Mac
* ### Step 1: Download Burp Suite
Download the Burp Suite Community Edition from the PortSwigger website.
```bash
https://portswigger.net/burp/communitydownload
```

* ###  Step 2: Run the installer script to set up Burp Suite:
Run the installer script to set up Burp Suite.
```bash
burpsuite_community_installer.sh
```
***

# Configuration
## Launch Burp Suite
* ### Step 1: Launch Burp Suite from the Applications folder and choose "Temporary Project" to create a new project session. 
<img width="1429" alt="Screenshot 2024-10-04 at 12 54 46 PM" src="https://github.com/user-attachments/assets/2a002186-6036-4d64-a6da-d13293e0c17f">

* ### Step 2:  Select "Use Burp Defaults" and click "Start Burp." This will open the main dashboard, where tabs like Proxy, Target, and Repeater are accessible.

<img width="1428" alt="Screenshot 2024-10-04 at 12 55 57 PM" src="https://github.com/user-attachments/assets/5869103d-605b-42b4-b6ca-107f742bfba7">

* ### Step 3: Go to the Proxy tab and turn on "Intercept" mode to capture and view HTTP requests as you load pages.

![Screenshot 2024-10-12 002816](https://github.com/user-attachments/assets/76a33e91-c82f-422d-aff2-0cc5ed490ce2)

***

# Implementation
## Capturing HTTP Requests
* ### Step 1: Set Up the Intercept
In the Proxy tab, click "Open Browser" to launch Burp's browser and begin intercepting requests.
![Screenshot 2024-10-12 002845](https://github.com/user-attachments/assets/9a757d1d-bbba-4d06-92d3-2070577ee74a)

* ### Step 2: Capture Team Project URL Requests
Enter the team project URL in Burp's browser to see the intercepted HTTP requests.

![Screenshot 2024-10-12 002927](https://github.com/user-attachments/assets/000dd012-096a-43d9-af9a-222cd2c8a6c2)


* ### Step 3: Forward and Monitor Requests
In the Proxy tab, click "Forward" to pass through requests, and use "HTTP history" to monitor all HTTP traffic.

![Screenshot 2024-10-12 002940](https://github.com/user-attachments/assets/836380e5-84d9-4628-91a8-96ca16b93e58)

* ### Step 4: Click Forward to allow the requests to pass through while monitoring the traffic and select http history option

![Screenshot 2024-10-12 003439](https://github.com/user-attachments/assets/9dc859d6-3490-4807-ad47-255941c5430f)

***

# Usage
## Using Repeater for Testing WebSocket Vulnerabilities
* ### Step 1: Select a WebSocket request to test for vulnerabilities by sending it to the Repeater tab.

![Screenshot 2024-10-12 005241](https://github.com/user-attachments/assets/689873b2-2b34-42b6-9a70-355831b35372)


* The request is attempting to upgrade the connection to a WebSocket.
* We focus on testing how the server responds to unexpected modifications in Host, Connection, Sec-WebSocket-Key, Sec-WebSocket-Version and Origin


* ### Step 2: In Repeater, modify headers:
* Origin Header: Changing this header helps test if the server restricts connections based on the origin, enhancing security against CSWSH.
* Sec-WebSocket-Key: Altering this key tests if the server verifies requests, which prevents unauthorized access.
* Sec-WebSocket-Protocol: Removing this tests server response to missing protocols, identifying if protocol validation is enforced.

![Screenshot 2024-10-12 010039](https://github.com/user-attachments/assets/6e283942-976c-4fba-acfc-fcdf2f06f03e)


* ### Step 3: Click "Send" to observe server response and verify if connections from unauthorized origins are blocked.

![Screenshot 2024-10-12 010136](https://github.com/user-attachments/assets/7b26ebd1-4d76-4e4a-81f6-f2304d1b7924)

* ### Step 4: Response from the server will be displayed at the right side

![Screenshot 2024-10-12 005857](https://github.com/user-attachments/assets/c45389cc-463d-4b2a-9c57-642805dda3e7)

* The response we received is "Cross origin websockets not allowed", It prevents WebSocket connections from unauthorized origins
* The server is blocking WebSocket requests from any origins that aren't the anticipated one.
* This is a form of protection against Cross-Site WebSocket Hijacking (CSWSH), ensuring that only WebSocket requests from allowed origins can establish a connection

* ### Step 5: Original request response

![Screenshot 2024-10-12 010234](https://github.com/user-attachments/assets/c25654bb-461d-4410-9298-50e33f976e87)

***

# Troubleshooting
1. ### Unable to Launch Burp Suite
   * Verify Java is installed.
   ```bash
   java -version

2. ### SSL/TLS Certificate Error
* If you encounter SSL/TLS certificate errors, ensure Burp Suite's certificate is installed in your browser.
* Go to Proxy > Options > Import / export CA Certificate, and follow the instructions.

3. ### High CPU Usage
   * Reduce threads in Burp Suite settings:
     * Go to Settings > Project Options > Connections > Reduce threads.

***