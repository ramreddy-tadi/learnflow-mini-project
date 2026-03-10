# LearnTrackYT

A production-ready YouTube Playlist Learning Tracker MERN Application enhanced with powerful AI capabilities to simplify, organize, and accelerate your learning experience.

---

## ✨ Comprehensive Feature List

LearnTrackYT goes beyond a simple bookmark manager. It is a full-fledged study application built to handle long courses spanning multiple videos.

### 📚 Advanced Course & Playlist Management
- **One-Click Playlist Import**: Fetch and load entire YouTube playlists instantly using a playlist ID (e.g., enter `demo-java` to load sample data without calling the YouTube API).
- **Interactive Progress Tracking**: Click on individual videos in your dashboard to toggle their completion status. Visual progress bars calculate the overall completion percentage of the course dynamically.
- **Jump Back In Module**: Never lose your place again. The application remembers exactly which video you were on and provides a dedicated "Resume Learning" button.
- **Playlist Organization**: Manage multiple courses simultaneously, with a dedicated view highlighting courses in progress vs. completed.

### 🤖 AI-Powered Learning Tools
- **Smart Video Summary**: Submit any educational YouTube video link to generate an instant, personalized study guide.
- **Concept Clarity & Quiz Generation**: Automatically extracts key concepts from video transcripts and generates practice quizzes to test your understanding immediately.
- **AI Doubt Solver (Grok Chat)**: An integrated conversational AI assistant ready to answer your questions and clarify doubts contextually while you watch the course material.

### 📈 Study Analytics & Behavioral Insights
- **Detailed Study Heatmap**: A GitHub-style contribution graph visualizing your daily learning activity, keeping you accountable and consistent.
- **Study Statistics Dashboard**: Track total learning hours, number of completed videos, and maintain your learning streaks.

### 📝 Integrated Study Utilities
- **Contextual Notes Section**: Take, save, and manage custom Markdown-supported notes locked to specific videos. Notes are saved automatically to the database.
- **Floating Mini Player**: Minimize the active video to a smaller, draggable player, allowing you to read notes or explore other courses without pausing the lecture.
- **Motivation Engine**: Curated motivational quotes dynamically displayed on your dashboard to keep your spirits high during long study sessions.

### 🎨 Seamless UI/UX Architecture
- **Theme Toggle System**: Instantly switch between custom-designed Dark and Light modes based on your visual preference.
- **Skeleton Loading States**: Beautiful placeholder UI components (Skeleton loaders) ensure a seamless transition and zero layout shift while fetching heavy playlist data.
- **Fully Responsive Design**: Tailored experiences for desktop, tablet, and mobile viewing.

---

## �️ Technology Stack

LearnTrackYT is built using the robust MERN stack, heavily utilizing modern libraries for an optimized user experience:

- **Frontend Core**: React 18, React Router DOM v7, Vite
- **Styling & UI**: TailwindCSS v4, Framer Motion (animations), Recharts (analytics graphs), Lucide React (icons)
- **State & Data Fetching**: Context API / Custom Hooks, Axios
- **Backend Infrastructure**: Node.js, Express.js (v5)
- **Database layer**: MongoDB with Mongoose (v9)
- **Security & Auth**: JWT (JSON Web Tokens), bcryptjs, Helmet, CORS
- **Mobile Capabilities**: Capacitor for compiling the React Web App into a native Android APK.

---

## 🚀 Quick Start (Local Setup)

The application is built to run effortlessly on your local machine.

### Prerequisites:
- Node.js installed (v18+ recommended)
- MongoDB installed locally or a MongoDB Atlas URI

### 1. Start the Backend Server (Port 5000)
Open a terminal and establish the backend API:
```powershell
cd "backend"
# Or using the absolute path: cd "E:\YT TRACK\backend"

npm install
npm start
```
*Expected Output: "MongoDB Connected" and "Server running on port 5000".*

### 2. Start the Frontend Development Server (Port 5173)
Open a **new** terminal, leaving the backend running:
```powershell
cd "frontend"
# Or using the absolute path: cd "E:\YT TRACK\frontend"

npm install
npm run dev
```
*The application should now be live at `http://localhost:5173`.*

---

## ⚠️ Troubleshooting Guide

- **Directory Mismatch**: If you see "Cannot find module" or "Command not found", verify that you are actually inside the `frontend` or `backend` folder respectively before running `npm install`.
- **Space in File Paths**: If your project folder contains spaces (e.g., `E:\YT TRACK`), always wrap the path in quotes (`cd "E:\YT TRACK\backend"`).
- **Environment Variables**: Make sure your `.env` file in the backend contains the `MONGO_URI` and a secret string for `JWT_SECRET`. Without these, the application cannot authenticate users or save progress.
- **Build Errors**: If `npm run build` fails during deployment testing, use `npm run dev` for local testing. The dev server contains all features.

---

## 📱 Cross-Platform Android Build

LearnTrackYT is configured with Capacitor to generate a native Android application directly from the web build.

To generate your APK, execute these commands inside the `frontend` directory:
```powershell
cd "frontend"
npm run build        # React must successfully build the production dist/ bundle
npx cap sync         # Syncs web assets to the native Android folder
npx cap open android # Opens Android Studio to compile the APK
```
*(Note: Requires Android Studio to be installed on your machine).*
