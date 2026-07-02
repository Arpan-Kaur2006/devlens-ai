# DevLens AI Architecture

## Project Overview

DevLens AI is an AI-powered career copilot for software engineers. It helps students and developers understand how prepared they are for a specific job by analyzing their resume, GitHub profile, LeetCode profile (future), and the target job description.

Instead of simply giving an ATS score, DevLens AI provides actionable insights such as:

- Resume Analysis
- GitHub Repository Analysis
- ATS Compatibility Score
- Skill Gap Detection
- Personalized Learning Roadmap
- Project Recommendations
- Interview Questions generated from the candidate's own profile

The goal is to give users a clear understanding of their strengths, weaknesses, and the exact steps needed to become job-ready.

---

# Tech Stack

## Frontend

- React
- Tailwind CSS
- React Router
- Axios

## Backend

- Node.js
- Express.js

## Database

- PostgreSQL
- Prisma ORM

## AI

- OpenAI API
- LangChain
- RAG (Future Enhancement)

## Authentication

- Clerk (or JWT)

## File Storage

- Resume PDF Upload

## Deployment

- Vercel (Frontend)
- Railway / Render (Backend)
- Supabase PostgreSQL

---

# High-Level Architecture

```
                User
                  │
                  │
      Upload Resume / GitHub / Job Description
                  │
                  ▼
          React Frontend
                  │
         REST API Requests
                  │
                  ▼
          Express Backend
                  │
      ┌───────────┼───────────┐
      │           │           │
 Resume Parser GitHub API Database
      │           │           │
      └───────────┼───────────┘
                  │
                  ▼
          AI Orchestrator
                  │
      ┌───────────┼────────────┐
      │           │            │
 Resume      ATS Agent   Skill Gap
 Agent                    Agent
      │           │            │
      └───────────┼────────────┘
                  │
                  ▼
        Final Report Generator
                  │
                  ▼
             User Dashboard
```

---

# Component Flow

The application consists of five major components.

## 1. Frontend

Responsible for:

- User Authentication
- Resume Upload
- GitHub Connection
- Job Description Input
- Dashboard Visualization

---

## 2. Backend API

Responsible for:

- Receiving requests
- Authentication
- File Upload
- Calling AI services
- Managing database operations

---

## 3. Database

Stores:

- User Information
- Candidate Profile
- Projects
- Skills
- Generated Reports
- ATS Scores

---

## 4. AI Layer

Processes user information and generates intelligent insights.

Responsibilities include:

- Resume Understanding
- GitHub Analysis
- ATS Evaluation
- Skill Gap Analysis
- Roadmap Generation
- Interview Question Generation

---

## 5. Dashboard

Displays:

- Overall Readiness Score
- ATS Score
- Missing Skills
- Recommended Projects
- Personalized Roadmap
- Interview Questions

---

# AI Orchestrator

The AI Orchestrator acts as the central controller of all AI agents.

Instead of one large prompt, the orchestrator distributes tasks to specialized AI agents.

Workflow:

1. Receive Candidate Profile
2. Send Resume to Resume Agent
3. Send GitHub data to GitHub Agent
4. Compare with Job Description
5. Run ATS Analysis
6. Detect Missing Skills
7. Generate Learning Roadmap
8. Generate Interview Questions
9. Combine all outputs into one final report

This modular architecture makes the system easier to scale and maintain.

---

# Request Flow

The following sequence describes how a typical request is processed.

```
User

↓

Uploads Resume

↓

Connects GitHub

↓

Pastes Job Description

↓

Frontend sends request

↓

Backend receives request

↓

Resume Parser extracts information

↓

GitHub data is fetched

↓

Candidate Profile is created

↓

AI Orchestrator processes profile

↓

AI Agents generate insights

↓

Results are stored in PostgreSQL

↓

Dashboard displays report
```

---

# Architecture Goals

- Modular Design
- Easy Scalability
- Reusable AI Agents
- Maintainable Codebase
- Fast API Responses
- Clean Separation of Frontend and Backend