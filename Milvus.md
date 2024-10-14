# What is Milvus?

Milvus is an open-source vector database optimized for handling and searching large-scale vector data, commonly used in AI applications like recommendation systems and similarity search. It supports scalable, real-time processing of billions of vectors with advanced indexing techniques for fast and accurate results.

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

      from pymilvus import connections, Collection, FieldSchema, CollectionSchema, DataType

      #Establish a connection to Milvus
      connections.connect("default", host="localhost", port="19530")

      #Define the schema for a collection
      schema = CollectionSchema([
      FieldSchema(name="id", dtype=DataType.INT64, is_primary=True),
      FieldSchema(name="vector", dtype=DataType.FLOAT_VECTOR, dim=128)
      ])

      #Create a collection
      collection = Collection(name="example_collection", schema=schema)
 
      #Insert random data into the collection
      import random

      #Generate 1000 IDs
     ids = [i for i in range(1000)]

      #Generate 1000 vectors, each with 128 dimensions
      vectors = [[random.random() for _ in range(128)] for _ in range(1000)]

      #Insert both ids and vectors into the collection
      collection.insert([ids, vectors])

      print("Data inserted successfully into Milvus.")

   <img width="1014" alt="Screenshot 2024-10-11 at 9 03 05 PM" src="https://github.com/user-attachments/assets/ebaa6969-6987-41e4-820b-8e13af23a1e6">

# Usage
## Perform Vector Searches in Milvus
* Once data is inserted into the Milvus collection, you can perform vector similarity searches to find the nearest vectors. Milvus supports various similarity metrics, such as L2 (Euclidean distance), IP (Inner Product), and others.

      from pymilvus import connections, Collection, DataType 
      import random

      #Establish a connection to Milvus
      connections.connect("default", host="localhost", port="19530")

      #Load the collection you created earlier
      collection = Collection("example_collection")

      #Create an index on the 'vector' field of the collection
      index_params = {
          "index_type": "IVF_FLAT",  # You can choose other types like IVF_SQ8, HNSW, etc.
          "metric_type": "L2",  # L2 distance metric for similarity
          "params": {"nlist": 128}
      }

      #Build the index
      collection.create_index(field_name="vector", index_params=index_params)

      #Load the collection into memory
      collection.load()

      #Define query data for the search (first 10 random vectors)
      query_data = [[random.random() for _ in range(128)] for _ in range(10)]  # Generate 10  random vectors

      #Perform a similarity search in Milvus
      search_params = {"metric_type": "L2", "params": {"nprobe": 10}}

      #Search for the top 5 vectors similar to the query data
      results = collection.search(query_data, "vector", search_params, limit=5)
 
      #Display the search results
      for i, result in enumerate(results):
          print(f"Results for query vector {i}:")
          for match in result:
              print(f"  - ID: {match.id}, Distance: {match.distance}")

   <img width="1133" alt="Screenshot 2024-10-11 at 9 05 38 PM" src="https://github.com/user-attachments/assets/528823ac-317f-481c-8d19-15dc131e15f9">

   <img width="837" alt="Screenshot 2024-10-11 at 9 05 15 PM" src="https://github.com/user-attachments/assets/b437265b-6bd7-465f-b155-40e0dc556e89">


# Troubleshooting
### Security considerations
* HTTPS Configuration: Serve the Streamlit app over HTTPS, especially in production, using reverse proxies like Apache or Nginx.
### Connection issues
* "Failed to connect to server"
   * Ensure the Milvus service is running and accessible on the correct port (default is 19530).
   * Check network settings and firewall rules that might block the connection.
   * Use docker logs milvus to inspect logs for any connectivity errors.
* Performance tuning: Adjust the configuration files and environment variables to optimize performance.
### Checking logs for any errors
* Log inspection and direct interaction with the container can be performed to diagnose problems:

      docker logs milvus-standalone

   <img width="1710" alt="Screenshot 2024-10-11 at 9 06 22 PM" src="https://github.com/user-attachments/assets/e28f68e3-d417-4b98-9010-5b1caa1dd5ec">

### Restarting milvus dependencies if needed
* If we encounter issues with the any milvus dependency, restart the container using the following commands:
      docker restart milvus-standalone
   ![Screenshot 2024-10-11 at 9 13 13 PM](https://github.com/user-attachments/assets/4e4edfa8-62da-4718-9f94-5c337ce3caee)

* Using docker compose
       docker-compose restart

   ![Screenshot 2024-10-11 at 9 14 14 PM](https://github.com/user-attachments/assets/44049be4-3998-494c-a529-7bc15cb12ed8)
