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
| Vision Board | Product vision and business goals | |
| | | |
| | | |
| | | |
| | | |

---

## a.) Sample Input/Output

### Input Examples

| Function | Input |
|----------|-------|
| | |
| | |

### Output Examples

| Function | Output |
|----------|--------|
| | |
| | |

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

Describe the problem, opportunity, or need that the software addresses.

---

## d.) Packaging / Deployment Considerations

Describe any special requirements related to:

- Initial deployment
- Security
- Installation
- Export restrictions (if any)

---

## Requirement Status

State whether the information presented in this section **is** or **is not** considered part of the software requirements.

Example:

> The information contained in this section is provided as supporting documentation and is **not considered a software requirement unless explicitly referenced in Section 3.**

---

# 3. Specific Requirements

## 3.1 Functional Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR01 | El sistema debe permitir consultar los reglamentos de la universidad usando prompts en lenguaje natural | High | HU01 |
| FR02 | El sistema debe permitir mostrar los pasos exactos para realizar trámites o acceder a servicios de la universidad | High | HU02 |
| FR03 | El sistema debe permitir ser accedida mediante una página web centralizada  | High | HU03 |
| FR04 | El sistema debe permitir que los administradores puedan cargar nuevos reglamentos, guías de trámites y contenidos institucionales en la base de conocimientos del chatbot| High | HU04 |
| FR05 | El sistema debe permitir que los administradores puedan visualizar las preguntas y temas más frecuentes que realizan los estudiantes al chatbot| Low | HU05 |
| FR06 | El sistema debe tener una interfaz de chat responsiva que se ajuste automáticamente a las dimensiones del dispositivo| Medium | HU06 |
| FR07 | El sistema debe mostrarle al usuario un indicador visual mientras la IA genera una respuesta para saber que la solicitud esta siendo procesada y el sistema no ha fallado | Low | HU07 |
| FR08 | El sistema debe procesar las consultas de los usuarios usando lenguaje natural sin necesidad de que los usuarios tengan que usar vocabulario técnico| High | HU08 |
| FR09 | El sistema debe citar de dónde sacó la información para tener la seguridad de que la respuesta es verídica| Medium | HU09 |
| FR10 | El sistema solo debe responder temas relacionados de la universidad para evitar que se genere información falsa o actúe como un asistente genérico | Medium | HU010 |
| FR11 | El sistema debe forzar un timeout para manejar los fallos de red si es que la plataforma o un usuario cierra la conexión abruptamente | Medium | HU011 |
| FR12 | | | |
| FR13 | El sistema debe permitir al administrador borrar reglamentos antiguos| Low | HU013 |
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
| UR01 | La interfaz debe aplicar buenas prácticas de UI/UX. Es decir, debe ser intuitiva |
| UR02 | La interfaz debe ser responsiva y funcionar en cualquier disponitivo razonable (como celular y computador)|
| UR03 | La pantalla de inicio debe ofrecer categorias de acceso rápido usando un navbar o un hamburger menu |
| UR04 | El sistema debe mostrar un indicador visual mientras procesa una consulta |
| UR05 | Las respuestas deben usar lenguaje no ténico y en español |

---

## 3.3 Logical Database Requirements

| ID | Requirement |
|----|-------------|
| DB01 | El sistema debe almacenar la metadata de cada documento para permitir la citación (fuente, sección, fecha de consulta, etc.) para poder llevar a cabo FR09 |
| DB02 | El sistema debe poder eliminar documentos obsoletos para soportar su eliminación para poder llevar a cabo FR13 |
| DB03 | El sistema debe registrar un historial de versiones de los documentos para soportar su actualización para poder llevar a cabo FR13|
| DB04 | El sistema debe almacenar logs de las consultas realizadas de los estudiantes para poder llevar a cabo FR05|
| DB05 | El sistema debe permitir indexar documentos por categoría (matricula, becas, calendario, grado, bienester, etc.) para segmentar mejor las búsquedas y clasificar qué tipo de consulta ha sido realizada para FR05|

---

## 3.4 Constraints

| ID | Constraint |
|----|------------|
| C01 | El frontend debe desarrollarse en Angular |
| C02 | El backend y la pipeline del RAG deben desarrollarse en Python |
| C03 | Se debe usar una base de datos relacional|
| C04 | El sistema debe responder solo y solamente en español |
| C05 | El desarrollo debe ajustarse al cronograma académico del curso mediante los sprints |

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
| 1 | FR__ | |
| 2 | FR__ | |
| 3 | FR__ | |
| 4 | FR__ | |
| 5 | FR__ | |
| 6 | FR__ | |
| 7 | FR__ | |
| 8 | FR__ | |
| 9 | FR__ | |
| 10 | FR__ | |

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

#### Member 4 : JUAN JOSÉ ?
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