# HabitFlow – AI-Powered Daily Habit Tracker

HabitFlow is a full-stack habit tracking application designed to help users build consistent routines, monitor their daily progress, and understand their productivity through data-driven insights.

It provides a centralized dashboard for managing habits, tracking completion streaks, visualizing activity, and identifying patterns in personal productivity.

**Live Demo:** https://habitracker-ai.netlify.app/

## Features

- **User Authentication:** Secure registration and login using JWT authentication.
- **Habit Management:** Create, view, update, and delete personal habits.
- **Daily Tracking:** Mark habits as completed and monitor daily progress.
- **Streak Tracking:** Calculate consecutive completion streaks with Streak Freeze functionality.
- **Dashboard:** View an overview of habit activity and progress.
- **Analytics:** Explore weekly charts, monthly momentum, and a 90-day activity heatmap.
- **Smart Insights:** Generate personalized insights from historical habit data.
- **Dark Mode:** Switch between light and dark themes.
- **Responsive UI:** Access the application across different screen sizes.

## Technology Stack

| Layer | Technologies |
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

## Application Architecture

```text
          User
           |
           v
    React Frontend
       (Netlify)
           |
           | REST API Requests
           v
    Node.js + Express
        (Render)
           |
     +-----+------+
     |            |
     v            v
 Authentication  Application
                 Logic
                    |
                    v
                MongoDB
              (Atlas)
```

## Smart Insights

HabitFlow includes an insights engine that evaluates historical habit completion data to provide useful productivity information.

| Insight | Description |
|---|---|
| Consistency Score | Measures overall habit completion. |
| Best Day Detection | Identifies the most productive day of the week. |
| At-Risk Habits | Highlights habits with low completion rates over the last 30 days. |
| Momentum Trends | Compares current and previous weekly performance. |
| Overload Detection | Identifies potential difficulties in maintaining multiple habits. |

These insights are generated using application logic and historical habit data.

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
│   ├── index.html
│   └── package.json
│
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

## Getting Started

Follow these instructions to run HabitFlow locally.

### Prerequisites

- Node.js and npm
- MongoDB Community Server or MongoDB Atlas
- Git

### 1. Clone the Project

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

Replace the database URI and JWT secret with your own configuration.

Start the backend:

```bash
npm run dev
```

If a development script is not configured, run:

```bash
node server.js
```

### 3. Frontend Setup

Open a new terminal:

```bash
cd frontend
npm install
```

Create a `.env` file inside the `frontend` directory:

```env
VITE_API_URL=http://localhost:5000/api
```

Start the frontend:

```bash
npm run dev
```

Open the local development URL displayed in the terminal.

### 4. Demo Account

The project includes seed data for exploring the application.

| Field | Value |
|---|---|
| Email | alex@demo.com |
| Password | demo1234 |

Run the seed script from the backend directory if the demo data has not been created:

```bash
node seed.js
```

## API Endpoints

The following are the primary API endpoints:

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Authenticate a user |
| GET | `/api/habits` | Retrieve user habits |
| POST | `/api/habits/:id/complete` | Toggle today's habit completion |
| GET | `/api/analytics/summary` | Retrieve habit analytics |
| GET | `/api/ai/suggestions` | Retrieve generated insights |

## Deployment

HabitFlow is deployed using the following services:

- **Frontend:** Netlify
- **Backend:** Render
- **Database:** MongoDB Atlas

The deployed frontend communicates with the backend through the configured `VITE_API_URL` environment variable.

## Security

- JWT-based authentication.
- Protected backend routes.
- Environment variables for sensitive configuration.
- `.env` files excluded from version control.

Never commit database credentials, JWT secrets, or other sensitive configuration to the repository.

## Future Enhancements

- Advanced habit performance reports.
- More personalized recommendations.
- Customizable reminders and notifications.
- Additional analytics and visualization options.

---

**HabitFlow** – Building better habits through consistency and insights.
