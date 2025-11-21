# 🐞 Software Bug Tracking System (SQL Project)

A complete SQL-based system designed to track, manage, and analyze software bugs across multiple real-world projects.
This project simulates a **mini version of Jira/Bugzilla**, built entirely with **MySQL** and supported by a synthetic dataset of **20,000+ realistic records**.

## 📌 **Project Overview**

This project models how engineering teams track bugs in real software applications.
It includes:

* Multiple **real-world project names** (e.g., Banking App, E-Commerce Website, LMS, CRM, etc.)
* **Developers with assigned roles** (Frontend, Backend, Database, QA)
* Realistic **bug categories based on project type**
* Intelligent **bug–developer assignment** based on skill/role
* 20,000+ rows for deep analytical SQL queries

This system is ideal for learning **SQL, database design, analytics, joins, window functions, and real-world data modeling**.

## 🗂️ **Database Schema**

The project contains 4 core tables:

### **1. Projects**

Stores details of software projects.

| Column       | Type    | Description             |
| ------------ | ------- | ----------------------- |
| project_id   | INT     | Primary key             |
| project_name | VARCHAR | Real-life project names |
| start_date   | DATE    | Project start           |
| end_date     | DATE    | Project end             |


### **2. Developers**

Stores developer information.

| Column       | Type    | Description                     |
| ------------ | ------- | ------------------------------- |
| developer_id | INT     | Primary key                     |
| name         | VARCHAR | Developer full name             |
| email        | VARCHAR | Unique email                    |
| role         | VARCHAR | Frontend/Backend/QA/DB Engineer |

---

### **3. Bugs**

Stores all reported bugs.

| Column      | Type     | Description                         |
| ----------- | -------- | ----------------------------------- |
| bug_id      | INT      | Primary key                         |
| project_id  | INT      | Foreign key → Projects              |
| title       | VARCHAR  | Bug headline                        |
| description | TEXT     | Detailed description                |
| status      | ENUM     | Open, In Progress, Resolved, Closed |
| priority    | ENUM     | Low, Medium, High, Critical         |
| created_at  | DATETIME | Timestamp                           |

---

### **4. BugAssignments**

Maps developers to bugs.

| Column        | Type     | Description              |
| ------------- | -------- | ------------------------ |
| assignment_id | INT      | Primary key              |
| bug_id        | INT      | Foreign key → Bugs       |
| developer_id  | INT      | Foreign key → Developers |
| assigned_date | DATETIME | Date assigned            |

---

## 🔧 **Tech Stack**

* **MySQL** (Core database)
* **Python + Faker + Pandas** (Dataset generation)
* **Power BI / Tableau (Optional)** for dashboards
* **Excel/CSV** for dataset import

## 📂 **Dataset (20,000+ Rows)**

This project includes:

* **50 real-world projects**
* **200 developers** with assigned job roles
* **19,000+ bugs** tailored to each project
* **19,000+ realistic developer assignments**

Each bug is created with:

* Logical titles
* Domain-specific descriptions
* Correct priority
* Realistic timestamps
* Developer matching via role-based assignment


## 📘 **How to Use the Project**

### **1. Import CSV Files**

Use MySQL Workbench or CLI:

```sql
LOAD DATA INFILE 'projects_real.csv'
INTO TABLE Projects
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
IGNORE 1 ROWS;
```

Repeat for:

* `developers_real.csv`
* `bugs_real.csv`
* `bug_assignments_real.csv`
* 
## 📊 **SQL Analysis Included**

The project comes with **50+ analytical SQL queries**, including:

* Bug counts per project
* Critical bug identification
* Developer workload & performance
* Bug trend analysis
* Project health checks
* Window functions for ranking
* Insights into severity distribution

Example query:

```sql
SELECT project_id, COUNT(*) AS critical_bugs
FROM Bugs
WHERE priority = 'Critical'
GROUP BY project_id
ORDER BY critical_bugs DESC;
```

## 📈 **Key Insights from the Data**

* Banking and E-commerce systems had the **highest number of critical bugs**.
* Backend developers handled **majority of severe bugs**.
* Frontend developers fixed most **UI/UX issues**.
* Medium & low priority bugs took **longer to resolve**.
* Projects with structured assignments showed **faster bug closure rates**.

---

## ✅ **Conclusion**

The Bug Tracking System demonstrates how SQL can be used to manage, analyze, and optimize the software development workflow.
It provides:

* Centralized bug storage
* Developer accountability
* Priority-driven resolution
* Actionable insights through analytics

This project is ideal for:
* Data Analysts
* Data Engineers
* Backend Developers
* Students building SQL portfolios

## 🚀 **Future Enhancements**

* Add a web UI for bug reporting
* Build a real-time dashboard with Power BI/Tableau
* Implement ML to predict bug resolution time
* Add authentication & user roles

