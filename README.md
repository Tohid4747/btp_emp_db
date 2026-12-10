# ☁️ SAP BTP Central Employee Database (`btp_emp_db`)

A central employee database project built using **SAP HANA Cloud** and **SAP HANA Deployment Infrastructure (HDI)**. This project focuses on managing employee database artifacts in a dedicated HDI container and making database objects accessible to other SAP BTP applications through cross-container access.

It is designed to work alongside the `btp_emp` SAP CAP Employee Management Application.

---

## 📌 Project Overview

The `btp_emp_db` project provides a centralized database layer for employee-related data using SAP HANA Cloud.

The project uses an HDI container named `hdi_BTP_DB_EMPLOYEE` to manage database artifacts such as tables and views.

The database is maintained separately from the CAP application, allowing another application to consume the required database objects through configured privileges, roles, and synonyms.

### 🎯 Main Objectives

- Create and manage a centralized employee database.
- Deploy database artifacts using SAP HANA Deployment Infrastructure (HDI).
- Store employee-related data in SAP HANA Cloud.
- Expose database objects for access by other HDI containers.
- Implement cross-container access using roles and synonyms.
- Separate database management from application development.

---

## ✨ Key Features

- 🗄️ **Centralized Database:** Employee-related database objects managed in a dedicated HDI container.
- ☁️ **SAP HANA Cloud:** Cloud-based relational database.
- 📦 **HDI Deployment:** Deployment of database artifacts using SAP HANA Deployment Infrastructure.
- 🔗 **Cross-Container Access:** Enables other applications to access authorized database objects.
- 🔐 **Role-Based Access:** Uses database roles to control object-level access.
- 🔄 **Database Reusability:** Allows multiple applications to consume centralized database objects.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| SAP BTP | Cloud application platform |
| SAP HANA Cloud | Relational database |
| SAP HANA HDI | Database artifact deployment |
| SAP Business Application Studio | Development environment |
| Cloud Foundry | Application deployment environment |
| MTA | Multi-Target Application deployment |
| SQL / HANA Database Artifacts | Database development |

---

## 🏗️ Project Architecture

The project follows a centralized database architecture in which the database is maintained independently and consumed by the CAP application.

```text
             SAP BTP
                |
                |
       SAP HANA Cloud
                |
                |
      Central HDI Container
      hdi_BTP_DB_EMPLOYEE
                |
        -------------------
        |                 |
   Database Tables    Database Views
        |
        |
   Access Roles
        |
        |
   Cross-Container Access
        |
        |
   Application HDI Container
        |
        |
       btp_emp
   SAP CAP Application
```

---

## 🗄️ Central HDI Container

The central database project uses the following HDI service:

**HDI Service Name:** `hdi_BTP_DB_EMPLOYEE`

**Database Schema:** `BTP_DB_EMPLOYEE`

The HDI container is responsible for managing and deploying the database artifacts required by the employee management application.

### Database Objects

The project includes employee-related database objects, including the following referenced database view:

| Object | Description |
|---|---|
| `BTP_V.V_EMPLOYESS` | Employee-related database view |
| `BTP_DB_EMPLOYEE` | Central database schema |

---

## 🔐 Cross-Container Access

One of the important implementations in this project is cross-container access.

The central database is maintained in a separate HDI container, while the CAP application uses its own HDI container.

To allow communication between these containers, database privileges, roles, and synonyms are configured.

### 1. Central Database Container

The central HDI container is:

`hdi_BTP_DB_EMPLOYEE`

### 2. Application Database Container

The CAP application uses its own HDI container:

`btp_emp-db`

### 3. Database Roles

The following roles are used for cross-container access:

| Role | Purpose |
|---|---|
| `BTP_DB_EMPLOYEE::write#` | Object owner role |
| `BTP_DB_EMPLOYEE::write` | Application user role |

### 4. Synonym Configuration

A synonym is configured in the application database container to reference an object in the central database.

**Synonym Name:**

`EMP_APP_CENTRALEMPLOYEES`

**Target Object:**

`BTP_V.V_EMPLOYESS`

**Target Schema:**

`BTP_DB_EMPLOYEE`

This allows the application container to reference the central database object without directly hardcoding its physical schema into application logic.

---

## 🔗 Integration with `btp_emp`

This project is designed to work with the separate `btp_emp` SAP CAP application.

The central database stores the database artifacts, while the CAP application handles the service and application logic.

| Project | Responsibility |
|---|---|
| `btp_emp_db` | Central database and database artifacts |
| `btp_emp` | CAP application and employee management services |

The CAP application accesses the central database through its own HDI container using the configured cross-container access mechanism.

---

## 🚀 Deployment

The project uses the Multi-Target Application (MTA) approach for deployment to SAP BTP Cloud Foundry.

### Deployment Details

| Component | Details |
|---|---|
| MTA Project | `btp_emp_db` |
| MTA Version | `0.0.1` |
| Central HDI Service | `hdi_BTP_DB_EMPLOYEE` |
| Database Deployer | `BTP_DB_EMPLOYEE_C` |
| Platform | SAP BTP Cloud Foundry |

### Build and Deployment

Build the MTA archive:

```bash
mbt build
```

Deploy the generated archive:

```bash
cf deploy mta_archives/btp_emp_db_0.0.1.mtar -f
```

---

## 🧰 Development Environment

The project was developed using:

- SAP Business Application Studio
- SAP HANA Cloud
- SAP HANA Database Explorer
- SAP BTP Cockpit
- Cloud Foundry CLI
- Multi-Target Application Build Tool

---

## 🎓 Learning Outcomes

Through this project, I gained practical experience with:

- SAP HANA Cloud database development.
- SAP HANA Deployment Infrastructure (HDI).
- Creating and deploying database artifacts.
- Understanding HDI containers and database schemas.
- Working with database roles and privileges.
- Implementing cross-container access.
- Configuring database synonyms.
- Understanding MTA-based database deployment.
- Integrating a centralized HANA database with a CAP application.

---

## 🔮 Future Enhancements

- Add more employee-related database objects.
- Expand the database model with additional entities.
- Improve database access management.
- Extend centralized database integration to other SAP BTP applications.
- Add further database views and reusable database artifacts.

---

## 📊 Project Status

**Project:** `btp_emp_db`

**Platform:** SAP BTP

**Database:** SAP HANA Cloud

**Deployment Approach:** MTA / HDI

**Purpose:** Centralized Employee Database

---

## 👨‍💻 Author

**Tohid Mulla**

B.Tech Computer Science and Engineering Student

**GitHub:** [Tohid4747](https://github.com/Tohid4747)

**LinkedIn:** [Tohid Mulla](https://www.linkedin.com/in/tohidmulla)

---

⭐ This project is part of my learning journey in SAP BTP, SAP HANA Cloud, HDI, and CAP development.
