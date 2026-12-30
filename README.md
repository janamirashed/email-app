<div align="center">

# Jaryn Mail

[![CI](https://img.shields.io/github/actions/workflow/status/janamirashed/jaryn/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/janamirashed/jaryn/actions/workflows/ci.yml)
[![Java](https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](https://www.java.com/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.0-6DB33F?style=flat-square&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Angular](https://img.shields.io/badge/Angular-21-DD0031?style=flat-square&logo=angular&logoColor=white)](https://angular.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-DB-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)

<sub>
<a href="#demo"><b>Demo</b></a> &nbsp;·&nbsp;
<a href="#overview">Overview</a> &nbsp;·&nbsp;
<a href="#features">Features</a> &nbsp;·&nbsp;
<a href="#design-patterns">Design Patterns</a> &nbsp;·&nbsp;
<a href="#project-structure">Structure</a> &nbsp;·&nbsp;
<a href="#running-locally">Run Locally</a>
</sub>

</div>

---

A full-stack email application with real-time notifications, smart filtering, and a rich set of software design patterns.

## Overview

Jaryn is a full-stack email application built with Spring Boot and Angular. It covers the core email workflow (sending, receiving, drafts, trash, attachments, contacts, and automated filtering) with stateless JWT authentication and real-time inbox updates via Server-Sent Events (SSE).

The project was built as a deep exploration of software design patterns, applying seven distinct patterns across the backend.

## Demo

https://github.com/user-attachments/assets/6d4dddd3-ab61-41d5-8dcb-61664fa3d201

## Features

- **Email:** Send, receive, reply, forward, drafts, trash management, attachments with expiry enforcement, and real-time inbox updates via SSE
- **Filtering:** User-defined rules to automatically move, delete, star, or forward incoming emails, plus composable search with AND/OR logic
- **Contacts:** Contact book with strategy-based search (name, email, or all) and sorting by name or date
- **Authentication:** Stateless JWT-based login and registration

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Backend | Java 17, Spring Boot 4.0, Maven |
| Database | PostgreSQL (users), File System JSON (emails/attachments) |
| Security | JWT (JJWT) |
| Frontend | Angular 21, TypeScript 5.9, Tailwind CSS v4 |
| Real-time | Server-Sent Events (SSE) |

## Design Patterns

| Pattern | Where |
| :--- | :--- |
| **Command** | Filter actions: Move, Delete, Star, Forward executed dynamically |
| **Strategy** | Contact search (by name / email / all) and contact sorting |
| **Factory** | `FilterFactory` generates matching logic from filter rule definitions |
| **Builder** | `EmailBuilder` provides a fluent API for constructing and cloning emails |
| **Observer** | SSE event publishing on email receipt and draft save |
| **Filter** | Composable search criteria: `AndFilter`, `OrFilter`, `SubjectFilter`, `SenderFilter` |
| **Proxy** | `AttachmentService` manages lifecycle, expiry, and encryption of stored files |

## Project Structure

<details>
<summary><b>View directory tree</b></summary>

```text
jaryn/
├── .github/workflows/
│   └── ci.yml                                # Backend Maven compile workflow
├── backend/
│   ├── src/main/java/                        # Controllers, services, patterns, security
│   ├── src/main/resources/                   # Spring configuration
│   ├── src/test/java/                        # Backend tests
│   └── pom.xml
├── demo/
│   └── JarynDemo.mp4                         # Recorded demo video
└── frontend/
    ├── src/app/
    │   ├── components/
    │   ├── core/
    │   ├── features/
    │   └── shared/
    └── package.json
```

</details>

## Running Locally

**Prerequisites:** Java 17+, Maven, Node.js 18+, PostgreSQL

Configure `backend/src/main/resources/application.properties` with your database credentials, then:

```bash
# Backend
cd backend
./mvnw spring-boot:run

# Frontend (http://localhost:4200)
cd frontend
npm install
npm start
```

## Authors

Jana Rashed · Ahmed Sherif Abd El-Moniem · Mohamed Radwan · Yousef Walid · Nour El Atawy

---

<div align="center">
<sub>
<strong>Jana Rashed</strong> &nbsp;·&nbsp;
<a href="https://github.com/janamirashed">GitHub</a> &nbsp;·&nbsp;
<a href="https://www.linkedin.com/in/jana-rashed/">LinkedIn</a> &nbsp;·&nbsp;
<a href="https://janamirashed.github.io/my-portfolio/">Portfolio</a>
</sub>
</div>
