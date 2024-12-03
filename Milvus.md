!!!!!!!!!DEPRECATED-Not in use!!!!!!!!!

# Milvus Documentation

This guide provides detailed instructions on installation, configuring, implementing, and troubleshooting milvus, a vector database for similarity search and AI applications. It covers all necessary steps with relevant screenshots and examples to help students understand the usage of milvus for the IT Support Chatbot project.

# What is Milvus?

Milvus is an open-source vector database optimized for handling and searching large-scale vector data, commonly used in AI applications like recommendation systems and similarity search. It supports scalable, real-time processing of billions of vectors with advanced indexing techniques for fast and accurate results.


# Contents
1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#troubleshooting)

---

# Installation
### Step 1: Download Milvus
   * Install Milvus locally or use Docker.
   * For Docker:

```python
docker pull milvusdb/milvus:standalone-latest
docker run -d --name milvus -p 19530:19530 -p 9091:9091 milvusdb/milvus:standalone-latest
```
* You will see successful download of milvus as follows:
     <img width="891" alt="Screenshot 2024-11-23 at 1 53 00 AM" src="https://github.com/user-attachments/assets/0f849e58-1fdd-4a5a-9d59-17e082f4ee1c">


### Step 2: Install Python Dependencies
* Install required libraries using `pip`:


   ```python
   pip install pymilvus sentence-transformers langchain
   ```       
* You can see the installation of dependencies once you run the command:
   <img width="1043" alt="Screenshot 2024-11-23 at 1 58 46 AM" src="https://github.com/user-attachments/assets/70062228-74c6-4ce7-b1ef-56e3719e4d9c">


### Step 3: Set Environment Variables
* Create a `.env` file with the following content:

          
   ```python
   MILVUS_URI=/app/milvus/milvus_vector.db
   GROQ_API_KEY=<your_api_key>
   ```

### Step 4: Verify Connection
* Use the `connections.connect` function in your script to ensure Milvus is reachable:

   ```python
   from pymilvus import connections
   connections.connect("default", uri="/app/milvus/milvus_vector.db")
   ```
### Step 5: Test Installation
* Run a simple query to ensure Milvus is functioning correctly:
    ```python
    from pymilvus import utility
    print(utility.list_collections())
    ```

---

# Configuration

### Step 1: Define the Vector Schema
* Create a schema for the Milvus collection:
     ```python
     from pymilvus import CollectionSchema, FieldSchema, DataType

     fields = [
         FieldSchema(name="hash_id", dtype=DataType.VARCHAR, max_length=32, is_primary=True),
         FieldSchema(name="embedding", dtype=DataType.FLOAT_VECTOR, dim=384),
         FieldSchema(name="text", dtype=DataType.VARCHAR, max_length=5000),
         FieldSchema(name="title", dtype=DataType.VARCHAR, max_length=200),
         FieldSchema(name="source", dtype=DataType.VARCHAR, max_length=200),
         FieldSchema(name="dynamically_generated", dtype=DataType.BOOL)
     ]
     schema = CollectionSchema(fields, description="Vector store schema")
     ```
   

### Step 2: Initialize the Collection
* Create a collection in Milvus using the schema:
     ```python
     from pymilvus import Collection
     collection = Collection(name="MyCollection", schema=schema)
     ```


### Step 3: Set Indexing Parameters
* Create an index for the `embedding` field to improve search performance:
     ```python
     collection.create_index(
         field_name="embedding",
         index_params={
        "index_type": "HNSW",
        "metric_type": "IP",
        "params": {"M": 16, "efConstruction": 200}
        })
     ```
  

### Step 4: Search Parameter Configuration
   - Define the parameters for querying the collection:
     ```python
     search_params = {
         "metric_type": "IP",
         "params": {
            "ef": 200
         }
     }
     ```
   

### Step 5: Verify Configuration
* Use the `utility.list_collections()` function to ensure the collection is registered:
     ```python
     from pymilvus import utility
     print(utility.list_collections())
     ```
     ![image](https://github.com/user-attachments/assets/80e578cb-0461-44b6-aae5-7c631ae08c65)

---   

# Implementation

### Step 1: Load Documents
* Fetch and clean documents from the web using `RecursiveUrlLoader`:
  
   ![image](https://github.com/user-attachments/assets/00d5e53e-6ce9-40a3-81e3-37ac3be7a3cb)


### Step 2: Clean and Split Documents
* Clean the documents to remove unnecessary HTML elements:

  * Fetch the content from the main section of the webpage
  ![image](https://github.com/user-attachments/assets/0c37bfde-382f-42b0-9614-656c72dca130)

  * Clean the data and remove extra spaces and empty lines from the main content 
  ![image](https://github.com/user-attachments/assets/46737e9e-a866-4867-8368-8c0c212fdcb3)

* Split documents into chunks for vectorization:
  
  ![image](https://github.com/user-attachments/assets/ea45315e-19e2-4c07-8365-23780abf3f76)


### Step 3: Generate Embeddings
* Use `SentenceTransformers` to encode document text into embeddings:

  * Generate the embedding model based on the `SentenceTransformers` model
   ![image](https://github.com/user-attachments/assets/38e0cc71-99ce-4e18-9810-110c808c30c6)

  * Embed each chunk of cleaned data and insert into the vector store
   ![image](https://github.com/user-attachments/assets/6dde9130-8099-4b0e-97bd-0d54d07a892e)
 
### Step 4: Insert Data into Milvus
- Add document chunks and embeddings to Milvus using the `create_vector_store` function:
  
  ![image](https://github.com/user-attachments/assets/ce0052c4-2169-4164-88c6-8349697ccea6)


### Step 5: Test Querying
* Search for relevant documents using a query embedding:

  ```python
  query_embedding = model.encode("example query")
  results = collection.search(
      data=[query_embedding],
      anns_field="embedding",
      limit=5,
      output_fields=["text", "title", "source"]
  )
  ```

---

# Usage
### Step 1: Initialize Milvus Connection
* Establish a connection to the Milvus database:
   <img width="1075" alt="Screenshot 2024-11-23 at 2 40 25 AM" src="https://github.com/user-attachments/assets/7613b991-5fa7-4787-a463-8791c5aea218">


### Step 2: Retrieve Relevant Documents
* Use the ScoreThresholdRetriever to retrieve documents based on query embeddings:

```python
from retriever import ScoreThresholdRetriever
```
   <img width="1078" alt="Screenshot 2024-11-23 at 2 44 53 AM" src="https://github.com/user-attachments/assets/9614f670-4e5c-4367-a38e-145cd60039e5">

### Step 3: Generate Responses
* Combine retrieved documents and generate an answers:
   <img width="970" alt="Screenshot 2024-11-23 at 2 49 34 AM" src="https://github.com/user-attachments/assets/07c50901-3d2f-46dc-9461-d7ee3c726d3e">



### Step 4: Synchronize updates
* Update the Milvus collection by comparing hashes of new and existing documents:

```python
def update_collection(docs, existing_hashes, collection):
   documents_to_insert = [
      doc for doc in docs if hash_text(doc.page_content) not in existing_hashes
   ]
   collection.insert(documents_to_insert)
   collection.load()
```

### Step 5: Monitor Performance
* View logs to verify real-time operation during usage:
```python
import logging
logging.basicConfig(level=logging.INFO)
logging.info("Milvus connection established and ready for querying.")
```

---

# Troubleshooting
### Connection Issues
* Problems connecting to the Milvus server, resulting in timeout errors or inability to access the vector store
   * Verify Milvus Server Status: Run `docker ps` to check if the Milvus container is active. 
   * Confirm Network Access: Use `ping` or `curl` to check access to the Milvus server.
   * Firewall Configuration: Ensure no firewall rules block the server port.

### Security considerations
* HTTPS Configuration: Serve the Streamlit app over HTTPS, especially in production, using reverse proxies like Apache or Nginx.
### Embedding Retrieval Failures
* We may encounter errors when attempting to retrieve embeddings or receive empty results
   * Confirm that embeddings have been successfully inserted into the vector store by checking the database status
   * Ensure that the retrieval query is correctly structured, and the vector dimensions match those stored in the database
   * Adjust the search parameters such as score thresholds to allow for more flexible retrieval options

### Version Compatibility Problems
* Issues may arise if there is a mismatch between the PyMilvus library version and the Milvus server version
   * Ensure your `PyMilvus` version matches the Milvus server version using [Milvus Compatibility Matrix](https://milvus.io/docs/versioning.md)
   * Update the PyMilvus library using `pip install --upgrade pymilvus` to ensure you have the latest features and fixes

###  Performance Issues
* Slow response times during embedding storage or retrieval may occur, affecting the chatbot's responsiveness
   * Optimize data ingestion by using batching for bulk operations to improve efficiency
   * Monitor server resources (CPU, memory, and disk usage) to identify bottlenecks
   * Tune Milvus configuration settings like `insert_timeout` and `search_timeout` to better suit your workload

### Debugging Logs
* If problems persist, users can refer to the Milvus server logs for detailed error messages and diagnostics
   * Access log files located in the Milvus installation directory (usually located at `/var/log/milvus/`)
   * Review the logs to identify specific errors or warnings that can provide insight into the issues being faced