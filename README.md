# 🚀 AI Interview Preparation Platform

An AI-powered full-stack web application that helps candidates prepare for job interviews through personalized interview reports, skill gap analysis, preparation plans, and AI-generated resumes.

Built using the MERN stack, Google Gemini AI, and Puppeteer.

## ✨ Features

- User registration, login, and logout
- JWT-based authentication and protected routes
- Optional resume PDF upload
- Self-description-based interview preparation
- AI-powered job match score
- Technical and behavioral interview questions
- Suggested answers and interviewer intentions
- Skill gap analysis with severity levels
- Personalized day-wise preparation plan
- ATS-friendly resume PDF generation
- Interview report history
- Responsive dark-themed user interface

## 🛠️ Tech Stack

| Category          | Technologies           |
| ----------------- | ---------------------- |
| Frontend          | React.js, Vite, SCSS   |
| Backend           | Node.js, Express.js    |
| Database          | MongoDB, Mongoose      |
| Authentication    | JWT, bcryptjs, Cookies |
| AI Integration    | Google Gemini API      |
| PDF Processing    | Puppeteer, PDF Parse   |
| File Upload       | Multer                 |
| Validation        | Zod                    |
| API Communication | Axios                  |
| Routing           | React Router           |

## 📂 Project Structure

```text
AI-Interview-Preparation-Platform/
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
├── Frontend/
│   ├── public/
│   ├── src/
│   │   ├── features/
│   │   │   ├── auth/
│   │   │   └── interview/
│   │   ├── style/
│   │   ├── App.jsx
│   │   └── app.routes.jsx
│   └── package.json
├── .gitignore
└── README.md
```

## ⚙️ Getting Started

### Prerequisites

- Node.js and npm
- MongoDB database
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

Create a `.env` file inside the Backend directory:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GOOGLE_GENAI_API_KEY=your_gemini_api_key
```

Start the backend server:

```bash
npm run dev
```

### 3. Frontend Setup

Open a new terminal:

```bash
cd Frontend
npm install
npm run dev
```

## 🌐 Local Development

- Frontend: http://localhost:5173
- Backend: http://localhost:3000

## 🧠 How It Works

1. Register or log in to your account.
2. Enter your target job description.
3. Upload your resume or provide a quick self-description.
4. Generate an AI-powered interview report.
5. Review your match score, interview questions, and skill gaps.
6. Follow your personalized preparation plan.
7. Generate and download a tailored resume PDF.

## 🔮 Future Enhancements

- AI-powered mock interviews
- Voice-based interview practice
- Interview performance tracking
- Multiple resume templates
- Improved error handling and security
- Cloud deployment

## ⚠️ Important Notes

- Gemini API availability may affect AI-generated responses.
- Resume PDF generation requires a compatible Puppeteer browser configuration.
- AI-generated content should be reviewed before professional use.
- Never commit environment variables or API keys to the repository.

## 👨‍💻 Author

**Akshit Aggarwal**

GitHub: [@akshitofficials](https://github.com/akshitofficials)

---

⭐ If you find this project useful, consider giving it a star!
