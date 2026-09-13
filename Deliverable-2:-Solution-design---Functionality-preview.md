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
   │
   ▼
Angular Web Application
   │
   ▼
Django REST API
   ├──────────────► Authentication / User Management
   │                         │
   │                         ▼
   │                      Database
   │
   ▼
Chatbot Service
   │
   ▼
AI Engine
   │
   ▼
EAFIT Knowledge Base
```

#### Component Diagram

> **TODO:** Insert the UML Component Diagram here.

<img width="1170" height="1016" alt="Components" src="https://github.com/user-attachments/assets/e0f64f19-9f19-483b-aba6-41bed4a91b48" />

---
### 1.3 Data Model
 
The relational data model defines the information that must be stored and managed by EAFinder.
 
The model supports the management of regulation versions, their articles and content fragments, the anonymous query history, the sources cited in each answer, user feedback, content gaps, referral links to institutional channels, and system configuration.
 
#### Entities
 
| Entity | Description |
|---|---|
| **RegulationVersion** | Represents a version of the academic regulation document, including its status (in force or retired). |
| **Article** | Represents an article within a regulation version, used as the citable source of a response. |
| **Fragment** | Represents a segment of an article, used during semantic information retrieval. |
| **QueryEvent** | Represents an anonymous question-and-answer interaction between a user and EAFinder. |
| **QueryArticle** | Represents the association between a query and the article(s) cited in its answer. |
| **Feedback** | Represents the optional rating and comment a user leaves on an answer. |
| **KnowledgeGap** | Represents a question the assistant could not answer, used to identify content gaps. |
| **ReferralLink** | Represents an official institutional link offered when a topic falls outside the regulation. |
| **QueryReferral** | Represents the association between a query and the referral link(s) shown in its answer. |
| **StarterPrompt** | Represents a suggested question displayed on the chat interface. |
| **SystemConfiguration** | Represents an environment-specific configuration value (thresholds, credentials, messages, etc.). |
| **ModerationLog** | Represents an input or output moderation check performed on a query. |
 
#### Relational Database Model

<img width="833" height="1092" alt="datamodel" src="https://github.com/user-attachments/assets/2ec7cb3b-5c5a-48a7-a5b1-828075ee106b" />

#### Embedding Reference
 
Although the relational model stores the full text of every article and fragment, the semantic search used to retrieve relevant content during a conversation is performed by an external vector store (Chroma), not by MySQL.
 
The link between the two stores is the `vector_ref` field on the **Fragment** entity. When a fragment is ingested, its text is sent to the embedding model, the resulting vector is stored in a Chroma collection, and the identifier Chroma assigns is saved back into `Fragment.vector_ref`. When a user asks a question, Chroma returns the IDs of the most semantically similar fragments, and those IDs are used to look up the citable text, article number, and regulation version in MySQL.
 
This separation keeps the two stores in their respective responsibilities: Chroma resolves *"what is semantically similar to this question?"*, while MySQL resolves *"what does that content say, from which version, and how is it traced for audit?"*.
 
#### Vector Store Diagram
 
<img width="1402" height="452" alt="diagramavectorstore" src="https://github.com/user-attachments/assets/b0964d19-0ee8-4506-a178-cb2757831088" />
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

During this Sprint, the EAFinder team focused on defining and preparing the main functionality required for an AI-powered chatbot specialized in EAFIT academic regulations.

The sprint included user stories related to natural-language queries, knowledge-base management, centralized access, natural-language processing, and academic regulation procedures.


## 5.1 Weekly Meetings

The team conducts weekly meetings with the project management team to monitor progress, distribute responsibilities, review user stories, and identify possible obstacles.

Each member reports:

- What did I do last week?
- What will I do this week?
- What obstacles or difficulties am I facing?

The following responsibilities were distributed among the six team members according to the activities required for the delivery.

| Team Member | What did I do last week? | What will I do this week? | Obstacles |
|---|---|---|---|
| **Andres Eusee Chavarria** | Organized the sprint activities and reviewed the project progress. | Coordinate the remaining tasks, review the delivery checklist, and follow up on the GitHub Project board. | Coordinating the availability of all team members. |
| **Jhon Pulgarin Restrepo** | Worked on the initial EAFinder architecture and technical documentation. | Complete the deployment and component diagrams and review the technologies used in the solution. | Defining the final technologies and deployment environment. |
| **Juan Esteban Jimenez Cardona** | Reviewed the requirements and user stories selected for the sprint. | Define acceptance criteria and update the status and priority of the selected user stories. | Ensuring that each requirement is clear, feasible, and verifiable. |
| **Juan José Garcia Urrego** | Reviewed the information structure required by the chatbot knowledge base. | Prepare the relational data model and define the relationships between documents, chunks, conversations, messages, and sources. | Determining which data must be persistent in the first version. |
| **Yesid Hurtado Montoya** | Reviewed the expected user interaction with the chatbot. | Prepare the main chat interface, conversation flow, and no-information/error mockups. | Maintaining a simple interface while covering the required functionality. |
| **Sebastian Villegas Calle** | Reviewed the repository and documentation requirements. | Organize the README, `requirements.txt`, installation instructions, and evidence for the delivery video. | Confirming the actual commands and dependencies required to run the project. |


### Proof of the meetings


<img width="1277" height="669" alt="image" src="https://github.com/user-attachments/assets/5ab65fa2-d1a3-4317-b03f-10ff3511f4fd" />
<img width="1365" height="693" alt="image" src="https://github.com/user-attachments/assets/c3fb23c6-99ab-4ff7-8f8e-a4e4157feedb" />
<img width="925" height="522" alt="image" src="https://github.com/user-attachments/assets/17efc43e-dd73-4ebc-9be6-cb0a3bad51a4" />
<img width="1358" height="700" alt="image" src="https://github.com/user-attachments/assets/a6e29095-0cd8-421d-8487-dc5df42beb31" />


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

The class assignments completed during the sprint are documented below.

| Assignment | Description | Status |
|---|---|---|
| Project definition | Definition of the EAFinder project, problem, opportunity, and proposed solution. | Completed |
| Software Requirements Specification | Definition and prioritization of the main functional and non-functional requirements. | Completed |
| Architecture definition | Initial definition of the EAFinder architecture and main system components. | Completed |
| Sprint planning | Selection and organization of the user stories for Sprint 1. | Completed |
| Delivery 2 Review (Videos) | Review of the sent videos | Completed |
| Workshop 2 | Bootstrap usage and BD | Completed | 

---

## 5.4 Requirements Status

The following table tracks the user stories planned for Sprint 1.

| ID | User Story | Priority | Sprint | Responsible | Status |
|---|---|---|---|---|---|
| US01 | As a student, I want to ask questions about EAFIT regulations using natural language so that I can obtain understandable answers. | Should | Sprint 1 | Juan Esteban Jimenez Cardona | In Progress |
| US02 | As a system administrator, I want to train and update the knowledge base so that the chatbot can use current institutional information. | Must | Sprint 1 | Juan José Garcia Urrego | In Progress |
| US03 | As a student, I want to access EAFinder through a centralized interface so that I can find institutional information in one place. | Should | Sprint 1 | Yesid Hurtado Montoya | In Progress |
| US04 | As a student, I want to consult the academic regulation procedure so that I can understand the required steps and conditions. | Should | Sprint 1 | Juan Esteban Jimenez Cardona | To Do |
| US08 | As a student, I want the system to process natural-language questions so that I can communicate with the chatbot naturally. | Must | Sprint 1 | Jhon Pulgarin Restrepo | In Progress |

### Status Legend

- **Not Started** — Requirement has not been started.
- **In Progress** — Requirement is currently being developed.
- **Completed** — Requirement has been implemented and/or validated.
- **Blocked** — Progress is currently prevented by an identified obstacle.
