# Contents
LangChain is a framework designed to streamline the development of applications powered by large language models (LLMs). It provides tools and abstractions to build applications for tasks such as natural language processing, question answering, information retrieval, and generative AI. LangChain emphasizes modularity, making it easier to integrate various components like models, prompts, tools, and memory to create robust applications.

1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/LangChain#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/LangChain#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/LangChain#implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/LangChain#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/LangChain#troubleshooting)

# Installation
Further installation instructions can be found on the [LangChain](https://python.langchain.com/v0.1/docs/get_started/installation/)
## Prerequisites
* Python 3.8 or later
* pip (Python package manager)
## Installation Steps

**Create a requirements.txt file to list all project dependencies**

* Start by creating a requirements.txt file to specify all the essential  libraries for the project

* Include dependencies like LangChain, FAISS, and Hugging Face, along with any other required packages

* Save the following content in a file named requirements.txt located in your project directory
```
streamlit
jupyter
langchain
langchain-core
langchain-community
langchain-huggingface
sentence-transformers
langchain-text-splitters
langchain-mistralai
sentence-transformers
faiss-cpu
mistralai
pymilvus
pydantic==2.5.2
yake
pandas
numpy
```
![image](https://github.com/user-attachments/assets/73107f97-b1a2-480d-83e7-0857887d09dc)

**Copy the requirements**
*  Copy `requirements.txt` into the Docker Container
* To make the `requirements.txt` file accessible within the Docker container, include it using the following command in your Dockerfile
```
COPY requirements.txt /app/requirements.txt
```

**Install Python dependencies listed in `requirements.txt`**
* After adding the `requirements.txt` file to the container, run the following command to install the specified dependencies
```
RUN mamba install --yes --file requirements.txt && mamba clean --all -f -y
```
**Langchain installation using pip**







* Install Langchain using pip
```
pip install langchain
```
![qwe](https://github.com/user-attachments/assets/330c207c-7ad1-4595-befe-bcba78247ba8)
* Install additional dependencies using pip
```
pip install transformers
pip install torch
```
![wer](https://github.com/user-attachments/assets/7a1ba8f2-c6b1-4d7b-8069-75a868028833)


![ert](https://github.com/user-attachments/assets/1a54831e-45cc-4989-ad31-6f0f6c469a13)


![rty](https://github.com/user-attachments/assets/524811c9-8699-409b-8a9b-9f095840e747)





# Configuration
## 1.Import the required libraries
```
from dotenv import load_dotenv
from langchain.chains.combine_documents import create_stuff_documents_chain
from langchain.schema import Document
from langchain_core.prompts import PromptTemplate, ChatPromptTemplate
#from langchain_mistralai import MistralAIEmbeddings
from langchain_mistralai.chat_models import ChatMistralAI
#from langchain_cohere import ChatCohere
from langchain_milvus import Milvus
from langchain_community.document_loaders import WebBaseLoader, RecursiveUrlLoader
from bs4 import BeautifulSoup
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain.chains import create_retrieval_chain
from langchain_huggingface import HuggingFaceEmbeddings
```
![Screenshot 2024-11-24 210815](https://github.com/user-attachments/assets/78ba60cf-159b-44c2-89f6-d5c3a24b3d54)

## **2.Setting up and loading the environment**
```
load_dotenv()
MISTRAL_API_KEY = os.environ.get("MISTRAL_API_KEY")
```
![image](https://github.com/user-attachments/assets/a29883bb-a841-4f5c-9254-b3e6b4ad2c9b)


## **3.Configuring the Embedding Function**

```
def get_embedding_function():
    """
    returns embedding function for the model

    Returns:
        embedding function
    """
    embedding_function = HuggingFaceEmbeddings(model_name=MODEL_NAME)
    return embedding_function
```
![Screenshot 2024-11-24 212620](https://github.com/user-attachments/assets/de4a8a62-1c6b-4fd1-856e-90091ce81f8c)





# Implementation
## Constructing the Chat Prompt
```
def create_prompt():
    """
    Create a prompt template for the RAG model

    Returns:
        PromptTemplate: The prompt template for the RAG model
    """
    # Define the prompt template
    PROMPT_TEMPLATE = """
    You are an AI assistant that provides answers strictly based on the provided context. Adhere to these guidelines:
     - Only answer questions based on the content within the <context> tags.
     - If the <context> does not contain information related to the question, respond only with: "I don't have enough information to answer this question."
     - For unclear questions or questions that lack specific context, request clarification from the user.
     - Provide specific, concise ansewrs. Where relevant information includes statistics or numbers, include them in the response.
     - Avoid adding any information, assumption, or external knowledge. Answer accurately within the scope of the given context and do not guess.
     - If information is missing, respond only with: "I don't have enough information to answer this question."
    """

    prompt = ChatPromptTemplate.from_messages([
        ("system", PROMPT_TEMPLATE),
        ("human", "<question>{input}</question>\n\n<context>{context}</context>"),
    ])
    print("Prompt Created")

    return prompt
```
![Screenshot 2024-11-24 214648](https://github.com/user-attachments/assets/3c30a5aa-3ac1-4e60-b5f9-438fa989bea9)




# Usage
## Initialize the vector store for the RAG model
```
def initialize_milvus(uri: str=MILVUS_URI):
    """
    Initialize the vector store for the RAG model

    Args:
        uri (str, optional): Path to the local milvus db. Defaults to MILVUS_URI.

    Returns:
        vector_store: The vector store created
    """
    if vector_store_check(uri):
        vector_store = load_existing_db(uri)
    else:
        embeddings = get_embedding_function()
        print("Embeddings Loaded")
        documents = load_documents_from_web()
        print("Documents Loaded")
        print(len(documents))

        # Split the documents into chunks
        docs = split_documents(documents=documents)
        print("Documents Splitting completed")

        vector_store = create_vector_store(docs, embeddings, uri)

    return vector_store
```
![Screenshot 2024-11-24 221915](https://github.com/user-attachments/assets/350e4dc6-f604-42d4-bcfb-31db1626dfdb)


## Load documents from the web
```
def load_documents_from_web():
    """
    Load the documents from the web and store the page contents

    Returns:
        list: The documents loaded from the web
    """
    loader = RecursiveUrlLoader(
        url=CORPUS_SOURCE,
        prevent_outside=True,
        base_url=CORPUS_SOURCE
        )
    raw_documents = loader.load()

    # Ensure documents are cleaned
    cleaned_documents = []
    for doc in raw_documents:
        cleaned_text = clean_text_from_html(doc.page_content)
        cleaned_documents.append(Document(page_content=cleaned_text, metadata=doc.metadata))

    return cleaned_documents
```
![Screenshot 2024-11-24 222410](https://github.com/user-attachments/assets/7a8a8fdd-1fd2-407d-be55-6d0a5e43dbfd)
## Cleaning the text
```
def clean_text(text):
    """
    Clean the text by removing extra spaces and empty lines

    Args:
        text (str): The text to clean

    Returns:
        str: The cleaned text
    """
    lines = (line.strip() for line in text.splitlines())
    cleaned_lines = [line for line in lines if line]
    return '\n'.join(cleaned_lines)
```
![Screenshot 2024-11-24 222738](https://github.com/user-attachments/assets/e3a0e3e9-6edb-4be2-a4cd-8eab56b79741)
### Splitting the documents into chunks
```
def split_documents(documents):
    """
    Split the documents into chunks

    Args:
        documents (list): The documents to split

    Returns:
        list: list of chunks of documents
    """
    # Create a text splitter to split the documents into chunks
    text_splitter = RecursiveCharacterTextSplitter(
        chunk_size=1000,  # Split the text into chunks of 1000 characters
        chunk_overlap=300,  # Overlap the chunks by 300 characters
        is_separator_regex=False,  
    )
    # Split the documents into chunks
    docs = text_splitter.split_documents(documents)
    return docs
```
![Screenshot 2024-11-24 223036](https://github.com/user-attachments/assets/7c791741-0aed-467f-9dda-1ec617e97896)
## Creating a vector store using the provided documents and embeddings
```
def create_vector_store(docs, embeddings, uri):
    """
    This function initializes a vector store using the provided documents and embeddings.

    Args:
        docs (list): A list of documents to be stored in the vector store.
        embeddings : A function or model that generates embeddings for the documents.
        uri (str): Path to the local milvus db

    Returns:
        vector_store: The vector store created
    """
    # Create a new vector store and drop any existing one
    vector_store = Milvus.from_documents(
        documents=docs,
        embedding=embeddings,
        collection_name="IT_support",
        connection_args={"uri": uri},
        drop_old=True,
    )
    print("Vector Store Created")
    return vector_store
```
![image](https://github.com/user-attachments/assets/538e5f3d-18cc-486d-9008-17167ee83b61)
## Loading an existing vector store from the local Milvus database specified by the URI
```
def load_existing_db(uri=MILVUS_URI):
    """
    Load an existing vector store from the local Milvus database specified by the URI.

    Args:
        uri (str, optional): Path to the local milvus db. Defaults to MILVUS_URI.

    Returns:
        vector_store: The vector store created
    """
    # Load an existing vector store
    vector_store = Milvus(
        collection_name="IT_support",
        embedding_function = get_embedding_function(),
        connection_args={"uri": uri},
    )
    print("Vector Store Loaded")
    return vector_store

if __name__ == '__main__':
    pass
```
![image](https://github.com/user-attachments/assets/622ac53f-a287-4d30-b708-f20ca8f21555)
 




# Troubleshooting


1. **Schema Mismatch:**
Make sure that the vector dimensionality in the Milvus collection matches the vectors being inserted.

2. **MistralAI API Key Errors:**
Verify that the MistralAI API key is set correctly and has the necessary permissions.

3. **Document loading issues:**
* The document loading and embedding process may fail if the file path is incorrect or inaccessible, such as with document_path = "data/textbook"
* Troubleshoot by verifying the existence and accessibility of the data/textbook directory and ensuring the files are in a supported format for loading 
 and embedding.
```
import os
print(os.listdir(document_path))
```
4. **Environment Variables Not Loaded Correctly:**
* The Mistral API key may not load correctly if the .env file is not properly configured or found, causing os.getenv("MISTRAL_API_KEY") to return None and raise a ValueError.
* To troubleshoot, verify that the .env file exists with the correct API key, confirm its location and the script's working directory, ensure proper file permissions, and print the API key for debugging.
```
print(f"Loaded API key: {os.getenv('MISTRAL_API_KEY')}")
```
 
5. **General Error Logging:**
To handle any unforeseen errors in the workflow, wrap critical sections with a try-except block.

