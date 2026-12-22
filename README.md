# 🚀 AI Interview Preparation Platform

An AI-powered full-stack web application designed to help candidates prepare for job interviews through personalized interview reports, skill gap analysis, structured preparation plans, and tailored resume generation.

Built using the MERN Stack, Google Gemini AI, and Puppeteer.

![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Gemini AI](https://img.shields.io/badge/Gemini_AI-4285F4?logo=google&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?logo=render&logoColor=black)

## 🌐 Live Demo

| Service          | Link                                                                                      |
| ---------------- | ----------------------------------------------------------------------------------------- |
| Live Application | [Launch Application](https://ai-interview-preparation-platform-silk.vercel.app)           |
| Backend API      | [Render API](https://ai-interview-preparation-platform-vq1q.onrender.com)                 |
| Source Code      | [GitHub Repository](https://github.com/akshitofficials/AI-Interview-Preparation-Platform) |

> The backend is hosted on Render's free tier. The first request after a period of inactivity may take longer due to cold starts.

## 📖 Overview

Preparing for interviews can be challenging when candidates are unsure about their technical skills, job requirements, and preparation strategy.

This platform uses artificial intelligence to analyze job descriptions, resumes, and candidate self-descriptions to generate personalized interview preparation resources.

The application provides an AI-generated job match score, relevant interview questions, suggested answers, skill gap analysis, and a structured preparation roadmap.

## ✨ Key Features

### 🔐 Authentication

- User registration, login, and logout
- JWT-based authentication
- HTTP-only authentication cookies
- Password hashing using bcryptjs
- Protected routes

### 🤖 AI-Powered Interview Preparation

- Job description analysis
- Optional resume PDF upload
- Candidate self-description analysis
- AI-generated job match score
- Technical interview questions
- Behavioral interview questions
- Suggested answers and interviewer intentions

### 📊 Skill Gap Analysis

- Identification of missing or weak skills
- Skill gap severity levels
- Personalized preparation recommendations
- Structured day-wise preparation roadmap

### 📄 Resume Generation

- AI-generated tailored resumes
- Job-specific resume content
- ATS-oriented resume formatting
- PDF generation using Puppeteer
- Downloadable resume files

### 🗂️ Interview History

- Access previously generated interview reports
- Persistent data storage using MongoDB
- User-specific interview preparation history

### 🎨 User Interface

- Responsive dark-themed design
- Interactive interview reports
- Organized preparation dashboard
- Loading states during AI generation

## 🛠️ Technology Stack

| Category          | Technologies                     |
| ----------------- | -------------------------------- |
| Frontend          | React.js, Vite, SCSS             |
| Backend           | Node.js, Express.js              |
| Database          | MongoDB Atlas, Mongoose          |
| Authentication    | JWT, bcryptjs, HTTP-only Cookies |
| AI Integration    | Google Gemini API                |
| PDF Generation    | Puppeteer                        |
| PDF Processing    | PDF Parse                        |
| File Upload       | Multer                           |
| Validation        | Zod                              |
| API Communication | Axios                            |
| Routing           | React Router                     |
| Version Control   | Git, GitHub                      |
| Frontend Hosting  | Vercel                           |
| Backend Hosting   | Render                           |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[User] --> B[React Frontend - Vercel]
    B --> C[Vercel API Rewrites]
    C --> D[Express Backend - Render]
    D --> E[JWT Authentication]
    D --> F[MongoDB Atlas]
    D --> G[Google Gemini AI]
    D --> H[PDF Processing]
    G --> D
    H --> I[Puppeteer PDF Generation]
    I --> D
    D --> C
    C --> B
```

## 🧠 How It Works

1. Register or log in to your account.
2. Enter your target job description.
3. Upload a resume or provide a quick self-description.
4. The backend processes the submitted information.
5. Gemini AI generates a structured interview preparation report.
6. Review the job match score, interview questions, and suggested answers.
7. Identify skill gaps and follow the personalized preparation roadmap.
8. Generate and download a tailored resume PDF.
9. Access previously generated reports from the dashboard.

## 📂 Project Structure

```text
AI-Interview-Preparation-Platform/
│
├── Backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middlewares/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   └── app.js
│   ├── .env.example
│   ├── package.json
│   └── server.js
│
├── Frontend/
│   ├── public/
│   ├── src/
│   │   ├── features/
│   │   │   ├── auth/
│   │   │   └── interview/
│   │   ├── style/
│   │   ├── App.jsx
│   │   └── app.routes.jsx
│   ├── package.json
│   └── vercel.json
│
├── .gitignore
└── README.md
```

## ⚙️ Getting Started

### Prerequisites

Make sure you have the following installed or configured:

- Node.js and npm
- Git
- MongoDB database or MongoDB Atlas account
- Google Gemini API key
- Compatible Chrome browser for Puppeteer

### 1. Clone the Repository

```bash
git clone https://github.com/akshitofficials/AI-Interview-Preparation-Platform.git

cd AI-Interview-Preparation-Platform
```

### 2. Backend Setup

```bash
cd Backend
npm install
```

Create a `.env` file inside the `Backend` directory using `.env.example` as a reference.

```env
PORT=3000
NODE_ENV=development
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_jwt_secret
GOOGLE_GENAI_API_KEY=your_gemini_api_key
FRONTEND_URL=http://localhost:5173
```

If Puppeteer requires a custom Chrome executable, configure:

```env
CHROME_EXECUTABLE_PATH=your_chrome_executable_path
```

Start the backend development server:

```bash
npm run dev
```

### 3. Frontend Setup

Open a new terminal from the project root:

```bash
cd Frontend
npm install
npm run dev
```

## 🌍 Local Development

| Service  | URL                   |
| -------- | --------------------- |
| Frontend | http://localhost:5173 |
| Backend  | http://localhost:3000 |

During local development, Vite proxies API requests to the Express backend.

## 📦 Production Build

To generate an optimized frontend production build:

```bash
cd Frontend
npm run build
```

The generated production files are available in the `dist` directory.

## ☁️ Deployment

The application is deployed using cloud-based hosting services.

| Component   | Platform          |
| ----------- | ----------------- |
| Frontend    | Vercel            |
| Backend     | Render            |
| Database    | MongoDB Atlas     |
| AI Service  | Google Gemini API |
| Source Code | GitHub            |

### Frontend Deployment

- Vite production build
- Vercel hosting
- API rewrites for backend communication
- Client-side routing support

### Backend Deployment

- Node.js and Express.js server
- Render web service
- Environment-based configuration
- MongoDB Atlas integration
- Puppeteer browser configuration

## 🔒 Security

The application includes:

- JWT-based authentication
- HTTP-only authentication cookies
- Password hashing
- Protected API routes
- Environment-based secret management
- AI response schema validation

Never commit `.env` files, API keys, database credentials, or authentication secrets to the repository.

## ⚠️ Important Notes

- Gemini API availability may affect AI-generated responses.
- Temporary AI service overload can cause HTTP 503 errors.
- Render free-tier services may experience cold starts.
- Resume PDF generation requires a compatible Puppeteer browser configuration.
- AI-generated match scores are estimates, not official recruitment assessments.
- AI-generated resumes and answers should be reviewed before professional use.

## 🔮 Future Enhancements

- AI-powered interactive mock interviews
- Voice-based interview practice
- Interview performance tracking
- Multiple resume templates
- AI model fallback mechanism
- Improved retry and error handling
- API rate limiting
- Automated testing
- Enhanced accessibility and security

## 👨‍💻 Author

**Akshit Aggarwal**

MERN Stack Developer | Full-Stack Development Enthusiast

- GitHub: [@akshitofficials](https://github.com/akshitofficials)
- Live Project: [AI Interview Preparation Platform](https://ai-interview-preparation-platform-silk.vercel.app)

---

⭐ If you find this project useful, consider giving it a star!

Built with React, Node.js, Express.js, MongoDB, and Google Gemini AI.
