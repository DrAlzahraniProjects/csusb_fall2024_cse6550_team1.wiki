

1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Mistral#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Mistral#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Mistral#implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Mistral#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Mistral#troubleshooting)

***


# Installation

To install mistral we need to have a latest python 3.11 version installed in your device you can check your python version by using python --version and Using an earlier version of Python may lead to compatibility issues or missing functionality when working with Mistral

![Screenshot 2024-11-23 204451](https://github.com/user-attachments/assets/33f7c771-61b0-4bac-b104-731717925451)
The above picture shows how to check your python version

Most of us get a question like why to use only the 3.11 version it is because of these factorsPerformance Enhancements like Python 3.11 includes numerous optimizations that improve execution speed. These enhancements can lead to better performance when running applications that involve complex computations or require significant processing power, which is common in AI and machine learning applications like Mistral. New Language Features Python 3.11 introduces new syntax features and standard library improvements that can enhance code clarity and reduce boilerplate code. These features might be leveraged by Mistral to offer a more efficient and user-friendly API

## 1.1 Required python packages

you can use this prompt in the command line if your system has python installed 

```bash
pip install langchain langchain-mistralai python-dotenv pymilvus
```

![mis](https://github.com/user-attachments/assets/b93c68b1-2a50-40eb-bf84-1259462de120)

Package description

## LangChain

Purpose: LangChain is a framework designed for building applications that utilize language models. It simplifies the process of integrating these models into various applications
Features:
Supports memory management, prompt templates, and modular components
Helps create complex workflows that can understand and generate human-like text

Usage in Mistral: LangChain provides the infrastructure for Mistral to handle text generation and document retrieval efficiently

## LangChain-Mistralai

Purpose: This package serves as a specialized integration between LangChain and Mistral AI.
Features:
Provides the necessary tools and interfaces to connect Mistral’s text generation capabilities with LangChain’s structured workflows

Usage in Mistral: It allows developers to seamlessly leverage Mistral’s advanced language models within the LangChain framework, enhancing functionality and usability



## Python-Dotenv

Purpose: Python-Dotenv is a library that helps manage environment variables from a .env file
Features:
Allows sensitive information like API keys to be stored securely and loaded into your application without hardcoding them into your source code

Usage in Mistral: It is used to load the Mistral API key securely, ensuring that sensitive data remains private and reduces the risk of accidental exposure in your codebase



## Pymilvus

Purpose: Pymilvus is the Python SDK for Milvus, a vector database designed for managing and searching large-scale vector data
Features:
Provides efficient storage and retrieval capabilities for high-dimensional data, crucial for tasks involving AI and machine learning

Usage in Mistral: Pymilvus can be used to enhance the retrieval capabilities of Mistral, particularly for semantic searches, allowing Mistral to perform well with vectorized data

we can conclude that these packages are essential for the proper functioning of Mistral, enabling it to utilize language models effectively, manage sensitive configurations securely, and interact with databases for document retrieval and storage. Always ensure that you have the latest versions compatible with Python 3.11 to avoid any issues during development



## 1.2 Milvus Database

Mistral uses Milvus as a vector database to store and retrieve document embeddings. Install and set up Milvus by following the instructions in the [Milvus Installation Guide](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Milvus).

![Screenshot 2024-11-23 205127](https://github.com/user-attachments/assets/31d8068e-0ee2-49aa-b18f-ed2893b9e700)


Mistral uses milvus in different kinds like 

Vector Database Functionality:

Document Embeddings: In NLP and AI, document embeddings are numerical representations that capture a document’s semantic meaning, enabling effective search and comparison. 

Semantic Search: Milvus manages and queries vector data, supporting semantic search to retrieve documents by relevance rather than exact matches—essential for context-driven applications like Mistral

Performance and Scalability:

Efficient Retrieval: Milvus uses optimized algorithms for fast retrieval of relevant documents, ensuring a responsive user experience. 

Scalability: As Mistral handles more data and queries, Milvus scales seamlessly, supporting growth in user engagement and data volume without performance loss.

Integration with AI Workflows:


AI and ML Support: Milvus integrates well with AI and ML frameworks, making it ideal for Mistral’s architecture by streamlining embedding generation and model inference. 

Real-Time Data Handling: It supports real-time data updates, essential for dynamic applications like chatbots and interactive systems.

## 1.3 Python Environment
Make sure your environment is set up with Python 3.10 or later. You can create a virtual environment to avoid dependency conflicts:

```bash
python -m venv myenv
source myenv/bin/activate  # On Windows use `myenv\Scripts\activate`
```

This setup is for creating a virtual environment in Python, which is an isolated workspace for managing dependencies and packages for a specific project.

1. Python Environment Setup: Ensures your project uses Python 3.10 or later, as different Python versions might handle packages and syntax differently.

2. Virtual Environment Creation: Python -m venv myenv creates a virtual environment named myenv. This directory will store all the necessary libraries and dependencies specifically for this project.

3. Activating the Environment: Source myenv/bin/activate (or myenv\Scripts\activate on Windows) "activates" the environment. Once activated, any packages you install will be isolated within myenv instead of affecting the global Python installation on your machine.


***


# Configuration


Configuring Mistral involves setting up environment variables and preparing the connection to your vector store. Here’s how you can do that:

Environment Variables: Create a .env file in your project directory to store sensitive information such as your Mistral API key.
![Screenshot 2024-11-23 210129](https://github.com/user-attachments/assets/375c83b9-804b-49f7-ac98-4f417d84d0d1)


Connecting to Milvus: Ensure you have the connection details to your Milvus instance ready. For local instances, the URI it looks like tcp://localhost:19530

***


# Implementation

Now that you have everything set up, it’s time to implement Mistral in your project. Here’s a simplified example of how you can integrate Mistral into a retrieval-augmented generation (RAG) model:

1. Import Necessary Libraries:


![Screenshot 2024-10-28 044248](https://github.com/user-attachments/assets/a8b0d505-2f6b-4d40-93d4-5dff73ba1551)




2. Load Environment Variables:

![Screenshot 2024-10-28 044330](https://github.com/user-attachments/assets/62644dd2-4dab-4fe1-92db-a581c6ace8fb)


3. Initialize Mistral:

![Screenshot 2024-10-28 044403](https://github.com/user-attachments/assets/2914e3e4-28f3-4cc2-9e8b-c4c41ef848de)


4. Set Up Vector Store:

![Screenshot 2024-10-28 044602](https://github.com/user-attachments/assets/51f3124b-cfbd-488a-8dd6-7c5907b26410)



5. Creating the Retrieval Chain:

![Screenshot 2024-10-28 044639](https://github.com/user-attachments/assets/c8b1abf9-16a0-4251-805f-d4ca1b6b8720)



***


# Usage
## 1. Running the Application

To run the mistral application we need to use the following command
```bash
streamlit run app.py
```
Keeping in mind that we have all the required softwares and libraries that has been installed in our machine as discussed in the previous steps and by running this command it will start the streamlit app allowing the users to interact with the chatbot


## 2. Interacting with the Chatbot

Mistral's integration with the chatbot is achieved through the following steps:

The Mistral Integration in the Campus IT Support Chatbot is key to enabling the system to provide accurate and contextually relevant answers to user queries. Below is an in-depth breakdown of how Mistral integrates with the chatbot via multiple methods in the code:

**2.1 run_query() Method**

The run_query() function is responsible for orchestrating the entire process of handling a user's query, retrieving the relevant documents, and generating a response using Mistral. This is the function called when a user interacts with the chatbot interface.

**prompt**: The query provided by the user.

**Return Value:** This function returns a tuple containing:
The generated response (response).
The retrieved documents (retrieved_docs), which are used as context for generating the answer.

**Retrieve Documents:** The first step in RAG is to fetch the most relevant documents from the knowledge base, which is stored in Milvus (a vector database). The retrieve_documents() function is responsible for performing the document retrieval:

```bash
retrieved_docs = retrieve_documents(prompt)
```
This function uses vector search techniques to find the closest matching documents based on the embeddings of the query and the documents.

**Generate Response Using Mistral:** Once the documents are retrieved, the mistral_generate_response() function is invoked. This function takes the user's query and the retrieved documents as input and uses Mistral to generate a contextually relevant response.

```bash
response = mistral_generate_response(prompt, retrieved_docs)
```
Mistral processes the prompt and documents, understanding the context and generating a well-formed, human-like response.

**Return the Results:** The function returns the generated response and the source (the documents retrieved) as a tuple:
```bash
return response, retrieved_docs
```

This tuple is used in the run_query() method to provide the answer and display the corresponding sources to the user.

2.2 initialize_milvus() Method

Before any document retrieval can happen, the Milvus vector store must be initialized. The initialize_milvus() function ensures that the vector store is ready for queries.

Function Description
```bash
def initialize_milvus():
    """
    Initialize the vector store for storing the embeddings of the questions.
    """

```



**Check if Already Initialized:** The function checks if the vector store has been initialized by inspecting an environment variable (vector_store_initialized). This ensures that the vector store is only initialized once to avoid redundant setup.
```bash
if not hasattr(os.environ, "vector_store_initialized"):
    # Initialize Milvus vector store here
    os.environ.vector_store_initialized = True
```


**Milvus Initialization:** If the vector store hasn't been initialized, it proceeds with the setup. This involves connecting to Milvus and loading the embeddings of the knowledge base into memory, so that the chatbot can use it for retrieving relevant documents during query processing.

Initialization Function:

![Screenshot 2024-11-24 162744](https://github.com/user-attachments/assets/6fb215a6-0427-48eb-974b-32069a2550ef)






## 3.  Feedback Handling

Feedback mechanisms play a crucial role in enhancing the chatbot's performance and user satisfaction over time. By capturing user feedback on each response, such as through "like" or "dislike" buttons or more detailed feedback forms, the system can identify areas for improvement. This feedback data can then be stored in a structured format and analyzed to understand patterns, such as frequent inaccuracies or common user preferences.

For example, if users consistently mark certain responses as unhelpful, the chatbot can flag those cases for review. These flagged interactions can guide developers in retraining the underlying Mistral model or refining the retrieval logic used in conjunction with the Milvus vector store. Feedback can also help optimize the chatbot’s natural language understanding capabilities, ensuring more precise query processing.

Additionally, feedback mechanisms can enable automated improvements. By integrating this data into a reinforcement learning loop, the chatbot can dynamically adjust its algorithms or weighting criteria for retrieved content. Over time, this results in a system that not only learns from its mistakes but also aligns more closely with user expectations, making interactions more intuitive, accurate, and engaging.

## 4.Data Extraction and Analysis

* **Application:** Converts unstructured data into structured information, which is crucial for sectors like healthcare and finance that depend on data processing.

* **Usage:** Mistral is perfect for text analysis, market research, and interpreting survey findings since it can analyse massive text volumes to find certain data points, patterns, or trends.

## 5.Interpretation and Positioning

* **Application:** Localise material for various locales and cultures or translate text between languages.

* **Usage:** To enhance the quality of translation for specialised or low-resource languages, fine-tune Mistral for particular languages, particularly when combined with language-specific data.

***



# Troubleshooting
Here are some common issues and solutions:
## 1. Missing or Incorrect API Key

* **Issue:** A missing or incorrect API key causes the chatbot to experience issues or not start at all.

* **Error Message**: ValueError: "MISTRAL_API_KEY not found in .env"

**Solution:** Make sure the following line in the.env file in your project directory has your Mistral API key:
```
MISTRAL_API_KEY=your_api_key_here
```
Check that the API key corresponds to the one specified in your Mistral account settings if the problem continues.

<img width="406" alt="Screenshot 2024-10-27 at 2 24 27 PM" src="https://github.com/user-attachments/assets/0066e64b-fd69-47eb-b4b0-cf3383fd0bff">


## 2. Document Retrieval Issues

* **Issue:** It is challenging to give precise answers since the chatbot is unable to locate pertinent support documents.

* **Solution:**

> * **Verify Document Path:** Make that `document_path` leads to a legitimate directory with troubleshooting instructions, FAQs, and IT help information.

> * **FAISS Index:** Make sure FAISS is set up and correctly indexed. Make sure FAISS is included in `requirements.txt` and use `pip install -r requirements.txt` to install all dependencies, since missing packages may cause retrieval to fail.


## 3. API Key Authentication Fails

* **Issue:** If the API key is entered improperly or has expired, the chatbot displays an authentication problem.

* **Solution:** Log into Mistral and check your credentials under account settings to double-check the API key.
To implement changes, restart the program after making any required updates to the`.env` file.

## 4. Logging Output for the Debugging 

* **Method:** Add logging to track important operations in order to troubleshoot document retrieval or response production difficulties. For example, record the papers that were obtained and the replies that were created inside the chatbot's primary purpose.

* **Implementation:** For more control over debugging output, use Python's logging package. 

For instance:
```
import logging
logging.basicConfig(level=logging.DEBUG)
logging.debug("Retrieved document for query: %s", retrieved_docs)
logging.debug("Generated response: %s", response)
```
## 5. Changing the Token Limit

* **Issue:** Low `max_tokens` settings might lead to brief, insufficient replies, which is particularly troublesome for IT help enquiries that are sophisticated.

* **Solution:** A larger number for max_tokens will permit full answers. `Max_token`s should be set between 200 and 500 to let the chatbot produce thorough responses for in-depth troubleshooting methods.
Balance completeness and performance by keeping an eye on reaction length and making necessary adjustments.

## 6. Verification of the Environment

* **Issue:** Unexpected behaviour may result from misconfigured Python environments or inconsistent package versions.

* **Solution:** To verify compatibility, examine installed packages and versions using `pip list`.
Create a virtual environment (`conda` or `venv`) to isolate dependencies, which will improve stability and lessen conflict.

***

