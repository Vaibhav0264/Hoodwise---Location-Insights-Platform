# HoodWise - Location Insights Platform

HoodWise is a platform for finding paying guests (PGs) and rental locations, designed for both students/users looking for accommodation and property owners looking to manage their listings. 

## Features
- **Frontend Exploration:** Clean, intuitive UI (Home, Explore, Details, and Compare).
- **Client & Admin Portals:** Custom dashboards for property owners (clients) and an administrative approval system.
- **RESTful API:** Robust Node.js API with scalable endpoints for users, properties, clients, and admin functionalities.
- **Authentication:** JWT and Google OAuth flow integration via Passport. 

## Project Architecture
This repository contains two main parts:
1. **Frontend:** Static HTML, Vanilla CSS, and JavaScript. 
2. **Backend:** Node.js + Express.js API connected to a MongoDB database.

---

## Getting Started

### Prerequisites
Before running the application, please make sure you have installed:
- [Node.js](https://nodejs.org/)
- [MongoDB](https://www.mongodb.com/) (Running locally on the default port `27017` or a remote cluster URL).

### Backend Setup
1. Open your terminal and navigate to the `backend` folder:
   ```bash
   cd backend
   ```
2. Install the necessary dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file in the root of the `backend` folder and add the following keys. (Do not upload this file to GitHub!):
   ```
   MONGO_URI=mongodb://localhost:27017/hoodwise
   JWT_SECRET=your_jwt_secret_here
   PORT=5000
   EMAIL_FROM=test@example.com
   EMAIL_PASS=your_email_password
   GOOGLE_CLIENT_ID=your_google_id
   GOOGLE_CLIENT_SECRET=your_google_secret
   ```
4. Start the backend server:
   ```bash
   npm start
   ```

### Frontend Setup
1. In a separate terminal window, open the `frontend` directory:
   ```bash
   cd frontend
   ```
2. Serve the frontend by using a live server extension or `npx`:
   ```bash
   npx serve -p 3000
   ```
3. Open `http://localhost:3000` in your browser. 

---

## License
MIT License
