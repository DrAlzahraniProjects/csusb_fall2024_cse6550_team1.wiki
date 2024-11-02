# What is Milvus?

Milvus is an open-source vector database optimized for handling and searching large-scale vector data, commonly used in AI applications like recommendation systems and similarity search. It supports scalable, real-time processing of billions of vectors with advanced indexing techniques for fast and accurate results.

1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#troubleshooting)

# Installation
   <img width="482" alt="Installation" src="https://github.com/user-attachments/assets/ad60f6f5-e1c6-417f-b313-b225f0e3876c">

### `cython`
      RUN pip install -qU cython
* Installs Cython, a programming language that makes writing C extensions for Python easier, allowing for performance improvements and the integration of C/C++ code in Python projects, which can enhance the efficiency of the chatbot’s underlying algorithms.
### `langchain_milvus`
* It is an integration that conects Milvus with LangChain that enables direct storage, retrieval, and management of embeddings in Milvus, simplifying the connection between LangChain’s language model workflows and Milvus’s vector database capabilities.
* This integration is especially useful for building retrieval-augmented generation (RAG) applications, allowing our chatbot to efficiently query Milvus for relevant information based on user inputs.

      RUN pip install -qU langchain_milvus #nemo-curator nemoguardrails
* NVIDIA NeMo Integration: `nemo-curator` and `nemoguardrails` are optional NVIDIA NeMo packages that enhance the chatbot's functionality when used with Milvus, enabling refined responses and safety controls for handling conversational data.
   * `nemo-curator`: Enhances chatbot response quality by leveraging NVIDIA’s pre-trained conversational models.
   * `nemoguardrails`: Adds control over chatbot responses, enforcing accuracy and safety guidelines.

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
