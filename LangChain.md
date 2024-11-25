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

Setting Up LangChain with MistralAI
Integrate MistralAI's LLM into LangChain
```
from langchain.llms import Mistral
from langchain.chains import SimpleChain

# Initialize the Mistral LLM
llm = Mistral(api_key=os.environ["MISTRALAI_API_KEY"], model_name="mistral-model")

# Create a simple chain for processing text
chain = SimpleChain(llm=llm, input_key="text", output_key="response")

# Example input
input_text = "Explain the benefits of using Milvus for vector search."

# Get the response from the chain
response = chain({"text": input_text})
print("LLM Response:", response["response"])
```

![fgh](https://github.com/user-attachments/assets/5ece2aee-f7a3-4c31-90d6-deb3ffd4dbbf)




# Troubleshooting
## Common Issues and Solutions

* **Schema Mismatch**
Make sure that the vector dimensionality in the Milvus collection matches the vectors being inserted.

* **MistralAI API Key Errors**
Verify that the MistralAI API key is set correctly and has the necessary permissions.
 

## Debugging Tips:
Verify Milvus Collection Status
Make sure the collection exists and is loaded before performing searches:
```
if utility.has_collection("IT_support"):
        print("Collection already exists. Loading existing Vector Store.")
```
![image](https://github.com/user-attachments/assets/7652f10d-a900-4d33-80e0-69ffc593384e)

