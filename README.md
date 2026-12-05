# AI Career Gap Navigator
### Intelligent Career Readiness & Skill Gap Analysis Platform

<p align="center">
  <strong>From Current Skills to Career-Ready Competencies.</strong>
  <br/>
  An intelligent platform for assessing career readiness, identifying competency gaps, and generating personalized skill-development recommendations.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Frontend-React-61DAFB?logo=react&logoColor=black" alt="React"/>
  <img src="https://img.shields.io/badge/Build-Vite-646CFF?logo=vite&logoColor=white" alt="Vite"/>
  <img src="https://img.shields.io/badge/Backend-FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Language-Python-3776AB?logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Domain-Career%20Analytics-7C3AED" alt="Career Analytics"/>
</p>

---

## 1. Introduction

**AI Career Gap Navigator** is a career-readiness and skill gap analysis platform designed to help students and job seekers make informed decisions about their professional development.

The platform addresses a common challenge in career preparation: understanding the difference between an individual's existing competencies and the skills expected for a specific professional role.

Users can select a target career, evaluate their current skill profile, identify missing competencies, and access recommendations to guide their learning journey.

The application combines a React-based frontend with a Python FastAPI backend to provide an organized, interactive experience for career analysis and personalized guidance.

## 2. Problem Statement

Students and early-career professionals often encounter difficulties when preparing for specific technical roles because:

- Career requirements are distributed across different sources.
- Existing skill levels are difficult to compare with industry expectations.
- Learning priorities are often unclear.
- Generic learning roadmaps may not address individual skill deficiencies.
- Tracking progress toward a specific career objective can be challenging.

AI Career Gap Navigator aims to address these challenges through structured skill analysis and role-oriented recommendations.

## 3. Core Functionalities

| Module | Description |
|---|---|
| Target Role Analysis | Evaluates a user's profile against a selected professional role. |
| Skill Gap Identification | Highlights missing or underdeveloped skills. |
| Career Readiness Assessment | Provides an overview of preparation for the selected role. |
| Personalized Recommendations | Suggests relevant competencies to develop. |
| Learning Guidance | Supports discovery of learning resources. |
| Progress Tracking | Helps monitor skill-development progress. |
| Interactive Dashboard | Presents career-related information in an organized interface. |

## 4. System Architecture

The platform follows a client-server architecture. The React frontend communicates with the FastAPI backend through API requests.

```text
                  USER
                    |
                    v
             REACT FRONTEND
                 (Vite)
                    |
                    v
              REST API LAYER
                    |
                    v
             FASTAPI BACKEND
                    |
          +---------+----------+
          |         |          |
          v         v          v
       PROFILE    ROLE       SKILL
       ANALYSIS  MANAGEMENT  ANALYSIS
          |         |          |
          +---------+----------+
                    |
                    v
            CAREER GAP ANALYSIS
                    |
                    v
          RECOMMENDATION PROCESSING
                    |
                    v
             API RESPONSE
                    |
                    v
             REACT DASHBOARD
                    |
                    v
          PERSONALIZED GUIDANCE
```

## 5. Career Analysis Workflow

The application follows a structured workflow to convert career objectives into actionable development recommendations.

1. **Profile Input:** Collect information about the user's existing skills and professional interests.
2. **Career Selection:** Identify the target professional role.
3. **Requirement Mapping:** Retrieve the skills associated with the selected role.
4. **Skill Comparison:** Compare the user's current competencies with the expected requirements.
5. **Gap Identification:** Identify missing or underdeveloped skills.
6. **Recommendation Generation:** Provide relevant skill-development suggestions.
7. **Progress Monitoring:** Support tracking of the user's preparation journey.

## 6. Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, Vite, HTML5, CSS3, JavaScript |
| Backend | Python, FastAPI |
| API Architecture | RESTful APIs |
| AI & Analysis | Python, Machine Learning, Generative AI |
| Data Processing | Python |
| Development Environment | Visual Studio Code |
| Version Control | Git, GitHub |

## 7. Backend API Documentation

The FastAPI backend provides endpoints for career analysis, role information, skill information, and recommendations.

| Endpoint | Function |
|---|---|
| `GET /roles` | Retrieves available career roles. |
| `GET /skills` | Retrieves relevant skill information. |
| `POST /api/analyze` | Processes career analysis requests. |
| `GET /recommendations` | Retrieves career-related recommendations. |

Interactive API documentation is available through FastAPI's Swagger interface when the backend is running:

`http://127.0.0.1:8000/docs`

*Refer to the backend implementation for exact request parameters, response schemas, and supported methods.*

## 8. Repository Structure

```text
AI_Career_Gap_Navigator/
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── main.py
│   ├── ...
│   └── requirements.txt
│
├── README.md
└── .gitignore
```

The project separates frontend presentation from backend processing to support modular development and independent maintenance.

## 9. Installation & Configuration

### Prerequisites

Ensure the following tools are installed:

- Python 3.x
- Node.js
- npm
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/khushisaxena29/AI_Career_Gap_Navigator.git
```

### Step 2: Navigate to the Project

```bash
cd AI_Career_Gap_Navigator
```

### Step 3: Configure the Backend

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

Install the backend dependencies:

```bash
pip install -r requirements.txt
```

### Step 4: Start the Backend Server

```bash
uvicorn main:app --reload
```

The backend should be accessible at:

```text
http://127.0.0.1:8000
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

### Step 5: Configure the Frontend

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local development URL displayed in the terminal.

**Configuration:** Ensure the frontend API base URL points to the running backend server. If the application uses environment variables, configure the required `.env` file according to the project's implementation.

## 10. Key Design Principles

- **Role-Oriented Analysis:** Career recommendations are organized around a selected professional objective.
- **Modular Architecture:** Frontend and backend responsibilities are separated.
- **Personalized Guidance:** Recommendations are intended to reflect individual skill gaps.
- **Extensibility:** The architecture can accommodate additional roles, competencies, and recommendation capabilities.
- **Interactive Experience:** Career information is presented through a dedicated web interface.

## 11. Future Scope

Potential enhancements include:

- Resume parsing and automated skill extraction.
- Integration with real-world job descriptions.
- Dynamic skill-demand analysis.
- AI-generated personalized learning roadmaps.
- Integration with online learning platforms.
- Interview preparation based on target roles.
- Career-readiness visualization and progress analytics.
- Role recommendations based on user profiles.
- Industry-oriented competency mapping.

## 12. Project Information

**Project Name:** AI Career Gap Navigator

**Domain:** Artificial Intelligence | Career Analytics | Skill Development

**Architecture:** React Frontend + FastAPI Backend

**Repository:** [AI Career Gap Navigator](https://github.com/khushisaxena29/AI_Career_Gap_Navigator)

## 13. Author

**Khushi Saxena**

B.Tech — Computer Science and Engineering (AI & ML)

- GitHub: [@khushisaxena29](https://github.com/khushisaxena29)
- Repository: [AI_Career_Gap_Navigator](https://github.com/khushisaxena29/AI_Career_Gap_Navigator)

---

<p align="center">
  <strong>AI Career Gap Navigator</strong>
  <br/>
  Making career preparation more structured, focused, and actionable.
</p>
