# 📘 Student Enrollment Form using JsonPowerDB

## 📌 Description
This project is a **Student Enrollment Form** developed using **HTML, CSS, and JavaScript**, integrated with **JsonPowerDB (JPDB)** — a serverless, high-performance database provided by Login2Explore.

The form allows users to **store, retrieve, and update student records** in real time using **REST APIs**. It follows a **primary key-based workflow**, where the **Roll Number** uniquely identifies each student.

The application dynamically:
- Checks whether a student already exists
- Enables/disables form controls accordingly
- Performs **Save**, **Update**, and **Reset** operations

All operations are handled using **AJAX calls**, ensuring fast and seamless interaction without page reloads.

---

## 🧾 Table of Contents
- Description  
- Features  
- Benefits of JsonPowerDB  
- Scope of Functionalities  
- Examples of Use  
- Tech Stack  
- Project Structure  
- Release History  
- Project Status  
- Sources  

---

## 🚀 Features
- Primary key-based data validation (**Roll Number**)  
- Auto-fetch existing student data  
- Dynamic enable/disable of fields and buttons  
- CRUD operations using JPDB APIs  
- Client-side validation (no empty fields allowed)  
- Fast response using AJAX (no page refresh)  

---

## 🎯 Scope of Functionalities

### 📥 Input Fields
- Roll No (Primary Key)  
- Full Name  
- Class  
- Birth Date  
- Address  
- Enrollment Date  

### ⚙️ Functional Workflow
1. On page load:
   - Empty form is displayed  
   - Only **Roll No field is enabled**  
   - Cursor is focused on Roll No  

2. When Roll No is entered:
   - If **not present in DB**:
     - Enable **Save** and **Reset**
     - Allow full data entry  

   - If **already exists**:
     - Fetch and display data  
     - Disable Roll No  
     - Enable **Update** and **Reset**

3. Button Actions:
   - **Save** → Inserts new record into database  
   - **Update** → Updates existing record  
   - **Reset** → Clears form and returns to initial state  

---

## ⚡ Benefits of using JsonPowerDB
JsonPowerDB (JPDB) provides:

- 🔹 **Serverless Architecture**  
  No need to manage backend servers or database setup  

- 🔹 **High Performance**  
  Faster response compared to traditional databases  

- 🔹 **REST API Based**  
  Easily integrates with any frontend technology  

- 🔹 **Supports All Data Types**  
  Structured, semi-structured, and unstructured data  

- 🔹 **No Schema Restrictions**  
  No need for predefined tables, PK, FK, etc.  

- 🔹 **Low Development Cost**  
  Quick development with minimal setup  

- 🔹 **Real-time Data Handling**  
  Instant insert, update, and fetch operations  

---

## 💡 Examples of Use
- School student management systems  
- Registration portals  
- Small-scale CRUD web applications  
- Learning projects for REST APIs and serverless DB  

---

## 🛠️ Tech Stack

### Client Side:
- HTML  
- CSS (Bootstrap)  
- JavaScript (jQuery, AJAX)  

### Server Side:
- JsonPowerDB (JPDB)  

---

## 🗂️ Project Structure

Student-Enrollment-Form/
│
├── index.html
├── script.js
├── style.css
└── README.md


---

## 📦 Release History

### Version 1.0
- Initial release of Student Enrollment Form  
- Integrated with JsonPowerDB  
- Implemented:
  - Save (PUT API)  
  - Update (SET API)  
  - Fetch (GET_BY_KEY API)  
- Dynamic UI behavior implemented  

---

## 📊 Project Status
✅ Completed  
✅ Fully functional  
⚡ Ready for submission / demonstration  

---

## 📚 Sources
- Login2Explore Official Documentation  
- JsonPowerDB API Reference  
- Bootstrap Documentation  
- jQuery Documentation  

---

## ℹ️ Other Information
- Database used: `SCHOOL-DB`  
- Relation used: `STUDENT-TABLE`  
- Primary Key: `Roll_No`  
- API base URL:  

http://api.login2explore.com:5577