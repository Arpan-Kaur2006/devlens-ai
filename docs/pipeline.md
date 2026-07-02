# DevLens AI Processing Pipeline

## Overview

This document describes the complete workflow of DevLens AI, from user input to the final AI-generated career report.

The pipeline ensures that every uploaded resume and job description is processed in a structured and modular manner.

---

# Pipeline Flow

```
User
 │
 ▼
Upload Resume
 │
 ▼
Connect GitHub
 │
 ▼
Paste Job Description
 │
 ▼
Frontend Validation
 │
 ▼
Backend API
 │
 ▼
Resume Parsing
 │
 ▼
GitHub Data Fetching
 │
 ▼
Candidate Profile Creation
 │
 ▼
AI Orchestrator
 │
 ├──────────────┬──────────────┬──────────────┐
 ▼              ▼              ▼              ▼
Resume      GitHub        ATS         Skill Gap
Agent       Agent         Agent       Agent
 └──────────────┬──────────────┬──────────────┘
                ▼
        Roadmap Agent
                │
                ▼
      Interview Agent
                │
                ▼
     Final Report Generation
                │
                ▼
Store Report in Database
                │
                ▼
Display Dashboard
```

---

# Step 1 — User Input

The user provides:

- Resume (PDF)
- GitHub Username
- Target Job Description

These inputs are collected through the React frontend.

---

# Step 2 — Backend Processing

The backend receives the request and performs:

- Input validation
- Resume upload
- GitHub API request
- Job description processing

---

# Step 3 — Resume Parsing

The Resume Agent extracts:

- Name
- Education
- Skills
- Experience
- Projects
- Certifications

The extracted data is converted into a structured Candidate Profile.

---

# Step 4 — GitHub Analysis

The GitHub Agent analyzes:

- Public repositories
- Programming languages
- Project quality
- Repository activity
- README quality

---

# Step 5 — ATS Analysis

The ATS Agent compares:

- Resume
- Job Description

It generates:

- ATS Score
- Missing Keywords
- Resume Suggestions

---

# Step 6 — Skill Gap Analysis

The Skill Gap Agent compares:

Candidate Skills

VS

Required Job Skills

It identifies:

- Missing Skills
- Strong Skills
- Weak Skills

---

# Step 7 — Roadmap Generation

The Roadmap Agent creates:

- Personalized learning roadmap
- Suggested projects
- Learning priorities
- Recommended resources

---

# Step 8 — Interview Preparation

The Interview Agent generates:

- Technical Questions
- Behavioral Questions
- Project-Based Questions

---

# Step 9 — Report Generation

All AI outputs are combined into one report containing:

- Overall Readiness Score
- ATS Score
- Skill Analysis
- Missing Skills
- Recommended Projects
- Learning Roadmap
- Interview Questions

---

# Step 10 — Database Storage

The generated report is stored in PostgreSQL.

Stored data includes:

- Candidate Profile
- AI Report
- Scores
- Skills
- Recommendations

---

# Step 11 — Dashboard

The frontend fetches the report and displays:

- Overall Score
- ATS Score
- GitHub Insights
- Skill Analysis
- Roadmap
- Interview Questions

---

# Pipeline Goals

- Modular processing
- Independent AI agents
- Easy scalability
- Fast response time
- Reusable architecture
- Clean separation of responsibilities