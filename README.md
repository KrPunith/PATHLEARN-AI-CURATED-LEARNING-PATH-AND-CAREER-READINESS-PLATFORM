# 🚀 PathLearn – AI-Curated Learning Path & Career-Readiness Platform

### Learn Smarter. Practice Better. Build Your Career.

PathLearn is an AI-powered learning and career-readiness platform designed to help students and job seekers develop industry-relevant skills, prepare for interviews, and achieve their career goals through personalized learning experiences.

The platform integrates personalized learning roadmaps, AI-generated study materials, interactive quizzes, mock interviews, resume building, job discovery, and progress tracking into a single unified platform.

---

## 🌟 Key Features

### 1. 🎯 Personalized Learning Roadmaps
- AI-generated learning paths based on user interests and career goals.
- Customized roadmaps according to existing skill levels.
- Structured learning with step-by-step guidance.

### 2. 📚 Smart Notes & Quizzes
- AI-generated notes for different technical topics.
- Interactive quizzes to evaluate knowledge.
- Instant feedback to improve understanding.

### 3. 🤖 AI Mock Interviews
- AI-powered interview practice.
- Questions based on selected job roles and domains.
- Performance evaluation and feedback.

### 4. 📄 Resume Building
- Create professional resumes.
- Improve resume content for job applications.
- Support career preparation.

### 5. 💼 Job & Internship Discovery
- Explore job opportunities and internships.
- Discover relevant career opportunities.
- Find opportunities matching career interests.

### 6. 📊 Progress Tracking & Analytics
- Monitor learning progress.
- Track completed learning activities.
- Analyze performance and skill development.

### 7. 🏆 Digital Certificates
- Generate certificates for completed learning activities.
- QR-based certificate verification.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, TypeScript, Vite |
| Backend | Node.js, Express.js |
| Programming Languages | JavaScript, TypeScript |
| Database | PostgreSQL |
| ORM | Prisma |
| AI Integration | Google Gemini API, Claude API |
| Authentication | JWT, HTTP-only Cookies |
| Deployment | Vercel, Render |

---

## 🏗️ Project Architecture

```text
PathLearn/
│
├── client/                 # Frontend application
│
├── server/                 # Backend application
│
├── uploads/
│   └── certificates/       # Generated certificates
│
├── .env.example            # Environment variables template
├── .gitignore
├── README.md
└── vercel.json
```

---

## ⚙️ Installation & Setup

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- PostgreSQL
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/KrPunith/PATHLEARN-AI-CURATED-LEARNING-PATH-AND-CAREER-READINESS-PLATFORM.git
```

### 2. Navigate to the Project

```bash
cd PATHLEARN-AI-CURATED-LEARNING-PATH-AND-CAREER-READINESS-PLATFORM
```

### 3. Install Frontend Dependencies

```bash
cd client
npm install
```

### 4. Install Backend Dependencies

Open another terminal:

```bash
cd server
npm install
```

### 5. Configure Environment Variables

Create the required `.env` files using the provided `.env.example` files.

Configure the necessary values, including:

- Database connection URL
- JWT secret
- Gemini API key
- Claude API key (if used)
- Frontend URL
- Backend API URL

Never upload actual API keys, passwords, or secrets to GitHub.

### 6. Database Setup

Run the Prisma commands according to the project's configuration:

```bash
npx prisma generate
npx prisma migrate deploy
```

### 7. Run the Application

Start the backend:

```bash
npm run dev
```

Start the frontend from the client directory:

```bash
npm run dev
```

---

## 🎯 Project Objectives

- Provide personalized learning experiences using Artificial Intelligence.
- Simplify technical skill development through structured roadmaps.
- Improve interview preparation through AI-powered mock interviews.
- Help students and job seekers become industry-ready.
- Integrate learning, assessment, and career opportunities into one platform.

---

## 🔮 Future Enhancements

- Advanced AI-based career recommendations.
- More personalized learning analytics.
- Additional programming language support.
- Enhanced interview evaluation.
- Integration with
