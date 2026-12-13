🏙️ SmartNagar – Smart Civic Complaint Portal

A Bilingual (Hindi & English) Platform for Smarter Civic Complaint Management

<p align="center">🚀 Live Demo: "SmartNagar – Visit Live Website" (https://smartnagar-8xcv.onrender.com)

💻 GitHub Repository: "View Source Code" (https://github.com/Kumkum2301/SmartNagar)

</p>---

📌 About the Project

SmartNagar is a smart civic-complaint portal designed to connect citizens with municipal teams through a digital platform.

Citizens can report civic issues by uploading photos and sharing their location, receive rule-based category and severity suggestions, generate Hindi complaint drafts, and track complaint progress.

The platform also provides role-based dashboards for department teams, municipal authorities, and administrators to manage complaints, analyze hotspots, and prioritize public-safety concerns.

✨ Key Features

- 🌐 Hindi and English language support
- 📸 Photo-based civic complaint submission
- 📍 Location-based complaint reporting
- 🤖 Rule-based complaint category and severity suggestions
- 📝 Automatic Hindi complaint draft generation
- 📊 Role-based dashboards and analytics
- 🗺️ Complaint hotspot mapping
- 🌦️ Locally selected weather-risk prioritization
- 🔄 Complaint status tracking and resolution updates
- 🔍 Similar unresolved complaint suggestions

🛠️ Technology Stack

Frontend

- React 19
- TypeScript
- Vite
- Tailwind CSS
- Leaflet

Backend

- Node.js
- Express 4

Database

- SQLite
- sql.js (WebAssembly)

Machine Learning

- MobileNetV2
- TensorFlow
- OpenCV
- Python
- TF-IDF / Logistic Regression

🏗️ System Architecture

SmartNagar follows a role-based Single Page Application (SPA) architecture.

- React and Vite power the frontend.
- Express handles API requests and serves the application.
- SQLite stores users, departments, complaints, locations, and resolution history.
- Local ML inference supports experimental image classification.
- Rule-based logic handles complaint diagnosis and priority scoring.

🚀 Getting Started

Requirements: Node.js 24 and npm.

1. Clone the repository

git clone https://github.com/Kumkum2301/SmartNagar.git
cd SmartNagar

2. Install dependencies

npm install

3. Configure environment variables

if (-not (Test-Path .env.local)) {
  Copy-Item .env.example .env.local
}

Set the required demo passwords in ".env.local".

4. Start the development server

npm run dev

For local image classification:

python -m pip install -r ml/image-requirements.txt

The application runs at:

"http://localhost:3000"

📡 API Overview

Endpoint| Purpose
POST /api/auth/register| Citizen registration
POST /api/auth/login| User authentication
POST /api/ai/diagnose| Complaint diagnosis
GET /api/complaints| View permitted complaints
POST /api/complaints| Submit a complaint
PATCH /api/complaints/:id/status| Update complaint status
GET /api/analytics/summary| Municipal analytics

🧪 Testing & Build

npm run lint
npm run build
npm start

☁️ Deployment

SmartNagar is deployed on Render.

Live Application: https://smartnagar-8xcv.onrender.com

The repository includes a "render.yaml" Blueprint for deployment. Persistent disk storage is recommended for SQLite data.

⚠️ Security & Limitations

- Authentication is currently demo-only.
- Passwords are stored as plain text in this build.
- Bearer tokens are user IDs.
- Live weather data is not fetched.
- Image classification is experimental and may not generalize to real citizen photos.
- Do not use this build with real citizens or sensitive data until the security limitations are addressed.

📚 Documentation

For more technical details, refer to:

- "TECHNICAL_ARCHITECTURE.md"
- "MODEL_TRAINING.md"
- "TESTING_REPORT.md"
- "ml/README.md"

👩‍💻 Project Information

Detail| Information
Project Name| SmartNagar
Project Type| Hackathon Project
Development| Collaborative Team Project
Deployment| Render

📄 License

This repository currently does not include a LICENSE file. No reuse or redistribution rights are granted by this README.

---

⭐ If you find this project interesting, don't forget to star the repository!

Built with ❤️ as a Hackathon Project.
