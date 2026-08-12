# Deliverable 1 - Software Requirements Specification (SRS)

# 1. Introduction

## 1.1 Product Perspective
The product, hereafter **EAFIT Regulations Assistant** `Eafinder`, is a web-based conversational assistant (AI chatbot) that answers questions about **one** institutional document: the *Reglamento académico de los programas de pregrado* of Universidad EAFIT. Answers are generated exclusively from the indexed version of that regulation in force (retrieval-augmented generation), and every answer cites the article it was derived from. Any question the regulation does not cover — fees, calendar dates, the operational execution of a procedure in an institutional system, or a student's individual academic situation — is out of scope by design, and is answered with an explicit statement of that limitation plus a referral to the corresponding official channel.

The product is **not a standalone system**: it is an element of the larger **EAFIT digital ecosystem**, in which it acts as a *read-only orientation layer* placed in front of already existing institutional assets. It does not replace, duplicate, or perform transactions in any institutional system of record. Its role in the larger system is:

| Larger-system element | Relationship to this product | Direction |
|---|---|---|
| EAFIT public web portal (`eafit.edu.co`), *Reglamentos* and *Servicios en línea* sections | Source of the official regulation file and of the institutional links surfaced to users | Inbound (content), outbound (links) |
| *Reglamento académico de los programas de pregrado* (file, versioned) | The **entire** corpus ingested, embedded and indexed by the product | Inbound |
| Academic calendar, fee schedules, procedure manuals | **Explicitly excluded from the corpus.** Referenced by link as the authoritative source for what the assistant will not answer | Outbound link only |
| **Epik** (student academic system) | Referenced and deep-linked as the place where the user actually executes procedures. No data exchange | Outbound link only |
| **EAFIT Interactiva** (LMS), **OnBase AyR** (academic requests), library, payment portals | Referenced and deep-linked when a question falls outside the regulation | Outbound link only |
| Institutional identity provider (SSO) | **Not used.** The product implements no end-user accounts, authentication or role management; maintenance functions are protected at deployment level instead (see d, and the constraint in 1.4-f) | — |
| External AI provider (LLM + embeddings) | Third-party service consumed over the public Internet to produce embeddings and generate answers | Outbound |
| Browser speech-recognition service | Optional third-party service used, where the browser provides it, to transcribe dictated questions | Outbound |
| Human support channels (Admisiones y Registro, Línea de Servicio, Decanaturas) | Referral target whenever the assistant cannot answer from the regulation | Outbound (referral) |
### a.) System Interfaces
The product interfaces with (i) the external AI provider API for embedding generation and answer generation; (ii) a vector store for semantic retrieval; (iii) a relational store for anonymous query events, knowledge-gap records and feedback; (iv) an object/document store holding the regulation file and its version metadata; (v) the EAFIT public portal and transactional systems by hyperlink only — no read or write API integration is in scope; (vi) optionally, the browser's speech-recognition service for voice input. No interface with an identity provider exists, since the product manages no user accounts.

### b.) User Interfaces
Public chat interface hosted on a single centralized entry point, providing free-text input, optional voice dictation, progressive answer rendering, a processing indicator, error and retry handling, suggested starter prompts, per-answer citations with access to the literal article text, per-answer feedback controls, a light/dark theme toggle and a permanent informative-only notice — requiring no registration or sign-in of any kind;

### c.) Hardware Interfaces
The product requires no dedicated or specialized hardware and defines no low-level hardware interface. It executes on commodity cloud compute. On the client side it targets standard consumer hardware — smartphones, tablets, laptops and desktops — using the browser's standard input devices (touchscreen, keyboard, pointer) and, optionally, the device microphone for voice dictation, accessed exclusively through the browser's permission-gated speech-recognition interface, with the captured audio never stored by the product. No camera, printer or biometric device is used.

### d.) Software Interfaces
(i) Client browsers: current and previous major versions of Chrome, Edge, Safari and Firefox, plus their local storage for the device-level display preference; (ii) AI provider: HTTPS/JSON API for chat completions, embeddings and, where available, content moderation; (iii) vector store; (iv) relational database; (v) text-extraction components for PDF and DOCX ingestion; (vi) the browser speech-recognition interface where the browser provides it, the product degrading gracefully to text-only input where it does not; (vii) observability components for logging and metrics; (viii) a deployment-level access control mechanism supplied by the hosting platform for the maintenance interface, in place of an authentication component built into the product. Every external software dependency is consumed through an internal interface (adapter) so that a substitution — notably of the AI provider — does not propagate to the rest of the system. Concrete product and version selections are and will be recorded in the architecture documentation.

### e.) Communication Interfaces
All communication uses TCP/IP over the public Internet. Browser-to-backend traffic uses HTTP/1.1 or HTTP/2 over TLS 1.2 or higher, with JSON payloads over a REST interface; incremental answer delivery, if implemented, uses Server-Sent Events or WebSockets. Backend-to-provider traffic uses HTTPS/REST with bearer-token authentication, request timeouts and retry with exponential backoff. Outbound institutional links use standard HTTPS URLs.

### f.) Memory
No hard memory ceiling is imposed by the target environment; the driving factors are the corpus size and the model context window. Indicative constraints: the vector index grows approximately linearly with corpus size, and a single regulation yields on the order of hundreds to a few thousand fragments, well within the free or low tiers of managed vector stores; the number of retrieved fragments per query is bounded so that the assembled prompt stays inside the provider's context window

### g.) Operations
The public assistant is designed for unattended, anonymous self-service operation, continuously available and with demand peaks concentrated in registration, withdrawal, grade-reporting and graduation-request periods defined by the academic calendar. Maintenance operations — ingestion, version replacement and re-indexing — are performed on demand by the knowledge base maintainer, typically in business hours, and follow the institutional cycle by which the regulation is amended and published, which is infrequent (on the order of once per academic period or less). Operational needs include backup and restore of the regulation store and the operational database, the ability to rebuild the vector index from the stored file, monitoring of provider availability and cost, and logging sufficient to audit both maintenance actions and answer traceability.

### h.) Site Adaptation Requirements

The product is deployed per environment (development, production) with all environment-specific values supplied as external configuration rather than code: base URL and institutional subdomain, maintenance-interface access secret, AI provider and model identifiers plus credentials, vector store and database endpoints, retrieval relevance threshold and moderation thresholds, usage rate limits, log retention period, response language, system prompt and limitation messages, the catalog of referral links for out-of-scope topics, and the set of suggested starter prompts. Visual identity (logo, palette, typography) is parameterized to comply with EAFIT's brand guidelines. Adapting the assistant to a different regulatory corpus — for example graduate programs, or another regulation — shall require only content ingestion and configuration, not source-code modification.

---

## Block Diagram

<img width="1068" height="420" alt="image" src="https://github.com/user-attachments/assets/0242736e-8653-4a14-af9d-fd2d76e0e413" />

---

## System Overview
<img width="850" height="500" alt="image" src="https://github.com/user-attachments/assets/c7bc03b6-fbd1-4553-8ece-cb4c4f482601" />

## UML activity diagram
<img width="577" height="801" alt="image" src="https://github.com/user-attachments/assets/953f51a9-bed7-4d43-8f3f-71bd8f61619a" />

---

## 1.2 Product Functions

Identifiers in brackets trace each function to its user story.

Consultation

- Answers free-text questions about the student regulation, grounded strictly in the indexed version in force [US01].
- Uses the previous questions and answers of the current conversation to resolve follow-up questions; nothing is carried over from an earlier conversation [US01].
- Tolerates typos, colloquial wording and phrasing variations, so different formulations of one question retrieve the same article [US08].
- Cites regulation title, version in force and article; shows the literal text of that article and links to the official document at the cited page [US09].
- Explains the conditions, requirements and time limits the regulation sets for an academic procedure, reproducing time limits as the regulation words them, without stating fees, calendar dates or steps inside institutional systems [US04].
- Distinguishes three cases and answers each differently — outside the university domain, about the university but not covered by the regulation, and covered by the regulation — never stating rules absent from the retrieved context, and always offering the official channel when it cannot answer [US10].
- Displays a permanent notice that its answers are informative and that official interpretation rests with the competent institutional body [US21].
- Moderates both the incoming question and the generated answer [US20].

Interaction

- Publishes the assistant on a single centralized entry point that also gathers links to essential institutional portals [US03].
- Adapts to mobile, tablet and desktop viewports without horizontal scrolling [US06].
- Shows a processing indicator until the answer starts rendering [US07].
- Reports connection and server errors in comprehensible terms and offers to retry [US11].
- Offers suggested starter prompts, all answerable from the regulation [US16].
- Switches between light and dark themes, keeping the preference on the device [US19].
- Accepts dictated questions where the browser supports it, allowing review before sending [US14].
- Keeps the current conversation in the browser so it survives a page reload, and does not persist it beyond the browsing session [US01].
- Lets the user rate each answer and add an optional comment on a negative rating [US15].

Corpus and monitoring — performed by the development team; the product exposes no administrative screen

- Ingests the regulation file (PDF or DOCX), validating that it contains extractable text, and indexes it, recording its version and effective date [US12, US02].
- Registers a new version as the one in force and retires the previous one, keeping it out of retrieval but available for traceability [US13].
- Records anonymous query events and feedback in the database — question, date, classification, relevance score, cited articles, rating — so usage can be analysed [US05, US15].
- Flags and stores the questions it could not answer, distinguishing out of domain from in domain without source, so content gaps can be prioritized [US18].

---

## 1.3 User Characteristics

### Primary Users
Adults of roughly 17–26 years, Spanish speakers, with high digital literacy and no need for training to use a chat, but low familiarity with normative language: they do not know the regulation's structure, its article numbering or its exact vocabulary ("cancelación extemporánea", "prueba académica", "homologación"), so they ask colloquially and imprecisely, often from a phone and under the pressure of an approaching deadline or an already-materialized problem. This demands tolerance to typos, a mobile-first layout, short answers with a path to the official text, and a neutral tone.

### Secondary Users
Other campus users — prospective students, applicants, families, faculty and staff. Heterogeneous in age and digital skill, without institutional credentials and without knowing where each piece of information lives on the university's websites. A large share of their questions will fall outside the regulation, which makes the wording of the out-of-scope message and its referral link decisive for this group.

### Accessibility Considerations
The audience includes people with low vision or visual fatigue (light/dark theme with sufficient contrast, respect for the text size set in the browser or operating system, no reliance on colour alone), reduced motor precision on touchscreens (adequate touch targets, with voice dictation as an extra accommodation), and reading or cognitive difficulties (short structured answers, numbered steps, plain language instead of jargon). Screen-reader compatibility and keyboard operability are required. Interface language: Spanish

---

## 1.4 Limitations

| | Limitation |
|---|---|
| **a) Regulatory policies** | Storing questions and feedback is subject to *habeas data* and to EAFIT's data-treatment policy: records must be anonymous, minimized and retained for a declared period. The AI provider's terms must allow institutional use and exclude reuse of submitted content for training. Voice dictation depends on a browser service that may transcribe on vendor servers, so it stays optional and stores no audio. |
| **b) Hardware limitations** | Eafinder is designed as a web-based application and does not require specialized hardware. Latency is dominated by the provider. No GPU capacity, so no self-hosted model |
| **c) Interfaces to other applications** | No read or write access to Epik, OnBase AyR, Interactiva or payment platforms: integration is hyperlinks only, so answers cannot be personalized with enrolment, grade or financial data. The regulation is not consumed through an API but curated manually, so the indexed file may lag behind the published version until the team updates it. The academic calendar and fee schedules are not integrated by design |
| **d) Parallel operation** | The assistant coexists with the institutional website and human channels, and any divergence resolves in favour of the official source. Simultaneous conversations must not contaminate each other's context. Registering a new version must never leave answers mixing two versions, and a failed indexing run must leave the previous version serving queries |
| **e) Audit functions** | Every answer must be traceable to its retrieved fragments and to the version in force when it was produced, which requires **retaining retired versions instead of deleting them**. Corpus updates must be timestamped and recorded. Feedback and gap records must link to the question and the cited article without identifying who asked |
| **f) Control functions** | There are no user accounts, authentication or roles; consequently the public interface exposes no operation able to alter the corpus or the configuration, and every change is made through the database or the deployment. The generation flow has a fixed order of control points: input moderation, rate limiting, scope evaluation, retrieval, relevance thresholding, grounded generation, output moderation, citation. Without a fragment above the threshold the system must state the limitation instead of answering |
| **g) Signal handshake protocols** | Not applicable at signal level (no serial or industrial devices). The equivalent constraints are the HTTP request/response cycle with standard status codes, TLS negotiation, bearer-token authentication, bounded timeouts with exponential-backoff retry, and idempotent handling of a retried question so one query is not billed or logged twice |
| **h) Quality requirements** | Availability during academic peaks, a response time that keeps the conversation usable, and above all **verifiable grounding**: a defined proportion of answers over an agreed evaluation set must be correct and cite the right article, and no answer may appear without a source. Reliability depends on a third party the team cannot repair, so failure must degrade gracefully. Maintainability is constrained by provider replaceability and by a corpus that changes independently of releases `[TBD: numeric targets in section 3]` |
| **i) Criticality** | Not safety-critical, but **consequential academically and reputationally**: a wrong or outdated answer about time limits, academic probation, withdrawal or graduation can cost a student a semester or a right, and since the assistant carries the university's name, an invented answer is attributed to EAFIT. This ranks citation, refusal of out-of-scope questions, retirement of superseded versions and the informative notice above conversational fluency or coverage |
| **j) Safety and security** | Collect no personal data and no user identifier; keep credentials and API keys out of the repository; expose no corpus-altering operation publicly, since an open upload would let a third party poison the knowledge base of an assistant bearing the university's name; treat the ingested file as untrusted input, because embedded text can attempt prompt injection; resist jailbreak attempts; rate-limit per origin, which is the only cost and abuse containment available without accounts; encrypt all traffic; store no audio; never disclose configuration or system prompts. Moderation applies to input and output |
| **k) Physical/mental considerations** | Accommodate visual fatigue and low vision, reduced motor precision, and reading or cognitive load, with no time limit imposed on the interaction. Many consultations arise from stressful situations — academic probation, sanctions, financial difficulty, loss of enrolment — so wording must be neutral and non-judgemental, refusals must never be dead ends, and questions touching on mental health, harassment or discrimination must be routed to institutional support channels rather than answered by the model |

---

# 2. References

## Supporting Documents

| Document | Description | Link |
|----------|-------------|------|
| Vision Board | Product vision and business goals | https://github.com/Eusse7/Eafinder/blob/main/Visi%C3%B3n/visio%CC%81n%20.pdf |
| Mockup #1 | The first mockup of the project, made in Figma | https://tweet-digest-52810647.figma.site/ |
| Backlog | Contains all the user stories | https://github.com/users/Eusse7/projects/3/views/6 |

---

## a.) Sample Input/Output

### Input Examples

| Function | Input |
|----------|-------|
| Regulation inquiry | What are the requirements for the "Talento" scholarship (beca Talento)?|
| Administrative procedure guide | How do I request a "paz y salvo" certificate (clearance certificate)? |

### Output Examples

| Function | Output |
|----------|--------|
| Regulation inquiry | Text response with the scholarship requirements + source citation |
| Administrative procedure guide | Numbered steps for the procedure + reference link/document |

---

## b.) Supporting Information

Include any additional information that helps understand the requirements, such as:

- User surveys
- Cost analysis
- Business rules
- Assumptions
- Domain knowledge

---

## c.) Problem Description

All the information posted by Universidad EAFIT is decentralized across multiple websites, social media accounts, etc. This is a problem for students because it slows down access to information they need, forcing them to search through several disconnected sources or wait in line at administrative offices just to get a simple answer. We aim to build a chatbot that centralizes all of this data in a very clean and intuitive way.

---

## d.) Packaging / Deployment Considerations

- Initial deployment

Depending on whether there's a computer to perform all the required AI-related pipeline calculations, we might just first deploy it locally so we can test it. We might use docker to speed up the deployment process.

- Security

The system should be user-amnesic. That is, the system should not retrain itself using the prompts from the students because the prompts made might contain sensitive data. Prompts will still be collected by the system so that the administrators can visualize the most searched queries nevertheless.

- Installation

The final user should not install anything. The final solution should be accessible via an URL since it would be a website.

- Export restrictions (if any)

None.

---

# 3. Specific Requirements

## 3.1 Functional Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR01 | The system must allow users to query the university's regulations using natural language prompts | High | HU01 |
| FR02 | The system must display the exact steps to complete procedures or access university services | High | HU02 |
| FR03 | The system must be accessible through a centralized web page | High | HU03 |
| FR04 | The system must allow administrators to upload new regulations, procedure guides, and institutional content to the chatbot's knowledge base | High | HU04 |
| FR05 | The system must allow administrators to view the most frequent questions and topics students ask the chatbot | Low | HU05 |
| FR06 | The system must have a responsive chat interface that automatically adjusts to the device's screen size | Medium | HU06 |
| FR07 | The system must show the user a visual indicator while the AI generates a response, so they know the request is being processed and the system hasn't failed | Low | HU07 |
| FR08 | The system must process user queries using natural language, without requiring users to use technical vocabulary | High | HU08 |
| FR09 | The system must cite where it got the information from, to ensure the response is trustworthy | Medium | HU09 |
| FR10 | The system must only answer topics related to the university, to prevent generating false information or acting as a generic assistant | Medium | HU010 |
| FR11 | The system must enforce a timeout to handle network failures in case the platform or a user closes the connection abruptly | Medium | HU011 |
| FR12 | The system must allow the administrator to upload new regulation files| Medium | HU012 |
| FR13 | The system must allow the administrator to delete outdated regulations | Low | HU013 |
| FR14 | The system must allow users to dictate queries using a voice-to-text feature| Low | HU014 |
| FR15 | The system must allow users to answer to thumbs up or thumbs down the generated answers by the system | Medium | HU015 |
| FR16 | The system must show suggested FAQ prompts on the home page | Medium | HU016 |
| FR17 | The system must show important academic dates and deadlines | Medium | HU017 |
| FR18 | The system must allow the administrator to check the log of user questions that the AI could not answer | Low | HU018 |
| FR19 | The system must allow the user to toggle between Light and Dark visual modes | Low | HU019 |
| FR20 | The system must allow the administrator to enforce security and moderation filters on queries and answers | Medium | HU020 |

---

## 3.2 Usability Requirements

| ID | Requirement |
|----|-------------|
| UR01 | The interface must apply good UI/UX practices. That is, it must be intuitive |
| UR02 | The interface must be responsive and work on any reasonable device (such as phones and computers) |
| UR03 | The home screen must offer quick-access categories using a navbar or a hamburger menu |
| UR04 | The system must show a visual indicator while processing a query |
| UR05 | All responses must use non-technical language and be in Spanish |

---

## 3.3 Logical Database Requirements

| ID | Requirement |
|----|-------------|
| DB01 | The system must store each document's metadata to enable citation (source, section, date accessed, etc.) in order to support FR09 |
| DB02 | The system must be able to delete outdated documents to support their removal in order to support FR13 |
| DB03 | The system must record a version history of documents to support their updating in order to support FR13 |
| DB04 | The system must store logs of the queries made by students in order to support FR05 |
| DB05 | The system must allow documents to be indexed by category (enrollment, scholarships, calendar, graduation, student wellness, etc.) to segment searches better and classify what type of query has been made, for FR05 |

---

## 3.4 Constraints

| ID | Constraint |
|----|------------|
| C01 | The frontend must be made in Angular |
| C02 | The backend and the AI pipeline must be made in Python |
| C03 | The use of nonrelational databases is forbidden |
| C04 | The system must only answer in Spanish |
| C05 | All deliveries must meet the deadlines established in the course schedule |

---

# 4. Video

## Video Link

**YouTube/Vimeo:**

> https://youtu.be/GmzP177dYhI

---

### Video Content Checklist

- [x] Project/Team name
- [x] Problem / Opportunity / Need
- [x] Team members
- [x] Proposed solution
- [x] Top 12 Functional Requirements

---

# 5. Project Management

## GitHub Project

Project link: https://github.com/Eusse7/Eafinder/projects

---

## Top 10 Requirements

| Priority | Requirement ID | Description |
|----------|----------------|-------------|
| 1 | FR01 | The system must allow users to query the university's regulations using natural language prompts |
| 2 | FR02 | The system must display the exact steps to complete procedures or access university services |
| 3 | FR03 | The system must be accessible through a centralized web page |
| 4 | FR04 | The system must allow administrators to upload new regulations, procedure guides, and institutional content to the chatbot's knowledge base |
| 5 | FR08 | The system must process user queries using natural language, without requiring users to use technical vocabulary |
| 6 | FR06 | The system must have a responsive chat interface that automatically adjusts to the device's screen size |
| 7 | FR09 | The system must cite where it got the information from, to ensure the response is trustworthy |
| 8 | FR10 | The system must only answer topics related to the university, to prevent generating false information or acting as a generic assistant |
| 9 | FR11 | The system must enforce a timeout to handle network failures in case the platform or a user closes the connection abruptly |
| 10 | FR13 | The system must allow the administrator to delete outdated regulations |

---

## Weekly Meetings

### Week 5

#### Member 1 : ANDRES EUSEE CHAVARRIA

- **What did you do last week?**

  Worked on the project documentation and helped define the system architecture.

- **What are you going to do this week?**

  Support the development of the SRS and review functional requirements.

- **Obstacles?**

  No major obstacles.

#### Member 2 : JHON PULGARIN RESTREPO

- **What did you do last week?**

  Designed the chatbot architecture, prepared the presentation, and drafted the SRS document. Did block diagram.

- **What are you going to do this week?**

  Continue writing the requirements specification and improve the project documentation.

- **Obstacles?**

  Organizing and prioritizing the software requirements.

#### Member 3 : JUAN ESTEBAN JIMENEZ CARDONA

- **What did you do last week?**

  Contributed to defining the project requirements and researching AI chatbot solutions.

- **What are you going to do this week?**

  Review the requirements and help validate the proposed solution.

- **Obstacles?**

  None at the moment.

#### Member 4 : JUAN JOSÉ GARCIA URREGO

- **What did you do last week?**

  Collaborated on the product vision and requirement analysis.

- **What are you going to do this week?**

  Assist with the documentation and prepare presentation materials.

- **Obstacles?**

  Coordinating meeting schedules.

#### Member 5 : YESID HURTADO MONTOYA

- **What did you do last week?**

  Reviewed institutional information sources and helped organize project content.

- **What are you going to do this week?**

  Continue supporting documentation and verify project requirements.

- **Obstacles?**

  No significant obstacles.

#### Member 6 : SEBASTIAN VILLEGAS CALLE

- **What did you do last week?**

  Participated in requirement discussions and reviewed the proposed system design. Design of the UML diagram.

- **What are you going to do this week?**

  Help refine the requirements and review the final documentation.

- **Obstacles?**

  None.

---

## Sprint Retrospective

### Continue Doing

- Maintaining clear communication during team meetings.
- Collaborating on documentation and requirement analysis.
- Sharing progress regularly.

### Start Doing

- Define tasks earlier in the sprint.
- Increase testing and requirement reviews.
- Schedule more frequent follow-up meetings.

### Stop Doing

- Delaying task updates.
- Duplicating work between team members.

---

## Class Assignments

- [X] Assignment 1
- [ ] Assignment 2
- [ ] Assignment 3