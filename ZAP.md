# **ZAP API Documentation**

This guide provides detailed instructions on setting up, configuring, implementing, and troubleshooting **ZAP API** for web application security testing. It covers all necessary steps with relevant screenshots and examples to help students understand the usage of ZAP for the class project.

## **Table of Contents**
1. [Installation](#Installation)
2. [Configuration](#Configuration)
3. [Implementation](#Implementation)
4. [Usage](#Usage)
5. [Troubleshooting](#Troubleshooting)

# **Installation**

## **Prerequisites:**

  * Download Java JDK from the official [Oracle download page](https://www.oracle.com/java/technologies/javase-downloads.html). Choose the version that corresponds to your system (e.g., Windows, macOS, Linux).
  * Install Java following the on-screen instructions.

* Open a new Command Prompt and check the Java version:

         java -version

### **Example:**

![java](https://github.com/user-attachments/assets/c8f80ec1-3e70-40bb-a7d2-784f6d7ac6b6)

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
  * Run the following command to verify the version:

        zap --version

  * This will output the version of ZAP installed, `e.g., OWASP ZAP 2.11.1`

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

## **Step 2: Saving and Analyzing Reports**

### **Generate a Report:**
  * After scanning, you can generate an **HTML** report by going to Reports > **Generate Report**.
  * Choose the format and location to **save** the file.

## **ZAP Report**

[reports/ZAP-Report-.pdf](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/blob/b97af855416b72b3d0521d51e621773f082e8d48/reports/ZAP-Report-.pdf)

### **Example:**

![gene](https://github.com/user-attachments/assets/1e59ef9c-e2d6-4177-9e08-01eae9da4944)

### **Review Alerts:**

  * ZAP will categorize the vulnerabilities found (e.g., XSS, SQL Injection) under the Alerts tab. Each alert has detailed descriptions and recommended fixes.

**Example:**

* **Fig1:** The summery of the alerts in side the report

![sq](https://github.com/user-attachments/assets/b4c1c626-bcf7-4282-980c-f958ea22efc1)

* **Fig2:** The fig represents the types of alerts, Risk level and no of instances.

![alt](https://github.com/user-attachments/assets/65e8ce7a-780a-48c9-ae87-e2bef5d0c407)

* **Fig3:** The fig represents the alert Missing click-jacking header.

![misss](https://github.com/user-attachments/assets/2db8321f-c57b-424b-8ffa-3dd703b51ee6)

## **Step 3: Viewing Results**

  * **Results:** Vulnerabilities with varying severity levels (low, medium, high, critical) are shown in the Alerts tab.
  * **Customizing the Scan Policy:** You can adjust the scan policy by enabling or disabling specific attack types.
  * You can view detailed information about each alert, including the risk level and possible exploitations.

### **Example:** 
 * Viewing Alerts of the website inside ZAP tool

![risk](https://github.com/user-attachments/assets/1045b26b-031c-4b60-a379-7acd3c4b4bb5)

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

## **Resources**

### **ZAP User Guide:**
  * The official documentation provides detailed explanations on ZAP’s features, configuration, and usage:
  * [ZAP User Guide](https://www.zaproxy.org/docs/desktop/)
### **API Documentation: ZAP has a powerful REST API for automation and integration:**

  * [ZAP API Documentation](https://www.zaproxy.org/docs/api/#introduction)


