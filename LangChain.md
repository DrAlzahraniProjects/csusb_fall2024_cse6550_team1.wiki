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
## Step 1: Configure MistralAI API Key
Set up your MistralAI API key for language model integration
```
import os

# Configure the MistralAI API key
os.environ["MISTRALAI_API_KEY"] = "your_mistralai_api_key"
print("MistralAI API key configured.")
```
![tyu](https://github.com/user-attachments/assets/fe8d50ea-63cc-46d2-8071-e50dc8ad6b8c)


## Step 2: Set Up Milvus Connection
Configure a connection to Milvus, which will serve as the vector database
```
def configure_milvus_connection(uri: str = MILVUS_URI):
    """
    Configure the connection to the Milvus database.

    Args:
        uri (str, optional): Path to the local Milvus db. Defaults to MILVUS_URI.
    """
    # Connect to Milvus using the provided URI
    connections.connect("default", uri=uri)
    print(f"Connected to Milvus at {uri}")
```
![yui](https://github.com/user-attachments/assets/bfdccb79-c060-478d-a38a-4087188425d1)
![image](https://github.com/user-attachments/assets/de4f23e7-4b7f-449f-bcd5-987f510dcc7f)




# Implementation
## Example:Creating a Milvus Collection and Inserting Data
* To store vectors in Milvus, create a collection and insert vectors
```
from pymilvus import Collection, FieldSchema, CollectionSchema, DataType

# Define the schema for the Milvus collection
fields = [
    FieldSchema(name="id", dtype=DataType.INT64, is_primary=True, auto_id=True),
    FieldSchema(name="vector", dtype=DataType.FLOAT_VECTOR, dim=128)
]
schema = CollectionSchema(fields, description="Example collection for LangChain")

# Create a Milvus collection
collection = Collection(name="langchain_vectors", schema=schema)

# Insert some random vectors
import numpy as np
vectors = np.random.random((1000, 128)).tolist()  # Example vector data

# Insert into the collection
 collection.insert([vectors])
 print("Data inserted into Milvus collection.")
```
![ioa](https://github.com/user-attachments/assets/35cd486f-cca3-4879-8a02-bce5da8879a7)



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

* Schema Mismatch
Make sure that the vector dimensionality in the Milvus collection matches the vectors being inserted.

* MistralAI API Key Errors
Verify that the MistralAI API key is set correctly and has the necessary permissions.

## Debugging Tips:
Verify Milvus Collection Status
Make sure the collection exists and is loaded before performing searches:
```
if utility.has_collection("IT_support"):
        print("Collection already exists. Loading existing Vector Store.")
```
![image](https://github.com/user-attachments/assets/7652f10d-a900-4d33-80e0-69ffc593384e)

