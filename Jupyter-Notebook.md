Jupyter is a powerful open-source platform for interactive computing . Here's a comprehensive overview of Jupyter, focusing on its  key aspects.
# Contents
1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/_new?wiki%5Bname%5D=_Footer#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/_new?wiki%5Bname%5D=_Footer#2-configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/_new?wiki%5Bname%5D=_Footer#3-implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/_new?wiki%5Bname%5D=_Footer#4-usage-for-producing-resultsreports)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/_new?wiki%5Bname%5D=_Footer#5-troubleshooting)

# 1. Installation
Further installation instructions can be found on the [jupyter notebook](https://docs.jupyter.org/en/latest/install.html)
## Prerequisites
* Python 3.7 or later
* pip (Python package manager)

## Installation Steps
1. Install Jupyter Notebook via `pip` 

 ```
 pip install notebook
 ```
![image](https://github.com/user-attachments/assets/d9dd13ee-d9a6-415b-9a1d-be94f91ca97f)




2. Verify the installation 

```
jupyter --version
```
![image](https://github.com/user-attachments/assets/8622710e-75ac-419e-a5e1-ed6286e3be11)





You should see the Jupyter version along with additional tool versions.

3. Launch Jupyter Notebook

```
jupyter notebook
```
![147](https://github.com/user-attachments/assets/6dcb656f-de0a-4555-be40-21c2ed4c6023)



This will open a browser window where you can create and manage notebooks.
![Untitled 102](https://github.com/user-attachments/assets/02c8a594-b91c-491b-8069-87903d437c56)
* You can even access the notebook by this url [http://localhost:6001/team1/jupyter](http://localhost:6001/team1/jupyter)





## Alternative Installation Methods:
* **Using Anaconda**: Install Jupyter as part of the Anaconda distribution

```
conda install -c conda-forge notebook
```
* **Docker**: Run Jupyter Notebooks inside a Docker container

```
docker run -p 8888:8888 jupyter/base-notebook
```
# 2. Configuration
## Default Configuration
* By default, Jupyter saves files in the current directory where it was launched.

* You can configure Jupyter by editing the `jupyter_notebook_config.py` file:

```
jupyter notebook --generate-config
```
![image](https://github.com/user-attachments/assets/92726275-6f39-4da9-8bbd-0daa1f0b8826)




* Set a password

```
jupyter notebook password
```
![image](https://github.com/user-attachments/assets/700328e8-622c-4cc0-8364-84e66e9f29b4)



## Custom Themes & Extensions
* Change the default notebook directory
* Edit `jupyter_notebook_config.py` to set the desired folder:
```
c.NotebookApp.notebook_dir = '/path/to/project-folder'
 
```
* Install Jupyter themes for a customized interface:

```
pip install jupyterthemes
```
![980](https://github.com/user-attachments/assets/c1573346-5561-4699-8a4a-9f5f5a0650ab)


```
jt -t <theme-name>
```
![image](https://github.com/user-attachments/assets/a2973375-b885-48e0-9e02-187c09d7dbda)
![097](https://github.com/user-attachments/assets/f7f158be-4f53-45ec-ba38-0320e6cd3ad9)




* Use extensions like JupyterLab for an enhanced experience:

```
pip install jupyterlab
```
![149](https://github.com/user-attachments/assets/a93eaa92-60da-4162-a538-74ae512079e9)



# 3. Implementation
## Installing Jupyter and IPython kernel
* To include Jupyter and the IPython kernel, add the following lines to your Dockerfile: 
```
RUN /bin/bash -c "source ~/.bashrc && mamba install -c conda-forge jupyter ipykernel"
```
## Installing kernel for the environment
```
RUN /root/miniconda3/envs/team1_env/bin/python -m ipykernel install --name team1_env --display-name "Python (team1_env)"
```
## Specify the required ports in the Dockerfile
```
EXPOSE 6001
```
![Screenshot 2024-11-21 113236](https://github.com/user-attachments/assets/96e8b1c6-7d9e-48b8-9893-4160fcc10524)
## Launching the jupyter
```
jupyter notebook
```
* Configure the default command to launch Jupyter
```
CMD ["jupyter", "notebook", "--port=6001", "--no-browser", "--ip=0.0.0.0"]
```


## Creating a Notebook
1. Open Jupyter in a browser.
2. Click on "New" → "Python 3" to create a new Python notebook.
3. Each notebook consists of cells where you can enter Python code or markdown for the documentation.

## Example Code
```
# Sample Python code in a Jupyter cell
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(0, 10, 100)
y = np.sin(x)

plt.plot(x, y)
plt.show()
```
![879](https://github.com/user-attachments/assets/eb8b5ba1-3ba2-4032-a904-1eede0e4ef0e)



## Saving and Exporting Notebooks
* Save your work by clicking the **Save** button or pressing `Ctrl+S`.
* Export notebooks as PDFs, HTML, or LaTeX via **File → Download as**.
# 4. Usage 
## Function to create Vector Store (Milvus database)
* Creates the milvus directory if it doesn’t already exist, then attempts to connect to the database file. Returns a boolean indicating whether the database was successfully found
```
def vector_store_check(uri):
    """
    Returns response on whether the vector storage exists

    Returns:
        boolean
    """
    # Create the directory if it does not exist
    head = os.path.split(uri)
    os.makedirs(head[0], exist_ok=True)
    
    # Connect to the Milvus database
    connections.connect("default", uri=uri)

    # Return True if exists, False otherwise
    return utility.has_collection("IT_support")

print("Function `vector_store_check` defined.")
```

![Screenshot 2024-11-21 101130](https://github.com/user-attachments/assets/9b0e8e01-5f2d-4eae-8f43-36cc951eb78b)


## Function to clean the text 
* This function removes extra whitespace and blank lines from given input,returning a more readable,compact version of the text.
```
def clean_text(text):
    """Further clean the text by removing extra whitespace and new lines."""
    lines = (line.strip() for line in text.splitlines())
    cleaned_lines = [line for line in lines if line]
    return '\n'.join(cleaned_lines)

print("Function `clean_text` defined.")
```
![Screenshot 2024-11-21 100459](https://github.com/user-attachments/assets/21e3e42c-ee7c-4e32-ab0f-0e071d507034)
## Function to Clean and Extract Text from HTML Content
* This function parses HTML content, removes unnecessary elements scripts, styles, headers, footers, and navigation elements, and extracts the main text. If a element is present, the function prioritizes its content. The cleaned content is returned as plain text, free from HTML tags and unnecessary whitespace.
```
def clean_text_from_html(html_content):
    """Clean HTML content to extract main text."""
    soup = BeautifulSoup(html_content, 'html.parser')

    # Remove unnecessary elements
    for script_or_style in soup(['script', 'style', 'header', 'footer', 'nav']):
        script_or_style.decompose()

    main_content = soup.find('main')
    if main_content:
        content = main_content.get_text(separator='\n')
    else:
        content = soup.get_text(separator='\n')

    return clean_text(content)

print("Function `clean_text_from_html` defined.")

```
![Screenshot 2024-11-21 102005](https://github.com/user-attachments/assets/1d765eaa-95af-4a7a-8005-84e5b7ff1d0a)
## Function for loading documents from the web
* Recursively load documents from the web according to CORPUS_SOURCE, ensuring that only pages within the base_url of CORPUS_SOURCE are retrieved. The function returns the loaded documents.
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

print("Function `load_documents_from_web` defined.")
```
![Screenshot 2024-11-21 102724](https://github.com/user-attachments/assets/abbfe454-0650-429d-ae5d-2ab3d6d5c0f5)


    

# 5. Troubleshooting
## Common Issues
1. Unable to access Jupyter in browser: 
Verify port configuration: Ensure that port `6001` is properly exposed and correctly mapped in your Docker run command

2. Check firewall settings: Make sure no firewall rules are restricting access to port 6001.       
3. Kernel Errors: Restart the kernel by clicking Kernel → Restart.
4. Ensure the IP address is correct: Confirm you are using the appropriate IP address or localhost if the service is running locally.
5. Notebook Missing: Verify the directory you used to launch the Jupyter Notebook.
6. Rebuild the container: If changes to Jupyter are not applied after updating the Dockerfile, rebuild the Docker image.
```
docker build -t team1-app 
```




## Debugging Tips
* View detailed error logs by navigating to the terminal where the Jupyter is running.
* Use `%debug` magic command to step into any errors within the notebook.
