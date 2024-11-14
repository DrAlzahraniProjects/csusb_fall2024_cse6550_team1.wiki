# **ZAP API Documentation**

This guide provides detailed instructions on setting up, configuring, implementing, and troubleshooting **ZAP API** for web application security testing. It covers all necessary steps with relevant screenshots and examples to help students understand the usage of ZAP for the class project.

## **Table of Contents**
1. [Installation](#Installation)
2. [Configuration](#Configuration)
3. [Implementation](#Implementation)
4. [Usage](#Usage)
5. [Troubleshooting](#Troubleshooting)

# **Installation**

## Step 1: Downloading ZAP
**For macOS:**

  * Visit the official [ZAP download page](https://www.zaproxy.org/download/).
  * Select the appropriate version for macOS:
    * **Intel (amd64)**
    * **Apple Silicon (aarch64)**

**For Windows:**

  * Download the ZAP installer:
    * Choose the **Windows (64-bit)** or **Windows (32-bit)** installer based on your system.

### **Example:** 
![win](https://github.com/user-attachments/assets/aa0165d8-8683-4a58-a182-d11c8c932f50)

## **Step 2: Installing ZAP**
After downloading, follow the installation prompts:

  * On **macOS**, open the downloaded `.dmg` file and drag ZAP into the **Applications** folder.
  * On **Windows**, run the installer and follow the on-screen instructions to complete the installation.

# **Configuration**

## **Step 1: Setting Up ZAP Proxy**

  **1. Open ZAP:** Start the ZAP application.

### **Example:**

![Screenshot 2024-11-12 230822](https://github.com/user-attachments/assets/d29d4f30-c657-419b-b892-5f4cf9e63c6d)

  **2. Configure Proxy Settings:**

   * Go to **Options** > **Network** > **Local Servers/Proxies**.
   * Ensure that **localhost** is set with Port **8081** (default).

### **Example:**

![c2](https://github.com/user-attachments/assets/c10eeece-4eba-4d7f-bc5c-fbbc354e944d)

## **Step 2: Configuring Firefox to Use ZAP as Proxy**

  1. Open Firefox and go to **Settings > Network Settings > Manual proxy configuration**.

  2. Set the HTTP Proxy to **127.0.0.1** and Port to **8081**.

  3. Ensure the checkbox for **Use this proxy server for all protocols** is checked.

### **Example:**

![Screenshot 2024-11-13 150941](https://github.com/user-attachments/assets/8023d3c3-f349-471f-947e-9cbcaed6c9ea)

# **Implementation**
## **Step 1: Verify Proxy Setup**
  1.Open Firefox and visit a test website (e.g., https://sec.cse.csusb.edu/team1).

  2.In ZAP, go to **Sites** or **History** tab to see traffic being intercepted.

### **Example:**

![site](https://github.com/user-attachments/assets/b36e68e7-642a-40c9-87b7-330cf2badf01)

## **Step 2: Conducting Basic Scans**
### **Spidering the Website:**

  1. Open ZAP, go to **Manual Explore**, enter the URL of the website, and start crawling.

### **Example:**

![spider](https://github.com/user-attachments/assets/24889657-cce2-48d6-8bac-331ed66472ec)


### **Active Scanning:**

  1. After spidering, click the **Active Scan** button to scan for vulnerabilities on the identified pages.

### **Example:**

![active](https://github.com/user-attachments/assets/95ab782a-fa37-4837-8a6e-6c82985bf4f0)

# **Usage**

## **Step 1: Passive Scanning**
  * **Passive** scanning monitors traffic between the browser and application without impacting the site's functionality.

  * **Typical vulnerabilities detected** include:

    * Missing Security Headers
    * Insecure Cookies
    * Information Leakage

### **Example:**

![pass](https://github.com/user-attachments/assets/96e74eac-a008-479d-bca1-926246ace108)

## **Step 2: Generate Scan Report**

Once you have performed a scan (whether passive, active, or spidering), you can generate a detailed report of the findings.

### **Steps to Generate a Report:**
  1. Open **ZAP** and make sure you have completed a scan.
  2. Go to the **Report** tab on the top menu.
  3. Select **Generate HTML Report** or **Generate XML Report**, depending on your preference.
  4. Choose a location to save the report file and click **Save**.

### **Example:** 

  After generating the report, you'll receive a downloadable file that summarizes the vulnerabilities found during the scan. Here’s an example of a report that was generated:

  [Download ZAP Scan Report](https://downloads1.sejda.com/api/tasks/WRAWFUIC-202411130833/download/ZAP%20by%20Checkmarx%20Scanning%20Report.pdf?s=web-oIqvXMZ%3Db2wOYUs5G6o5M7yRJM%3DgyxlwW3xA7&d=true&_s=36)

### **Note:** 
You can use this process to create detailed security reports based on the results of your scans. The reports provide an overview of the findings and can be shared with stakeholders for further analysis.






























# **Troubleshooting**

## **Issue 1: ZAP Not Opening on macOS**
If ZAP fails to open, go to **System Preferences** > **Security & Privacy** > **Allow Anyway** under the **General** tab.

### **Example:**

![Screenshot 2024-09-28 at 4 09 16 PM](https://github.com/user-attachments/assets/45e88dbe-4968-4d16-b10b-11bd5fe8dd19)

![Screenshot 2024-09-28 at 4 15 31 PM](https://github.com/user-attachments/assets/e710c99b-8dac-487f-b4f2-b6f074ce7a0e)

## **Issue 2: ZAP Not Capturing Traffic**
  * Double-check your browser’s proxy settings:

    * Ensure `127.0.0.1` and Port `8081` are configured correctly in both Firefox and ZAP.

## **Issue 3: For Windows Users**
  * **Access Denied:** **Right-click** the ZAP executable and select **Run as Administrator**.

### **Example:**

![run](https://github.com/user-attachments/assets/4c06e2c6-1465-48de-89e4-605b991270a5)




