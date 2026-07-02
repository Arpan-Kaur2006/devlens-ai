# DevLens AI - AI Agents

## Overview

DevLens AI uses multiple specialized AI agents instead of one large AI model prompt.

Each agent is responsible for one specific task. This modular approach improves scalability, maintainability, and response quality.

---

# 1. Resume Agent

## Purpose

Analyze the uploaded resume and extract structured information.

### Input

- Resume PDF

### Output

- Name
- Education
- Skills
- Experience
- Projects
- Certifications

### Responsibilities

- Parse resume
- Extract important sections
- Identify technical skills
- Build Candidate Profile

---

# 2. GitHub Agent

## Purpose

Analyze the candidate's GitHub profile.

### Input

- GitHub Username

### Output

- Repository Analysis
- Languages Used
- Project Quality
- README Quality
- Activity Level

### Responsibilities

- Fetch repositories
- Analyze technologies used
- Detect project complexity
- Evaluate coding consistency

---

# 3. ATS Agent

## Purpose

Evaluate how ATS-friendly the resume is.

### Input

- Resume
- Job Description

### Output

- ATS Score
- Missing Keywords
- Formatting Suggestions

### Responsibilities

- Keyword matching
- Resume formatting evaluation
- ATS optimization suggestions

---

# 4. Skill Gap Agent

## Purpose

Compare candidate skills with job requirements.

### Input

- Candidate Profile
- Job Description

### Output

- Missing Skills
- Strong Skills
- Weak Skills

### Responsibilities

- Skill comparison
- Gap analysis
- Prioritize missing technologies

---

# 5. Roadmap Agent

## Purpose

Generate a personalized learning roadmap.

### Input

- Candidate Profile
- Missing Skills

### Output

- Weekly roadmap
- Learning resources
- Project recommendations

### Responsibilities

- Create learning plan
- Recommend projects
- Suggest practice resources

---

# 6. Interview Agent

## Purpose

Generate interview preparation material.

### Input

- Candidate Profile
- Job Description

### Output

- Technical Questions
- Project Questions
- Behavioral Questions

### Responsibilities

- Generate personalized interview questions
- Focus on candidate's own projects
- Cover both technical and behavioral topics

---

# Agent Workflow

```
Resume
        │
        ▼
Resume Agent
        │
        ▼
Candidate Profile
        │
        ├───────────────┐
        │               │
        ▼               ▼
GitHub Agent      ATS Agent
        │               │
        └──────┬────────┘
               ▼
        Skill Gap Agent
               │
               ▼
        Roadmap Agent
               │
               ▼
      Interview Agent
               │
               ▼
        Final AI Report
```

---

# Benefits of Multi-Agent Architecture

- Modular design
- Easier maintenance
- Better scalability
- Independent agent development
- More accurate task-specific analysis
- Easy to add new agents in the future

---

# Future Agents

- LeetCode Agent
- LinkedIn Agent
- Portfolio Agent
- Coding Style Agent
- Salary Estimation Agent
- Mock Interview Agent