

## Table of Contents
1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Implementation](#implementation)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)

---

## Installation



### 1. Installing Docker on Windows
- Download the Docker Desktop for Windows from the [official website](https://www.docker.com/products/docker-desktop).
- Run the installer and follow the on-screen instructions.
- After installation, verify Docker is working by opening a command prompt and typing:
  ```bash
  docker --version
  ```

### 2. Installing Docker on Mac
- Download Docker Desktop for Mac from the [Docker website](https://www.docker.com/products/docker-desktop).
- Open the downloaded `.dmg` file and drag Docker to the Applications folder.
- Start Docker, and run the following command in Terminal to verify the installation:
  ```bash
  docker --version
  ```

### 3. Installing Docker on Linux
- Use the following commands to install Docker on a Debian-based system:
  ```bash
  sudo apt-get update
  sudo apt-get install -y docker.io
  ```
- To verify Docker installation, type:
  ```bash
  docker --version
  ```
- For other Linux distributions, refer to the [Docker Linux Installation Guide](https://docs.docker.com/engine/install/).

### 4. Using Docker Desktop
- Docker Desktop simplifies Docker installation and management. It is available for both Windows and Mac.
- [Read more about Docker Desktop](https://docs.docker.com/desktop/).



---

## Configuration



### 1. Configuring Docker Network
- Docker uses a bridge network by default. You can create custom networks to connect containers:
  ```bash
  docker network create my-network
  ```

### 2. Configuring Docker Volumes
- Docker volumes are used to persist data between container restarts. Create a volume using:
  ```bash
  docker volume create my-volume
  ```

### 3. Environment Variables
- Pass environment variables to containers using the `-e` option:
  ```bash
  docker run -e MY_VARIABLE=value my-container
  ```

### 4. Docker Compose Configuration
- Docker Compose uses a YAML file to define multi-container applications.
- Create a `docker-compose.yml` file with the following structure:
  ```yaml
  version: '3'
  services:
    web:
      image: nginx
      ports:
        - "80:80"
    db:
      image: mysql
      environment:
        MYSQL_ROOT_PASSWORD: example
  ```



---

## Implementation



Creating a Dockerfile The Dockerfile defines how your application runs inside a container. Here's an example for a basic Python application:
![img png](https://github.com/user-attachments/assets/0ec36163-6904-44b1-a911-8912198519af)

A `Dockerfile` is a script that contains instructions on how to build a Docker image.

```dockerfile
 # Use Python as the base image
 FROM python:3.10-slim

 # Set the working directory in the container
 WORKDIR /app

 # Install the dependencies
 RUN pip install --no-cache-dir -r requirements.txt

 # Streamlit port
 EXPOSE 5001

 ENTRYPOINT ["python"]
 CMD ["python", "app.py"]
 ```

Building and Running Containers Build the image:
  ```bash
  docker build -t team1_app:latest .
  ```
  ![build](https://github.com/user-attachments/assets/a16432b0-4b45-4019-b476-7e4f92fc0bca)



  ```bash
  docker run -d -p 5001:5001 team1_app
  ```
  ![run](https://github.com/user-attachments/assets/fdd83e45-af59-4561-a70e-c327083bf1f5)


Can confirm the docker container running in docker app
![DD](https://github.com/user-attachments/assets/ae7a127b-437c-4b1e-8d88-57d4117226ae)

making the application accessible via http://localhost:5001/team1/
![app](https://github.com/user-attachments/assets/517738c6-dabf-4236-b03c-4eb054b31cb0)



---

## Usage



### Common Commands
 Start a container:
  ```bash
  docker start <container_id>
  ```
 
![start](https://github.com/user-attachments/assets/52aa687a-41a7-46f5-b28e-23303da52110)

 Stop a container:
  ```bash
  docker stop <container_id>
  ```
 
![stop](https://github.com/user-attachments/assets/111aded5-5b31-480a-96bc-16cc54755e08)

 Remove a container:
  ```bash
  docker rm <container_id>
  ```
 
![rm](https://github.com/user-attachments/assets/2299ff81-8969-416f-b38a-1579bbb07501)


### Managing Containers
 List all containers:
  ```bash
  docker ps -a
  ```
 
![ps](https://github.com/user-attachments/assets/1ba44d7d-1584-49be-9b72-13a197a288ee)


 Inspect a container:
  ```bash
  docker inspect <container_id>
  ```
 
![inspect](https://github.com/user-attachments/assets/79bb1796-aa82-49e3-acc6-989df4d19bab)


### Connecting Containers
- Use Docker networks to connect containers. Create a network and connect containers to it:
  ```bash
  docker network create my-network
  docker network connect my-network container1
  docker network connect my-network container2
  ```

### Deploying Applications
- Deploy a web application using Docker Compose:
  ```bash
  docker-compose up -d
  ```


---

## Troubleshooting


### 1. Common Issues
- **Issue:** Docker daemon not starting.
  - **Solution:** Restart the Docker service:
    ```bash
    sudo systemctl restart docker
    ```

### 2. Debugging
- Check Docker logs for detailed error information:
  ```bash
  docker logs <container_id>
  ```

### 3. Performance Optimization
- Allocate more resources to Docker in the Docker Desktop settings.

### 4. Logs and Monitoring
- Access container logs using:
  ```bash
  docker logs <container_id>
  ```
- Use monitoring tools like `cAdvisor` or `Prometheus` to monitor container performance.


---
