# Contents
LangChain is a framework that simplifies building applications using large language models by integrating them with external data, tools, and APIs. It allows for modular development, enabling tasks like data retrieval, summarization, and question-answering.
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
```
pip install langchain
```
![image](https://github.com/user-attachments/assets/4ab39599-e271-499e-a730-5b023b4afa90)



# Configuration
## Step 1: Configure MistralAI API Key
Set up your MistralAI API key for language model integration:
```
import os

# Configure the MistralAI API key
os.environ["MISTRALAI_API_KEY"] = "your_mistralai_api_key"
print("MistralAI API key configured.")
```
![image](https://github.com/user-attachments/assets/d75586c2-b7dd-4211-a49d-e0ff08bee563)

## Step 2: Set Up Milvus Connection
Configure a connection to Milvus, which will serve as the vector database:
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
![image](https://github.com/user-attachments/assets/2994bb6a-389f-4f58-83d4-cbaa7e060179)


# Implementation
## Example:Creating a Milvus Collection and Inserting Data
* To store vectors in Milvus, create a collection and insert vectors:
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
![image](https://github.com/user-attachments/assets/f9254f66-68c6-4635-be04-d1557dd233ff)


# Usage

Setting Up LangChain with MistralAI
Integrate MistralAI's LLM into LangChain:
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
How we actually implemented in the project is listed below
![image](https://github.com/user-attachments/assets/e1b1293c-0236-41a0-b57b-faf0906eb2b9)


# Troubleshooting
## Common Issues and Solutions

* Schema Mismatch:
Make sure that the vector dimensionality in the Milvus collection matches the vectors being inserted.

* MistralAI API Key Errors:
Verify that the MistralAI API key is set correctly and has the necessary permissions.

## Debugging Tips:
Verify Milvus Collection Status
Make sure the collection exists and is loaded before performing searches:
```
if utility.has_collection("IT_support"):
        print("Collection already exists. Loading existing Vector Store.")
```
![image](https://github.com/user-attachments/assets/2fa6a734-55dc-4fea-ad67-889c643c04b3)
