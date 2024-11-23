# Milvus Documentation

This guide provides detailed instructions on installation, configuring, implementing, and troubleshooting milvus, a vector database for similarity search and AI applications. It covers all necessary steps with relevant screenshots and examples to help students understand the usage of milvus for the IT Chatbot project.

# What is Milvus?

Milvus is an open-source vector database optimized for handling and searching large-scale vector data, commonly used in AI applications like recommendation systems and similarity search. It supports scalable, real-time processing of billions of vectors with advanced indexing techniques for fast and accurate results.

1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#troubleshooting)

# Installation
### Step 1: Download Milvus
   * Install Milvus locally or use Docker.
   * For Docker:

          docker pull milvusdb/milvus:standalone-latest
          docker run -d --name milvus -p 19530:19530 -p 9091:9091 milvusdb/milvus:standalone-latest

### Step 2: Install Python Dependencies
   * Install required libraries using `pip`:

          pip install pymilvus sentence-transformers langchain

### Step 3: Set Environment Variables
   * Create a `.env` file with the following content:

          MILVUS_URI=/app/milvus/milvus_vector.db
          MISTRAL_API_KEY=<your_api_key>


### Step 4: Verify Connection
   * Use the `connections.connect` function in your script to ensure Milvus is reachable:

          from pymilvus import connections
          connections.connect("default", uri="/app/milvus/milvus_vector.db")

### Step 5: Test Installation
* Run a simple query to ensure Milvus is functioning correctly:

       from pymilvus import utility
       print(utility.list_collections())

# Configuration

#### **Steps for Configuring Milvus**
1. **Define the Vector Schema:**
   - Create a schema for the Milvus collection:
     ```python
     from pymilvus import CollectionSchema, FieldSchema, DataType

     fields = [
         FieldSchema(name="hash_id", dtype=DataType.VARCHAR, max_length=32, is_primary=True),
         FieldSchema(name="embedding", dtype=DataType.FLOAT_VECTOR, dim=384),
         FieldSchema(name="text", dtype=DataType.VARCHAR, max_length=5000),
         FieldSchema(name="title", dtype=DataType.VARCHAR, max_length=200),
         FieldSchema(name="source", dtype=DataType.VARCHAR, max_length=200),
     ]
     schema = CollectionSchema(fields, description="Vector store schema")
     ```
   

2. **Initialize the Collection:**
   - Create a collection in Milvus using the schema:
     ```python
     from pymilvus import Collection
     collection = Collection(name="MyCollection", schema=schema)
     ```


3. **Set Indexing Parameters:**
   - Create an index for the `embedding` field to improve search performance:
     ```python
     collection.create_index(
         field_name="embedding",
         index_params={"index_type": "FLAT", "metric_type": "L2"}
     )
     ```
  

4. **Search Parameter Configuration:**
   - Define the parameters for querying the collection:
     ```python
     search_params = {
         "metric_type": "L2",
         "params": {"nprobe": 10}
     }
     ```
   

5. **Verify Configuration:**
   - Use the `utility.list_collections()` function to ensure the collection is registered:
     ```python
     from pymilvus import utility
     print(utility.list_collections())
     ```
     ![image](https://github.com/user-attachments/assets/80e578cb-0461-44b6-aae5-7c631ae08c65)

   
# Implementation

#### **1. Load Documents**
- Fetch and clean documents from the web using `RecursiveUrlLoader`:
  ```python
  CORPUS_SOURCE = "https://www.csusb.edu/its"
  from langchain_community.document_loaders import RecursiveUrlLoader
  
  loader = RecursiveUrlLoader(
      url=CORPUS_SOURCE,
      prevent_outside=True,
      base_url=CORPUS_SOURCE
  )
  raw_documents = loader.load()
  ```

---

#### **2. Clean and Split Documents**
- Clean the documents to remove unnecessary HTML elements:
  ```python
  from bs4 import BeautifulSoup
  
  def clean_text_from_html(html_content):
      soup = BeautifulSoup(html_content, 'html.parser')
      for script_or_style in soup(['script', 'style', 'header', 'footer', 'nav']):
          script_or_style.decompose()
      main_content = soup.find('main')
      if main_content:
          return main_content.get_text(separator='\n')
      return soup.get_text(separator='\n')
  ```
- Split documents into chunks for vectorization:
  ```python
  from langchain_text_splitters import RecursiveCharacterTextSplitter

  def split_documents(documents):
      text_splitter = RecursiveCharacterTextSplitter(
          chunk_size=500,
          chunk_overlap=200
      )
      return text_splitter.split_documents(documents)
  ```


---

#### **3. Generate Embeddings**
- Use SentenceTransformers to encode document text into embeddings:
  ```python
  from sentence_transformers import SentenceTransformer
  
  model = SentenceTransformer("sentence-transformers/all-MiniLM-L12-v2")
  embeddings = [model.encode(chunk.page_content) for chunk in chunks]
  ```

---

#### **4. Insert Data into Milvus**
- Add document chunks and embeddings to Milvus using the `create_vector_store` function:
  ```python
  def create_vector_store(docs):
      fields = [
          FieldSchema(name="hash_id", dtype=DataType.VARCHAR, max_length=32, is_primary=True),
          FieldSchema(name="embedding", dtype=DataType.FLOAT_VECTOR, dim=384),
          FieldSchema(name="text", dtype=DataType.VARCHAR, max_length=5000),
          FieldSchema(name="title", dtype=DataType.VARCHAR, max_length=200),
          FieldSchema(name="source", dtype=DataType.VARCHAR, max_length=200),
      ]
      schema = CollectionSchema(fields, description="Vector Store Schema")
      collection = Collection(name=re.sub(r'\W+', '', CORPUS_SOURCE), schema=schema)

      collection.create_index(
          field_name="embedding",
          index_params={"index_type": "FLAT", "metric_type": "L2"}
      )

      model = get_embedding_model()
      for doc in docs:
          text = doc.page_content[:MAX_TEXT_LENGTH]
          hash_id = hash_text(text)
          embedding = model.encode(text)
          title = doc.metadata.get("title", "Untitled")
          source = doc.metadata.get("source", "Unknown")
          collection.insert([[hash_id], [embedding], [text], [title], [source]])
      
      collection.load()
      print("Vector Store Created")
  ```

---

#### **5. Test Querying**
- Search for relevant documents using a query embedding:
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

       from pymilvus import connections
       connections.connect("default", uri="/app/milvus/milvus_vector.db")

### Step 2: Retrieve Relevant Documents
* Use the ScoreThresholdRetriever to retrieve documents based on query embeddings:
       from retriever import ScoreThresholdRetriever

       retriever = ScoreThresholdRetriever(score_threshold=0.2, k=3)
       relevant_docs = retriever.get_related_documents(query_embedding, collection=collection)

### Step 3: Generate Responses
* Combine retrieved documents and generate an answers:

       response = document_chain.invoke({"input": query, "context": relevant_docs})


### Step 4: Synchronize updates
* Update the Milvus collection by comparing hashes of new and existing documents:

        def update_collection(docs, existing_hashes, collection):
           documents_to_insert = [
           doc for doc in docs if hash_text(doc.page_content) not in existing_hashes
           ]
       collection.insert(documents_to_insert)
       collection.load()


### Step 5: Monitor Performance
* View logs to verify real-time operation during usage:

        import logging
        logging.basicConfig(level=logging.INFO)
        logging.info("Milvus connection established and ready for querying.")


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