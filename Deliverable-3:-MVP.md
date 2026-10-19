# EAFinder — Deliverable 3: MVP

## 1. Architecture & Data

### 1.1 Deployment Diagram

The deployment diagram was improved according to the requirements addressed during this sprint.

#### Changes from the Previous Version

1. Removed the arrow «enqueues» `ingestion_job` from `eafinder-api` to `eafinder-worker`: the queue is a table in `eafinder_db`.
2. Literal article text (US09) is read from `eafinder_db`; the Document store only holds source files (written by the api, read by the worker).
3. Technologies, versions, ports and protocols added to every node.
4. Artifacts in `eafinder_db` renamed to the entities of the data model; `ingestionjob` added.
5. Maintenance console is a lazy module of the SPA; access restricted at platform level.
6. Moderation goes through the provider via `llm_adapter`; environments note added (production vs development).

**Nodes**
 
| Node | Technology | Notes |
|---|---|---|
| User device / Web browser | Chrome, Edge, Safari, Firefox; Angular 18 SPA | `sessionStorage` holds the conversation (US01), `localStorage` the theme (US19) |
| Maintainer workstation | Any supported browser | Same SPA, lazy maintenance module (US02, US12, US13, US18) |
| CDN / static hosting | Angular 18 build (Node 20 at build time) | Delivers the SPA (US03) |
| Application node | Linux, Docker Engine 27 / docker compose | Hosts proxy, api and worker containers |
| `eafinder-proxy` | Nginx 1.27, :443 | TLS 1.2+, HTTP/2, per-origin rate limiting (US20), restricts `/api/v1/maintenance/*` (1.4-f) |
| `eafinder-api` | Python 3.12, Django 5.1, DRF 3.15, Uvicorn 0.30, :8000 | `chat_api`, `maintenance_api`, `rag_pipeline`, adapters |
| `eafinder-worker` | Python 3.12 | Ingestion pipeline (US12, US13), polls `ingestionjob` |
| Database node | Managed PostgreSQL 16 + pgvector 0.7, :5432 TLS | Relational and vector store |
| Document store | Object storage / volume | `reglamento_academico_vN.pdf\|docx`, retired versions retained (1.4-e) |
| Observability node | Logs and metrics | Audit logs, provider availability and cost |
| External AI provider | HTTPS/REST, bearer token | Chat completions, embeddings, moderation; timeout + exponential backoff |

**Connections**
 
| From → To | Protocol | Purpose |
|---|---|---|
| Browser → CDN | HTTPS GET | SPA delivery (US03) |
| Browser → Nginx | HTTPS JSON REST + SSE, :443 | Questions, progress indicator (US07), timeout and retry (US11), feedback |
| Nginx → api | HTTP :8000, internal network | Reverse proxy |
| api → eafinder_db | TCP 5432, TLS | SQL, vector search, event logging, job insertion |
| worker → eafinder_db | TCP 5432, TLS | Poll `ingestionjob`, upsert articles and fragments |
| api → Document store | write | Uploaded regulation file (US12) |
| worker → Document store | read | Regulation file to ingest |
| api / worker → External AI provider | HTTPS/REST | Chat + moderation / embeddings |
| api / worker → Observability | logs | Audit logs, metrics |
| Browser → Web Speech API · EAFIT ecosystem | HTTPS | Dictation (US14) · referral hyperlinks (US10, no API, 1.4-c) |


#### Deployment Diagram


<img width="2678" height="2613" alt="despliegue" src="https://github.com/user-attachments/assets/f490d6fc-061d-4b6f-b586-07883fb956d4" />


---

### 1.2 Component Diagram

The component diagram was improved to reflect the functionality implemented during this sprint.

#### Changes from the Previous Version

1. "AI Engine" split into Moderation Gate, Scope & Relevance Policy, Retriever, Answer Generator, Citation Resolver and Referral Resolver.
2. "Chatbot Service" replaced by RAG Orchestrator (fixed stage order) and Event Logger.
3. "Knowledge Base" is no longer a component: it is data in eafinder_db and the Document store.
4. Generic "Database" replaced by Relational Repository, Vector Repository, Job Queue and Document Store Gateway (shared library eafinder-core).
5. Added the ingestion worker, the maintenance side and the Config Provider.
6. Every dependency goes through a named interface; authentication made explicit.

**Architectural overview.** Three layers. *Presentation*: Angular SPA in the browser. *Application*: `eafinder-api` (synchronous request path: guard → orchestrator → services) and `eafinder-worker` (asynchronous ingestion). *Data and integration*: the shared library `eafinder-core` isolates PostgreSQL/pgvector, the Document store and the AI provider behind interfaces, so the provider or the vector store can be replaced without touching the services.


#### Component Diagram

<img width="2340" height="2250" alt="componentes (1)" src="https://github.com/user-attachments/assets/f164ead1-1bed-4ae9-8f43-74feb9f8013a" />

### Component descriptions
 
| Component | Responsibility | Stories |
|---|---|---|
| Chat UI | Conversation view, question input, answer with citations and referrals, progress indicator, retry | US01, US07, US10, US11 |
| Voice Input | Dictation through the browser Web Speech API; no audio stored | US14 |
| Feedback Widget | Useful / not useful + optional comment | US15 |
| Theme Service | Light/dark theme in `localStorage` | US19 |
| Session Store | Conversation in `sessionStorage` | US01 |
| API Client | REST calls and SSE stream reader | all |
| Maintenance Console | Upload regulation, versions, ingestion status, knowledge gaps | US02, US12, US13, US18 |
| Request Guard | Rate limit, anonymous session token | US20 |
| Chat API / Maintenance API | REST endpoints (chat also SSE) | — |
| RAG Orchestrator | Runs the pipeline in fixed order: input moderation → rate limit → scope → retrieval → relevance threshold → grounded generation → output moderation → citation | US08, US09, US10, US20 |
| Moderation Gate | Input and output moderation via provider; writes `moderationlog` | US20 |
| Scope & Relevance Policy | In-scope check and relevance threshold (from `systemconfiguration`) | US08 |
| Retriever | Embeds the question, vector search filtered by active version | US08 |
| Answer Generator | Generates an answer grounded on retrieved fragments | US08 |
| Citation Resolver | Literal article text, page, chapter from `article` | US09 |
| Referral Resolver | Referral links by `topic_category` | US10 |
| Event Logger | `queryevent`, `queryarticle`, `queryreferral`, `moderationlog` | US05 |
| Feedback & Gap Service | `feedback`, `knowledgegap`; gap review | US15, US18 |
| Regulation Catalog | Versions, status, upload, enqueue ingestion | US02, US12, US13 |
| Config Provider | Reads `systemconfiguration` per environment | — |
| Ingestion Runner · Text Extractor · Structure Validator · Chunker · Version Indexer | Worker pipeline: PDF/DOCX → validated articles → fragments → embeddings → activate new version, retire previous | US12, US13 |
| Relational / Vector Repository · Job Queue · Document Store Gateway · llm_adapter · embeddings_adapter | Data and provider access (`eafinder-core`) | — |


---

### 1.3 Data Model

According to the teacher's feedback, the data model was OK and it doesn't have any issue. So we decided to keep it the same:
"Se destaca especialmente la descripción del modelo de datos y la explicación de la interacción entre la base relacional y el almacenamiento vectorial"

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

#### Data Model

![Relational Database Model](https://github.com/user-attachments/assets/2ec7cb3b-5c5a-48a7-a5b1-828075ee106b)

#### 1.3.1 Embedding Reference
 
Although the relational model stores the full text of every article and fragment, the semantic search used to retrieve relevant content during a conversation is performed by an external vector store (Chroma), not by MySQL.
 
The link between the two stores is the `vector_ref` field on the **Fragment** entity. When a fragment is ingested, its text is sent to the embedding model, the resulting vector is stored in a Chroma collection, and the identifier Chroma assigns is saved back into `Fragment.vector_ref`. When a user asks a question, Chroma returns the IDs of the most semantically similar fragments, and those IDs are used to look up the citable text, article number, and regulation version in MySQL.
 
This separation keeps the two stores in their respective responsibilities: Chroma resolves *"what is semantically similar to this question?"*, while MySQL resolves *"what does that content say, from which version, and how is it traced for audit?"*.

#### Vector Store Diagram
 
![Vector Store Diagram](https://github.com/user-attachments/assets/b7094480-fa7e-452b-ab6c-f2ceb45326bf)

---

# 2. Corporate Image

## 2.1 Brand Identity

The EAFinder brand identity defines the visual elements used to represent the product consistently across its interfaces and documentation.

### Logo

![EAFinder Logo](./images/eafinder-logo.png)

### Slogan
> **"Tu guía sobre el Reglamento Académico de la Universidad EAFIT."**  
> *("Your guide to the Academic Regulations of Universidad EAFIT.")*
> TODO
## Color Palette
| *Color* | *Hex Code* | *Usage* |
| :--- | :--- | :--- |
| **Primary (Institutional Dark Navy)** | `#0F172A` / `#1E293B` | Main headings (*"Hola, soy EAFinder"*), EAFIT brand badge text, and primary card titles. |
| **Secondary (Soft Indigo / Periwinkle)** | `#EEF2FF` / `#3B82F6` | Icon containers inside starter prompt cards, interactive hover states, and institutional aesthetics. |
| **Accent (Status Green & Semantic Alerts)** | `#22C55E` / `#F59E0B` | Online status indicator dot on the brand badge (`#22C55E`), semantic category icons, and system warning banners (`#FEF3C7` background with `#92400E` text). |
| **Background (Soft Cool Lavender & White)** | `#F0F4FF` / `#FFFFFF` | Main application canvas (`#F0F4FF`) and elevated interactive cards, pills, and containers (`#FFFFFF`) with subtle borders (`#E2E8F0`). |
| **Text (Slate Gray)** | `#475569` / `#64748B` | Subtitle text, starter prompt descriptions, section labels (*PORTALES INSTITUCIONALES*), and helper prompts. |


## 2.2 Brand Integration

The following screenshots demonstrate the integration of the EAFinder brand identity into the main product interfaces.

### Main Chat Interface

<img width="2558" height="1252" alt="Image" src="https://github.com/user-attachments/assets/b519d419-388e-459a-afc7-a30f51bf0e2a" />



### Conversation Interface

<img width="2323" height="1243" alt="Image" src="https://github.com/user-attachments/assets/7d44fc6e-212d-432a-acd0-c1f7a2f2f827" />

### Other Interface

<img width="777" height="615" alt="Image" src="https://github.com/user-attachments/assets/81ef87ca-ea20-4a1d-9fa2-db5e05c8f8de" />

---
# 3. Repository

## 3.1 GitHub Repository

**Repository:** https://github.com/Eusse7/Eafinder

The repository contains the source code (Angular frontend and Django backend), configuration templates, tests and run instructions for EAFinder. The MVP code is on the branch [`feat/Sprint01`](https://github.com/Eusse7/Eafinder/tree/feat/Sprint01).

## 3.2 Team Contributions

The table lists the contributions that can be verified in the EAFinder repository history.

| Team Member | Main Contribution | Evidence / Commit |
|---|---|---|
| Andres Eusee Chavarria | Repository creation, initial README and project vision document | `main`: [79ee9c4](https://github.com/Eusse7/Eafinder/commit/79ee9c4), [1e6a7de](https://github.com/Eusse7/Eafinder/commit/1e6a7de), [66fefe3](https://github.com/Eusse7/Eafinder/commit/66fefe3) |
| Jhon Pulgarin Restrepo | Pending | No EAFinder commits yet |
| Juan Esteban Jimenez Cardona | Pending | No EAFinder commits yet |
| Juan José Garcia Urrego | Sprint 1 integration: RAG chatbot with Django and Angular (US01, US02, US03, US04, US08) | `feat/Sprint01`: [7506904](https://github.com/Eusse7/Eafinder/commit/7506904) |
| Yesid Hurtado Montoya | Pending | No EAFinder commits yet |
| Sebastian Villegas Calle | Base frontend and backend, first README, offline-backend indicator and mobile/chat bug fixes | `features1`: [389d3ea](https://github.com/Eusse7/Eafinder/commit/389d3ea), [b2c1748](https://github.com/Eusse7/Eafinder/commit/b2c1748), [2490a01](https://github.com/Eusse7/Eafinder/commit/2490a01), [24228aa](https://github.com/Eusse7/Eafinder/commit/24228aa), [d6dda2e](https://github.com/Eusse7/Eafinder/commit/d6dda2e), [d11f07d](https://github.com/Eusse7/Eafinder/commit/d11f07d), [9baf28f](https://github.com/Eusse7/Eafinder/commit/9baf28f) |

## 3.3 Project Structure

```text
Eafinder/
├── backend/
│   ├── chats/              # conversations, messages and cited sources (REST API)
│   ├── knowledge/          # documents, chunks, RAG pipeline and ingestion
│   │   ├── services/       # ai_provider · chunker · retriever · indexer · rag
│   │   └── management/commands/
│   │       ├── ingest_document.py   # indexes the Academic Regulations
│   │       └── check_ai.py          # AI provider diagnostics
│   ├── config/             # settings, urls, cors
│   ├── manage.py
│   ├── requirements.txt    # backend libraries
│   └── .env.example        # configuration template
├── frontend/               # Angular application
│   └── src/app/
│       ├── core/           # API, session and state services
│       ├── layout/         # sidebar, top bar, query composer
│       └── pages/          # welcome screen and conversation
├── docs/                   # document to index (not versioned)
├── requirements.txt        # references backend/requirements.txt
├── README.md
└── .gitignore
```

## 3.4 Requirements.txt

The backend libraries are listed in `backend/requirements.txt`. The root `requirements.txt` references it, so the installation works from either folder.

**`requirements.txt` (root)**

```text
-r backend/requirements.txt
```

**`backend/requirements.txt`**

```text
Django==6.1.1
djangorestframework==3.18.1
django-cors-headers==4.9.0
django-environ==0.14.0

# HTTP client for the AI provider
httpx==0.28.1

# Text extraction from institutional documents
pypdf==6.18.1
python-docx==1.2.0
```

The frontend dependencies (Angular 21, RxJS, TypeScript) are declared in `frontend/package.json` and installed with `npm install`.

## 3.5 README

The [README](https://github.com/Eusse7/Eafinder/blob/feat/Sprint01/README.md) contains the instructions to configure and run EAFinder.

### Prerequisites

- Python 3.12 or higher (required by Django 6.1)
- Node.js 20.19+, 22.12+ or 24+ (required by Angular 21)
- An API key from the AI provider (Gemini from Google AI Studio, or OpenAI)

### Installation

**Backend (Windows PowerShell)**

```powershell
git clone https://github.com/Eusse7/Eafinder.git
cd Eafinder
git checkout feat/Sprint01
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
```

**Backend (macOS / Linux)**

```bash
git clone https://github.com/Eusse7/Eafinder.git
cd Eafinder
git checkout feat/Sprint01
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

**Frontend**

```bash
cd frontend
npm install
```

### Configuration

Edit `backend/.env` and set the AI provider key:

```text
AI_PROVIDER=gemini
AI_API_KEY=<your key>
```

`backend/.env` and `backend/.venv/` are in `.gitignore`; the key is never uploaded to the repository.

### Execution

```bash
# 1. Backend (from backend/, with the virtual environment active)
python manage.py migrate
python manage.py runserver            # http://localhost:8000

# 2. Index the Academic Regulations (once)
python manage.py ingest_document ../docs/reglamento.pdf \
  --title "Reglamento Académico de los programas de pregrado" \
  --doc-version 2025-1

# 3. Frontend (from frontend/)
npm start                             # http://localhost:4200

# Tests (from backend/)
python manage.py test
```

### Parameters

**Environment variables (`backend/.env`)**

| Parameter | Description | Required | Default |
|---|---|---|---|
| `AI_PROVIDER` | AI provider: `gemini` or `openai` | No | `gemini` |
| `AI_API_KEY` | AI provider key | **Yes** | — |
| `AI_CHAT_MODEL` | Model that generates the answers | No | Provider default |
| `AI_EMBEDDING_MODEL` | Model that computes the embeddings | No | Provider default |
| `AI_MAX_OUTPUT_TOKENS` | Maximum tokens per answer | No | `2048` |
| `AI_THINKING_LEVEL` | Model reasoning: `minimal`, `low`, `medium` or `high` | No | `low` |
| `AI_EMBED_BATCH_SIZE` | Chunks per embedding request | No | `10` |
| `RAG_TOP_K` | Articles passed to the model as context | No | `4` |
| `RAG_MIN_RELEVANCE` | Minimum similarity to answer (hallucination control) | No | `0.55` |
| `DJANGO_DEBUG` | Django debug mode | No | `True` |
| `DJANGO_SECRET_KEY` | Django secret key (required in production) | No | Development key |
| `DJANGO_ALLOWED_HOSTS` | Allowed hosts, comma-separated | No | `localhost,127.0.0.1` |
| `CORS_ALLOWED_ORIGINS` | Allowed frontend origins, comma-separated | No | `http://localhost:4200,http://127.0.0.1:4200` |

**`manage.py` commands**

| Command | Parameters | Description |
|---|---|---|
| `migrate` | — | Creates or updates the database tables |
| `runserver` | `[port]` (optional, default `8000`) | Starts the backend |
| `ingest_document` | `path` (required), `--title` (required), `--doc-version` (default `1`), `--source-url`, `--retire-previous` | Indexes an institutional document (`.pdf`, `.docx`, `.txt` or `.md`) |
| `check_ai` | — | Checks the connection with the AI provider (embeddings and generation) |
| `createsuperuser` | — | Creates a user for the Django admin |
| `test` | — | Runs the backend tests without calling the external provider |

---
# 4. Usability & User Experience Acceptance Test

## 4.1 System Information

- **System Name:** EAFinder
- **Version:** MVP v1.0

## 4.2 General Objective of the Test

The objective of the usability and user experience acceptance test is to evaluate how effectively, efficiently, and satisfactorily end users can interact with EAFinder to accomplish the main tasks supported by the MVP.

## 4.3 Scope of Evaluation

### Functionalities / Modules to Evaluate

- **Natural-language query (US01, US08):** the user writes a question about the Academic Regulations in the query field and sends it.
- **Answer with source citation (US09):** the user reads the answer and identifies the article of the Regulations it comes from through the source chips shown under the answer.

### Out of Scope Functionalities

- Welcome screen suggestion cards and links to institutional portals.
- Conversation history in the sidebar (new conversation, reopen and delete conversations).
- Behavior for questions not covered by the Regulations (limitation message and referral to the official channel).
- Knowledge base maintenance: document ingestion (`ingest_document`), Django admin and re-indexing.
- AI provider diagnostics (`check_ai`) and the backend connection indicator.
- Mobile view.

## 4.4 Input and Output Criteria

### Input Criteria

The following conditions must be met before executing the test:

- **Modality:** remote session through a video call with screen sharing and remote control enabled.
- **Evaluator's computer:** EAFinder MVP running locally — backend (Django, `http://localhost:8000`) and frontend (Angular, `http://localhost:4200`) — in a desktop web browser.
- **Knowledge base:** Academic Regulations indexed with `ingest_document`, and `python manage.py check_ai` completed without errors before the session.
- **Clean state:** a new conversation is started for each participant, so no previous questions are visible.
- **Participant:** computer with a stable internet connection, microphone and the video call application installed.
- **No test accounts:** the MVP does not require login.
- **Test material prepared in advance:** predefined tasks (section 4.12), questions about the Regulations whose answering article is known by the evaluator, observation sheet and post-test questionnaire (section 4.8).
- **Time tracking:** a timer to record the time on each task.

### Output Criteria

The test produces, for each participant and task:

- **Task completion:** whether the participant obtained an answer to the question and identified the article cited as its source.
- **Time on task:** time from the moment the task is read until the participant states the answer and its source.
- **Errors:** unsuccessful attempts, rephrased questions caused by the interface, and wrongly identified sources.
- **Satisfaction:** scores of the post-test questionnaire (section 4.8).
- **Qualitative findings:** think-aloud comments, observed difficulties and suggestions.

The test is considered passed when these results meet the targets defined in section 4.6 (Success Metrics).

## 4.5 User Profile Definition

### Type of User to Evaluate

- **Primary target:** EAFIT undergraduate student who needs to look up rules or procedures of the Academic Regulations.
- **Secondary target:** applicant or newly admitted student who is not yet familiar with the Academic Regulations.

### Relevant User Characteristics

| Characteristic | Definition |
|---|---|
| Age range | 16–25 years |
| Technical skills level | Basic to medium: uses web pages and apps daily; no programming knowledge required |
| Experience with similar systems | Not required; prior use of chatbots or AI assistants is recorded in each participant's profile |
| Context of use | Remote session, from the participant's home or another place with internet access |
| Device | Desktop web browser on the evaluator's computer, controlled remotely through the video call |

## 4.6 Success Metrics

| Metric | Measurement | Target |
|---|---|---|
| Task completion rate | Percentage of successfully completed tasks | TODO |
| Time on task | Time required to complete each task | TODO |
| Error rate | Number or percentage of errors | TODO |
| User satisfaction | Likert scale / SUS | TODO |

## 4.7 Usability Indicators

### Learnability

TODO

### Efficiency

TODO

### Error Prevention and Recovery

TODO

### Memorability

TODO

### User Satisfaction

TODO

## 4.8 Scales and Instruments

### Likert Scale

A 1–5 Likert scale will be used to measure user satisfaction.

| Score | Meaning |
|---|---|
| 1 | Very dissatisfied |
| 2 | Dissatisfied |
| 3 | Neutral |
| 4 | Satisfied |
| 5 | Very satisfied |

### Additional Instrument

- TODO: SUS / custom questionnaire / observation checklist.

## 4.9 Test Procedure Description

1. Introduction and briefing to the user.
2. Explanation of the test tasks.
3. Execution of the tasks by the user.
4. Observation and collection of usability data.
5. Recording of completion times and errors.
6. Post-test questionnaire or interview.
7. Consolidation of the results.
8. Analysis of findings and improvement opportunities.

## 4.10 Evaluator Role

The evaluator is responsible for:

- Guiding the session.
- Providing instructions.
- Observing user behavior.
- Recording metrics and incidents.
- Avoiding influence over the user's decisions.
- Ensuring that the same procedure is applied to each participant.

## 4.11 Instructions for the User

The participant must:

- Perform the tasks naturally as they would in a real scenario.
- Think aloud while interacting with the system.
- Report any confusion or difficulty.
- Ask questions if an instruction is unclear.
- Understand that there are no right or wrong answers.
- Provide honest feedback after completing the tasks.

## 4.12 Test Tasks

| Task | Description | Expected Result |
|---|---|---|
| T01 | TODO | TODO |
| T02 | TODO | TODO |
| T03 | TODO | TODO |
| T04 | TODO | TODO |

## 4.13 Test Execution Results

The usability test must be applied to at least two end users.

### User 1

#### Profile

- User type: TODO
- Age range: TODO
- Technical skill level: TODO
- Context of use: TODO

#### Tasks Performed

| Task | Completed | Time | Errors | Observations |
|---|---|---|---|---|
| T01 | TODO | TODO | TODO | TODO |
| T02 | TODO | TODO | TODO | TODO |
| T03 | TODO | TODO | TODO | TODO |
| T04 | TODO | TODO | TODO | TODO |

#### Usability Score

- Likert score: TODO
- SUS score: TODO

#### Observations and Issues

- TODO
- TODO

---

### User 2

#### Profile

- User type: TODO
- Age range: TODO
- Technical skill level: TODO
- Context of use: TODO

#### Tasks Performed

| Task | Completed | Time | Errors | Observations |
|---|---|---|---|---|
| T01 | TODO | TODO | TODO | TODO |
| T02 | TODO | TODO | TODO | TODO |
| T03 | TODO | TODO | TODO | TODO |
| T04 | TODO | TODO | TODO | TODO |

#### Usability Score

- Likert score: TODO
- SUS score: TODO

#### Observations and Issues

- TODO
- TODO

## 4.14 Results Analysis

### Common Usability Issues

- TODO
- TODO

### Differences in Performance

- TODO
- TODO

### Strengths of the System

- TODO
- TODO

### Critical Pain Points

- TODO
- TODO

## 4.15 Conclusions and Improvement Opportunities

### Usability Conclusion

TODO

### Key Improvements

1. TODO
2. TODO
3. TODO

### Prioritized Recommendations

| Priority | Recommendation | Reason |
|---|---|---|
| High | TODO | TODO |
| Medium | TODO | TODO |
| Low | TODO | TODO |

---

# 5. Project Management

## 5.1 Backlog

The backlog contains the requirements and user stories addressed by the project. Each item includes its acceptance criteria, current status, associated tasks, and responsible team members.

| ID | User Story / Requirement | Priority | Sprint | Acceptance Criteria | Tasks | Responsible | Status |
|---|---|---|---|---|---|---|---|
| US01 | TODO | Must | Sprint 3 | TODO | TODO | TODO | TODO |
| US02 | TODO | Must | Sprint 3 | TODO | TODO | TODO | TODO |
| US03 | TODO | Must | Sprint 3 | TODO | TODO | TODO | TODO |
| US04 | TODO | Should | Sprint 3 | TODO | TODO | TODO | TODO |
| US08 | TODO | Must | Sprint 3 | TODO | TODO | TODO | TODO |

### Sprint 3 Goals

- TODO
- TODO
- TODO

## 5.2 Weekly Meetings

The team conducts weekly meetings to monitor project progress and identify obstacles.

Each member reports:

- What did I do last week?
- What am I going to do this week?
- Are there any obstacles in the way?

| Team Member | What did I do last week? | What am I going to do this week? | Obstacles |
|---|---|---|---|
| Andres Eusee Chavarria | TODO | TODO | TODO |
| Jhon Pulgarin Restrepo | TODO | TODO | TODO |
| Juan Esteban Jimenez Cardona | TODO | TODO | TODO |
| Juan José Garcia Urrego | TODO | TODO | TODO |
| Yesid Hurtado Montoya | TODO | TODO | TODO |
| Sebastian Villegas Calle | TODO | TODO | TODO |

### Product Owner Meetings

| Date | Meeting Objective | Participants | Decisions / Follow-up Activities |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

### Project Manager Follow-up

| Date | Activity | Participants | Results / Follow-up |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

## 5.3 Retrospective

The Sprint Retrospective is conducted after the Sprint Review.

### Continue Doing

- TODO
- TODO
- TODO

### Start Doing

- TODO
- TODO
- TODO

### Stop Doing

- TODO
- TODO
- TODO

---

# 6. Sprint Review

## 6.1 Pitch

The project pitch will be presented by a single team member.

### Pitch Member

**TODO**

### Pitch Structure

1. Project and team introduction.
2. Problem / opportunity / need.
3. EAFinder solution.
4. Current MVP status.
5. Main functionality developed during this sprint.
6. Expected value for the final product.

## 6.2 Functionality Demo

The demonstration will focus on the requirements developed during this sprint that provide the greatest value to the final product.

### Requirements to Demonstrate

| Requirement / User Story | Functionality Demonstrated | Presenter | Evidence |
|---|---|---|---|
| TODO | TODO | TODO | TODO |
| TODO | TODO | TODO | TODO |
| TODO | TODO | TODO | TODO |

### Demo Flow

1. Introduce the functionality.
2. Explain the user problem addressed.
3. Demonstrate the functionality in the MVP.
4. Show the expected result.
5. Explain how the functionality satisfies the corresponding requirement.

---

# Appendix A — Delivery Checklist

## Architecture & Data

- [ ] Deployment Diagram updated.
- [ ] Deployment changes explicitly documented.
- [ ] Technologies and versions documented.
- [ ] Component Diagram updated.
- [ ] Component changes explicitly documented.
- [ ] Module descriptions included.
- [ ] Relational Data Model updated.
- [ ] Data-model changes explicitly documented.

## Corporate Image

- [ ] Logo included.
- [ ] Slogan included.
- [ ] Color palette included.
- [ ] Main interface screenshots included.
- [ ] Brand identity integrated into the product interfaces.

## Repository

- [ ] GitHub repository updated.
- [ ] Every team member has commits.
- [ ] Commit messages are descriptive.
- [ ] `requirements.txt` updated.
- [ ] README updated.
- [ ] Installation instructions included.
- [ ] Execution commands included.
- [ ] Parameters documented.

## Usability & User Experience

- [ ] Test design completed.
- [ ] Test executed with at least two end users.
- [ ] User profiles documented.
- [ ] Tasks defined.
- [ ] Metrics collected.
- [ ] Usability scores collected.
- [ ] Observations documented.
- [ ] Results compared.
- [ ] Improvement opportunities identified.

## Project Management

- [ ] Backlog updated.
- [ ] Acceptance criteria added.
- [ ] Status updated.
- [ ] Tasks assigned.
- [ ] Responsible individuals assigned.
- [ ] Weekly meetings documented.
- [ ] Product Owner meetings documented.
- [ ] Project manager follow-ups documented.
- [ ] Sprint Retrospective completed.

## Sprint Review

- [ ] Pitch member selected.
- [ ] Pitch prepared.
- [ ] Main Sprint requirements selected for demonstration.
- [ ] Functionality demo prepared.
- [ ] Presenters assigned.
- [ ] Evidence prepared.
