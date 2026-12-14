# Nutri-Track — Nutrition & Fitness Platform

<p align="center">
  <img src="https://img.shields.io/badge/React-18-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express"/>
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB"/>
</p>

A full-stack nutrition and fitness platform that helps users understand their health numbers, explore diet plans, read health articles, and keep personal notes.

> **Note:** a hosted demo is not currently available. Run the project locally with the setup below.

## Features

- **BMI calculator** with live category feedback
- **Diet plans** for weight loss, weight gain, and keto
- **Health news and articles**
- **JWT authentication** — register and log in with hashed passwords
- **Personal notes** — create, edit, and delete notes per user
- **Reviews and testimonials**
- Responsive React UI built with Bootstrap 5

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React 18, React Router 7, Bootstrap 5, Axios |
| Backend | Node.js, Express, JWT, bcryptjs, express-validator |
| Database | MongoDB + Mongoose |
| Deployment | Vercel (serverless API + React build) |

## Getting Started

### 1. Backend API

```bash
cd api
npm install
```

Create `api/.env`:

```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_strong_random_secret
PORT=5000
FRONTEND_URL=http://localhost:3000
```

Run the API:

```bash
npm run dev
```

The API runs at [http://localhost:5000](http://localhost:5000). A health check is available at `/api`.

### 2. Frontend

From the project root:

```bash
npm install
```

Create `.env`:

```env
REACT_APP_API_URL=http://localhost:5000
REACT_APP_NEWS_API=your_newsapi_org_key
```

Start the React app:

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000).

## Project Structure

```text
api/
├── models/        # Mongoose models (User, Note)
├── routes/        # auth, notes, news
├── middleware/    # JWT authentication
└── index.js       # Express app / serverless entry

src/
├── component/     # pages and UI components
├── context/       # notes state
└── images/        # static assets
```

## API Routes

| Method | Route | Description |
| --- | --- | --- |
| `POST` | `/api/auth/createuser` | Register a user |
| `POST` | `/api/auth/login` | Log in and receive a JWT |
| `POST` | `/api/auth/getuser` | Get the authenticated user |
| `GET` | `/api/note/fetchallnotes` | Fetch all notes for the user |
| `POST` | `/api/note/addnote` | Create a note |
| `PUT` | `/api/note/updatenote/:id` | Update a note |
| `DELETE` | `/api/note/deletenote/:id` | Delete a note |
| `GET` | `/api/news` | Fetch health news |

> Note: the news feature may require a valid NewsAPI key in `REACT_APP_NEWS_API`.
