# Contents

1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/StreamLit#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/StreamLit#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/StreamLit#implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/StreamLit#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/StreamLit#troubleshooting)

***

# 1. Installation
## Inside the Dockerfile
To set up Streamlit in a Docker container, create a Dockerfile with these steps:
* ### Add Python Packages and Requirements

Start by copying the `requirements.txt` file to the container and installing the required Python packages:

```
# Copy requirements.txt into the container
COPY requirements.txt /app/requirements.txt

# Install Python packages from requirements.txt
RUN mamba install --yes --file requirements.txt && mamba clean --all -f -y
```
<img width="1052" alt="Screenshot 2024-10-13 at 4 50 15 PM" src="https://github.com/user-attachments/assets/1b8d7993-8842-4e57-a8e8-d46ecfd18409">


* ### Streamlit Server Setup

Set up environment variables for running the Streamlit server, customizing the URL path and port as needed:
```
ENV STREAMLIT_SERVER_BASEURLPATH=/team1

ENV STREAMLIT_SERVER_PORT=5001
```

* ### Run Streamlit Application
Expose the port that Streamlit will run on

```
# Streamlit port
EXPOSE 5001
```

Define the command to run the Streamlit app on startup:

```
ENV PATH=/opt/miniforge/envs/team1_env/bin:$PATH

ENTRYPOINT ["python"]

CMD ["app.py"]

```
<img width="1087" alt="Screenshot 2024-10-13 at 4 52 43 PM" src="https://github.com/user-attachments/assets/67601053-cb40-46cc-b7a3-843057fc7610">

Once running, the app will be accessible at:

* http://localhost:5001/team1 
* http://127.0.0.1:5001/team1

***

# 2. Configuration
* ###  Add CSS for Styling

To add custom styling, load the `style.css` file within `app.p`y:
```
 def load_css(file_name):
    """
    Load a CSS file to style the app.

    Args:
        file_name (str): css file path
    """
    try:
        with open(file_name) as f:
            st.markdown(f'<style>{f.read()}</style>', unsafe_allow_html=True)
    except FileNotFoundError:
        st.error(f"css file '{file_name}' not found.")
```

***


# 3. Implementation

## 3.1 Import Streamlit and Other Packages

Import Streamlit and other necessary libraries in `app.py`:

```
import streamlit as st
import os
import subprocess
from RAG import *
```
<img width="280" alt="Screenshot 2024-10-27 at 3 04 04 PM" src="https://github.com/user-attachments/assets/9896f9d8-e173-4799-b01a-3303e39f3f7b">

## 3.2  Define the Main Application Logic

The main application logic is encapsulated within the `main()` function, which sets up the Streamlit interface, loads custom CSS, handles user input, and displays responses.
## 3.3 Load Custom CSS

The `load_css()` function loads an external CSS file (`assets/style.css`) to style the chatbot's appearance. This enhances UI elements and customizes button styles.
```
def load_css(file_name):
    try:
        with open(file_name) as f:
            st.markdown(f'<style>{f.read()}</style>', unsafe_allow_html=True)
    except FileNotFoundError:
        st.error(f"CSS file '{file_name}' not found.")
```
<img width="731" alt="Screenshot 2024-10-27 at 3 04 38 PM" src="https://github.com/user-attachments/assets/5da2abe1-1894-4e60-a2cb-5a8ce1f5b29e">

## 3.4 Interface Design with Streamlit Widgets
### 3.4.1 Headers and Layout
Streamlit containers are used to define the chatbot’s title and layout. Additionally, custom CSS is added for styling assistant and feedback messages:
```
header = st.container()
header.write("""<div class='chat-title'>Team 1 Support Chatbot</div>""", unsafe_allow_html=True)
header.write("""<div class='fixed-header'/>""", unsafe_allow_html=True)
```
<img width="749" alt="Screenshot 2024-10-27 at 3 05 03 PM" src="https://github.com/user-attachments/assets/7a679786-7740-412d-a330-92826fa1d034">

<img width="539" alt="Screenshot 2024-11-24 at 10 00 26 PM" src="https://github.com/user-attachments/assets/130fe12a-9dad-427c-b6af-edfcc882131a">



### 3.4.2 Displaying the Confusion Matrix
The confusion matrix shows the count of `True Positives`, `False Positives`, `True Negatives`, and `False Negatives`. It updates as users interact with the chatbot:
```
confusion_matrix = {
    "True Positives": 0,
    "False Positives": 0,
    "True Negatives": 0,
    "False Negatives": 0
}

def update_confusion_matrix(key, increment=1):
    """
    Updates the confusion matrix based on feedback.

    Args:
        key (str): Metric to update (e.g., 'True Positives').
        increment (int): Value to add to the metric (default is 1).
    """
    confusion_matrix[key] += increment

st.write("### Confusion Matrix")
for key, value in confusion_matrix.items():
    st.write(f"{key}: {value}")
```
<img width="325" alt="Screenshot 2024-11-24 at 9 59 55 PM" src="https://github.com/user-attachments/assets/2da6d532-ec72-42ff-87ef-8c96deae9def">


### 3.4.3 User Input and Assistant Response Handling
User messages are input using the Streamlit `st.chat_input` widget, which stores messages in `st.session_state` to enable persistent storage across reruns. The chatbot retrieves the response through the `query_rag` function and displays it alongside user messages:
```
## 3.5 Handle user input
    if prompt := st.chat_input("Message Team1 support chatbot"):

        # creating user_message_id and assistant_message_id with the same unique "id" because they are related
        unique_id = str(uuid4())
        user_message_id = f"user_message_{unique_id}"
        assistant_message_id = f"assistant_message_{unique_id}"

        # save the user message in the session state
        st.session_state.messages[user_message_id] = {"role": "user", "content": prompt}
        st.markdown(f"<div class='user-message'>{prompt}</div>", unsafe_allow_html=True)

        response_placeholder = st.empty()
        with response_placeholder.container():
            with st.spinner('Generating Response...'):
                # generate response from RAG model
                answer, sources = query_rag(prompt)

            # removing the sources from the answer for keyword extraction
            # main_answer = answer.split("\n\nSources:")[0].strip()
            # total_text = prompt + " " + main_answer
            # extract_keywords(total_text)

            if sources == []:
                st.error(f"{answer}")
            else:
                st.session_state.messages[assistant_message_id] = {"role": "assistant", "content": answer, "sources": sources}
                st.rerun()
```
<img width="1105" alt="Screenshot 2024-11-24 at 10 00 03 PM" src="https://github.com/user-attachments/assets/ca0e2475-d5c6-4043-aef1-c2234aa55d7b">


## 3.5 Feedback Functionality
Each response includes "like" and "dislike" feedback buttons to gather user sentiment on assistant messages. This feature uses `handle_feedback()` to update message feedback in `st.session_state`:
```
def handle_feedback(assistant_message_id):
    """
    Handle feedback for a message.

    Args:
        id (str): The unique ID of the message
    """
    previous_feedback = st.session_state.messages[assistant_message_id].get("feedback", None)
    feedback = st.session_state.get(f"feedback_{assistant_message_id}", None)
    user_message_id = assistant_message_id.replace("assistant_message", "user_message", 1)
    question = st.session_state.messages[user_message_id]["content"]

    if question.lower().strip() in answerable_questions:
        if feedback == 1:
            if previous_feedback == None:
                db_client.increment_performance_metric("true_positive")
            elif previous_feedback == "dislike":
                db_client.increment_performance_metric("false_negative", -1)
                db_client.increment_performance_metric("true_positive")
            st.session_state.messages[assistant_message_id]["feedback"] = "like"
        elif feedback == 0:
            if previous_feedback == None:
                db_client.increment_performance_metric("false_negative")
            elif previous_feedback == "like":
                db_client.increment_performance_metric("true_positive", -1)
                db_client.increment_performance_metric("false_negative")
            st.session_state.messages[assistant_message_id]["feedback"] = "dislike"
        else:
            if previous_feedback == "like":
                db_client.increment_performance_metric("true_positive", -1)
            elif previous_feedback == "dislike":
                db_client.increment_performance_metric("false_negative", -1)
            st.session_state.messages[assistant_message_id]["feedback"] = None
    elif question.lower().strip() in unanswerable_questions:
        if feedback == 1:
            if previous_feedback == None:
                db_client.increment_performance_metric("true_negative")
            elif previous_feedback == "dislike":
                db_client.increment_performance_metric("false_positive", -1)
                db_client.increment_performance_metric("true_negative")
            st.session_state.messages[assistant_message_id]["feedback"] = "like"
        elif feedback == 0:
            if previous_feedback == None:
                db_client.increment_performance_metric("false_positive")
            elif previous_feedback == "like":
                db_client.increment_performance_metric("true_negative", -1)
                db_client.increment_performance_metric("false_positive")
            st.session_state.messages[assistant_message_id]["feedback"] = "dislike"
        else:
            if previous_feedback == "like":
                db_client.increment_performance_metric("true_negative", -1)
            elif previous_feedback == "dislike":
                db_client.increment_performance_metric("false_positive", -1)
            st.session_state.messages[assistant_message_id]["feedback"] = None
            
    db_client.update_performance_metrics()
 
```
<img width="1100" alt="Screenshot 2024-11-24 at 10 00 21 PM" src="https://github.com/user-attachments/assets/4c3a6dd8-7c83-4f5f-afdb-69aaffaeb438">

## 3.6 App Execution and Environment Check
Finally, the main function runs the Streamlit app with a specified server configuration. The environment variable `STREAMLIT_RUNNING` ensures that only a single instance is initiated, and a specified port and server address are set for deployment:
```
if __name__ == "__main__":
    # If streamlit instance is running
    if os.environ.get("STREAMLIT_RUNNING") == "1":
        main()
    else:
        os.environ["STREAMLIT_RUNNING"] = "1"  # Set the environment variable to indicate Streamlit is running
		#if multiple processes are being started, you must use Popen followed by run subprocess!
        subprocess.Popen(["streamlit", "run", __file__, "--server.port=5001", "--server.address=0.0.0.0", "--server.baseUrlPath=/team1"])
        subprocess.run(["jupyter", "notebook", "--ip=0.0.0.0", "--port=6001", "--no-browser", "--allow-root", "--NotebookApp.base_url=/team1/jupyter"])
```

***

# 4. Usage
## 4.1 Starting the Application
Run the Docker container containing your Streamlit app, and it should automatically launch the application on the specified port (e.g., `5001`). You can access it via:
* `http://localhost:5001/team1 `
* `http://127.0.0.1:5001/team1`
## 4.2 Confusion Matrix Display
The application dynamically displays a confusion matrix summarizing chatbot performance. This is shown in the main app body:
```
# Initialize and display the confusion matrix
confusion_matrix = {
    "True Positives": 0,
    "False Positives": 0,
    "True Negatives": 0,
    "False Negatives": 0
}

st.write("### Confusion Matrix")
for key, value in confusion_matrix.items():
    st.write(f"{key}: {value}")
```
## 4.3 User Input Handling
The chatbot uses the `st.chat_input` widget for user inputs, creating a conversational experience:
```
user_input = st.chat_input("Message Team1 support chatbot")
```
## 4.4 Chat Interface
The conversation is displayed sequentially using the `st.chat_message` widget, ensuring a smooth flow of communication between the user and the chatbot:
# Chat display
```
if "messages" not in st.session_state:
    st.session_state.messages = []

for message in st.session_state.messages:
    with st.chat_message(message["role"]):
        st.markdown(message["content"])
```
## 4.5 Feedback Mechanism (Like/Dislike Buttons)
User feedback on chatbot responses is collected using interactive buttons. These buttons allow users to indicate whether they found a response helpful or not:
```
if st.button("Like", key=f"like_{assistant_message_id}"):
    handle_feedback(assistant_message_id, "like")
if st.button("Dislike", key=f"dislike_{assistant_message_id}"):
    handle_feedback(assistant_message_id, "dislike")
```


***

# 5. Troubleshooting
Here are some common issues and solutions:
## 5.1 Port Conflicts
* **Issues:** You encounter an error indicating that the port is already in use.
* **Solution:** Change the port by updating the Dockerfile’s port setting or use the following command when starting the container:
``` 
docker run -p 5001:5001 <your_image>
```
This ensures the application runs on port `5001`, or another port of your choosing.

<img width="456" alt="Screenshot 2024-10-27 at 3 21 30 PM" src="https://github.com/user-attachments/assets/aca3f05d-b731-4b8d-9b9f-0129987fc23b">

## 5.2 Environment Path Issues
* **Issues:** Streamlit can’t find installed libraries, even though they’re in the container.
* **Solution:** Ensure the environment’s bin directory is correctly added to the PATH in your Dockerfile:
```
ENV PATH=/opt/miniforge/envs/team1_env/bin:$PATH
```
This ensures that the libraries installed in the container are accessible to the Streamlit app.
## 5.3 Application Fails to Start
* **Issues:** The app crashes immediately upon running.
* **Solution:** Check the following:
> * Ensure `requirements.txt` includes all necessary packages, including Streamlit.
> * Verify any syntax errors in `app.py`.
> * Use `docker logs <container_id>` to view logs and identify the issue.
## 5.4 Access Issues from Web Browser
* **Issues:** You can’t access the app at the specified URL.
* **Solution:**
>* Confirm that Docker Desktop or Docker Engine is running.
> *  Verify that you’re accessing the correct port (e.g., `5001`) as configured in the Dockerfile.
> *  Check that no other applications are using the same port.
## 5.5 Application Not Updating Changes
* **Issues:** Modifications made to `app.py` or other files are not reflected when you run the app.
* **Solution:**

 Rebuild the Docker container to ensure changes are applied:
```
docker build -t <your_image_name> .
docker run -p 5001:5001 <your_image_name>
```
If developing locally without Docker, clear the Streamlit cache by running:
```
streamlit cache clear
```
## 5.6 Style and Formatting Issues
* **Issues:** CSS styling or themes are not applying as expected.
* **Solution:** Ensure that the CSS file is correctly located and loaded using `st.markdown`. If needed, use absolute paths for referencing the file.

***
