# Deliverable 1 - Software Requirements Specification (SRS)

# 1. Introduction

## 1.1 Product Perspective

### a.) System Interfaces
<!-- Describe interactions with external systems -->

### b.) User Interfaces
<!-- Describe the user interface -->

### c.) Hardware Interfaces
<!-- Describe required hardware -->

### d.) Software Interfaces
<!-- Describe software dependencies -->

### e.) Communication Interfaces
<!-- Describe communication protocols/APIs -->

### f.) Memory
<!-- Memory requirements -->

### g.) Operations
<!-- Operational environment -->

### h.) Site Adaptation Requirements
<!-- Deployment or installation considerations -->

---

## 1.2 Product Functions

<!-- Brief description of the main functionalities -->

---

## 1.3 User Characteristics

### Primary Users
### Secondary Users
### Technical Skills
### Accessibility Considerations

---

## 1.4 Limitations

### a.) Regulatory Policies

### b.) Hardware Limitations

### c.) Interfaces to Other Applications

### d.) Parallel Operation

### e.) Audit Functions

### f.) Control Functions

### g.) Communication Protocols

### h.) Quality Requirements

### i.) Criticality

### j.) Safety and Security

### k.) Physical/Mental Considerations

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

## Requirement Status

> The information contained in this section is provided as supporting documentation and is **not considered a software requirement unless explicitly referenced in Section 3.**
---

## System Overview
<img width="850" height="500" alt="image" src="https://github.com/user-attachments/assets/c7bc03b6-fbd1-4553-8ece-cb4c4f482601" />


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
| FR12 | | | |
| FR13 | The system must allow the administrator to delete outdated regulations | Low | HU013 |
| FR14 | | | |
| FR15 | | | |
| FR16 | | | |
| FR17 | | | |
| FR18 | | | |
| FR19 | | | |
| FR20 | | | |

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

> Paste the video link here.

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

Project link: https://github.com/Eusse7/Eafinder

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
- What did you do last week?
- What are you going to do this week?
- Obstacles?

#### Member 2 : JHON PULGARIN RESTREPO
- What did you do last week?
- What are you going to do this week?
- Obstacles?

#### Member 3 : JUAN ESTEBAN JIMENEZ CARDONA
- What did you do last week?
- What are you going to do this week?
- Obstacles?

#### Member 4 : JUAN JOSÉ GARCIA URREGO
- What did you do last week?
- What are you going to do this week?
- Obstacles?

#### Member 5 : YESID HURTADO MONTOYA
- What did you do last week?
- What are you going to do this week?
- Obstacles?

#### Member 6 : SEBASTIAN VILLEGAS CALLE
- What did you do last week?
- What are you going to do this week?
- Obstacles?
---

## Sprint Retrospective

### Continue Doing
- 

### Start Doing
- 

### Stop Doing
- 

---

## Class Assignments

- [X] Assignment 1
- [ ] Assignment 2
- [ ] Assignment 3