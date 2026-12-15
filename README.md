# HabitFlow – AI-Powered Daily Habit Tracker

HabitFlow is a full-stack habit tracking application designed to help users build consistent routines, monitor their daily progress, and understand their productivity through analytics and personalized insights.

The application combines habit management, progress tracking, visual analytics, and an intelligent insights engine in a single dashboard.

**Live Application:** https://habitracker-ai.netlify.app/  
**GitHub Repository:** https://github.com/jhansi-11-22/HabitFlow

---

## Overview

Building good habits requires consistency, but tracking progress and identifying patterns can be challenging.

HabitFlow addresses this by providing a centralized platform where users can:

- Create and manage personal habits.
- Track daily completion and maintain streaks.
- Monitor consistency through visual analytics.
- Identify productivity patterns.
- Receive insights based on their habit history.

## Key Features

### 1. User Authentication
- User registration and login.
- JWT-based authentication.
- Protected application routes.

### 2. Habit Management
- Create, view, update, and delete habits.
- Track daily habit completion.
- Calculate and monitor habit streaks.
- Streak Freeze capability.

### 3. Dashboard and Analytics
- Overview of habit progress.
- Weekly activity charts.
- Monthly momentum tracking.
- 90-day activity heatmap.
- Visual representation of consistency.

### 4. AI-Powered Insights
HabitFlow analyzes historical habit activity to generate useful insights, including:

- Consistency score.
- Best day detection.
- At-risk habit identification.
- Weekly momentum comparison.
- Habit overload detection.

These insights are computed from user habit data using application logic.

### 5. User Experience
- Modern dashboard interface.
- Dark mode support.
- Responsive interface.
- Interactive charts and visualizations.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite |
| Styling | Tailwind CSS |
| Charts | Recharts |
| Icons | Lucide React |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JSON Web Tokens (JWT) |
| Deployment | Netlify, Render |
| Database Hosting | MongoDB Atlas |

---

## Application Architecture

```text
              USER
                |
                v
       React Frontend (Vite)
          Hosted on Netlify
                |
                | HTTP Requests
                v
       Node.js + Express API
          Hosted on Render
                |
        +-------+--------+
        |       |        |
        v       v        v
     Auth    Habits   Analytics
        |       |        |
        +-------+--------+
                |
                v
          MongoDB Atlas
                |
                v
       Habit Data & User Data
```

---

## AI Insights Engine

The insights engine processes users' historical habit completion data to identify useful productivity patterns.

| Insight | Purpose |
|---|---|
| Consistency Score | Measures overall habit completion. |
| Best Day Detection | Identifies the most productive weekday. |
| At-Risk Habits | Highlights habits with less than 40% completion over the last 30 days. |
| Momentum Trends | Compares current and previous weekly performance. |
| Overload Detection | Identifies potential difficulty in maintaining too many habits. |

---

## Project Structure

```text
HabitFlow/
│
├── backend/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   ├── seed.js
│   └── package.json
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── api/
│   │   └── ...
│   ├── index.html
│   └── package.json
│
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

---

## Getting Started

Follow these instructions to run HabitFlow locally.

### Prerequisites

Make sure you have installed:

- Node.js and npm.
- MongoDB Community Server or a MongoDB Atlas account.
- Git.

### 1. Clone the Repository

```bash
git clone https://github.com/jhansi-11-22/HabitFlow.git
cd HabitFlow
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend` directory:

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/habitflow
JWT_SECRET=your_secure_secret
NODE_ENV=development
```

Replace the JWT secret with your own secure value.

Start the backend:

```bash
npm run dev
```

If your backend package does not define a development script, use:

```bash
node server.js
```

### 3. Seed Demo Data

In the backend directory, run:

```bash
node seed.js
```

The seed script creates demo data for application exploration.

**Demo Login**

- Email: `alex@demo.com`
- Password: `demo1234`

### 4. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
```

Create a frontend `.env` file:

```env
VITE_API_URL=http://localhost:5000/api
```

Start the frontend:

```bash
npm run dev
```

Open the local URL displayed in your terminal to access HabitFlow.

---

## Deployment

HabitFlow is deployed using the following services:

| Component | Hosting Platform |
|---|---|
| Frontend | Netlify |
| Backend API | Render |
| Database | MongoDB Atlas |

The frontend communicates with the deployed backend through the configured API URL.

---

## API Endpoints

Some of the primary API endpoints include:

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Authenticate a user |
| GET | `/api/habits` | Retrieve user habits |
| POST | `/api/habits/:id/complete` | Toggle today's completion |
| GET | `/api/analytics/summary` | Retrieve analytics summary |
| GET | `/api/ai/suggestions` | Retrieve habit insights |

---

## Future Improvements

- More detailed habit performance reports.
- Enhanced personalized recommendations.
- Additional data visualization options.
- Improved notification and reminder features.
- Expanded user customization.

---

## Project Purpose

HabitFlow was developed to explore full-stack application development, database integration, authentication, data visualization, and insight generation through real-world application logic.

It demonstrates the integration of frontend development, backend API design, database management, and deployment into one complete application.

---

**Developed with dedication and ❤️.**
