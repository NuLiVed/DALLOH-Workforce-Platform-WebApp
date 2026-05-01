# 🏢 DALLOH: Workforce Time-Tracking & Productivity Platform

**Live Deployment:** [https://dalloh.dev.nimbus-solutions.tech/](https://dalloh.dev.nimbus-solutions.tech/)  
⚠️ **Note:** The source code for this project is proprietary to **Nimbus Solutions**. This repository serves as a technical architecture case study detailing my contributions and feature integrations during my Software Development Internship (March 09, 2026 – April 17, 2026).

---

## 📌 Project Overview
DALLOH is a cloud-based workforce productivity platform designed to streamline employee time-tracking and task management. As a **Software Developer Intern**, I contributed to the MVP development by engineering core dashboard components, building data-rich reporting modules, and integrating localized holiday logic.

---

## 🛠️ Tech Stack
* **Backend:** ASP.NET Core, Entity Framework Core (EF Core)
* **Frontend:** Bootstrap 5, CSS Flexbox, JavaScript (Revealing Module Pattern)
* **Database:** SQL Server
* **Integrations:** Nager.Date API, OpenXML / EPPlus for Excel Export, Chart.js

---

# Virtual Time Card & Attendance Management System

## 🚀 Key Contributions & Feature Ownership

### 1. High-Performance Reporting Engine
* **Engineered a multi-tier reporting system** capable of aggregating thousands of clock-in/out logs into precise daily, weekly, and monthly summaries.
* **Optimized data retrieval** using a "Push-Down Strategy," moving complex time-span calculations from the application layer into optimized SQL Grouping queries to minimize memory overhead.
* **Implemented an O(1) lookup optimization** for project and schedule metadata using C# Dictionaries, significantly reducing the computational cost of generating large-scale reports.

### 2. Precise Time-Tracking Logic
* **Developed a sophisticated "Net Hours" algorithm** that automatically identifies and subtracts unpaid breaks from total shift durations using a boolean-flagged state machine (`IsStart`, `IsBreak`).
* **Resolved data-integrity edge cases** by implementing null-safe DateTime casting and filtering within Entity Framework Core, preventing crashes during incomplete user shift logs.

### 3. Professional UI & UX Engineering
* **Architected a responsive "Virtual Time Card" interface** using advanced CSS Flexbox layouts to ensure pixel-perfect alignment of headers, action controls (Excel Export), and data summaries.
* **Implemented a dynamic Tab-switch system** utilizing Partial Views and asynchronous data loading to provide a seamless, SPA-like experience for users navigating different reporting intervals.

### 4. Data Export & Integration
* **Integrated Excel Export functionality** that bridges the gap between raw database telemetry and payroll-ready documentation, allowing owners to export localized, billable data instantly.

---

## ⚙️ Engineering Challenges & Solutions

**The Challenge: Accurate Aggregation of Fragmented Logs** Standard clock-in systems often struggle with "messy" data—such as missing clock-outs or overlapping breaks. Calculating accurate payroll hours across different projects while maintaining high performance was a primary bottleneck.

**The Solution: SQL-Level Aggregation & Null-Safe Casting** I solved this by shifting the "heavy lifting" to the database. By utilizing **Conditional Aggregation** in LINQ-to-SQL, I was able to define "Work Envelopes" and "Break Envelopes" in a single pass. I handled database nullability issues by implementing **Explicit Nullable Casting**, which allowed the system to gracefully skip corrupted or incomplete logs without crashing the reporting service, ensuring 100% uptime for the payroll module.

---

# 🖼️ Preview 

<img width="2946" height="941" alt="image" src="https://github.com/user-attachments/assets/e9b9e029-454e-485f-88ac-c8566099659f" />

<img width="2957" height="933" alt="image" src="https://github.com/user-attachments/assets/70819f01-07aa-4672-b5ce-cda5ada40332" />

<img width="2951" height="937" alt="image" src="https://github.com/user-attachments/assets/842e8798-a126-4762-acac-a57e8f5ce251" />

<img width="214" height="185" alt="image" src="https://github.com/user-attachments/assets/b1da7c04-240e-4be8-93eb-11c83d87ee08" />

<img width="892" height="466" alt="image" src="https://github.com/user-attachments/assets/9fed2a4e-8f7a-4637-b7ad-aeeca9055108" />

---



