# SAP ABAP & ERP Knowledge Base

This repository serves as a **complete foundational guide to SAP ERP and ABAP**, designed for:
- SAP beginners
- ABAP developers
- Final year projects
- Interview preparation
- Real-time SAP project understanding

---

## 1. ERP & SAP Overview

### What is ERP?
**ERP (Enterprise Resource Planning)** is a centralized system that integrates all core business processes such as:
- Finance
- Sales
- Procurement
- Inventory
- Human Resources

### Traditional Systems
- Separate databases for each department
- Causes data duplication
- Leads to inconsistency and reporting errors

### SAP ERP
- Uses a **single centralized database**
- All modules access the same data in **real-time**
- Strong data integrity and process automation

---

## 2. SAP Client Concept (Very Important)

### What is a Client?
A **Client** in SAP is a **self-contained logical unit** within an SAP system that has:
- Its own master data
- Its own transaction data
- Its own users
- Its own configuration

### Client Code
- A **3-digit numeric identifier**
- Examples: `100`, `200`, `300`, `800`
- Assigned and managed by the **SAP Basis Team**

### Client Field Name
- Database field name: **`MANDT`**
- Present in **every SAP table**
- Ensures data separation between clients

### Example
| Client | Purpose |
|------|--------|
| 100 | Development |
| 200 | Quality / Testing |
| 300 | Production |

Even though all clients exist on the **same server**,  
data in **Client 100** is **not visible** in **Client 200** due to `MANDT`.

---

## 3. SAP Modules

### Functional Modules (Business-Oriented)

| Module | Full Name | Explanation |
|------|----------|------------|
| FI | Financial Accounting | External financial reporting |
| CO | Controlling | Internal cost and profit analysis |
| FICO | Finance & Controlling | FI + CO combined |
| MM | Materials Management | Procurement and inventory |
| SD | Sales & Distribution | Sales orders, billing, shipping |
| PP | Production Planning | Manufacturing planning |
| QM | Quality Management | Quality checks and audits |
| PM | Plant Maintenance | Equipment maintenance |
| HR / HCM | Human Capital Management | Payroll and employee data |

---

### Technical Modules

| Module | Full Name | Explanation |
|------|----------|------------|
| ABAP | Advanced Business Application Programming | SAP programming language |
| BASIS | System Administration | User management, transport, system health |
| SAP HANA | High-Performance Analytic Appliance | In-memory database |
| BW / BI | Business Warehouse / Intelligence | Analytics and reporting |
| PI / PO | Process Integration / Orchestration | System integration |
| Fiori | UX Technology | Web-based SAP UI |

---

## 4. SAP Documentation Lifecycle (End-to-End)

### 1. FS / FSD – Functional Specification Document
- Prepared by **Functional Consultant**
- Describes **WHAT** business wants
- Written in simple business language

### 2. TSD / TS – Technical Specification Document
- Prepared by **ABAP Developer**
- Describes **HOW** to implement logic
- Includes:
  - Tables
  - Fields
  - Flow diagrams
  - Pseudocode

### 3. TUT – Technical Unit Testing
- Performed by **ABAP Developer**
- Ensures code works technically

### 4. FUT – Functional Unit Testing
- Performed by **Functional Consultant**
- Verifies business logic

### 5. UAT – User Acceptance Testing
- Performed by **End Users**
- Final approval before production

### 6. Go-Live
- Transported to **Production system**

---

## 5. SAP Data Types & Tables

### Data Categories

#### Master Data
Stable data that rarely changes.

Examples:
- Materials
- Customers
- Vendors

#### Transaction Data
Generated from daily business activities.

Examples:
- Sales Orders
- Purchase Orders
- Invoices

#### Customizing Data
Configuration data.

Examples:
- Tax codes
- Currency codes

---

### Important SAP Tables

#### Master Data Tables

| Table | Description | Key Field |
|------|------------|----------|
| MARA | Material Master | MATNR |
| KNA1 | Customer Master | KUNNR |
| LFA1 | Vendor Master | LIFNR |

#### Transaction Data Tables

| Table | Description | Key Field |
|------|------------|----------|
| VBAK | Sales Order Header | VBELN |
| VBAP | Sales Order Item | VBELN, POSNR |
| EKKO | Purchase Order Header | EBELN |
| EKPO | Purchase Order Item | EBELN, EBELP |
| BKPF | Accounting Document Header | BELNR |

---

## 6. ABAP Developer Toolbox (Transaction Codes)

### Core Development T-Codes

| T-Code | Purpose |
|------|--------|
| SE11 | Data Dictionary |
| SE38 | ABAP Program Editor |
| SE80 | Object Navigator |
| SE24 | Class Builder |
| SE37 | Function Modules |
| SE93 | Transaction Code Creation |

---

### Debugging & Analysis

| T-Code | Purpose |
|------|--------|
| ST22 | Dump Analysis |
| SM21 | System Log |
| SAT | Runtime Analysis |
| SCI | Code Inspector |
| SLG1 | Application Logs |

---

### Table & Data Handling

| T-Code | Purpose |
|------|--------|
| SE16N | Table Data Browser |
| SM30 | Table Maintenance |
| SQ01 | SAP Query |
| SQ02 | InfoSet |
| SQ03 | User Groups |

---

### Transport & System

| T-Code | Purpose |
|------|--------|
| SE01 | Transport Organizer |
| SE09 | Workbench Requests |
| SE10 | Customizing Requests |
| STMS | Transport Management |
| SU01 | User Maintenance |
| PFCG | Role Management |

---

### Useful Commands

| Command | Purpose |
|------|--------|
| /n | End current transaction |
| /o | Open new session |
| /nSE38 | Jump to transaction |

---

## 7. ABAP Development Standards

### Naming Conventions
- Custom Objects: **Z*** or **Y***
- Standard SAP Objects: **A–X***

### Syntax Rules
- Every ABAP statement ends with a period (`.`)

### Chained Statements

```abap
DATA: lv_count TYPE i,
      lv_total TYPE i.
