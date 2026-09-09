# EAFinder — Deliverable 2: Solution Design and Functionality Preview

## 1. Architecture & Data

### 1.1 Deployment Diagram

The deployment diagram represents the physical deployment of the EAFinder system, showing the main hardware nodes, software components, networks, and external services involved in the solution.

EAFinder is designed as a web-based application that allows users to interact with an AI-powered chatbot through a web browser. The system communicates with the backend, which processes user queries and interacts with the knowledge base and Large Language Model (LLM).

The system does not require user authentication. Users can access the chatbot directly through the web interface.


#### Deployment Diagram

> **TODO:** Insert the UML Deployment Diagram here.

![EAFinder Deployment Diagram](./images/deployment-diagram.png)

---

### 1.2 Component Diagram

The component diagram describes the main software modules that compose EAFinder and the dependencies between them.

The system is divided into several components responsible for handling the user interface, chatbot logic, information retrieval, knowledge management, and interaction with the Large Language Model.

#### Main Components

| Component | Description |
|---|---|
| **Web Interface** | Provides the graphical interface through which users interact with EAFinder. |
| **Chatbot Engine** | Receives user questions and coordinates the processing of each request. |
| **Query Processing** | Processes and prepares the user's question for information retrieval and response generation. |
| **Knowledge Base** | Stores the institutional information used by EAFinder to answer questions. |
| **Information Retrieval** | Searches the knowledge base for information relevant to the user's question. |
| **LLM Service** | Generates natural-language responses using the retrieved institutional information. |
| **Response Manager** | Organizes the generated response and sends it back to the user interface. |
| **Monitoring & Logs** | Records system events and performance information for monitoring and improvement. |

#### Component Dependencies

```text
User
  |
  v
Web Interface
  |
  v
Chatbot Engine
  |
  +--------------------+
  |                    |
  v                    v
Query Processing    Information Retrieval
                       |
                       v
                  Knowledge Base
                       |
                       v
                    LLM Service
                       |
                       v
                Response Manager
                       |
                       v
                 Web Interface
```

#### Component Diagram

> **TODO:** Insert the UML Component Diagram here.

![EAFinder Component Diagram](./images/component-diagram.png)

---

### 1.3 Data Model

The relational data model defines the information that must be stored and managed by EAFinder.

The model supports the management of institutional documents, their content, conversations, messages, and the sources used to generate chatbot responses.

#### Entities

| Entity | Description |
|---|---|
| **Document** | Represents an official institutional document used as a source of information. |
| **Chunk** | Represents a segment of a document used during information retrieval. |
| **Conversation** | Represents a conversation session between a user and EAFinder. |
| **Message** | Represents an individual message exchanged during a conversation. |
| **Source** | Represents the institutional document or document segment used to support a response. |


#### Relational Database Model

> **TODO:** Insert the RDS diagram created using Draw.io, GenMyModel, or another database modeling tool.

![EAFinder Data Model](./images/data-model.png)

---

# 2. Mockups

The mockups represent the main graphical views of EAFinder and demonstrate the expected interaction between users and the chatbot.

The interface focuses on simplicity and direct access to institutional information.

## 2.1 Main Chat Interface

The main interface allows users to enter questions in natural language and receive answers from EAFinder.

### Main Elements

- Chat history
- User message area
- Chatbot response area
- Text input field
- Send button
- Source/reference information when applicable

<img width="1500" height="400" alt="image" src="https://github.com/user-attachments/assets/c627f9a4-c2b2-49a5-ae11-43a117b08ca0" />
<img width="1500" height="400" alt="image" src="https://github.com/user-attachments/assets/ee541985-6d64-4d26-aa61-5a93b2be97a4" />

---

## 2.2 Conversation Flow

EAFinder maintains the context of the current conversation, allowing users to ask follow-up questions without repeating all the information from previous messages.

### Example

```text
User:
"What are the requirements to enroll in a course?"

EAFinder:
"According to the institutional regulations, ..."

User:
"And what happens if I do not meet one of them?"

EAFinder:
"According to the same regulation, ..."
```

![Conversation Flow](./images/conversation-flow.png)

---

## 2.3 No Information / Error Response

When EAFinder cannot find sufficient information in its knowledge base, the system should clearly communicate that it does not have enough information to provide a reliable answer.

The system should avoid presenting unsupported information as fact.

### Example

```text
User:
"What is EAFIFest 2030's registration policy?"

EAFinder:
"I could not find sufficient information about this topic
in the available institutional sources."
```

![Error Response](./images/error-response.png)

---

# 3. Repository

## 3.1 GitHub Repository

The source code and project documentation are maintained in the team's GitHub repository.

**Repository:** TODO

The repository contains the source code, documentation, configuration files, and resources required to run the EAFinder project.

---

## 3.2 Project Structure

The project follows a modular structure separating the main application components.

```text
EAFinder/
│
├── frontend/
│   └── ...
│
├── backend/
│   └── ...
│
├── knowledge_base/
│   └── ...
│
├── docs/
│   └── ...
│
├── tests/
│   └── ...
│
├── requirements.txt
├── README.md
└── .gitignore
```

> **TODO:** Update this structure according to the actual repository.

---

## 3.3 Requirements.txt

The `requirements.txt` file contains the libraries and dependencies required to execute the project.

```text
TODO
```

> **TODO:** Replace this section with the actual contents of `requirements.txt`.

---

## 3.4 Installation & Execution

### Prerequisites

Before running EAFinder, the following software must be installed:

- TODO
- TODO
- TODO

### Installation

Clone the repository:

```bash
git clone TODO
```

Navigate to the project directory:

```bash
cd EAFinder
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

### Configuration

Configure the required environment variables:

```text
TODO
```

### Execution

Run the application using:

```bash
TODO
```

After starting the application, access the system through:

```text
TODO
```

---

# 4. Video

## 4.1 Project Video

The project video presents the EAFinder solution, the requirements addressed during the sprint, and evidence demonstrating compliance with the planned functionality.

**Video:** TODO — YouTube/Vimeo link

### Video Structure

The video follows the required structure:

1. **Pitch**
   - Team members
   - Project name
   - Problem
   - Proposed solution
   - Current project status
   - Future direction

2. **Requirements Explanation**
   - Explanation of the requirements addressed in this delivery.
   - Description of the implemented or designed functionality.

3. **Evidence of Compliance**
   - Demonstration of the implemented functionality.
   - Evidence supporting compliance with the planned requirements.

**Link**
   https://youtu.be/cf6M_7dT5Jw
---

# 5. Project Management

## 5.1 Weekly Meetings

The team conducts weekly meetings to monitor project progress and identify obstacles.

Each member reports:

- What did I do last week?
- What will I do this week?
- What obstacles or difficulties am I facing?

| Team Member | Last Week | This Week | Obstacles |
|---|---|---|---|
| Andres Eusee Chavarria | TODO | TODO | TODO |
| Jhon Pulgarin Restrepo | TODO | TODO | TODO |
| Juan Esteban Jimenez Cardona | TODO | TODO | TODO |
| Juan José Garcia Urrego | TODO | TODO | TODO |
| Yesid Hurtado Montoya | TODO | TODO | TODO |
| Sebastian Villegas Calle | TODO | TODO | TODO |

---

## 5.2 Sprint Retrospective

### Continue Doing

- Maintain clear communication between team members.
- Continue collaborating on requirements and documentation.
- Maintain regular progress tracking.
- Share technical findings and project decisions with the team.

### Start Doing

- Define tasks and responsibilities earlier in each sprint.
- Perform more frequent reviews of the implemented functionality.
- Increase testing and validation of requirements.
- Review the project progress before the end of each sprint.

### Stop Doing

- Leaving documentation activities until the end of the sprint.
- Delaying task updates.
- Duplicating work between team members.
- Waiting until the end of the sprint to identify problems.

---

## 5.3 Class Assignments

The class assignments completed during the sprint are documented and linked below.

| Assignment | Description | Status |
|---|---|---|
| TODO | TODO | TODO |
| TODO | TODO | TODO |

---

## 5.4 Requirements Status

The following table tracks the status of the requirements addressed during the sprint.

| ID | Requirement | Priority | Sprint | Responsible | Status |
|---|---|---|---|---|---|
| FR01 | TODO | Must | Sprint 2 | TODO | TODO |
| FR02 | TODO | Must | Sprint 2 | TODO | TODO |
| FR03 | TODO | Should | Sprint 2 | TODO | TODO |
| FR04 | TODO | Should | Sprint 2 | TODO | TODO |
| FR05 | TODO | Could | Sprint 2 | TODO | TODO |

### Status Legend

- **Not Started** — Requirement has not been started.
- **In Progress** — Requirement is currently being developed.
- **Completed** — Requirement has been implemented and/or validated.
- **Blocked** — Progress is currently prevented by an identified obstacle.
