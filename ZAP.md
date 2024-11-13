# **ZAP API Documentation**

**This wiki provides a guide to setting up and Testing Vulnerabilities using ZAP.**

# Contents
1. [Installation](#Installation)
2. [Configuration](#Configuration)
3. [Implementation](#Implementation)
5. [Usage](#Usage)
6. [Troubleshooting](#Troubleshooting)

# Installation

### On macOS and Windows
**1. Download the ZAP Installer**

* macOS: Visit the official [ZAP download page](https://www.zaproxy.org/download/) and select the appropriate version for your system:
   * Intel (amd64)
   * Apple Silicon (aarch64)
* Windows: Choose the correct Windows installer:
   * Windows (64-bit) Installer
   * Windows (32-bit) Installer

![win](https://github.com/user-attachments/assets/aa0165d8-8683-4a58-a182-d11c8c932f50)

# Configuration
**Setting Up a Proxy in ZAP and Configuring Firefox**

**Step 1:** Set Up Proxy in ZAP

**1. Open ZAP:** Start your ZAP machine and launch the application.

![Screenshot 2024-11-12 230822](https://github.com/user-attachments/assets/d29d4f30-c657-419b-b892-5f4cf9e63c6d)

**2.Configure Proxy Settings in ZAP:**

   * Click on the **Options** menu.

![c1](https://github.com/user-attachments/assets/1685cc84-5759-4223-b200-0f65ce05e3bb)

   * In the options window, select the **Network** tab.
   * Under the **Network** section, click on **Local Servers/Proxies**.

![c2](https://github.com/user-attachments/assets/fedb9504-3ce4-41f9-8cbf-272a4f398d02)

   * You should see a **localhost** entry with **Port 8080** (default setting). this is the proxy server ZAP will use to intercept traffic.

![c2](https://github.com/user-attachments/assets/99962d96-ad8b-4363-bca7-516f8df5c42c)


**Step 2: Explanation of IP Address and Port**
* **IP Address - 127.0.0.1:** This is the **loopback address**, commonly referred to as localhost. It refers to your own machine, meaning the proxy will only accept traffic from your computer.

* **Port 8080:** This is the port that ZAP listens on by default. You need to configure your browser to connect through this port for ZAP to intercept and analyze the traffic.

**Step 3: Configure Firefox to Use ZAP as a Proxy**
1. **Open Firefox:** Launch the Firefox browser on your machine.

![Screenshot 2024-11-13 122955](https://github.com/user-attachments/assets/3e8dc62a-e5f8-421e-91fc-be66741dfcf5)

2. **Access Network Settings:**

    * Click the **Menu** button (three horizontal lines) in the top-right corner of Firefox.
    * Go to **Settings**.

![44](https://github.com/user-attachments/assets/95fbf0a1-7c83-4319-bd6d-2275c98c7c85)

   * Scroll down to the **Network Settings** section at the bottom of the settings page, and click on **Settings**.

![41](https://github.com/user-attachments/assets/604a7e93-a177-4d97-b458-014f43c96cb1)

3. **Configure Proxy Settings:**

    * Select **Manual proxy configuration**.
    * In the **HTTP Proxy** field, enter `127.0.0.1`.
    * In the **Port** field, enter `8080` (or whatever port is configured in ZAP).
    * Ensure the **Use this proxy server for all protocols** box is checked.
Click **OK** to save the settings.

![Screenshot 2024-11-13 124606](https://github.com/user-attachments/assets/8ade4be8-4e81-4c26-9b01-7ccd3d412f37)

**Step 4: Test the Proxy Setup**

**1. Test Traffic Routing:**

   * To verify that traffic is being routed through ZAP, open a website in Firefox (e.g., I have taken http://testphp.vulnweb.com/)

![Screenshot 2024-11-13 120032](https://github.com/user-attachments/assets/57ce6a2f-0f53-436e-83b3-667e109e2681)


   * Switch to the **Sites** or **History** tab in ZAP.
If you see traffic being captured (URLs, requests, etc.), then the proxy setup is successful, and ZAP is intercepting the traffic as expected.

![61](https://github.com/user-attachments/assets/808df9e2-9771-445a-aa15-6baf2c2223c3)

# Implementation

**Setting Up Proxy Configuration**
**1.Testing Proxy Connection**
 * **Before:** Open the web browser and browse a sample URL (e.g., https://sec.cse.csusb.edu/team1).
* **After:**

**1.Test the Proxy Setup**

   * Open the web browser and browse a sample URL (e.g., https://sec.cse.csusb.edu/team1).

   ![ProUI](https://github.com/user-attachments/assets/fdd69ad8-c532-4f8b-bcc9-0894d8c6c8a0)

**Caption:** Browsing a test website to verify ZAP is capturing traffic

   * Expected Outcome: ZAP captures the web traffic and logs it under the Sites and History panels, confirming the setup is working correctly.
   ![Unt](https://github.com/user-attachments/assets/2b4739b4-0fec-4db3-9812-6f0efa1d152e)

**Caption:** ZAP capturing web traffic in the Sites and History sections

**2. Troubleshooting:** If ZAP isn’t capturing traffic, verify that the browser’s proxy settings match **localhost:8080** and that there are no VPNs or firewalls blocking the connection.

## Conducting Basic Scans
### Step 2: Scanning Target Website

### Spider the Website:
1. Open ZAP,click on Manual Explore.Paste URL of the website and click on Select to attack the website.

   ![EnterURL](https://github.com/user-attachments/assets/50e351d0-6316-4bcc-82a3-0cb1a53026ff)

**Caption:** Entering a website URL in ZAP's Manual Explore feature

2. ZAP will crawl the website and find all accessible pages.

   ![Crawling](https://github.com/user-attachments/assets/a531362b-370f-4166-9124-48420828249e)

**Caption:** ZAP crawling the website to discover accessible pages

3. Click on Spider and view the log.   

   ![spi](https://github.com/user-attachments/assets/2702059c-8918-4e39-9a58-2ecefb80ae73)

**Caption:** Viewing the log of the spidering process in ZAP

# Usage

This section details ZAP's scanning capabilities, helping you identify and analyze vulnerabilities through passive and active methods.

### Scanning for Vulnerabilities

ZAP offers two primary types of scanning methods, each serving different purposes:

> **Quick Tip:** Always start with passive scanning to avoid impacting the site’s functionality during your initial tests.

## Passive Scanning

Passive scanning automatically monitors HTTP traffic between your browser and the application, helping detect potential security issues without impacting the site’s functionality.

 **Typical Vulnerabilities Detected:**
   * **Missing Security Headers:** e.g., `X-Content-Type-Options`, `Strict-Transport-Security`.
   * **Insecure Cookies:** Cookies lacking `HttpOnly` or `Secure` flags.
   * **Information Leakage:** e.g., revealing error messages that contain stack traces.
**How to Use:**
   * Passive scanning happens automatically in the background while browsing your site. You can view the findings in the Alerts tab in ZAP.

![PassScan](https://github.com/user-attachments/assets/d5321929-9ec6-4fb3-8ea8-b11318a9ea10)

## Active Scanning

Active scanning involves ZAP sending specific, intrusive requests to the application to uncover vulnerabilities by probing deeper into the site's functionality. This is a more aggressive scanning method that can impact the site's performance, so it should be used carefully, typically after passive scanning.
**Typical Vulnerabilities Detected:**

   * **SQL Injection:** Potential injection vulnerabilities in input fields or URLs.
   * **Cross-Site Scripting (XSS):** Malicious scripts injected into web pages that can compromise users' data.
   * **File Inclusion:** Unauthorized file access that can expose sensitive files on the server.

**How to Use:**
   * After the spidering process is complete, initiate an active scan on the identified pages by clicking the **Active Scan** button.

**Caution:** Active scanning may impact site performance. Use it in staging environments, and avoid testing on live sites without permission.

   ![ActScan](https://github.com/user-attachments/assets/bb501833-a2b8-4e5e-bf20-dc876cdfb718)

* ZAP will perform vulnerability tests on the website.

# Troubleshooting
**Common Issues**
1. **For Mac Users**
* **"ZAP" Not Opening**
If you see the message "Apple could not verify ZAP is free of malware that may harm your Mac or compromise your privacy," follow these steps:

  **1.** Open **Apple Menu** > **System Settings** > **Privacy & Security**.
  **2.**  Click **Open Anyway** next to ZAP.
    
![Screenshot 2024-09-28 at 4 09 16 PM](https://github.com/user-attachments/assets/45e88dbe-4968-4d16-b10b-11bd5fe8dd19)

![Screenshot 2024-09-28 at 4 15 31 PM](https://github.com/user-attachments/assets/e710c99b-8dac-487f-b4f2-b6f074ce7a0e)

2. **For Windows Users**
* **Access Denied:** Right-click the ZAP executable and select Run as Administrator.
3. **Permission Errors:** Set Full Control for the ZAP installation folder

4. **API Key Problems:** Ensure the correct API key is set in the zap.config file:

         api.key=YOUR_API_KEY

5. **If traffic is not appearing in ZAP:**

   * Double-check your **proxy settings** in both ZAP and Firefox.
   * Ensure that **localhost (127.0.0.1)** and **Port 8080** match in both places.
   * Verify that **Firefox is using manual proxy configuration**.




