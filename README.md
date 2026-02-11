# SmartElect--Voting_System_Using_Facial_Recognition

🗳️ Facial Recognition–Based Electronic Voting System -- 
A secure, scalable, and intelligent electronic voting platform that uses **Facial Recognition and Deep Learning** to authenticate voters and prevent electoral fraud. This system modernizes traditional voting by enabling facial verification, improving accessibility and ensuring secure digital participation.

---

## 📌 Project Overview

Traditional voting systems face several challenges, including:

- Identity fraud and voter impersonation
- Duplicate voting
- Administrative inefficiencies
- Human errors in manual verification
- Limited accessibility for elderly, disabled or remote voters

To address these issues, this system integrates **Facial Recognition using Convolutional Neural Networks (CNNs)** with a secure electronic voting platform.

The system performs:

- Facial identity verification
- Secure voter authentication
- Real-time facial matching
- Fraud prevention
- Digital vote casting and result management

---

## 🚀 Key Features

- Facial Recognition using Deep Learning (CNN)
- Secure biometric authentication
- Prevents duplicate and fraudulent voting
- CAPTCHA-based bot protection
- Aadhaar-based voter whitelist validation
- Real-time authentication and vote processing
- Secure database integration
- Role-based access control (Admin & Voter)
- Responsive and user-friendly interface
- Election status control (Open / Closed)
- Real-time election results

---

## 🧠 Technology Stack

### Frontend
- React.js
- HTML, CSS, JavaScript

### Backend
- Flask (Python)
- REST APIs

### Database
- MongoDB

### AI / Machine Learning
- Convolutional Neural Networks (CNN)
- Deep Facial Feature Extraction
- OpenCV / Face Recognition

### Security
- Encrypted data transmission
- CAPTCHA validation
- Secure authentication APIs
- Role-based access control

---

## 🏗️ System Architecture

```
Frontend (React)
      ↓
Backend (Flask API)
      ↓
Face Recognition Model (CNN)
      ↓
MongoDB Database
```

---

## 📊 Performance

- Authentication Accuracy: **97% – 99.5%**
- Real-time facial verification
- Scalable architecture for large elections
- Secure and reliable authentication system

---

## 📂 Project Structure

```
smartVoting/
│
├── backend/
│   ├── app.py
│   ├── models/
│   ├── routes/
│   └── face_recognition/
│
├── frontend/
│   ├── src/
│   ├── public/
│   │   └── images/
│
├── database/
├── README.md
└── requirements.txt
```

---

## ⚙️ Prerequisites

Install the following before running:

- Python 3.8+
- Node.js and npm
- MongoDB
- Mongosh
- Git

Python Libraries:

```
pip install flask pymongo opencv-python face-recognition numpy
```

Frontend dependencies:

```
npm install
```

---

# ▶️ Running Instructions

Follow these steps to run the system:

---

## STEP 1: Start Backend Server

Open Command Prompt:

```
cd backend
python app.py
```

Backend runs at:

```
http://localhost:5000
```

---

## STEP 2: Start MongoDB and Configure Database

Open mongosh:

```
mongosh
```

Switch to database:

```
use smartVoting
```

## STEP 3: Start Frontend Server

Open Command Prompt:

```
cd frontend
npm start
```

Frontend runs at:

```
http://localhost:3000
```

---

## STEP 4: System Usage Flow

1. Register voter
2. Login using credentials
3. Face authentication
4. Cast vote
5. Admin can close election
6. View results


---

# 🔒 Security Features

- Biometric facial authentication
- Encrypted data handling
- Secure REST APIs
- Role-based access control
- Fraud and duplicate vote prevention

---

# 🌍 Impact and Benefits

- Prevents voter fraud
- Improves election security
- Enhances accessibility
- Reduces manual errors
- Enables secure digital voting
- Scalable for national-level deployment

---

# 👩‍💻 Author

**Kanika M S**  
Email: kanikams810@gmail.com  

---

# ⭐ Future Improvements

- Blockchain integration for vote immutability
- Multi-factor authentication
- Cloud deployment
- Mobile application support
- Advanced anti-spoofing detection

---
