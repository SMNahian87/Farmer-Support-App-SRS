# Simple Mobile App to Support Farmers (SMASF) — SRS & Software Engineering Report

A comprehensive **Software Requirements Specification (SRS)**, **Product Requirements Document (PRD)**, system architecture, and software testing report for **Simple Mobile App to Support Farmers (SMASF)**. Developed as an undergraduate Software Engineering project at **American International University-Bangladesh (AIUB)**, this documentation outlines an integrated mobile and web platform designed to empower farmers with real-time weather forecasts, agricultural advisory services, market price transparency, and direct buyer-supplier trade.

> **Full Report Document:** [`SE - Project Report Final of final.pdf`](./SE%20-%20Project%20Report%20Final%20of%20final.pdf)

---

## Project Overview & Process Model

Traditional agricultural supply chains often leave farmers dependent on intermediaries due to limited access to timely market prices, weather alerts, and expert guidance. **SMASF** bridges this gap by connecting five stakeholder roles within a single digital ecosystem.

### Why Extreme Programming (XP)?
The project adopts the **Extreme Programming (XP)** agile methodology to support:
* **Short Development Cycles & Incremental Releases:** Core features (authentication, weather updates) are delivered first, followed by marketplace, advisory, and notification modules.
* **User-Centric Feedback:** Early prototypes allow non-tech-savvy rural users to validate usability and navigation.
* **Test-Driven Development (TDD) & Continuous Integration:** Frequent testing across multi-role interactions reduces integration risks.

---

## User Roles & Core Features

| Role | Key Capabilities |
| :--- | :--- |
| **Farmer** | View regional weather forecasts & severe alerts, access crop management & pest control tips, list agricultural produce, monitor market price trends, compare supplier inputs, and negotiate directly with buyers. |
| **Buyer / Trader** | Browse and compare farmer crop listings by type, price, and location; negotiate via direct chat; place orders with suppliers; and track purchase reports. |
| **Supplier** | Advertise agricultural inputs (seeds, fertilizers, equipment), manage product inventory levels, fulfill orders, and track sales revenue. |
| **Agricultural Expert** | Publish seasonal best-practice articles, answer farmer queries via direct messaging and Q&A discussion forums, and monitor engagement metrics. |
| **Administrator** | Manage user registrations, control role-based access permissions, edit user profiles, and moderate or remove inactive/unauthorized accounts. |

---

## Requirements Engineering & Traceability

* **User Story Mapping & Agile Tracking:** Complete user stories with explicit acceptance criteria across all five roles plus shared system stories (password reset, profile updates, notifications, search), tracked on a **Trello** Kanban board (`Product Backlog` → `To Do` → `In Progress` → `Test Case Results` → `Done`).
* **Requirements Traceability Matrix (RTM):** Maps **18 Functional Requirements (`FR-01` to `FR-18`)** directly to **18 Test Cases (`TC-01` to `TC-18`)** with priority classifications across five modules:
  1. Profile Management (`FR-01` – `FR-03`)
  2. Admin User Management (`FR-04` – `FR-06`)
  3. Information & Advisory (`FR-07` – `FR-10`)
  4. Market & Trade (`FR-11` – `FR-15`)
  5. Real-Time Notifications (`FR-16` – `FR-18`)
* **Non-Functional Requirements:** 24/7 availability, 2–3 second response latency under normal load, modular maintainability with Git version control, and simplified UI usability.

---

## System Design, Git Workflow & Testing Summary

```mermaid
flowchart LR
    A[Project Proposal & XP Planning] --> B[SRS & User Stories on Trello]
    B --> C[UML Use Case & Class Diagrams]
    C --> D[Figma UI Wireframes]
    D --> E[Multi-Branch Git Workflow: main / dev / feat]
    E --> F[Verification & Test Execution: T1–T10]
```

* **UML & UI Modeling:** Includes a multi-actor **Use Case Diagram**, a comprehensive **Class Diagram** (20+ domain classes including `User`, `MobileApp`, `Order`, `Product`, `InventoryItem`, `CropTip`, `WeatherForecast`, `MarketPrice`, `ExpertRequest`, and `ForumPost`), and **Figma** wireframes for login, registration, and dashboards.
* **Git Branching Workflow:** Structured multi-branch repository workflow (`main`, `dev`, `feat`) managing user story artifacts (`T1`–`T5`), `CHANGELOG.md`, and `PROJECT_FEATURES.md`.
* **Software Testing:** Covers Unit, Integration, System, Performance/Security, and White-Box testing strategies alongside **10 executed test cases (`T 1` – `T_10`)** across Admin, Farmer, and Buyer workflows (100% Pass).

---

## Document Structure

```text
Farmer-Support-App-SRS/
├── SE - Project Report Final of final.pdf   # Complete 34-page SRS & Software Engineering Report
└── README.md                                # Project overview, requirements summary & architecture
```

---

## Contributors (AIUB — Fall 2025–26)

* **S.M Nahian** (`23-51270-1`)
* **Sadab Shadman** (`23-50238-1`)
* **Md Sadman Islam Shams** (`23-52568-2`)
* **Asma Shadit Shamanta** (`23-50212-2`)
* **Apurba Reza** (`22-47447-2`)