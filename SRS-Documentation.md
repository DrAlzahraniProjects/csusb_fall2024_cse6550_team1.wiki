# Software Requirements Specification
for  **Campus IT support chatbot**

Prepared by  
**Group Name:** - [csusb_fall2024_cse6550_team1](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1)  
## Prepared by 

| Name           | Student # | E-mail                  |
|----------------|-----------|-------------------------|
|   Adina, Surya Siva Veera Bhadra Rao  | 123456789 | 008784796@coyote.csusb.edu|
| Jane Smith     | 987654321 | janesmith@example.com   |
| Alice Johnson   | 555555555 | alicej@example.com      |
| Bob Brown      | 444444444 | bobbrown@example.com     |
| Charlie Davis  | 111222333 | charlied@example.com    |
| Charlie Davis  | 111222333 | charlied@example.com    |
| Charlie Davis  | 111222333 | charlied@example.com    |
| Charlie Davis  | 111222333 | charlied@example.com    |
| Charlie Davis  | 111222333 | charlied@example.com    |
| Charlie Davis  | 111222333 | charlied@example.com    |
| Charlie Davis  | 111222333 | charlied@example.com    |
| Charlie Davis  | 111222333 | charlied@example.com    |
| Charlie Davis  | 111222333 | charlied@example.com    |

- <Aenala, Sai Vigneshwar Reddy >        <student #>   <008784796@coyote.csusb.edu> 
- <Ajjada, Jagadeesh>                    <student #>   <008456715@coyote.csusb.edu> 
- <Ashbaugh, Logan>                      <student #>   <007247156@coyote.csusb.edu> 
- <Bandaru, Dinesh>                      <student #>   <008772420@coyote.csusb.edu> 
- <Bandaru, Vamsi Krishna>               <student #>   <008771055@coyote.csusb.edu> 
- <Bandi, Bhavya Sree>                   <student #>   <008445808@coyote.csusb.edu> 
- <Bokka, Sai Ritvik>                    <student #>   <008778413@coyote.csusb.edu> 
- <Chanda, Sai Mani Ra>                  <student #>   <008735877@coyote.csusb.edu> 
- <Chapala, Dinesh>                      <008447160>   <008447160@coyote.csusb.edu>   
- <Clement, Michael Glenn>               <student #>   <005514726@coyote.csusb.edu>  
- <Craig, Andrew Ryan>                   <student #>   <007104559@coyote.csusb.edu>  
- <Dabhi, Jenil Pravinbhai>              <student #>   <008744860@coyote.csusb.edu> 
- <Dendukuri, Ahlad>                     <student #>   <008471860@coyote.csusb.edu> 
- <Devarapalli, Tejaswiramireddy>        <student #>   <008481142@coyote.csusb.edu>  

**Instructor:** - [Nabeel Alzahrani](https://www.csusb.edu/profile/alzahran)

**Course:** CSE 6550: Software Engineer Concepts - Fall 2024  

## Contents
- [1 Introduction](#1-introduction)
- [2 Overall Description](#2-overall-description)
- [3 Specific Requirements](#3-specific-requirements)
- [4 Other Non-functional Requirements](#4-other-non-functional-requirements)
- [5 Validation and Verification](#5-Validation-and-Verification)
- [Appendix - Group Log](#appendix---group-log)


---

# 1 Introduction

### 1.1 Document Purpose

The purpose of this document is to define the software requirements for the development of an IT support chatbot for the Campus IT Department. The chatbot will assist users by providing automated responses to IT-related inquiries, improving support efficiency, and reducing manual intervention.

### 1.2 Product Scope

The Campus IT Support Chatbot aims to provide a user-friendly interface for students and staff to seek assistance with IT support issues, such as password resets, troubleshooting common software problems, and accessing IT resources. The chatbot will enhance the efficiency of IT support services by providing immediate assistance, thereby reducing wait times and improving user satisfaction.

### 1.3 Intended Audience and Document Overview

This document is intended for developers, project managers, testers, and the client (university staff). The SRS is organized into sections detailing the overall product description, specific functional and non-functional requirements, and appendices containing a data dictionary and group log. Readers are encouraged to start with the overall description to understand the context before delving into specific requirements

### 1.4 Definitions, Acronyms and Abbreviations
- **SRS**: Software Requirements Specification
- **AI**: Artificial Intelligence
- **FR**: Functional Requirement
- **DoS**: Denial of Service

---

# 2 Overall Description
### 2.1 Product Overview
The IT support chatbot will function as a web-based service that streamline IT support services for university students and staff. It serves as a self-service tool, allowing users to resolve common IT issues through an interactive chat interface. The chatbot will integrate with existing university IT systems and databases to provide accurate and timely responses.

### 2.2 Product Functionality
- Respond to frequently asked IT support questions.
- Provide step-by-step troubleshooting guides.
- Offer links to IT resources and documentation.
- Escalate complex issues to human IT support staff.

### 2.3 Design and Implementation Constraints

- The chatbot must be compatible with existing university IT systems.
- It should be developed using Python and deployable on a cloud platform.
- User data must be handled in compliance with university data protection policies.

---

# 3 Specific Requirements
### 3.1 External Interface Requirements
#### 3.1.1 User Interfaces
The chatbot will have a web-based interface accessible through the university portal. Users will interact through a chat window that supports text input and button selections such as like and dislike the response.

#### 3.1.2 Hardware Interfaces
The system will operate on standard web servers and will not require specific hardware interfaces beyond standard hosting capabilities.

#### 3.1.3 Software Interfaces
The chatbot will connect with the university's databases to fetch information and manage user queries.

### 3.2 Functional Requirements
| ID  | Requirement                                   | Priority |
|-----|-----------------------------------------------|----------|
| FR-1| Chatbot shall respond to queries in less than 3 seconds. | High     |
| FR-2| Chatbot shall provide citations for answers.  | Medium   |
| FR-3| Chatbot shall track user engagement metrics.  | Low      |
| FR-4| Chatbot shall allow users to rate answers (right/wrong). | Medium   |
| FR-5| Chatbot shall generate a 10-statistic report. | High     |

### 3.3 System Models

#### 3.3.1 Use case

![Use Case Diagram](link_to_diagram)

#### 3.3.2 Data Flow Diagram
![Data Flow Diagram](link_to_diagram)

---

# 4 Other Non-functional Requirements
- **Performance**: The system must handle 100 concurrent users.
- **Security**: Implement DoS protection.
- **Usability**: Should be simple, intuitive, and similar to modern chatbot interfaces
- **Maintainability**: The codebase should be modular to allow for easy updates and maintenance.

---
# 5. Validation and Verification

## 5.1 Testing Methods
- **Performance Testing**: Ensure response times meet specified criteria.
- **Usability Testing**: Conduct user feedback sessions to gather insights on interface and functionality.
- **Security Testing**: Utilize tools like Burp Suite and Zed Attack Proxy to identify and fix vulnerabilities.

## 5.2 Acceptance Criteria
- All functional requirements must be implemented and verified.
- Response times must consistently meet the 3-second threshold.
- User ratings and engagement metrics must be collected and reported accurately

---

# Appendix

## Group Log
**Meeting Hours:**
- Every Monday and Friday from 12:00pm(PST) to 1:00pm(PST)

## References

- [GitHub Repository](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1)
- [Project Documentation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki)
