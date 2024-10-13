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
   <img width="1042" alt="M1" src="https://github.com/user-attachments/assets/e91e00ab-d610-44c1-9793-531b1ebbb702">

## Step 2: Run Docker Compose
* Once the download is completed, run docker compose:

      docker-compose up -d
* Terminal will ask access to get data from other apps,docker.Click Allow.
   <img width="1058" alt="Screenshot 2024-10-11 at 7 57 23 PM" src="https://github.com/user-attachments/assets/30868d2b-1c0f-4a9a-af3d-f2813673821e">

* You will see dependencies like milvus-minio,milvus-etcd,milvus-standalone getting started.
   <img width="1058" alt="Screenshot 2024-10-11 at 7 57 57 PM" src="https://github.com/user-attachments/assets/b3b7e85d-f5c7-4a4b-a97a-2e48cb26daf1">

## Step 3: Verify Milvus Services
* Run the following  command to list all the docker containers:

   docker ps

* You should see containers for milvus and its dependencies.
   <img width="1382" alt="Screenshot 2024-10-11 at 7 59 00 PM" src="https://github.com/user-attachments/assets/a4a399b1-829b-4f8c-add9-8180898e8f68">

## Step 4: Verifying in Docker Desktop
* Launch Docker Desktop on your system. You'll see a dashboard that lists all the containers running on your system.
* In the Containers/Apps tab, look for containers related to your Milvus setup. These containers may include:
   * milvus-standalone (or similar)
   * etcd (for metadata storage)
   * minio (for object storage)
* Each of these should show as "Running" with a green status indicator.
   <img width="1709" alt="Screenshot 2024-10-11 at 8 02 56 PM" src="https://github.com/user-attachments/assets/7a4abc53-6db9-46bd-a39d-53dfee158810">

# Configuration

# Implementation

# Usage

# Troubleshooting