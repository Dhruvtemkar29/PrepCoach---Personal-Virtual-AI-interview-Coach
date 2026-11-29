# PrepCoach – AI-Powered Interview Preparation Platform

\<p align="center">
&#x20; \<strong>Prepare Smarter. Practice Better. Get Interview Ready.\</strong>
\</p>

\<p align="center">
&#x20; An AI-powered platform designed to help students and job seekers prepare for technical and behavioural interviews through personalised practice, resume intelligence, performance evaluation and learning roadmaps.
\</p>

---

## Overview

**PrepCoach** is a full-stack AI-powered interview preparation platform that helps students and job seekers improve their interview skills through structured practice and personalised feedback.

The platform brings together interview management, resume analysis, answer evaluation, performance tracking and personalised learning recommendations in one application.

Unlike traditional interview preparation platforms that provide only static question banks, PrepCoach aims to deliver a more personalised experience by considering a user's skills, experience, resume and interview performance.

The application is being developed using React.js, Node.js, Express.js, MySQL and Python-based AI services.

## Key Features

### 1. User Authentication and Profile Management

- Email and password-based registration and login.
- Secure password hashing using bcrypt.
- JWT-based authentication.
- Protected application routes.
- User profile creation and management.
- Personalised account settings.

### 2. Interview Preparation

- Practice technical and behavioural interviews.
- Manage interview sessions.
- Organise interview questions and submitted answers.
- Track interview preparation history.
- Support role-specific and difficulty-based preparation.

### 3. AI-Powered Answer Evaluation

The planned AI evaluation system aims to assess interview responses based on multiple dimensions:

- Answer relevance.
- Technical correctness.
- Completeness.
- Communication clarity.
- Strengths and weaknesses.
- Areas requiring improvement.
- Suggestions for better answers.

### 4. Resume Management

- Upload and manage resumes.
- View available resumes.
- Select an active resume.
- Download uploaded resumes.
- Delete existing resumes.

### 5. Resume Intelligence

The planned AI-powered resume analysis module aims to provide:

- Resume content extraction.
- Skills identification.
- Education and experience analysis.
- Project identification.
- Resume improvement suggestions.
- Job description matching.

### 6. Performance Analytics

- Track interview preparation activity.
- Monitor evaluation results.
- Understand performance trends.
- Identify strengths and improvement areas.

### 7. Personalised Learning Roadmap

- Organise learning tasks.
- Track preparation progress.
- Identify skills requiring improvement.
- Support structured interview preparation.

### 8. User Settings

- Manage application preferences.
- Configure interview preparation settings.
- Personalise the user experience.

---

## Technology Stack

| Layer             | Technologies                                                    |
| ----------------- | --------------------------------------------------------------- |
| Frontend          | React.js, Vite                                                  |
| Styling           | Tailwind CSS, Material UI                                       |
| UI Components     | Lucide React, MUI Icons                                         |
| Animations        | Motion                                                          |
| Routing           | React Router DOM                                                |
| HTTP Client       | Axios                                                           |
| Charts            | Recharts                                                        |
| Backend           | Node.js, Express.js                                             |
| Database          | MySQL 8                                                         |
| Database Driver   | mysql2/promise                                                  |
| Authentication    | JWT                                                             |
| Password Security | bcrypt                                                          |
| AI Backend        | Python, FastAPI                                                 |
| AI Integration    | Gemini API, LiteLLM, Ollama (planned/configurable architecture) |
| API Testing       | Thunder Client / Postman                                        |
| Version Control   | Git and GitHub                                                  |

---

## System Architecture

PrepCoach follows a modular full-stack architecture.

```text
                 USER
                   |
                   v
          REACT FRONTEND
             (Vite)
                   |
                   v
             AXIOS CLIENT
                   |
                   v
          NODE.JS + EXPRESS
             (Port 5000)
                   |
          -------------------
          |                 |
          v                 v
    AUTHENTICATION      REST APIs
    JWT + bcrypt       Controllers
          |                 |
          |                 v
          |           MYSQL DATABASE
          |              prepcoach
          |
          v
      PROTECTED
       ROUTES

             AI INTEGRATION
                   |
                   v
            PYTHON FASTAPI
              (Port 8000)
                   |
                   v
             LLM ROUTER
                   |
          -------------------
          |        |        |
          v        v        v
        GEMINI    GROQ    OLLAMA
```

**Architecture responsibilities:**

- **React:** Handles the user interface and application navigation.
- **Node.js and Express:** Manage authentication, business logic and REST API requests.
- **MySQL:** Stores application records and user-related information.
- **Python FastAPI:** Provides a separate service for AI-related processing.
- **LLM providers:** Generate questions, evaluate responses and support intelligent recommendations.

The AI service is designed to remain separate from the main backend so that AI functionality can evolve without unnecessarily changing the existing application architecture.

---

## Database Design

PrepCoach uses **MySQL 8** with a database named `prepcoach`.

The current database schema contains nine main tables:

| Table                 | Description                                 |
| --------------------- | ------------------------------------------- |
| `users`               | User account and authentication information |
| `user_profiles`       | User profile information                    |
| `resumes`             | Uploaded resume records                     |
| `interviews`          | Interview practice sessions                 |
| `interview_questions` | Questions associated with interviews        |
| `interview_answers`   | Submitted interview answers                 |
| `evaluations`         | Interview evaluation results                |
| `user_settings`       | User preferences and settings               |
| `roadmap_tasks`       | Personalised learning roadmap tasks         |

---

## REST API

The backend exposes REST endpoints for communication between the frontend and database.

### Authentication

| Method | Endpoint             | Description                             |
| ------ | -------------------- | --------------------------------------- |
| POST   | `/api/auth/register` | Register a new user                     |
| POST   | `/api/auth/login`    | Authenticate a user                     |
| GET    | `/api/auth/me`       | Retrieve authenticated user information |

### Profile Management

| Method | Endpoint       | Description           |
| ------ | -------------- | --------------------- |
| GET    | `/api/profile` | Retrieve user profile |
| PUT    | `/api/profile` | Update user profile   |

### Health Check

| Method | Endpoint      | Description          |
| ------ | ------------- | -------------------- |
| GET    | `/api/health` | Check backend health |

### Additional Feature APIs

Backend modules are also provided for:

- Resume management.
- Interview management.
- Interview evaluations.
- User settings.
- Learning roadmap management.

Refer to the backend route files for the complete endpoint paths and request formats.

---

## Project Structure

The project is organised into separate frontend, backend and AI service components.

```text
PrepCoach/
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── context/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   ├── middleware/
│   ├── routes/
│   ├── uploads/
│   ├── .env.example
│   ├── .gitignore
│   └── server.js
│
├── ai-service/
│   ├── config/
│   ├── providers/
│   ├── routes/
│   ├── services/
│   ├── prompts/
│   ├── schemas/
│   ├── tests/
│   ├── main.py
│   └── requirements.txt
│
└── README.md
```

*Note: The AI service structure represents the planned modular architecture. Adjust the tree to match the actual files committed to the repository.*

---

## Installation and Setup

Follow the steps below to run PrepCoach locally.

### Prerequisites

Install the following before starting:

- Node.js and npm.
- MySQL 8.
- Python 3.12 or a compatible version for the AI service.
- Git.
- Visual Studio Code (recommended).

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate into the project:

```bash
cd PrepCoach
```

### 2. Configure the Database

1. Start your MySQL server.
2. Create a database named `prepcoach`.
3. Execute the project's database schema or migrations.
4. Configure the database connection variables.

Example:

```sql
CREATE DATABASE prepcoach;
```

Use the actual schema and migration files from the repository to create the tables.

### 3. Configure the Backend

Navigate to the backend folder:

```bash
cd backend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file using the provided `.env.example`.

Example configuration:

```env
PORT=5000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=prepcoach
JWT_SECRET=your_secure_jwt_secret
```

Use the exact environment variable names expected by your backend configuration.

Start the backend:

```bash
npm run dev
```

If a development script is not configured, run:

```bash
npx nodemon server.js
```

Backend URL:

```text
http://localhost:5000
```

### 4. Configure the Frontend

Open another terminal:

```bash
cd client
```

Install dependencies:

```bash
npm install
```

Start the Vite development server:

```bash
npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

### 5. Configure the AI Service

The Python AI service is designed to run independently from the Node.js backend.

Navigate to the AI service directory:

```bash
cd ai-service
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the AI service environment variables according to its `.env.example`.

Example configuration:

```env
AI_SERVICE_PORT=8000
LLM_PROVIDER=gemini
GEMINI_API_KEY=your_gemini_api_key
OLLAMA_BASE_URL=http://localhost:11434
```

Start the FastAPI service when its implementation and configuration are ready:

```bash
uvicorn main:app --reload --port 8000
```

AI service URL:

```text
http://localhost:8000
```

**Important:** AI provider configuration and available endpoints depend on the implemented AI service version. Keep API keys in environment variables and never expose them in the React frontend or GitHub repository.

---

## Application Execution

Once the required services and database are configured, the application follows this execution flow:

| Service           |           Port | Purpose              |
| ----------------- | -------------: | -------------------- |
| React + Vite      |           5173 | Frontend application |
| Node.js + Express |           5000 | Main backend         |
| Python + FastAPI  |           8000 | AI service           |
| MySQL             | 3306 (default) | Database             |

The frontend and backend can be run independently in separate terminals. The AI service can be started when its implementation is ready.

---

## Security Considerations

Security is an important part of PrepCoach.

- Passwords are hashed using bcrypt.
- JWT is used for authentication.
- Protected routes require valid authentication.
- Database credentials are stored in environment variables.
- API keys must never be committed to GitHub.
- Backend endpoints should validate incoming data.
- SQL queries should use parameterised inputs.
- Resume files should be handled securely.
- Users should only be able to access records they are authorised to view.
- Cloud AI processing of resumes should follow appropriate data-use and privacy requirements.

---

## Future Enhancements

PrepCoach is designed to evolve into a more intelligent interview preparation ecosystem.

Planned enhancements include:

- AI-generated interview questions based on job roles and skills.
- Real-time AI evaluation of interview answers.
- Resume parsing and intelligent analysis.
- Job description and resume matching.
- Personalised learning roadmaps using performance data.
- Advanced interview analytics.
- Voice-based mock interviews.
- Speech-to-text integration.
- Multi-provider LLM routing.
- Local LLM support using Ollama.
- API documentation using Swagger/OpenAPI.
- Automated backend and frontend testing.
- Production deployment.

---

## Learning Outcomes

This project provides practical experience in:

- Full-stack application development.
- React component-based architecture.
- REST API design and implementation.
- Node.js and Express backend development.
- MySQL database integration.
- JWT authentication and password security.
- Axios-based frontend-backend communication.
- CRUD operations and data validation.
- Modular backend architecture.
- AI service integration using Python.
- Working with LLM providers and AI-powered application features.

---

## Project Information

| Detail       | Information                                       |
| ------------ | ------------------------------------------------- |
| Project Name | PrepCoach                                         |
| Project Type | Full-Stack AI-Powered Web Application             |
| Domain       | Artificial Intelligence and Interview Preparation |
| Frontend     | React.js                                          |
| Backend      | Node.js and Express.js                            |
| Database     | MySQL 8                                           |
| AI Service   | Python and FastAPI                                |
| Developer    | Dhruv Temkar                                      |
| Programme    | MSc Artificial Intelligence & Machine Learning    |
| Institution  | CHRIST (Deemed to be University)                  |

---

## Author

**Dhruv Temkar**

MSc Artificial Intelligence & Machine Learning

Interested in Artificial Intelligence, Machine Learning, Full-Stack Development and building practical AI-powered applications.

- GitHub: [Dhruvtemkar29](https://github.com/Dhruvtemkar29)
- E-mail: temkardhruv29@gmail.com

---

## License

This project is developed for academic and learning purposes. Add an appropriate open-source license if you intend to distribute or reuse the project publicly.
