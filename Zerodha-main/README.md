# TradeSim - Zerodha Stack Trading Platform

A full-stack stock trading platform  built with the MERN stack. This project replicates the core features of Zerodha's trading dashboard, including live-style holdings, positions tracking, and a landing page with signup flow.

## Tech Stack

- **Frontend (Landing Page):** React, React Router, Bootstrap
- **Dashboard:** React, Recharts/Chart.js for data visualization
- **Backend:** Node.js, Express.js
- **Database:** MongoDB (Atlas)
- **Other:** Mongoose, dotenv, CORS

## Project Structure
Zerodha-main/
├── backend/ # Express + MongoDB API
├── dashboard/ # Trading dashboard (React)
└── frontend/ # Landing page + signup (React)
## Features

- Trading dashboard showing holdings, positions, and equity summary
- Doughnut chart visualization of portfolio distribution
- Watchlist with live-style stock price display
- Landing page with Signup, About, Product, Pricing, and Support pages
- RESTful API connected to MongoDB Atlas for persistent data storage

## Screenshots

### Dashboard
![Dashboard](screenshots/dashboard.png)

### Positions & Portfolio Chart
![Positions](screenshots/positions.png)

### Signup Page
![Signup](screenshots/signup.png)

### Pricing Page
![Pricing](screenshots/pricing.png)

### Support Portal
![Support](screenshots/support.png)

## Getting Started (Run Locally)

### Prerequisites
- Node.js (v18 or v20 recommended)
- MongoDB Atlas account (free tier) or local MongoDB

### 1. Clone the repo
```bash
git clone https://github.com/SayaliPote/Zerodha.git
cd Zerodha
```
MONGO_URL=your_mongodb_connection_string

### 2. Backend Setup
```bash
cd backend
npm install
```
Create a `.env` file in the `backend` folder:

Run the backend:
```bash
npm start
```

### 3. Dashboard Setup
```bash
cd dashboard
npm install
npm start
```
Runs on `http://localhost:3000`

### 4. Frontend Setup
```bash
cd frontend
npm install
npm start
```
Runs on `http://localhost:3001` (set PORT env variable to avoid conflict with dashboard)

## Notes

This project was built as a learning exercise to understand full-stack development, REST APIs, and MongoDB integration. It is not affiliated with Zerodha Broking Ltd.

## Author

Sayali Pote