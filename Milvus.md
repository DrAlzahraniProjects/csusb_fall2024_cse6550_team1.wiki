# Contents

1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#troubleshooting)

# Installation
## Step 1: Download Docker Compose
* Download the docker-compose.yml file to deploy milvus using docker compose.Use the below command to download:

      curl -L -o docker-compose.yml https://github.com/milvus-io/milvus/releases/download/v2.4.12/milvus-standalone-docker-compose.yml
   <img width="1042" alt="M1" src="https://github.com/user-attachments/assets/eb68c3fb-5103-476c-91b4-66f6330c0d88">

## Step 2: Run Docker Compose
* Once the download is completed, run docker compose:

      docker-compose up -d
* Terminal will ask access to get data from other apps,docker.Click Allow.
   <img width="1058" alt="Screenshot 2024-10-11 at 7 57 23 PM" src="https://github.com/user-attachments/assets/f498d503-2cd8-46cd-9aa7-468027b7132c">

* You will see dependencies like milvus-minio,milvus-etcd,milvus-standalone getting started.
   <img width="1058" alt="Screenshot 2024-10-11 at 7 57 57 PM" src="https://github.com/user-attachments/assets/8eb2dcba-e8c3-4162-977e-fb08c4841e3c">

## Step 3: Verify Milvus Services
* Run the following  command to list all the docker containers:

   docker ps

* You should see containers for milvus and its dependencies.
   <img width="1382" alt="Screenshot 2024-10-11 at 7 59 00 PM" src="https://github.com/user-attachments/assets/d3697d4d-ca9a-4169-9eaf-6612a6036957">

## Step 4: Verifying in Docker Desktop
* Launch Docker Desktop on your system. You'll see a dashboard that lists all the containers running on your system.
* In the Containers/Apps tab, look for containers related to your Milvus setup. These containers may include:
   * milvus-standalone (or similar)
   * etcd (for metadata storage)
   * minio (for object storage)
* Each of these should show as "Running" with a green status indicator.
   <img width="1709" alt="Screenshot 2024-10-11 at 8 02 56 PM" src="https://github.com/user-attachments/assets/5aa98385-03b9-4623-92fa-000121af0458">

# Configuration
## Step 1: Customizing millvus environment
* To customize Milvus settings, you can either modify the docker-compose.yml file or provide environment variables when launching the container.
* For example, to adjust Milvus's cache capacity, you can update the environment variables in the docker-compose.yml file as shown below:

      #Example environment variable to set cache capacity
      export MILVUS_CACHE_CAPACITY=16GB
   <img width="1710" alt="Screenshot 2024-10-11 at 8 36 53 PM" src="https://github.com/user-attachments/assets/5f786fd9-b2f9-42e0-a61c-d5bec443f5d5">
## Step 2: Removing and Restarting the Milvus Container
* Ensure you remove the current container and restart it to apply the changes. Run the following commands:

      docker-compose down
   <img width="1703" alt="Screenshot 2024-10-11 at 8 12 30 PM" src="https://github.com/user-attachments/assets/05b0d54b-b01f-41ef-a0c4-badf28d902bc">

      docker-compose up -d
   <img width="1709" alt="Screenshot 2024-10-11 at 8 13 07 PM" src="https://github.com/user-attachments/assets/cc956a89-8a70-4fbd-b07c-8331eab79e4c">

# Implementation
## Step 1: Install the Milvus Python Client
* To interact with Milvus programmatically, you need to install the Milvus Python SDK (pymilvus):

      pip install pymilvus
## Step 2: Connecting to Milvus and Creating Collections

# Usage

# Troubleshooting