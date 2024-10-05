Jupyter is a powerful open-source platform for interactive computing . Here's a comprehensive overview of Jupyter, focusing on its key aspects.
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
![image](https://github.com/user-attachments/assets/d1ae21c1-9e97-4bf5-bcc7-0b40dcdf171a)


2. Verify the installation 

```
jupyter --version
```
![image](https://github.com/user-attachments/assets/70dad2ee-455b-4b39-9836-00cef6cf3ad5)


You should see the Jupyter version along with additional tool versions.

3. Launch Jupyter Notebook

```
jupyter notebook
```
![image](https://github.com/user-attachments/assets/8a53aa6c-1c1c-4f9d-a21b-81580da99825)

This will open a browser window where you can create and manage notebooks.
![image](https://github.com/user-attachments/assets/577a2054-307c-4468-9c15-2a6bdf454c3d)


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
![image](https://github.com/user-attachments/assets/6d5cb065-9552-4e29-a5e4-0e9c6e5ee9c5)

* Set a password

```
jupyter notebook password
```
![image](https://github.com/user-attachments/assets/69152bbe-5ea1-4154-bd6c-b865b373adab)

## Custom Themes & Extensions
* Install Jupyter themes for a customized interface:

```
pip install jupyterthemes

```
![image](https://github.com/user-attachments/assets/e9b97961-fe22-44dd-9189-5cfc07a24175)
```
jt -t <theme-name>
```
![image](https://github.com/user-attachments/assets/4795d24a-e25e-40ce-939c-29e0db91625b)

* Use extensions like JupyterLab for an enhanced experience:

```
pip install jupyterlab
```
![image](https://github.com/user-attachments/assets/a7c1d38c-0a80-4113-90e1-74ef860303ca)

# 3. Implementation
## Creating a Notebook
1. Open Jupyter in a browser.
2. Click on "New" → "Python 3" to create a new Python notebook.
3. Each notebook consists of cells where you can enter Python code or markdown for documentation.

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
![image](https://github.com/user-attachments/assets/5646c6bd-c8ec-4e38-a74c-457de3e46bb5)

## Saving and Exporting Notebooks
* Save your work by clicking the **Save** button or pressing `Ctrl+S`.
* Export notebooks as PDFs, HTML, or LaTeX via **File → Download as**.
# 4. Usage (for Producing Results/Reports)
## Markdown Cells
* Use Markdown cells to create well-formatted reports with titles, headings, bullet points, links, and code formatting.

Example:

```
# Heading 1
## Heading 2
- Bullet point
```
## Visualization and Reporting
* Jupyter is excellent for creating visual reports:
```
import seaborn as sns
sns.set(style="darkgrid")
iris = sns.load_dataset("iris")
sns.pairplot(iris, hue="species")
```
![image](https://github.com/user-attachments/assets/32a4e657-070c-46d3-a7f9-3fbd8c08405a)

## Exporting as Reports
* Use `nbconvert` to convert notebooks into reports (PDF, HTML):
```
jupyter nbconvert --to pdf my_notebook.ipynb
```
# 5. Troubleshooting
## Common Issues
1. **Jupyter doesn’t launch in a browser**: Ensure that the port 8888 is not blocked and use:

```
jupyter notebook --no-browser
```
![image](https://github.com/user-attachments/assets/38b3561c-0c6d-49e7-8f06-b39b81529892)


        
   Open the provided link in your browser manually.

2. **Kernel Errors**: Restart the kernel by clicking **Kernel → Restart**.

3. **Libraries not found**: Ensure you have the required libraries installed by running:

```
pip install <package-name>
```
![image](https://github.com/user-attachments/assets/1345ec8c-882a-4bff-85ed-01461d4d9d6a)

## Debugging Tips
* View detailed error logs by navigating to the terminal where Jupyter is running.
* Use `%debug` magic command to step into any errors within the notebook.
