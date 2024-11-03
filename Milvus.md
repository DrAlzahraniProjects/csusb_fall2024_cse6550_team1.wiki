# What is Milvus?

Milvus is an open-source vector database optimized for handling and searching large-scale vector data, commonly used in AI applications like recommendation systems and similarity search. It supports scalable, real-time processing of billions of vectors with advanced indexing techniques for fast and accurate results.

1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus#troubleshooting)

# Installation
* We are using `langchain_milvus` in our project.This integration connects LangChain and Milvus, enabling the chatbot to efficiently retrieve relevant information for user queries from the Milvus vector database.

### `cython`
* Cython allows for Python and C/C++ integration, improving performance. Learn more at [Cython Documentation](https://cython.org).

      RUN pip install -qU cython

### `langchain_milvus`
* It is an integration that conects Milvus with LangChain that enables direct storage, retrieval, and management of embeddings in Milvus, simplifying the connection between LangChain’s language model workflows and Milvus’s vector database capabilities
* This integration is especially useful for building retrieval-augmented generation (RAG) applications, allowing our chatbot to efficiently query Milvus for relevant information based on user inputs

      RUN pip install -qU langchain_milvus #nemo-curator nemoguardrails
* NVIDIA NeMo Integration: `nemo-curator` and `nemoguardrails` are optional NVIDIA NeMo packages that enhance the chatbot's functionality when used with Milvus, enabling refined responses and safety controls for handling conversational data
   * NeMo includes advanced conversational AI models. Learn more at [NVIDIA NeMo](https://developer.nvidia.com/nemo).
   * `nemo-curator`: Enhances chatbot response quality by refining responses with NVIDIA’s pre-trained conversational models, improving context understanding.
   * `nemoguardrails`: Adds a layer of safety by filtering responses, enforcing guidelines to avoid inappropriate outputs.


   <img width="482" alt="Installation" src="https://github.com/user-attachments/assets/ad60f6f5-e1c6-417f-b313-b225f0e3876c">

# Configuration
## Step 1: Customizing millvus environment
* To customize Milvus settings, you can either modify the docker-compose.yml file or provide environment variables when launching the container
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
## Step 1: Importing Milvus
* Importing the Milvus module from LangChain for using Milvus as a vector store to store and retrieve embeddings, crucial for similarity searches in the chatbot

      from langchain_milvus import Milvus

   <img width="339" alt="Config1" src="https://github.com/user-attachments/assets/d30a316a-dd2e-41cf-8810-46bdfa9cf679">

## Step 2: Establishing Connection to Milvus Server
* This step connects the chatbot to the Milvus vector database server, allowing it to access and retrieve vector data efficiently during runtime.

    from pymilvus import connections, utility

   <img width="316" alt="Config2" src="https://github.com/user-attachments/assets/f9140e0b-c105-4e25-a02b-0436a9bddaa7">

#### `connections` 
* Connecting to the Milvus server to effectively manage and query the vector store, ensuring that the chatbot can access and utilize the stored embeddings as needed
#### `utility`
* Importing utility functions from PyMilvus for efficient vector management and to verify the server's operational status, which is vital for maintaining a reliable backend for the chatbot

      from pymilvus import connections, utility

## Step 3: Configuring Database and Embedding Model
* Defining the URI for the Milvus database file to pinpoint where the embeddings are stored, thus guaranteeing that the chatbot's vector store remains accessible for retrieval operations

       MILVUS_URI = "milvus/milvus_vector.db"

* Specifying the model name for generating embeddings, which allows the chatbot to convert text into vector representations using the designated sentence-transformers model

       MODEL_NAME = "sentence-transformers/all-MiniLM-L6-v2"

   <img width="413" alt="Screenshot 2024-11-02 at 5 09 46 PM" src="https://github.com/user-attachments/assets/16af3042-43ca-4652-8c50-b46a27451a14">

## Step 4: Loading Vector Store and Configuring Retrieval Mechanisms
* Loading the existing vector store database from the specified `MILVUS_URI`, enabling the chatbot to efficiently retrieve previously stored embeddings for processing queries

       vector_store = load_existing_db(uri=MILVUS_URI)
* Setting up the retriever to conduct searches within the vector store using the "mmr" search type, applying a score threshold and limiting results to the top 5 matches to enhance the relevance of the chatbot's responses

       retriever = vector_store.as_retriever(search_type="mmr", search_kwargs={"score_threshold": 0.7, "k": 5})

* Creating a document chain to manage the input data for the chatbot, which will be processed to yield meaningful responses to user queries

      document_chain = create_stuff_documents_chain(model, prompt)

* Establishing the retrieval chain to connect the retriever and document chain, facilitating an organized data flow for smooth document retrieval and response generation

      retrieval_chain = create_retrieval_chain(retriever, document_chain)
* Generating user responses based on the retrieved documents while incorporating error handling to manage high traffic or other potential issues effectively

      response = retrieval_chain.invoke({"input": f"{query}"})

   <img width="794" alt="Screenshot 2024-11-02 at 5 11 18 PM" src="https://github.com/user-attachments/assets/00732e81-1279-4be0-b98d-e655c9363a6a">

# Usage
## Step 1: Initialize Milvus Vector Store
* This function `initialize_milvus` is designed to initialize the Milvus vector store
* First it checks if a vector store already exists at the specified `uri` by calling the `vector_store_check` function. If the store exists, it loads the existing vector store using the `load_existing_db` function

       if vector_store_check(uri):
          vector_store = load_existing_db(uri)

* If the vector store does not exist:
   * Retrieve embeddings for document representation

          embeddings = get_embedding_function()

   * Load documents from an external source

          documents = load_documents_from_web()

   * Count and log the total number of documents loaded

          print(f"Total documents loaded: {len(documents)}")  # Outputs the total number of documents loaded

   * Split documents into manageable chunks for processing

          docs = split_documents(documents=documents)

   * Create a new vector store with embeddings and chunks

          vector_store = create_vector_store(docs, embeddings, uri)

   <img width="512" alt="Initialize_Milvus" src="https://github.com/user-attachments/assets/9df31fc4-4a0b-4bfd-9eb8-749ab54c9517">



## Step 2: Check for Existing Vector Store
* The function `vector_store_check` verifies if a Milvus vector store already exists for the specified uri

       def vector_store_check(uri):

* Extracts the directory path from the `uri`

       head = os.path.split(uri)

* Creates the directory path if it doesn't already exist to avoid file-not-found errors

       os.makedirs(head[0], exist_ok=True)

* Connects to the Milvus database using the default connection

      connections.connect("default", uri=uri)

* Checks if the collection "IT_support" exists in the database and returns True if it does, False otherwise

       return utility.has_collection("IT_support")

   <img width="388" alt="vect_str_check" src="https://github.com/user-attachments/assets/c77cb8ae-5fae-4ec6-b8cb-e695be6903f0">

## Step 3: Create New Vector Store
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

## Step 4: Load Existing Vector Store
* Loads the vector store from the specified collection name "IT_support" in Milvus, using an embedding function and connection URI

            vector_store = Milvus(
                collection_name="IT_support",
                embedding_function=get_embedding_function(),
                connection_args={"uri": uri},
            )
* The `load_existing_db` function loads an existing vector store in the Milvus database, using the specified collection name and embedding function. This function allows reusing previously stored vectors without re-computation

   <img width="430" alt="ld_vect_str" src="https://github.com/user-attachments/assets/d2bbb2a5-a38d-47b6-b342-f73cdf4e4ee0">

## Step 5: Importing milvus functions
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