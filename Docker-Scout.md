## Docker Scout Documentation

Docker Scout is a powerful security tool integrated into Docker that empowers developers to identify vulnerabilities, analyze dependencies, and follow best practices in Docker images. By seamlessly integrating with the Docker CLI, Docker Scout enables automated security checks that fit directly into development workflows, ensuring applications are secure and optimized.

### Key Features of Docker Scout
1. **Vulnerability Scanning**: Analyze Docker images for known vulnerabilities across OS packages and open-source dependencies.
2. **Dependency Analysis**: Gain visibility into direct and transitive dependencies, reducing the attack surface.
3. **Compliance and Optimization**: Identify unused dependencies, outdated packages, and recommend base image improvements.
4. **CI/CD Integration**: Automate security checks as part of your continuous integration and deployment processes.

This documentation provides a comprehensive guide to installing, configuring, and using Docker Scout within the context of our class project. You will learn how to:
- Analyze project images for vulnerabilities and compliance.
- Optimize image size and performance.
- Incorporate Docker Scout into your CI/CD pipelines.
- Troubleshoot common issues during development.

By leveraging Docker Scout, our class project ensures secure and reliable containerized applications, meeting modern development standards.

# Table of Contents
1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Docker-Scout/#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Docker-Scout/#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Docker-Scout/#implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Docker-Scout/#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Docker-Scout/#troubleshooting)

---


## Installation
This section provides step-by-step instructions for installing Docker Scout in your environment, including pre-requisites and installation procedures.
* Docker Scout can be easily installed using Docker's CLI or Docker Desktop. Below are the steps tailored for Windows, macOS, and Linux.

### * Pre-requisites
Ensure that Docker Desktop is installed on your system. Docker Scout is integrated as part of Docker Desktop version X.X or later. You can verify your Docker version using:
```bash
docker --version
```
<img width="524" alt="Screenshot 2024-11-08 234049" src="https://github.com/user-attachments/assets/0b3114bd-c519-4769-b1a1-069b142e1ab0">


### Platform-Specific Installation Instructions

#### * Windows
1. **Verify System Requirements**:
   - **Operating System**: Windows 10 (Build 15063 or later) or Windows 11.
   - **Virtualization**: WSL 2 must be enabled.
   - **Processor Architecture**: 64-bit systems only.

2. **Install WSL 2**:
   ```bash
   wsl --install
   ```
   Set WSL 2 as the default:
   ```bash
   wsl --set-default-version 2
   ```
   Restart your system if prompted.
> Docker Desktop uses WSL 2 to run Linux-based containers on Windows. It provides a full Linux kernel for better performance and compatibility. Without WSL 2, Docker wouldn't function properly as WSL 1 lacks the required features.
3. **Install Docker Desktop**:
   - Download Docker Desktop from [Docker’s website](http://bit.ly/411wjEN).
   - Run the installer and enable **WSL 2 Integration** during setup.

4. **Verify Installation**:
   ```bash
   docker --version
   docker run hello-world
   docker scout --help
   ```



#### * macOS
1. **Verify System Requirements**:
   - Supported macOS Versions: Mojave (10.14) or later.
   - Processor: Intel or Apple Silicon.

2. **Install Docker Desktop**:
   - Download the `.dmg` file from [Docker Desktop for macOS](https://shorturl.at/G1WGW).
   - Drag the Docker icon to the Applications folder and complete the setup.

3. **Verify Installation**:
   ```bash
   docker --version
   docker run hello-world
   docker scout --help
   ```



#### * Linux
1. **Update System and Install Dependencies**:
   ```bash
   sudo apt update && sudo apt upgrade
   sudo apt install apt-transport-https ca-certificates curl software-properties-common
   ```

2. **Add Docker’s GPG Key and Repository**:
   ```bash
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
   sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
   ```

3. **Install Docker**:
   ```bash
   sudo apt install docker-ce
   sudo usermod -aG docker $USER
   ```

4. **Verify Installation**:
   ```bash
   docker --version
   docker run hello-world
   docker scout --help
   ```



### Installing Docker Scout
1. If you are using Docker Desktop, Docker Scout comes pre-installed. You can activate it by enabling the relevant features in Docker Desktop settings.  
<img width="962" alt="Screenshot 2024-10-14 133539" src="https://github.com/user-attachments/assets/533bc340-6169-4422-8807-bd55c4819841">
  
 
2. For CLI-based installation:
   ```bash
   docker scout install
   ```

3. **Verify Installation**:
   ```bash
   docker scout --help
   ```
<img width="675" alt="Screenshot 2024-11-09 002242" src="https://github.com/user-attachments/assets/fa0da2fd-792e-4cc0-bac9-4756e053b9e0">



### Test Docker Scout Installation
To verify Docker Scout works with your class project:
```bash
docker scout cves team1_app:latest
```

> **Note**: Ensure that your Docker is up to date to use the latest features of Docker Scout.

---

## Configuration
This section will walk you through setting up Docker Scout in your environment, including necessary configurations and system adjustments.
* Before using Docker Scout, some basic configurations are required to ensure seamless integration with your project. This section covers environment variables and advanced configurations.



### Configuring Environment Variables

Docker Scout allows customization of its behavior through environment variables. Below are some commonly used variables and their application in the class project:

1. **Set a Timeout for Scans**:
   - Increase the timeout for large images:
     ```bash
     export DOCKER_SCOUT_TIMEOUT=60
     ```

2. **Specify the Image to Analyze**:
   - To avoid specifying the image name repeatedly, set it as an environment variable:
     ```bash
     export DOCKER_SCOUT_IMAGE=csusb-team1-repo/project-image:latest
     ```

3. **Enable Debugging Mode (Optional)**:
   - If you encounter issues, enable debug mode to see detailed logs:
     ```bash
     export DOCKER_SCOUT_DEBUG=true
     ```

4. **List Current Configuration**:
   - Verify all active environment variables for Docker Scout:
     ```bash
     docker scout config --list
     ```
![Screenshot 2024-11-22 223403](https://github.com/user-attachments/assets/6ecdd5e3-88cc-4c0b-94ed-3eef1be8ebd9)



### Advanced Configurations
In this section, you’ll explore advanced configuration options for Docker Scout, enabling customization for specific workflows and use cases
* Docker Scout supports advanced features like Software Bill of Materials (SBOM) and provenance tracking. Below are configurations relevant to the class project:

1. **Enable SBOM and Provenance Tracking**:
   - When building images, include SBOM data for enhanced security auditing:
     ```bash
     docker build --provenance=true --sbom=true -t csusb-team1-repo/project-image:latest .
     ```
   - This command generates an SBOM file during the image build process.

2. **Set Local Cache Options**:
   - Configure the format and directory for the SBOM cache:
     ```bash
     export DOCKER_SCOUT_CACHE_FORMAT=oci
     export DOCKER_SCOUT_CACHE_DIR=~/.docker-scout-cache
     ```

3. **Offline Mode (Optional)**:
   - To analyze images without connecting to the registry, enable offline mode:
     ```bash
     export DOCKER_SCOUT_OFFLINE=true
     ```

4. **Authenticate with the Docker Scout Backend**:
   - For enhanced features, provide your Docker Hub credentials:
     ```bash
     export DOCKER_SCOUT_HUB_USER=<your-docker-hub-username>
     export DOCKER_SCOUT_HUB_PASSWORD=<your-docker-hub-password>
     ```



### Testing the Configuration

After setting up environment variables, test the configuration:

1. **Analyze the Class Project Image**:
   ```bash
   docker scout cves team1_app:latest
   ```
 
![Screenshot 2024-11-22 224304](https://github.com/user-attachments/assets/2bdb74cb-1794-47cf-8597-1c957f395da4)


2. **List Vulnerabilities**:
   ```bash
   docker scout cves team1_app:latest
   ```

![Screenshot 2024-11-22 224834](https://github.com/user-attachments/assets/ec4a5b74-e510-4147-8a31-c8e85f8d299f)


* **Configure Docker** (optional, for better Docker Scout integration)
   * Increase Memory Limits: If Docker Scout is scanning large images, ensure Docker has sufficient memory by increasing the memory limit in the Docker settings.
   *Go to Docker Desktop > Settings > Resources > Memory and adjust accordingly
---

## Implementation
This section demonstrates how to use Docker Scout in practical scenarios, providing examples and commands for common use cases
* Docker Scout integrates seamlessly into development workflows and CI/CD pipelines, making it a powerful tool for identifying vulnerabilities, optimizing Docker images, and ensuring compliance. 
### Analyze Docker Images

1. **Scan the Class Project Image for Vulnerabilities**:
   - Use the following command to analyze your project image:
     ```bash
     docker scout cves <image-name>:<tag>
     ```
   - Example:
     ```bash
     docker scout cves team1_app:latest
     ```
  
![Screenshot 2024-11-22 225541](https://github.com/user-attachments/assets/d6678e00-b9e3-4144-9c4f-b7d4a3f21485)



2. **Generate a Software Bill of Materials (SBOM)**:
   - SBOM provides a list of components (dependencies, libraries) included in the image, helping to identify supply chain risks:
     ```bash
     docker scout sbom <image-name>:<tag>
     ```
   - Example:
     ```bash
     docker scout sbom team1_app:latest
     ```
![Screenshot 2024-11-22 230031](https://github.com/user-attachments/assets/a37aa711-7e28-427f-9256-32d7a90cfdf7)


3. **Compare Image Versions**:
   - Use Docker Scout to compare two versions of the same image to assess security improvements:
     ```bash
     docker scout compare <image1>:<tag1> <image2>:<tag2>
     ```
   - Example:
     ```bash
     docker scout compare csusb-team1-repo/project-image:v1 csusb-team1-repo/project-image:v2
     ```
   



### CI/CD Pipeline Integration

Automating Docker Scout scans in your CI/CD pipeline ensures that vulnerabilities are identified before deployment. Below is an example integration with GitHub Actions:

1. **Create a GitHub Actions Workflow**:
   - Add the following YAML file to your repository under `.github/workflows/docker-scout.yml`:
     ```yaml
     name: Docker Scout Scan
     on:
       push:
         branches:
           - main
     jobs:
       security-scan:
         runs-on: ubuntu-latest
         steps:
           - name: Checkout repository
             uses: actions/checkout@v3
           - name: Log in to Docker Hub
             run: docker login -u ${{ secrets.DOCKER_USERNAME }} -p ${{ secrets.DOCKER_PASSWORD }}
           - name: Install Docker Scout
             run: docker extension install docker/scout
           - name: Scan Project Image
             run: docker scout cves csusb-team1-repo/project-image:latest
     ```

2. **Set Up Secrets**:
   - Add `DOCKER_USERNAME` and `DOCKER_PASSWORD` as secrets in your GitHub repository settings to authenticate with Docker Hub.

3. **Commit and Push the Workflow**:
   - Push the `.yml` file to the `main` branch.
   - The workflow will trigger on every push to the `main` branch, scanning the project image for vulnerabilities.

4. **View Scan Results**:
   - Check the **Actions** tab in your GitHub repository to see the scan results.
 
**Note:** The `docker/scout` extension used in this workflow is available from [Docker's official extension marketplace](https://marketplace.docker.com/extensions/docker/scout). It can be installed with the `docker extension install` command to enable vulnerability scanning for your Docker images.



### Optimize Images

Use Docker Scout’s recommendations to optimize your project images for security and performance:

1. **Trim Unnecessary Layers**:
   - Analyze your image for unused dependencies:
     ```bash
     docker scout recommendations <image-name>:<tag>
     ```
   - Example:
     ```bash
     docker scout recommendations csusb-team1-repo/project-image:latest
     ```

2. **Switch to a Recommended Base Image**:
   - If Docker Scout suggests an updated base image, rebuild your image:
     ```bash
     docker build --provenance=true -t csusb-team1-repo/project-image:latest .
     ```

3. **Reduce Image Size**:
   - Use multi-stage builds and eliminate unnecessary files to minimize image size:
     ```dockerfile
     # Example Dockerfile
     FROM node:16 as builder
     WORKDIR /app
     COPY . .
     RUN npm install && npm run build

     FROM nginx:stable
     COPY --from=builder /app/build /usr/share/nginx/html
     ```



### Test Implementation

After implementing Docker Scout in your workflow, verify the integration:

1. **Run a Manual Scan**:
   ```bash
   docker scout cves csusb-team1-repo/project-image:latest
   ```

2. **Check CI/CD Logs**:
   - Confirm that vulnerability scans run automatically on every code push.

3. **Review Optimizations**:
   - Ensure that image size and vulnerabilities are reduced based on Docker Scout’s recommendations.

---

## Usage
This section demonstrates how to use Docker Scout in practical scenarios, providing examples and commands for common use cases.
* Docker Scout provides a variety of commands to analyze, optimize, and secure Docker images. This section explains how to use Docker Scout to analyze your class project images and leverage its features to improve security and performance.


### **Using Docker Desktop**
* Open Docker Desktop and navigate to the "Images" tab to view the list of available Docker images.
* We can see our project's image as shownn below:
    <img width="1710" alt="Screenshot 2024-11-25 at 8 51 12 PM" src="https://github.com/user-attachments/assets/76217e56-e7c8-48c9-b135-d70294493bda">

* Click on the options menu (three vertical dots) available and select " View packages and CVEs"

   <img width="1697" alt="Screenshot 2024-11-25 at 9 09 33 PM" src="https://github.com/user-attachments/assets/878601da-1773-4227-890b-d48a186e5fa0">

* After selecting “View packages and CVEs”, a detailed report for the image is displayed.
   
   <img width="1710" alt="Screenshot 2024-11-25 at 9 18 55 PM" src="https://github.com/user-attachments/assets/177f7c82-cef3-4e1b-8438-2123c025b545">

* Review the Image hierarchy to understand the base layers and dependencies of the image.
   <img width="704" alt="Screenshot 2024-11-25 at 9 21 28 PM" src="https://github.com/user-attachments/assets/658c1317-1dcc-41db-b939-ec2da9d0c086">

* Review the Layers section to see commands, sizes, and associated vulnerabilities.
   * Warning icons highlight layers with potential issues, while green checkmarks (✅) indicate no vulnerabilities.
   * Focus on layers with warnings to trace and address specific issues.
   <img width="689" alt="Layers" src="https://github.com/user-attachments/assets/d88f2a86-1e81-4da7-838b-a78b169b7806">

* We can also view the vulnerabilities along with their severity levels.

   <img width="704" alt="Screenshot 2024-11-25 at 9 25 28 PM" src="https://github.com/user-attachments/assets/88ef8d38-bd6d-4b1b-9fee-e2bfcd844e7e">

* Also the vulnerabilities across various images can be viewed.

   <img width="691" alt="Screenshot 2024-11-25 at 9 44 26 PM" src="https://github.com/user-attachments/assets/4a80f36c-1043-400b-a347-41a474c11e66">

* Click on the ">" on left side of the vulnerability title and then same with CVE title to get a brief description about the vulnerabiity
 
   <img width="667" alt="Screenshot 2024-11-25 at 9 55 15 PM" src="https://github.com/user-attachments/assets/27cda6e6-88f3-4f14-bfdd-61bac286f25f">

* Click on the hyperlink of CVE name to get more details. It will redirect you to official Docker Scout page containing the vulnerability's information.
   <img width="829" alt="Screenshot 2024-11-25 at 10 00 57 PM" src="https://github.com/user-attachments/assets/0c261352-c91a-4676-9869-88d082a08a68">

* After analyzing the docker image we get some recommended fixes.
   * Click on the dropdown "Recommended fixes".
   * Select "Recommended fixes for base image".
   
   <img width="1710" alt="Screenshot 2024-11-25 at 9 35 35 PM" src="https://github.com/user-attachments/assets/76575e3b-311f-4813-b1f1-2c754f535846">



* For advanced analysis, navigate to "Docker Scout" and select the image in the dropdown menu.
   <img width="1710" alt="Screenshot 2024-11-25 at 1 16 59 PM" src="https://github.com/user-attachments/assets/a8c4959a-3b72-4a6a-aa62-955df51a2d50">

### **Basic Commands**

1. **Analyze Vulnerabilities**:
   - Use Docker Scout to scan your project image for vulnerabilities:
     ```bash
     docker scout cves <image-name>:<tag>
     ```
   - Example:
     ```bash
     docker scout cves team1_app:latest
     ```
   

2. **Generate a Software Bill of Materials (SBOM)**:
   - Create an SBOM to list all dependencies in the image:
     ```bash
     docker scout sbom <image-name>:<tag>
     ```
   - Example:
     ```bash
     docker scout sbom csusb-team1-repo/project-image:latest
     ```
 

3. **Compare Images**:
   - Compare two versions of your project image to see differences in vulnerabilities:
     ```bash
     docker scout compare <image1>:<tag1> <image2>:<tag2>
     ```
   - Example:
     ```bash
     docker scout compare csusb-team1-repo/project-image:v1 csusb-team1-repo/project-image:v2
     ```




### **Advanced Commands**

1. **Review Optimization Recommendations**:
   - View Docker Scout’s suggestions to optimize your image:
     ```bash
     docker scout recommendations <image-name>:<tag>
     ```
   - Example:
     ```bash
     docker scout recommendations csusb-team1-repo/project-image:latest
     ```
   
![Screenshot 2024-11-22 224550](https://github.com/user-attachments/assets/35969e5a-0ce0-49b2-8888-fa02943c9325)

2. **Check Compliance**:
   - Analyze your image for compliance with organizational or industry standards:
     ```bash
     docker scout compliance <image-name>:<tag>
     ```
   - Example:
     ```bash
     docker scout compliance team1_app:latest
     ```

3. **Inspect Image Layers**:
   - Use Docker to inspect image layers and identify large or unnecessary components:
     ```bash
     docker history <image-name>:<tag>
     ```
   - Example:
     ```bash
     docker history team1_app:latest
     ```
![Screenshot 2024-11-22 232032](https://github.com/user-attachments/assets/af05fabb-abba-41db-8b93-9770df3167aa)



### **Best Practices**

1. **Scan Images Before Deployment**:
   - Always run a vulnerability scan before pushing updates to production:
     ```bash
     docker scout cves <image-name>:<tag>
     ```

2. **Regularly Update Base Images**:
   - Periodically rebuild your images using updated base images to patch known vulnerabilities:
     ```bash
     docker build --pull -t <image-name>:<tag> .
     ```

3. **Automate Scans in CI/CD**:
   - Integrate Docker Scout into your CI/CD pipelines to ensure consistent security checks (see Implementation section).

4. **Monitor Dependencies**:
   - Use SBOM to track dependencies and keep them up-to-date:
     ```bash
     docker scout sbom <image-name>:<tag>
     ```

5. **Minimize Image Size**:
   - Remove unnecessary dependencies and files using multi-stage builds or Docker Scout recommendations:
     ```dockerfile
     FROM node:16 as builder
     WORKDIR /app
     COPY . .
     RUN npm install && npm run build

     FROM nginx:stable
     COPY --from=builder /app/build /usr/share/nginx/html
     ```



### **Testing Usage Scenarios**

1. **Run a Vulnerability Scan**:
   ```bash
   docker scout cves csusb-team1-repo/project-image:latest
   ```
   - Confirm the output lists vulnerabilities with severity levels (Critical, High, Medium, Low).

2. **Generate an SBOM**:
   ```bash
   docker scout sbom csusb-team1-repo/project-image:latest
   ```
   - Verify the SBOM output includes dependencies relevant to your project.

3. **Compare Image Versions**:
   ```bash
   docker scout compare csusb-team1-repo/project-image:v1 csusb-team1-repo/project-image:v2
   ```
   - Ensure the comparison highlights differences in vulnerabilities between the versions.

---

## Troubleshooting
This section covers common issues that may arise while using Docker Scout and provides troubleshooting steps to resolve them efficiently.



### **1. Docker Scout Command Not Recognized**
- **Error**: `docker scout: command not found`
- **Fix**: Install Docker Scout:
  ```bash
  docker extension install docker/scout
  ```
  Verify with:
  ```bash
  docker scout --help
  ```



### **2. Image Not Found**
- **Error**: `No such image: <image-name>:<tag>`
- **Fix**:
  1. Check available images:
     ```bash
     docker images
     ```
  2. Pull the image:
     ```bash
     docker pull csusb-team1-repo/project-image:latest
     ```
  Re-run the scan:
  ```bash
  docker scout cves csusb-team1-repo/project-image:latest
  ```



### **3. Permission Denied**
- **Error**: `Permission denied`
- **Fix**:
  1. Add your user to the Docker group:
     ```bash
     sudo usermod -aG docker $USER
     ```
  2. Log out and back in, then retry.



### **4. False Positive Vulnerabilities**
- **Issue**: Vulnerabilities for unused packages.
- **Fix**:
  1. Check if the package is in use:
     ```bash
     docker run --rm csusb-team1-repo/project-image:latest dpkg -l | grep <package-name>
     ```
  2. Rebuild the image without unnecessary packages.



### **5. Long Scan Duration**
- **Issue**: Scans take too long.
- **Fix**:
  1. Optimize the image with:
     ```bash
     docker scout recommendations csusb-team1-repo/project-image:latest
     ```
  2. Increase the timeout:
     ```bash
     export DOCKER_SCOUT_TIMEOUT=120
     ```



### **6. CI/CD Integration Errors**
- **Issue**: Docker Scout fails in CI/CD pipelines.
- **Fix**:
  1. Install Docker Scout in the pipeline:
     ```yaml
     - name: Install Docker Scout
       run: docker extension install docker/scout
     ```
  2. Pull the image before scanning:
     ```yaml
     - name: Pull Docker Image
       run: docker pull csusb-team1-repo/project-image:latest
     ```



### **7. Outdated Vulnerability Database**
- **Issue**: Missing or outdated vulnerabilities.
- **Fix**:
  1. Update Docker Scout:
     ```bash
     docker extension update docker/scout
     ```
  2. Re-run the scan.



### **8. Unsupported Base Image Suggestions**
- **Issue**: Recommendations are unsuitable for your project.
- **Fix**: Review recommendations:
  ```bash
  docker scout recommendations csusb-team1-repo/project-image:latest
  ```
  Select a compatible base image and rebuild.



These quick fixes should resolve most issues. If you face other problems, revisit the Docker Scout documentation or ask for help!

 





