# Health Monitoring App - Complete MERN Stack Application

A comprehensive health monitoring application built with MERN Stack (MongoDB, Express.js, React, Node.js) featuring 13 major feature categories for complete health management.

## 🚀 Features Overview

### 1. **Health Monitoring**
- BMI Calculator with history tracking
- Diet suggestions and meal planning
- Blood Pressure monitoring with trends
- Blood Sugar tracking with AI analysis
- Health Score calculation (0-100)
- Weekly and monthly health trends
- Predictive risk analysis

### 2. **Fitness Tracking**
- Step counter integration
- Multi-activity tracker (Running, Cycling, Swimming, Gym, Yoga, etc.)
- Calories burned tracking
- Distance tracking
- Workout history
- Flexible goal setting
- AI fitness coach recommendations
- Wearable device integration (Fitbit, Apple Watch, etc.)

### 3. **Smart Reminders**
- Water intake reminders
- Medicine/medication reminders
- Sleep reminders
- Meal time reminders
- Meditation reminders
- Appointment reminders
- Health checkup reminders
- Custom reminder scheduler

### 4. **Medical Assistance**
- Symptom checker tool
- AI-powered symptom analysis
- Health risk detection
- Doctor contact directory
- Nearby hospitals information
- Nearby pharmacies finder
- Telemedicine/video consultation integration
- Emergency ambulance contact

### 5. **Emergency Support**
- Emergency SOS button
- Live location sharing during emergencies
- Auto-alert to family members
- Fall detection (AI-powered)
- Crash detection
- Emergency medical card
- Emergency services directory

### 6. **Health Records Management**
- Digital medical report storage
- Prescription history
- Lab report uploads
- Vaccination records
- Health report PDF generation
- Secure doctor sharing access

### 7. **Family Management**
- Add and manage family members
- Track family health records
- Monitor family BMI, BP, and sugar levels
- Elderly health monitoring
- Child growth tracking
- Shared family alerts

### 8. **AI Smart Features**
- AI personal health assistant
- Personalized diet recommendations
- Personalized exercise plans
- Sleep quality suggestions
- Stress level detection
- Mood tracking with insights
- Smart daily health tips

### 9. **Nutrition Features**
- Food calorie scanner
- Meal planner
- Water intake goal tracking
- Nutrient tracking (proteins, carbs, fats)
- Weight gain/loss planner
- Dietary preference management

### 10. **Analytics & Reports**
- Weekly progress reports
- Monthly health summaries
- Interactive graphs and charts
- Goal achievement tracker
- Habit score calculation
- Predictive health analytics

### 11. **Security & Privacy**
- Fingerprint login authentication
- Face recognition unlock
- End-to-end encrypted health data
- Secure cloud backup
- Secure doctor data sharing
- Two-factor authentication

### 12. **Community & Engagement**
- Daily health challenges
- Step challenges with leaderboards
- Reward badges system
- Health streak tracking
- Community motivation board
- Social sharing features

### 13. **Advanced Future Features**
- AI medical report reader
- Voice assistant integration
- AR workout trainer
- Smartwatch synchronization
- Predictive disease alerts
- Preventive health engine

## 🛠 Tech Stack

### Backend
- **Node.js** & **Express.js** - Server framework
- **MongoDB** - NoSQL database
- **Mongoose** - Object modeling
- **JWT** - Authentication
- **bcryptjs** - Password encryption
- **Socket.IO** - Real-time notifications
- **Multer** - File uploads
- **CORS** - Cross-origin requests

### Frontend
- **React 18** - UI framework
- **React Router v6** - Navigation
- **Axios** - HTTP client
- **Recharts** - Data visualization
- **React Icons** - Icon library
- **React Toastify** - Notifications
- **Socket.IO Client** - Real-time updates
- **date-fns** - Date utilities

## 📁 Project Structure

```
health-app/
├── backend/
│   ├── config/
│   │   ├── database.js
│   │   └── jwt.js
│   ├── models/
│   │   ├── User.js
│   │   ├── HealthMetrics.js
│   │   ├── FitnessActivity.js
│   │   ├── MedicalRecord.js
│   │   ├── Reminder.js
│   │   ├── FamilyMember.js
│   │   ├── NutritionTracking.js
│   │   ├── EmergencySOS.js
│   │   └── HealthAnalytics.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── healthMetricsController.js
│   │   ├── fitnessController.js
│   │   ├── reminderController.js
│   │   ├── familyController.js
│   │   ├── emergencyController.js
│   │   ├── nutritionController.js
│   │   ├── medicalRecordController.js
│   │   └── analyticsController.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── healthMetricsRoutes.js
│   │   ├── fitnessRoutes.js
│   │   ├── reminderRoutes.js
│   │   ├── familyRoutes.js
│   │   ├── emergencyRoutes.js
│   │   ├── nutritionRoutes.js
│   │   ├── medicalRecordRoutes.js
│   │   └── analyticsRoutes.js
│   ├── middleware/
│   │   └── auth.js
│   ├── package.json
│   ├── .env.example
│   └── server.js
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   │   ├── AuthPages.js
│   │   │   ├── DashboardPage.js
│   │   │   ├── HealthMetricsPage.js
│   │   │   ├── FitnessPage.js
│   │   │   ├── RemindersPage.js
│   │   │   └── EmergencyPage.js
│   │   ├── services/
│   │   │   └── apiService.js
│   │   ├── context/
│   │   │   └── AuthContext.js
│   │   ├── styles/
│   │   │   ├── index.css
│   │   │   ├── auth.css
│   │   │   ├── dashboard.css
│   │   │   ├── health-metrics.css
│   │   │   ├── fitness.css
│   │   │   ├── reminders.css
│   │   │   └── emergency.css
│   │   ├── App.js
│   │   └── index.js
│   ├── public/
│   │   └── index.html
│   └── package.json
│
└── README.md
```

## 🚀 Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- npm or yarn

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/health-app
JWT_SECRET=your_jwt_secret_key_here
ENVIRONMENT=development
```

4. Start the server:
```bash
npm start
# or for development with auto-reload
npm run dev
```

The backend will run on `http://localhost:5000`

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file:
```env
REACT_APP_API_URL=http://localhost:5000/api
```

4. Start the development server:
```bash
npm start
```

The frontend will run on `http://localhost:3000`

## 📚 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login
- `GET /api/auth/profile` - Get user profile
- `PUT /api/auth/profile` - Update profile

### Health Metrics
- `POST /api/health-metrics/bmi` - Record BMI
- `GET /api/health-metrics/bmi-history` - Get BMI history
- `POST /api/health-metrics/blood-pressure` - Record blood pressure
- `GET /api/health-metrics/blood-pressure-history` - Get BP history
- `POST /api/health-metrics/blood-sugar` - Record blood sugar
- `GET /api/health-metrics/blood-sugar-history` - Get sugar history
- `GET /api/health-metrics/health-score` - Get health score

### Fitness
- `POST /api/fitness/activity` - Log fitness activity
- `POST /api/fitness/steps` - Record steps
- `GET /api/fitness/today-summary` - Get today's summary
- `POST /api/fitness/goals` - Set fitness goals

### Reminders
- `POST /api/reminders` - Create reminder
- `GET /api/reminders` - Get all reminders
- `PUT /api/reminders/:id` - Update reminder
- `DELETE /api/reminders/:id` - Delete reminder

### Family
- `POST /api/family/add-member` - Add family member
- `GET /api/family/members` - Get family members
- `GET /api/family/member/:memberId/health-data` - Get member health

### Emergency
- `POST /api/emergency/trigger-sos` - Trigger SOS
- `POST /api/emergency/cancel-sos` - Cancel SOS
- `GET /api/emergency/sos-status` - Get SOS status
- `PUT /api/emergency/emergency-card` - Update emergency card

### Nutrition
- `POST /api/nutrition/log-meal` - Log meal
- `POST /api/nutrition/log-water` - Log water intake
- `GET /api/nutrition/daily-summary` - Get nutrition summary

### Medical Records
- `POST /api/medical-records/upload-report` - Upload medical report
- `GET /api/medical-records/reports` - Get all reports
- `POST /api/medical-records/prescription` - Add prescription

### Analytics
- `GET /api/analytics/weekly-report` - Get weekly report
- `GET /api/analytics/monthly-summary` - Get monthly summary
- `GET /api/analytics/health-trends` - Get health trends
- `GET /api/analytics/goal-tracker` - Get goal tracker
- `GET /api/analytics/habit-score` - Get habit score

## 🔐 Authentication

The app uses JWT (JSON Web Tokens) for authentication:

1. User registers/login
2. Backend generates JWT token with 30-day expiry
3. Token stored in localStorage on frontend
4. Token sent in Authorization header for all protected requests
5. Backend validates token on each request

## 💾 Database Models

### User
- Personal information (name, email, phone)
- Health data (height, weight, blood type)
- Emergency contacts
- Security settings (fingerprint, face unlock)
- Notification preferences
- Daily health goals

### HealthMetrics
- BMI history with trends
- Blood pressure readings
- Blood sugar levels
- Sleep records
- Stress levels
- Mood tracking
- Oxygen saturation
- Calculated health score

### FitnessActivity
- Activity logs with type, duration, distance
- Calorie tracking
- Step counting
- Fitness goals (weekly/monthly)
- Streak tracking
- Wearable device integration

### MedicalRecord
- Digital reports storage
- Prescription history
- Lab reports
- Vaccination records
- Doctor consultations
- Document sharing access

### Reminder
- Customizable reminders by type
- Recurring reminder support
- Completion tracking
- Priority levels
- Notification preferences

### FamilyMember
- Family member relationships
- Permission management
- Health monitoring settings
- Emergency alerts

### NutritionTracking
- Meal logging with nutritional info
- Water intake tracking
- Meal plans
- Weight goals
- Dietary restrictions

### EmergencySOS
- SOS alert management
- Emergency contacts
- Medical card information
- Fall detection
- Nearby hospitals/pharmacies

### HealthAnalytics
- Weekly reports
- Monthly summaries
- Health score trends
- Goal tracking
- Habit scoring
- Risk analysis

## 🎨 UI/UX Features

- Gradient-based modern design
- Responsive layout for all devices
- Real-time data visualization
- Interactive charts and graphs
- Smooth transitions and animations
- Toast notifications for user feedback
- Tab-based navigation
- Card-based content layout

## 🔄 Real-time Features (Socket.IO)

- Reminder notifications
- Emergency SOS alerts
- Family health alerts
- Live health updates
- Instant notifications

## 📊 Data Visualization

- Line charts for BMI trends
- Blood pressure tracking charts
- Activity history graphs
- Calorie burn visualization
- Weekly progress reports
- Goal achievement tracking

## 🛡️ Security Features

- Password encryption with bcryptjs
- JWT token-based authentication
- Protected API routes
- Role-based access control for family
- Secure data sharing with expiration
- Encrypted health data storage
- Two-factor authentication support

## 🚀 Deployment

### Backend (Heroku/Railway)
```bash
# Create Procfile
web: node server.js

# Deploy
git push heroku main
```

### Frontend (Vercel/Netlify)
```bash
# Build
npm run build

# Deploy using Vercel CLI
vercel --prod
```

## 📱 Future Enhancements

- Mobile app using React Native
- Wearable device data sync
- Machine learning for predictions
- Voice assistant integration
- AR workout trainer
- AI medical report reader
- Video consultation feature
- Smart home integration
- Blockchain for medical records

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 📞 Support

For issues or questions, please create an issue or contact the development team.

## 👨‍💻 Development Team

Developed as a comprehensive health monitoring solution to empower users with complete health management tools.

---

**Made with ❤️ for better health monitoring**
