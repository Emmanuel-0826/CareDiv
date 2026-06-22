# CareDiv - Healthcare Technology Platform

![CareDiv](public/logo.png)

A modern healthcare management web application that connects patients and doctors, enabling medication tracking, appointment scheduling, and seamless communication.

---

## 🏥 Overview

CareDiv helps patients stay on top of their medication schedules while giving doctors the tools to monitor patient adherence and manage appointments efficiently. Built with React, the platform offers a clean, intuitive interface for both patients and healthcare providers.

---

## ✨ Features

### 🔐 Authentication
- **Dual Signup**: Separate registration flows for patients and doctors
- **Document Upload**: Doctors upload medical licenses; patients upload doctor reports
- **Password Recovery**: Forgot password sends default password via email
- **Role-Based Access**: Protected routes for patients and doctors

### 👤 Patient Features
- **Medication Management**: Add medications with dosage, frequency, and start time
- **Daily Tracking**: Visual medication tracker with take/skip functionality
- **Adherence Logs**: Complete history of medication intake with timestamps
- **Appointment Booking**: View available doctors and book consultations
- **Doctor Chat**: Real-time messaging with assigned doctors
- **Dashboard**: Stats overview (active meds, adherence rate, skipped doses)

### 🩺 Doctor Features
- **Patient Records**: View assigned patients' medical history and reports
- **Adherence Monitoring**: Track patient medication consistency
- **FIFO Appointment Queue**: Manage patient appointments in order
- **Availability Toggle**: Switch between available and fully booked status
- **Patient Communication**: Chat with assigned patients
- **Dashboard**: Overview of assigned patients and queue status

---

## 🛠 Tech Stack

| Technology | Purpose |
|------------|---------|
| **React 18** | Frontend framework |
| **React Router 6** | Client-side routing |
| **Context API** | State management |
| **CSS3** | Styling (no external libraries) |
| **Mock Data** | Simulated backend (ready for API integration) |

---

## 📁 Project Structure
Frontend/
├── public/
│ ├── index.html
│ └── logo.png
├── src/
│ ├── components/
│ │ ├── auth/
│ │ │ ├── Login.jsx
│ │ │ ├── Signup.jsx
│ │ │ ├── ForgotPassword.jsx
│ │ │ ├── ResetPassword.jsx
│ │ │ └── ResetSuccess.jsx
│ │ ├── patient/
│ │ │ ├── PatientDashboard.jsx
│ │ │ ├── MedicationSetup.jsx
│ │ │ ├── MedicationTracker.jsx
│ │ │ ├── MedicationLogs.jsx
│ │ │ ├── DoctorList.jsx
│ │ │ ├── Chat.jsx
│ │ │ └── UploadReport.jsx
│ │ ├── doctor/
│ │ │ ├── DoctorDashboard.jsx
│ │ │ ├── PatientRecords.jsx
│ │ │ ├── AppointmentQueue.jsx
│ │ │ ├── DoctorChat.jsx
│ │ │ └── LicenseUpload.jsx
│ │ └── shared/
│ │ ├── Button.jsx
│ │ ├── Input.jsx
│ │ ├── Modal.jsx
│ │ ├── Alert.jsx
│ │ ├── Layout.jsx
│ │ └── Logo.jsx
│ ├── context/
│ │ ├── AuthContext.jsx
│ │ └── AppContext.jsx
│ ├── mock/
│ │ └── mockData.js
│ ├── App.jsx
│ ├── index.js
│ └── styles.css
├── package.json
└── README.md



 Usage Guide
Patient Flow
Splash screen → Onboarding → Sign Up (upload doctor's report)

Login with credentials

Dashboard shows medication stats

Add medications with dosage and schedule

Daily tracker alerts you to take meds

Chat with your assigned doctor

View medication history in logs

Doctor Flow
Splash screen → Onboarding → Sign Up (upload medical license)

Login with credentials

Dashboard shows assigned patients and queue

View patient records and adherence

Manage appointment queue (FIFO)

Chat with patients

Toggle availability status

🎨 Design Philosophy
CareDiv follows a warm, neutral design focused on:

Trust: Clean, professional interface

Clarity: Clear typography (Georgia serif)

Comfort: Warm cream backgrounds with amber accents

Accessibility: High contrast, readable text

Simplicity: Minimal, intuitive navigation

🔧 Backend Integration
This is a frontend-only application using mock data. To integrate with a backend:

Replace mock data in src/mock/mockData.js with API calls

Update AuthContext.jsx to use real authentication endpoints

Update AppContext.jsx to use real data CRUD operations

Add environment variables for API URLs

Implement proper JWT token handling

API endpoints needed:

POST /api/auth/login

POST /api/auth/signup

POST /api/auth/forgot-password

POST /api/auth/reset-password

GET/POST /api/medications

GET /api/medications/logs

GET/POST /api/appointments

GET/POST /api/chat

GET /api/doctors

GET /api/patients/:id/records

📄 License
This project is part of the Healthcare Technology platform.

👥 Contributors
Emmanuel - Frontend Development

🙏 Acknowledgments
React.js community

Healthcare professionals who inspired the UI/UX design
