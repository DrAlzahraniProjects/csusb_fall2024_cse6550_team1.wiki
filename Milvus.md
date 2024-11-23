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
* Our project utilizes`langchain_milvus`. This integration connects LangChain and Milvus, enabling the chatbot to efficiently retrieve relevant information for user queries from the Milvus vector database.

### `cython`
* [Cython](https://cython.org) enables performance improvements by allowing integration of C/C++ code into Python projects

      RUN pip install -qU cython

### `langchain_milvus`
* It is an integration that connects Milvus with LangChain that enables direct storage, retrieval, and management of embeddings in Milvus, simplifying the connection between LangChain’s language model workflows and Milvus’s vector database capabilities
* This integration is especially useful for building retrieval-augmented generation (RAG) applications, allowing our chatbot to efficiently query Milvus for relevant information based on user inputs

      RUN pip install -qU langchain_milvus #nemo-curator nemoguardrails
* NVIDIA NeMo Integration: `nemo-curator` and `nemoguardrails` are optional NVIDIA NeMo packages that enhance the chatbot's functionality when used with Milvus: enabling refined responses and safety controls for handling conversational data.
   * NeMo includes advanced conversational AI models. Learn more at [NVIDIA NeMo](https://developer.nvidia.com/nemo).
   * `nemo-curator`: Enhances chatbot response quality by refining responses with NVIDIA’s pre-trained conversational models, improving context understanding.
   * `nemoguardrails`: Adds a layer of safety by filtering responses, enforcing guidelines to avoid inappropriate outputs.


      <img width="500" alt="Installation" src="https://github.com/user-attachments/assets/ad60f6f5-e1c6-417f-b313-b225f0e3876c">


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
## Step 1: Check for Existing Vector Store
* The function `vector_store_check` verifies if a Milvus vector store already exists for the specified uri

       def vector_store_check(uri):

* Extracts the directory path from the `uri`

       head = os.path.split(uri)

* Creates the directory path if it doesn't already exist to ensure that the application can store and access the Milvus vector store without encountering file-not-found errors.

       os.makedirs(head[0], exist_ok=True)

* Connects to the Milvus database using the default connection

      connections.connect("default", uri=uri)

* Checks if the collection "IT_support" exists in the database and returns True if it does, False otherwise

       return utility.has_collection("IT_support")

   <img width="388" alt="vect_str_check" src="https://github.com/user-attachments/assets/c77cb8ae-5fae-4ec6-b8cb-e695be6903f0">

## Step 2: Create New Vector Store
* The `create_vector_store` function creates a new vector store in Milvus using the provided documents and embeddings
      def create_vector_store(docs, embeddings, uri):
* Creates a new vector store by passing documents and embeddings to the Milvus database, with additional parameters for the collection name and connection URI
* It also drops any existing collection with the same name before creating a new one

          vector_store = Milvus.from_documents(
             documents=docs,
             embedding=embeddings,
             collection_name="IT_support",
             connection_args={"uri": uri},
             drop_old=True,  # Drops any existing collection with the name "IT_support" to start fresh
          )
   <img width="448" alt="crt_vect_str" src="https://github.com/user-attachments/assets/effa677b-aee0-470f-91b0-516cbb768694">

## Step 3: Load Existing Vector Store
* Loads the vector store from the specified collection name "IT_support" in Milvus, using an embedding function and connection URI(Uniform Resource Identifier)

            vector_store = Milvus(
                collection_name="IT_support",
                embedding_function=get_embedding_function(),
                connection_args={"uri": uri},
            )
* The `load_existing_db` function loads an existing vector store in the Milvus database, using the specified collection name and embedding function. This function allows reusing previously stored vectors without re-computation

   <img width="430" alt="ld_vect_str" src="https://github.com/user-attachments/assets/d2bbb2a5-a38d-47b6-b342-f73cdf4e4ee0">

## Step 4: Importing milvus functions
* Import `milvus_initialization` into `app.py` from `RAG.py`

   <img width="670" alt="App1" src="https://github.com/user-attachments/assets/1834c2da-ab79-4263-af26-42282af0301a">

* Initialize the Milvus vector store by calling the `initialize_milvus` function

   <img width="1338" alt="App2" src="https://github.com/user-attachments/assets/1b517435-2e29-4490-b126-0ae86a62e809">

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