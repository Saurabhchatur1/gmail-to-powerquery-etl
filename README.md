# 📧 Gmail to Power Query – Automated Attachment ETL

## 🔍 Overview
This project automates the extraction of email attachments from Gmail and appends them into a unified dataset using **Microsoft Power Query**. Since Power Query does not support direct Gmail access, **Google Apps Script** is used as a secure API bridge.

This solution eliminates manual downloading, improves data accuracy, and enables refreshable ETL workflows in Excel and Power BI.

---

## 🧠 Architecture

Gmail Inbox  
↓  
Google Apps Script (Web API)  
↓  
Power Query (From Web)  
↓  
Base64 → Binary Transformation  
↓  
Excel / Power BI Dataset  

---

## 🛠️ Tech Stack
- Google Apps Script
- Gmail API
- Microsoft Excel Power Query
- Power BI (optional)
- ETL (Extract, Transform, Load)

---

## ✨ Key Features
- Automatically fetch Gmail attachments
- Supports Excel (.xlsx), CSV, and JSON files
- Base64 to Binary conversion
- Append multiple files dynamically
- Refreshable Power Query pipeline
- No manual email handling required

---

## ⚙️ Setup Instructions

### Step 1: Enable IMAP in Gmail
- Gmail → Settings → See all settings
- Forwarding and POP/IMAP
- Enable IMAP

---

### Step 2: Deploy Google Apps Script
1. Go to https://script.google.com
2. Create a new project
3. Paste the Apps Script code from `google-apps-script/`
4. Deploy as **Web App**
5. Access: **Anyone**
6. Copy the generated Web App URL

---

### Step 3: Connect Power Query
1. Open Excel
2. Data → Get Data → From Web
3. Paste the Web App URL
4. Load JSON response into Power Query

---

### Step 4: Convert Base64 to Binary
Use the following Power Query formula:

```m
Binary.FromText([binary_base64], BinaryEncoding.Base64)
```

---
### Step 5: Load Attachments as Tables

For Excel files:
Excel.Workbook([Binary], null, true)

---

### 📊 Sample Business Use Case

Daily sales and operational reports received from multiple regional teams via Gmail are automatically consolidated into a single dataset for reporting and analysis.

---



### 🚀 Why This Project Matters

Solves a real-world automation problem

Demonstrates ETL & API integration skills

Uses industry-standard tools

Portfolio & interview ready

---

### ⚠️ Limitations

Gmail API rate limits

Manual refresh required in Excel Desktop

---

### ⭐ Author

Saurabh Chatur
Data Analyst  | ETL Automation 