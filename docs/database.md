# DevLens AI Database Design

## Overview

DevLens AI uses PostgreSQL as its primary database.

The database stores:

- User Accounts
- Candidate Profiles
- Resume Information
- GitHub Data
- Skills
- AI Generated Reports

The database is managed using Prisma ORM.

---

# Database Tables

## 1. Users

Stores user account information.

| Field | Type |
|--------|------|
| id | UUID |
| name | String |
| email | String (Unique) |
| password | String |
| created_at | Timestamp |

Relationship

- One User can have many Candidate Profiles.

---

## 2. Candidate Profiles

Stores the main candidate information.

| Field | Type |
|--------|------|
| id | UUID |
| user_id | UUID |
| github_username | String |
| resume_url | String |
| overall_score | Integer |
| ats_score | Integer |
| created_at | Timestamp |

Relationship

- Belongs to one User.
- Has many Projects.
- Has many Skills.
- Has one AI Report.

---

## 3. Projects

Stores projects extracted from the resume or GitHub.

| Field | Type |
|--------|------|
| id | UUID |
| profile_id | UUID |
| title | String |
| description | Text |
| github_link | String |
| tech_stack | String |
| stars | Integer |

Relationship

- Many Projects belong to one Candidate Profile.

---

## 4. Skills

Stores candidate skills.

| Field | Type |
|--------|------|
| id | UUID |
| profile_id | UUID |
| skill_name | String |
| category | String |
| level | String |

Example

- Python
- React
- Docker
- PostgreSQL

Relationship

- Many Skills belong to one Candidate Profile.

---

## 5. Reports

Stores AI generated reports.

| Field | Type |
|--------|------|
| id | UUID |
| profile_id | UUID |
| strengths | JSON |
| weaknesses | JSON |
| missing_skills | JSON |
| roadmap | JSON |
| interview_questions | JSON |
| generated_at | Timestamp |

Relationship

- One Report belongs to one Candidate Profile.

---

# Entity Relationships

```
Users
   │
   │ 1
   │
   ▼
CandidateProfiles
   │
   ├───────────────┐
   │               │
   ▼               ▼
Projects        Skills
   │               │
   └──────┬────────┘
          ▼
       Reports
```

---

# Database Flow

```
User registers

↓

Creates Candidate Profile

↓

Uploads Resume

↓

Connects GitHub

↓

Resume & GitHub data stored

↓

AI Analysis

↓

Report Generated

↓

Dashboard Displays Results
```

---

# Future Tables

## JobDescriptions

Stores uploaded job descriptions.

Fields

- id
- profile_id
- company
- role
- description

---

## InterviewHistory

Stores interview practice history.

Fields

- id
- profile_id
- score
- feedback

---

## LearningProgress

Tracks roadmap completion.

Fields

- id
- profile_id
- completed_tasks
- progress_percentage

---

# Design Goals

- Normalized database structure
- Easy scalability
- Fast querying
- Minimal data duplication
- Clear relationships between entities