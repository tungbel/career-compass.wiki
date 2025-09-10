# 🛠 Career Compass Architecture

This page documents the technical design, folder structure, and system components of the Career Compass web application.

## 🧱 Tech Stack

| Layer         | Technology                     |
|--------------|---------------------------------|
| Frontend      | React + Vite, Tailwind CSS     |
| Backend       | Firebase Functions (optional)  |
| Database      | Firebase Firestore             |
| AI Engine     | OpenAI API (LLM integration)   |
| Auth          | Firebase Authentication        |
| Hosting       | Vercel or Firebase Hosting     |
| Analytics     | Google Analytics or PostHog    |

---

## 📁 Folder Structure

```plaintext
career-compass/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   ├── pages/
│   ├── services/
│   ├── styles/
│   ├── utils/
│   ├── App.jsx
│   └── main.jsx
├── index.html
├── package.json
├── tailwind.config.js
├── vite.config.js
└── README.md
