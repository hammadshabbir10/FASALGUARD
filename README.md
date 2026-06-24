# FasalGuard - Crop Prediction & Climate Analysis System

A comprehensive AI-powered agricultural platform for crop prediction, weather analysis, and historical climate trends visualization. This project aims to bridge the gap between advanced deep learning technologies and practical farming.

## Table of Contents
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Running the Project](#running-the-project)
- [Project Structure](#project-structure)
- [Environment Variables](#environment-variables)
- [Troubleshooting](#troubleshooting)

---

## Features

### Core Modules

**1. AI Crop & Climate Prediction Module**
- ML-powered predictions using LSTM & GRU models.
- Analyzes past climate trends (2013-2023) alongside live weather data.
- Provides highly accurate crop yield predictions to help farmers mitigate environmental risks.

**2. Comprehensive Soil Analysis Module**
- A dedicated interface for evaluating critical soil metrics: field pH, Nitrogen, Phosphorus, and Potassium (NPK).
- Processes metrics to recommend tailored fertilizer usage and ideal crop selections.
- Ensures sustainable, long-term soil health.

**3. Live Satellite Imagery & Actionable Intelligence**
- Farmers can pin live coordinates to fetch real-time satellite imagery of their specific fields.
- Processes geospatial data using powerful ML models, including XGBoost.
- Generates precise irrigation plans and overall crop health assessments.

**4. Weather Integration**
- Real-time data from OpenWeatherMap API covering 6 Pakistani cities (Lahore, Multan, Faisalabad, Bahawalpur, Gujrat, Sargodha).
- 7-day forecast including temperature, humidity, wind speed, and rainfall.

**5. Multilingual Voice Assistant**
- Integrated an intelligent voice assistant designed for true accessibility.
- Capable of reading complex analytical reports aloud in various local languages so farmers can easily understand the data without needing technical literacy.

**6. Actionable Recommendations**
- The system translates raw data (from soil, climate, and satellites) into direct, actionable advice.
- Provides optimized fertilizer usage advice, customized irrigation schedules, and alerts for mitigating environmental risks.

**7. Management and Security**
- **Admin Dashboard**: Centralized, secure hub for user management (approve/reject/delete), feedback tracking, and system analytics.
- **Security Architecture**: Implemented strict JWT (JSON Web Tokens) and Google Auth to guarantee data privacy and secure authorization.
- **Email Notifications**: Automated email system for user actions using Nodemailer.

---

## Tech Stack

### Frontend
- React 19.2.0
- Framer Motion (Animations)
- Lucide React (Icons)
- React Router (Navigation)

### Backend
- Node.js & Express.js
- MongoDB Atlas (Database)
- JWT (Authentication)
- Nodemailer (Email Service)
- Axios (HTTP Requests)

### Machine Learning
- Python with Flask
- TensorFlow/Keras (LSTM & GRU Models)
- XGBoost
- NumPy & Pandas
- Scikit-learn

---

## Prerequisites

Before you begin, ensure you have the following installed:
1. Node.js (v16 or higher)
2. Python (v3.8 or higher)
3. Git
4. MongoDB Atlas Account
5. OpenWeather API Key

---

## Installation & Setup

### Step 1: Clone the Repository
```bash
git clone https://github.com/hammadshabbir10/FASALGUARD.git
cd FASALGUARD
```

### Step 2: Install Frontend Dependencies
```bash
npm install
```

### Step 3: Install Backend Dependencies
```bash
cd backend
npm install
```

### Step 4: Set Up Python ML Service
```bash
cd backend/ml_service
pip install -r requirements.txt
```

### Step 5: Configure Environment Variables
Create a `config.env` file in the `backend` folder:
```env
# MongoDB Connection
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/fasalguard?retryWrites=true&w=majority

# JWT Secret
JWT_SECRET=your_super_secret_jwt_key_here

# Email Configuration (Gmail)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-app-specific-password

# OpenWeather API
OPENWEATHER_API_KEY=your_openweather_api_key_here

# Server Configuration
PORT=5000
NODE_ENV=development

# Frontend URL
FRONTEND_URL=http://localhost:3000
```

### Step 6: Set Up MongoDB Atlas
1. Go to MongoDB Atlas and create a new cluster.
2. Create a database user.
3. Whitelist your IP address.
4. Get your connection string and add it to `MONGODB_URI` in `config.env`.

---

## Running the Project

### Option 1: Run Everything Separately

**Terminal 1 - Frontend:**
```bash
npm start
```

**Terminal 2 - Backend:**
```bash
cd backend
node server.js
```

**Terminal 3 - Python ML Service:**
```bash
cd backend/ml_service
python app.py
```

### Option 2: Use Batch Scripts (Windows)
```bash
start-dev.bat
```

---

## Project Structure

```
FasalGuard/
├── public/                      # Static files
├── src/                         # React frontend
│   ├── HomePage.js             # Landing page
│   ├── CropPredictionPage.js   # Main prediction interface
│   ├── PastTrends.js           # Historical data visualization
│   ├── PredictionResults.js    # Results display
│   ├── AdminDashboard.js       # Admin panel
│   ├── FasalGuardAuth.js       # Authentication
│   └── App.js                  # Main app component
├── backend/
│   ├── server.js               # Express server entry point
│   ├── config.env              # Environment variables
│   ├── controllers/            # Request handlers
│   ├── models/                 # MongoDB schemas
│   ├── routes/                 # API routes
│   ├── middleware/             # Custom middleware
│   ├── ml_models/              # Trained ML models (.h5 files)
│   └── ml_service/             # Python Flask service
│       ├── app.py
│       ├── model_predictor.py
│       └── requirements.txt
├── package.json
└── README.md
```

---

## Troubleshooting

### 1. MongoDB Connection Failed
Check your MongoDB Atlas credentials, verify IP whitelist settings, and ensure the connection string format is correct.

### 2. Port Already in Use
If port 5000 is in use, change the port in `config.env` to 5001 or kill the running process.

### 3. ML Service Not Starting
Ensure all Python dependencies are installed. Run `pip install tensorflow numpy pandas flask xgboost` in the ml_service directory.

### 4. Email Not Sending
Use an App-specific password for Gmail, not your regular password.

---

## Creating Admin Account

After setting up MongoDB, create an admin account:
```bash
cd backend/scripts
node createAdminUser.js
```
Follow the prompts to set admin credentials.

---

## Contributing
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

---

## License
This project is licensed under the MIT License - see the LICENSE file for details.