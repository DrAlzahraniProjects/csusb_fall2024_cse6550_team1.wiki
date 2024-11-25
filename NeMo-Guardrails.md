!!!!!!!!!DEPRECATED-Not in use!!!!!!!!!

## Contents

1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/NeMo-Guardrails#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/NeMo-Guardrails#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/NeMo-Guardrails#implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/NeMo-Guardrails#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/NeMo-Guardrails#troubleshooting)

# Installation
Further installation instructions can be found on the [NeMo Guardrails repository](https://github.com/NVIDIA/NeMo-Guardrails)

## Installing NeMo Guardrails on Docker Linux Image

### Requirements
* Python 3.8, 3.9, 3.10 or 3.11 

### Base image
* Python base image `python:3.10-slim` for a lightweight container and to meet NeMo Curator requirements
```
FROM python:3.10-slim
```
![image](https://github.com/user-attachments/assets/fc72d640-121c-4ef5-a38b-0ef2ac649328)
### Run the essential packages
* Prepares the Dockerfile by installing essential packages for NeMo Curator
     * `RUN apt-get update` updates the package index
     * `&&` ensures the previous command succeded
     * `apt-get install` install packages using advanced package tool
     * `-y` answer "yes" automatically
     * `\` allows the command to continue on the next line
     * `build-essential` collection of meta packages
     * `python3-dev` necessary header files and static libraries 
     * `rm -rf /var/lib/apt/lists/*` removes the cached package files
```
 RUN apt-get update && apt-get install -y \
    build-essential \
    python3-dev \
    && rm -rf /var/lib/apt/lists/*
```

![image](https://github.com/user-attachments/assets/61add1ba-f7d9-4b16-bc63-6c387ce1e80c)

### Run the NeMo Guardrails installer
* Run the installer
     * `-q` reduces output during installation
     * `-U` upgrades package to latest version 
```
RUN pip install -qU nemoguardrails
```
![image](https://github.com/user-attachments/assets/20901798-975a-457f-a4fe-35233c4a007c)
# Configuration

## NeMo Guardrails Dockerfile configuration

* Set environment variables, `ENV` 

```
ENV GUARDRAILS_CONFIG=/app/guardrails_config.yaml
```

* Set up configuration file


![image](https://github.com/user-attachments/assets/3d65ba75-e713-4222-ae8a-72dcd33fda3d)

```
# guardrails_config.yml

version: 1.0

# Define the conversational rules (guardrails)
rules:
  - name: "polite_conversation"
    description: "Ensure the bot responds politely."
    input_patterns:
      - ".*"
    output_patterns:
      - "please"
      - "thank you"
    response_fallback: "Sorry, could you please rephrase?"

  - name: "prevent_harmful_statements"
    description: "Block any inappropriate or harmful responses."
    input_patterns:
      - ".*(hate|kill|violence|offensive).*"
    output_patterns:
      - "I'm sorry, I cannot engage in that conversation."
    response_fallback: "This topic is not allowed."

# Define behavior for unanswered queries
fallback_responses:
  - "I'm not sure about that, but I can look it up."
  - "I don't have the answer right now, but let's try something else."
  - "Can you please ask in a different way?"

# Time-out settings for long conversation
timeouts:
  conversation_timeout: 300  # Timeout after 5 minutes of inactivity
  input_timeout: 60          # Wait for 60 seconds for a user input

# Logging setup
logging:
  level: "INFO"
  log_to_file: true
  log_file_path: "/logs/guardrails.log"
```

# Implementation

## NeMo Curator Dockerfile implementation 

* Copy existing configuration file

`COPY ./guardrails_config.yaml /app/guardrails_config.yaml`

![image](https://github.com/user-attachments/assets/ebe32fc7-eeef-460e-a9f9-894d61b4439a)

# Usage

# Troubleshooting