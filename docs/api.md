# DevLens AI API Documentation

## Overview

This document defines all REST API endpoints used in DevLens AI.

Base URL

```
http://localhost:5000/api
```

---

# Authentication APIs

## POST /auth/signup

### Description

Creates a new user account.

### Request

```json
{
  "name": "Arpan",
  "email": "arpan@gmail.com",
  "password": "********"
}
```

### Response

```json
{
  "message": "User created successfully"
}
```

---

## POST /auth/login

### Description

Authenticates the user.

### Request

```json
{
  "email": "arpan@gmail.com",
  "password": "********"
}
```

### Response

```json
{
  "token": "JWT_TOKEN"
}
```

---

# Resume APIs

## POST /resume/upload

### Description

Uploads a candidate resume.

### Request

- PDF File

### Response

```json
{
  "resumeId": "12345",
  "status": "Uploaded Successfully"
}
```

---

## GET /resume/:id

### Description

Returns parsed resume information.

---

# GitHub APIs

## POST /github/connect

### Description

Connects GitHub profile.

### Request

```json
{
  "username": "Arpan-Kaur2006"
}
```

### Response

```json
{
  "status": "Connected"
}
```

---

## GET /github/profile

### Description

Returns GitHub statistics.

### Response

```json
{
  "repositories": 25,
  "stars": 42,
  "languages": [
    "Python",
    "JavaScript"
  ]
}
```

---

# Job APIs

## POST /job/analyze

### Description

Uploads a Job Description.

### Request

```json
{
  "jobDescription": "Software Engineer..."
}
```

### Response

```json
{
  "status": "Received"
}
```

---

# AI APIs

## POST /ai/analyze

### Description

Runs complete candidate analysis.

### Response

```json
{
  "overallScore": 84,
  "atsScore": 91,
  "missingSkills": [],
  "strengths": [],
  "weaknesses": []
}
```

---

## POST /ai/roadmap

### Description

Generates personalized learning roadmap.

---

## POST /ai/interview

### Description

Generates interview questions.

---

## GET /report

### Description

Returns the complete AI report.

---

# Dashboard APIs

## GET /dashboard

### Description

Returns dashboard statistics.

### Response

```json
{
  "overallScore": 84,
  "atsScore": 91,
  "projects": 6,
  "skills": 15
}
```

---

# Future APIs

- LeetCode Integration
- LinkedIn Integration
- Portfolio Analysis
- Resume PDF Export
- AI Chat Assistant