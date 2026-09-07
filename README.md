# 🤖 HEY-XL — Voice-Driven Excel Automation

**HEY-XL** is a voice-activated Excel automation assistant designed to simplify spreadsheet data entry and manipulation through natural language commands.

Instead of manually searching for a student, locating a subject, and entering values into an Excel sheet, users can simply speak commands such as:

> **“Add 85 for Priya in DSA.”**
> **“Update Rahul’s attendance to 92 percent.”**

HEY-XL converts spoken instructions into structured commands, interprets the user's intent, and performs the corresponding operation directly on an Excel file.

The project is designed with **college faculty, educators, administrators, and repetitive data-entry workflows** in mind, with the goal of reducing manual effort, minimizing human errors, and lowering the cognitive load associated with repetitive spreadsheet operations.

> 🚧 **Project Status:** Minimum Viable Product (MVP)
> 🔮 Future versions will introduce more advanced AI-driven contextual understanding and expanded spreadsheet integrations.

---

# 🚀 Project Overview

Traditional Excel-based workflows often require users to repeatedly perform the same sequence of actions:

**Find student → Find subject → Find cell → Enter value → Verify result**

HEY-XL aims to replace this repetitive process with a simple conversational interface.

### Example

**User says:**

> 🎤 “Add 95 for Shreyas in DSA.”

**HEY-XL interprets the command as:**

* **Action:** Add
* **Value:** 95
* **Name:** Shreyas
* **Subject:** DSA

The backend then identifies the appropriate location in the Excel workbook and updates the corresponding record.

This creates a simple workflow:

**🎤 Voice → 🧠 Command Understanding → ⚙️ Backend Processing → 📊 Excel Update → 🔊 Confirmation**

---

# ✨ Why HEY-XL?

Manual spreadsheet management can become increasingly difficult when dealing with large amounts of repetitive academic data.

HEY-XL focuses on three major problems:

* ⏱️ **Time Consumption** — Reduces repetitive typing and navigation.
* ❌ **Human Error** — Minimizes mistakes during repeated data entry.
* 🧠 **Cognitive Load** — Allows users to interact with spreadsheets using natural speech instead of constantly navigating cells.

The system is particularly useful for workflows involving:

* Student marks
* Attendance records
* Subject-wise scores
* Academic records
* Repetitive administrative data
* Structured Excel-based datasets

---

# 🎥 Demonstration

### Complete MVP Demonstration

https://github.com/user-attachments/assets/55d29bc6-7b55-4dfd-a37b-f7758f6118ae

### Excel Editing Using Tamil Voice Commands

https://github.com/user-attachments/assets/b68a1c1a-5465-4969-919c-6c10081c7985

---

# 🎨 HEY-XL UI/UX

### Figma — Home Page

![HEY-XL Home Page](https://github.com/user-attachments/assets/fc2b38cc-f92f-4b20-b248-86e3d44ec071)

### Live Preview Server

![HEY-XL Live Preview](https://github.com/user-attachments/assets/c463abb4-c225-45ac-9da5-58c7485cf614)

### Figma — Main Excel Orchestra

![HEY-XL Excel Orchestra](https://github.com/user-attachments/assets/32b7ff89-dc97-49ee-bfa8-e7cf30e7c66a)

---

# 🖥️ Console & System Output

### Successful Backend and Frontend Startup

https://github.com/user-attachments/assets/1ed1e294-d425-485b-80cb-2dcb61e3882d

### Failsafe Excel Modification Using Text Input

https://github.com/user-attachments/assets/175fee63-1c01-4c4b-8006-8302f6893ad0

### Successful Iteration — Console Output

![Console Output](https://github.com/user-attachments/assets/33f8d15f-b4d9-459c-be05-179a7e07d41a)

---

# 🧠 Problem Statement

Excel remains widely used for academic and administrative data management, but repetitive spreadsheet operations can become inefficient and error-prone.

Common challenges include:

* Manual data entry
* Repetitive cell navigation
* Difficulty managing large datasets
* Increased probability of typing errors
* Time-consuming record updates
* High cognitive effort for repetitive workflows

### Proposed Solution

HEY-XL introduces a **voice-driven interaction layer over Excel**, allowing users to perform structured spreadsheet operations using natural speech.

Instead of manually manipulating cells, users communicate their intended action and allow the system to translate that instruction into an Excel operation.

---

# ⚙️ Technology Stack

## 🧠 Backend

| Technology                             | Purpose                                  |
| -------------------------------------- | ---------------------------------------- |
| **Python**                             | Core backend logic                       |
| **Flask**                              | REST API and backend communication       |
| **SpeechRecognition / OpenAI Whisper** | Speech-to-text processing                |
| **pyttsx3**                            | Text-to-speech feedback                  |
| **pandas**                             | Data processing                          |
| **openpyxl**                           | Excel workbook manipulation              |
| **Resemblyzer**                        | Speaker analysis                         |
| **spaCy**                              | Natural language processing              |
| **FuzzyWuzzy**                         | Fuzzy matching and name/command handling |

## 💻 Frontend

* HTML
* CSS
* JavaScript
* Responsive UI
* Browser-based voice recording
* Real-time communication with the Flask API

---

# 🧩 Key Features

### 🎤 Voice-Driven Excel Automation

Perform spreadsheet operations through spoken commands instead of manually entering data.

### 🧠 NLP-Based Command Understanding

The system processes natural-language input and extracts the important components required for an Excel operation.

### 📊 Automated Excel Modification

The backend uses Python-based spreadsheet libraries to locate and modify the required Excel data.

### 🔊 Real-Time Voice Confirmation

HEY-XL provides feedback using text-to-speech, allowing users to know whether an operation was successfully processed.

### 🗣️ Speaker-Aware Processing

Resemblyzer can be used for speaker analysis as part of the system's voice-processing pipeline.

### 🌐 Multilingual Interaction

The MVP has been tested with **English and Tamil** input, demonstrating the possibility of multilingual spreadsheet interaction.

### 🛡️ Failsafe Text Input

Textual input can act as a fallback mechanism when voice recognition is unavailable or inaccurate.

---

# ☁️ Hybrid Serverless Architecture

HEY-XL uses a **hybrid architecture** that combines cloud-hosted frontend infrastructure with local backend execution.

This approach attempts to provide the accessibility of cloud deployment while keeping sensitive Excel files on the user's machine.

## 🌐 Frontend — Serverless

The frontend is deployed using **Vercel**.

It is responsible for:

* User interface
* User authentication
* Voice input capture
* User interactions
* API request orchestration

Authentication is handled using **Firebase**, with Google and GitHub OAuth support.

### Benefits

* Global content delivery
* Automatic scaling
* Minimal infrastructure maintenance
* Easy frontend deployment

---

## 🖥️ Backend — Local Execution

The HEY-XL backend runs locally on the user's computer.

This architecture is intentional because Excel files may contain sensitive academic or organizational information.

The local backend is responsible for:

* Receiving commands
* Processing speech/text input
* Understanding command patterns
* Locating spreadsheet records
* Modifying Excel files
* Returning operation results

The Flask API acts as the communication layer between the frontend and local processing system.

---

# 🔁 System Workflow

The overall workflow can be represented as:

**User**

↓

**🎤 Voice Command**

↓

**🌐 HEY-XL Frontend**

↓

**🔌 Flask API**

↓

**🧠 Speech & Command Processing**

↓

**📋 Intent / Entity Extraction**

↓

**📊 Excel Processing**

↓

**💾 Excel File Updated**

↓

**🔊 Confirmation**

---

# 🗣️ Command Processing

The current MVP uses **structured fixed-pattern commands** to provide reliable parsing.

### Example

> **“Add 95 for Shreyas in DSA.”**

HEY-XL extracts:

```text
Action   → Add
Value    → 95
Name     → Shreyas
Subject  → DSA
```

These extracted components are passed to the appropriate backend modules, which identify the relevant record and perform the required Excel operation.

This structured approach provides greater reliability for the current MVP while leaving room for more advanced contextual language understanding in future versions.

---

# 🔐 Privacy-Oriented Architecture

One of the important design considerations of HEY-XL is the handling of Excel data.

Instead of requiring academic spreadsheets to be uploaded to a centralized server, the backend can operate locally on the user's machine.

This provides an architecture where:

**Excel File → Remains on User's Machine**

while:

**Frontend → Provides the User Interface**

This separation is particularly useful for educational environments where spreadsheets may contain student-related information.

---

# 🔮 Future Roadmap

HEY-XL is currently an MVP, but the architecture provides several opportunities for expansion.

### 📑 Google Sheets Integration

Extend the system beyond Excel and support Google Sheets.

### 🧠 Context-Aware AI Commands

Move beyond fixed command patterns and allow users to issue more flexible instructions.

For example:

> “Give everyone in DSA five additional marks.”

### 🔗 Command Chaining

Allow multiple operations within a single interaction:

> “Update Priya's DSA mark to 85, set her attendance to 92, and save the sheet.”

### 🤖 Advanced AI Agent

Introduce an AI-driven spreadsheet agent capable of understanding context, reasoning about spreadsheet structure, and selecting appropriate operations automatically.

### 📊 Intelligent Spreadsheet Analysis

Future versions could allow users to ask questions such as:

> “Who scored above 90 in DSA?”

or:

> “What is the average attendance of the class?”

---

# 🏗️ Current MVP Architecture

```text
                 ┌──────────────────────┐
                 │        USER          │
                 │   Voice / Text       │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │   HEY-XL FRONTEND   │
                 │ HTML/CSS/JavaScript  │
                 │      Vercel          │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │      FLASK API       │
                 │   Local Backend      │
                 └──────────┬───────────┘
                            │
                ┌───────────┴───────────┐
                ▼                       ▼
       ┌─────────────────┐     ┌─────────────────┐
       │ Speech / NLP    │     │ Command Parser  │
       │ Whisper / NLP   │     │ Regex / Fuzzy   │
       └────────┬────────┘     └────────┬────────┘
                │                       │
                └───────────┬───────────┘
                            ▼
                 ┌──────────────────────┐
                 │   Excel Processing   │
                 │ pandas / openpyxl    │
                 └──────────┬───────────┘
                            ▼
                 ┌──────────────────────┐
                 │     EXCEL FILE       │
                 │    Local Storage     │
                 └──────────────────────┘
```

---

# 📌 Example Use Case

### Traditional Workflow

A faculty member wants to update a student's marks.

1. Open Excel.
2. Search for the student.
3. Find the subject column.
4. Locate the appropriate cell.
5. Enter the mark.
6. Verify the value.
7. Save the workbook.

### HEY-XL Workflow

The faculty member simply says:

> 🎤 **“Add 85 for Priya in DSA.”**

HEY-XL:

**Recognizes → Understands → Locates → Updates → Confirms**

The result is a significantly simpler interaction for repetitive spreadsheet workflows.

---

# 🎯 Project Objective

The primary objective of HEY-XL is to transform conventional spreadsheet interaction into a more natural and accessible experience.

The project explores how **voice interfaces, NLP, automation, and local computing** can work together to simplify everyday Excel-based workflows.

> **HEY-XL — Speak it. Understand it. Update it.**

---

# 👨‍💻 Developer

Developed by **Rohan Dev**.

---

# 📜 License

MIT License

Copyright (c) 2025 Rohan Dev

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.
