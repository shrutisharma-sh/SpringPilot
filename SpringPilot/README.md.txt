# SpringPilot 🚀
AI-Powered Spring Boot Learning & Productivity Automation System

---

## 📌 Problem Statement

As a Spring Boot learner, I faced constant workflow inefficiencies:

- Unstructured YouTube lecture notes
- Repeated debugging mistakes
- No centralized bug knowledge base
- No visibility into coding vs debugging time
- Manual project folder setup
- No measurable productivity tracking

These repetitive tasks reduced focus and slowed development progress.

---

## 💡 Solution

SpringPilot is a local AI-powered automation system designed using Accomplish to:

- Automatically analyze Spring Boot stack traces
- Generate structured bug explanations
- Build a searchable bug knowledge base
- Track debugging frequency
- Monitor time spent on coding, learning, and debugging
- Generate daily & weekly productivity reports
- Auto-generate standard Spring Boot project structure

It transforms chaotic learning into a structured, measurable system.

---

## 🧠 Core Features

### 1️⃣ Smart Bug Auto-Analyzer
- Detects Java/Spring Boot stack traces
- Extracts exception type
- Generates:
  - Beginner-friendly explanation
  - Root causes
  - Step-by-step fix
  - Prevention strategies
- Saves structured markdown file automatically

---

### 2️⃣ Bug Knowledge Base
- Stores all errors inside `/BugLog`
- Tracks:
  - First occurrence
  - Total occurrences
  - Last occurrence
- Builds searchable debugging history

---

### 3️⃣ Time Tracking & Productivity Monitoring
Tracks time spent on:
- 💻 IntelliJ (Coding)
- 🎥 YouTube (Learning)
- 🐞 Debugging

Generates:
- Daily productivity log
- Weekly analytics report
- Debug time reduction insights

---

### 4️⃣ Spring Boot Project Auto-Organizer
Automatically generates clean folder structure:

- controller
- service
- repository
- model
- config
- dto
- exception

Includes template files like:
- GlobalExceptionHandler
- AppConfig

Reduces setup time and enforces clean architecture.

---

## 🏗 System Architecture

Trigger → AI Analysis → Structured Markdown Output → Indexed Storage → Weekly Analytics

Example:
Clipboard Stack Trace  
↓  
AI Bug Analysis  
↓  
Markdown File Generated  
↓  
INDEX Updated  
↓  
Weekly Debug Report Updated  

---

## 📊 Before vs After Impact

| Metric | Before | After |
|--------|--------|--------|
| Avg Debug Time | ~60 minutes | ~15 minutes |
| Repeat Errors | Frequent | Reduced |
| Structured Logs | No | Yes |
| Productivity Tracking | None | Daily Reports |
| Project Setup Time | Manual | Automated |

Estimated Weekly Time Saved: 5–6 Hours

---

## 📁 Folder Structure

