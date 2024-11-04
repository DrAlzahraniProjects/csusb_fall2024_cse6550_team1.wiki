
Docker Scout is a powerful tool for enhancing container security and managing the software supply chain. This wiki provides comprehensive information on installation, configuration, implementation, usage, and troubleshooting.

# **Contents**

* [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Docker-Scout#installation)
* [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Docker-Scout#configuration)
* [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Docker-Scout#implementation)
* [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Docker-Scout#usage)
* [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Docker-Scout#troubleshooting)


# Installation
## 1. **Docker Desktop**:
   - Docker Scout CLI plugin is available by default on Docker Desktop starting with version 4.17.
## 2. **Manual Installation**:
   - Download the `docker-scout` binary corresponding to your platform from the latest releases.
   - Uncompress it as `docker-scout` on Linux and macOS, `docker-scout.exe` on Windows.
   - Copy the binary to the scout directory:
     - `$HOME/.docker/scout` on Linux and macOS
     - `%USERPROFILE%\\.docker\\scout` on Windows
   - Make it executable on Linux and macOS:
     - `chmod +x $HOME/.docker/scout/docker-scout`
   - Authorize the binary to be executable on macOS:
     - `xattr -d com.apple.quarantine $HOME/.docker/scout/docker-scout`
   - Add the scout directory to your `.docker/config.json` as a plugin directory:
     - `$HOME/.docker/config.json` on Linux and macOS
     - `%USERPROFILE%\\.docker\\config.json` on Windows
   - Add the `cliPluginsExtraDirs` property to the `config.json` file:
     ```json
     {
       ...
       "cliPluginsExtraDirs": [
         "<full path to the .docker/scout folder>"
       ],
       ...
     }
     ```
## 3. **Script Installation (macOS and Linux)**:
   - Run the following command in your terminal:
     ```sh
     curl -sSfL https://raw.githubusercontent.com/docker/scout-cli/main/install.sh | sh -s --
     ```

# Configuration
## **Environment Variables**:
  - `DOCKER_SCOUT_CACHE_FORMAT`: Format of the local image cache; can be `oci` or `tar`.
  - `DOCKER_SCOUT_CACHE_DIR`: Directory where the local SBOM cache is stored.
  - `DOCKER_SCOUT_NO_CACHE`: Disable the local SBOM cache.
  - `DOCKER_SCOUT_REGISTRY_TOKEN`: Registry Access token to authenticate when pulling images.
  - `DOCKER_SCOUT_REGISTRY_USER`: Registry user name to authenticate when pulling images.
  - `DOCKER_SCOUT_REGISTRY_PASSWORD`: Registry password/PAT to authenticate when pulling images.
  - `DOCKER_SCOUT_HUB_USER`: Docker Hub user name to authenticate against the Docker Scout backend.
  - `DOCKER_SCOUT_HUB_PASSWORD`: Docker Hub password/PAT to authenticate against the Docker Scout backend.
  - `DOCKER_SCOUT_OFFLINE`: Offline mode during SBOM indexing.
  - `DOCKER_SCOUT_NEW_VERSION_WARN`: Warn about new versions of the Docker Scout CLI.
  - `DOCKER_SCOUT_EXPERIMENTAL_WARN`: Warn about experimental features.
  - `DOCKER_SCOUT_EXPERIMENTAL_POLICY_OUTPUT`: Disable experimental policy output.

# Implementation
## **Integrations**:
  - Docker Scout can be integrated with Docker Desktop, Docker Hub, the Docker CLI, and the Docker Scout Dashboard.
  - It also facilitates integrations with third-party systems, such as container registries and CI platforms.


# Usage
## **CLI Commands**:
  - Use the CLI documentation available in the repository to learn about Docker Scout commands.
## **Dashboard**:
  - The web interface for Docker Scout provides a comprehensive view of your image analysis.
 1. click on the navigation pane for options and click on docker scout 

<img width="962" alt="Screenshot 2024-10-14 133539" src="https://github.com/user-attachments/assets/f4c7d856-110d-4ed3-9aa5-8b586dff9061">

2. After navigating to docker scout page, click on analyze image  

<img width="960" alt="Screenshot 2024-10-14 134622" src="https://github.com/user-attachments/assets/cf342850-b176-452a-942a-39fa9bab2bfe">

3. After the image is analyzed, you can see the data. check for any vulnerabilities in the generated image.  

![Screenshot 2024-11-04 001306](https://github.com/user-attachments/assets/e84fd2ee-4b9f-4ff4-bdb4-49e2a076f2a0)

# Troubleshooting
## **Common Issues**:
  - Ensure the correct environment variables are set.
  - Verify the installation paths and permissions.
  - Check for updates and compatibility with your Docker version.
## **Support**:
  - Refer to the official Docker Scout documentation for detailed troubleshooting steps.




