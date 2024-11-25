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
from langchain_core.prompts import ChatPromptTemplate
from langchain_mistralai.chat_models import ChatMistralAI
from langchain_milvus import Milvus
from langchain_community.document_loaders import WebBaseLoader, RecursiveUrlLoader
from bs4 import BeautifulSoup
from sentence_transformers import SentenceTransformer
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_huggingface import HuggingFaceEmbeddings
```
![Screenshot 2024-11-25 005325](https://github.com/user-attachments/assets/cdf619a6-cfb0-4e2f-8b91-e151944e6422)


## **2.Setting up and loading the environment**
```
load_dotenv()
MISTRAL_API_KEY = os.environ.get("MISTRAL_API_KEY")
MILVUS_URI = "/app/milvus/milvus_vector.db"
MODEL_NAME = "sentence-transformers/all-MiniLM-L12-v2"
MAX_TEXT_LENGTH = 5000
```
![image](https://github.com/user-attachments/assets/192252e1-fa5e-4d9d-ab4c-92aa386fba4d)
## 3.Document chaining
The create_stuff_documents_chain is used to combine retrieved documents for generating AI responses
```
document_chain = create_stuff_documents_chain(chat_model, prompt)
```
![Screenshot 2024-11-25 010108](https://github.com/user-attachments/assets/ad9cdef2-80fa-4be4-945a-4a8d0b199e32)
## 4.Text splitting
LangChain's `RecursiveCharacterTextSplitter` splits large documents into smaller chunks for processing
```
text_splitter = RecursiveCharacterTextSplitter(
         chunk_size=500,
         chunk_overlap=200,
         is_separator_regex=False
     )
     docs = text_splitter.split_documents(documents)
```
![image](https://github.com/user-attachments/assets/5f607d80-5e54-49f6-9266-549ec755f536)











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
## Document Processing
Documents are preprocessed using `RecursiveCharacterTextSplitter` from LangChain to ensure they are manageable for retrieval
```
text_splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=200)
     docs = text_splitter.split_documents(documents)
```
![Screenshot 2024-11-25 011144](https://github.com/user-attachments/assets/bb1df1ad-ff5a-4801-afd9-eb9a90698237)
## Retriever Logic
A custom retriever (ScoreThresholdRetriever) is built using LangChain's BaseRetriever. It extends functionality for document retrieval
```
class ScoreThresholdRetriever(BaseRetriever)
```
![image](https://github.com/user-attachments/assets/180d5760-a9ac-4c20-980d-c8f883b412d4)

## Document Chain execution
Retrieved documents are passed into a document chain to generate context-aware responses
```
response = document_chain.invoke({
         "input": query,
         "context": retrieved_documents
     })
```
![Screenshot 2024-11-25 012509](https://github.com/user-attachments/assets/e02cc64d-a48a-4fee-b856-d5499d7ab059)





# Usage


## Splitting text
LangChain's RecursiveCharacterTextSplitter automatically handles document splitting
```
split_docs = split_documents(documents)
```
![Screenshot 2024-11-25 003338](https://github.com/user-attachments/assets/96f7c35b-bef5-42ff-9d8a-e0bc8d809bed)

## Retriever with Custom Logic
Use the `ScoreThresholdRetriever` to retrieve documents based on similarity scores
```
retrieved_docs = retriever.get_related_documents(query_embedding, collection)
```
![image](https://github.com/user-attachments/assets/5653ac7f-838d-4d71-95b1-9c70b6ba2849)




# Troubleshooting


1. **Schema Mismatch:**
Make sure that the vector dimensionality in the Milvus collection matches the vectors being inserted.

2. **MistralAI API Key Errors:**
Verify that the MistralAI API key is set correctly and has the necessary permissions.

3. **Document loading issues:**
* The document loading and embedding process may fail if the file path is incorrect or inaccessible, such as with document_path = "data/textbook".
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

