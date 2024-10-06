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
![image](https://github.com/user-attachments/assets/4955ff53-641a-43e4-bb65-73767a8f03ef)



2. Verify the installation 

```
jupyter --version
```
![image](https://github.com/user-attachments/assets/8c3bc41a-8c0c-4f3f-817c-fbdbc35041bc)




You should see the Jupyter version along with additional tool versions.

3. Launch Jupyter Notebook

```
jupyter notebook
```
![Untitled](https://github.com/user-attachments/assets/9de4fa80-938f-40dd-854c-6e50c48bf265)


This will open a browser window where you can create and manage notebooks.
![Untitled 102](https://github.com/user-attachments/assets/02c8a594-b91c-491b-8069-87903d437c56)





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
![image](https://github.com/user-attachments/assets/543aa686-e2d2-4b19-9cfd-6daf5a13f0fb)



* Set a password

```
jupyter notebook password
```
![image](https://github.com/user-attachments/assets/4eae385d-da1f-4fcb-af75-56b87e11acd5)


## Custom Themes & Extensions
* Install Jupyter themes for a customized interface:

```
pip install jupyterthemes
```
![Untitled 3](https://github.com/user-attachments/assets/75efcde5-0bc2-48ce-a46d-1dd6dc9c4cca)

```
jt -t <theme-name>
```
![image](https://github.com/user-attachments/assets/a2973375-b885-48e0-9e02-187c09d7dbda)
![6](https://github.com/user-attachments/assets/7a16d8e1-fd83-4bca-970a-bd9900dc6937)



* Use extensions like JupyterLab for an enhanced experience:

```
pip install jupyterlab
```
![Untitled 5](https://github.com/user-attachments/assets/9314426c-b1b3-4343-bc26-c54c726c6d1e)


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
![Untitled 7](https://github.com/user-attachments/assets/579cf526-c5e0-4fe5-a494-d8f0cfec1035)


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
![892](https://github.com/user-attachments/assets/450035d5-767d-41c0-96b8-9903be9ce5f2)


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
![8](https://github.com/user-attachments/assets/d1d8c64a-bc71-45e1-83e2-cb62f8f59042)




        
   Open the provided link in your browser manually.

2. **Kernel Errors**: Restart the kernel by clicking **Kernel → Restart**.

3. **Libraries not found**: Ensure you have the required libraries installed by running:

```
pip install <package-name>
```
![image](https://github.com/user-attachments/assets/b5e24165-56f7-4482-ba17-0f50c9340b28)


## Debugging Tips
* View detailed error logs by navigating to the terminal where Jupyter is running.
* Use `%debug` magic command to step into any errors within the notebook.
