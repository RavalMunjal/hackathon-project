# 🔐 Emergency Security Locker

A full stack MERN application built to securely store a user's important emergency information, sensitive documents, critical contacts, and private notes in one protected digital locker.

This platform is designed for real-life emergency situations where family members or trusted contacts may need quick access to essential information like insurance details, blood group, emergency contacts, hospital preferences, bank basics, or important documents.

The goal of this project is simple:

**Keep important life information safe, organized, and accessible only when truly needed.**

---

## 🚀 Project Overview

In real life, many people keep their important information scattered across phones, diaries, WhatsApp chats, file folders, email inboxes, and memory.

During an emergency, this creates serious problems.

For example:

- Family members may not know which hospital to contact
- Important insurance files may not be easy to find
- Emergency contacts may not be available quickly
- Medical details like allergies or blood group may be unknown
- Important IDs and documents may be lost in confusion

**Emergency Security Locker** solves this problem by creating one secure digital space where users can store all critical emergency data and allow controlled access only to trusted people.

---

## 🎯 Problem Statement

In medical emergencies, accidents, sudden travel issues, or unexpected family situations, people often fail to access important information at the right time.

The main problems are:

- No single place for all emergency information
- Sensitive data is not stored safely
- Family members struggle to find critical documents
- Important contacts are not available instantly
- Medical details are often forgotten during panic
- There is no controlled digital access system for emergencies

This project provides a structured and secure emergency locker that is useful in real-world situations.

---

## 💡 Solution

This application allows users to create a private emergency locker where they can securely store and manage:

- Personal emergency profile
- Blood group and medical notes
- Emergency contacts
- Insurance details
- Important documents
- Private notes for trusted people
- Identity details
- Hospital preferences
- Special instructions

The user can also assign trusted contacts who may be allowed to view selected emergency data when necessary.

---

## 🛠 Tech Stack

### Frontend
- ReactJS
- Tailwind CSS
- React Router DOM
- Axios
- Context API

### Backend
- Node.js
- Express.js

### Database
- MongoDB
- Mongoose

### Authentication
- LocalStorage based authentication

---

## ✨ Main Features

### 1. User Authentication
- Signup page
- Login page
- Logout functionality
- Password validation
- Protected routes
- LocalStorage-based session handling

### 2. Personal Emergency Profile
Users can save:
- Full name
- Date of birth
- Blood group
- Address
- Phone number
- Known allergies
- Existing medical conditions
- Preferred hospital
- Emergency notes

### 3. Emergency Contacts Management
Users can add multiple trusted contacts such as:
- Parents
- Spouse
- Siblings
- Friends
- Family doctor

Each contact can include:
- Name
- Relationship
- Phone number
- Alternate number
- Email
- Priority level

### 4. Important Documents Locker
Users can store important document information like:
- Aadhaar card details
- PAN card details
- Insurance policy number
- Driving license number
- Passport number
- Medical card details

This can be expanded to support file uploads if needed.

### 5. Medical Information Section
The system can store:
- Blood group
- Allergies
- Current medications
- Existing health conditions
- Special emergency notes

### 6. Trusted Access System
The user can mark selected contacts as trusted contacts.

In the future, this can be expanded to:
- Request-based access
- Emergency unlock flow
- OTP verification
- Time-based access permission

### 7. Search, Filter, and Sort
Users can:
- Search emergency contacts
- Filter documents
- Sort records by priority or date

### 8. Full CRUD Operations
The application supports:
- Create emergency data
- Read emergency data
- Update stored information
- Delete records when not needed

### 9. Dark Mode / Light Mode
- Theme toggle available
- User preference can be saved

### 10. Pagination
If the data grows large, records such as contacts or document entries can be shown with pagination.

### 11. Responsive UI
The platform is designed for:
- Mobile
- Tablet
- Desktop

This is very important because emergency tools are often used on phones.

### 12. Proper Error Handling
- Backend validation
- API error handling
- Frontend error messages
- Loading states for requests

---

## 🔐 Why This Project Matters

This is not just another CRUD app.

This project solves a practical problem that many people actually face.

In real life, people often say:

- “Mere documents kaha rakhe hain?”
- “Insurance ka number kya hai?”
- “Emergency me kis ko call kare?”
- “Blood group kya hai?”
- “Doctor ka number kaha hai?”

This application gives one safe place for all such critical information.

It can be useful for:
- Families
- Senior citizens
- Students living away from home
- Working professionals
- Travelers
- Patients with medical history

---

## 📦 Core Modules

### Authentication Module
Handles signup, login, logout, and protected dashboard access.

### Profile Module
Stores personal information and emergency medical details.

### Emergency Contacts Module
Manages trusted people and high-priority emergency contacts.

### Documents Module
Stores important identity and insurance-related information.

### Medical Notes Module
Stores quick-access medical data for urgent situations.

### Trusted Access Module
Defines which people can be marked as trusted.

---

## 🌐 Example API Endpoints

### Auth Routes
- `POST /api/auth/signup`
- `POST /api/auth/login`

### User Profile Routes
- `GET /api/profile/:userId`
- `POST /api/profile`
- `PUT /api/profile/:id`

### Emergency Contact Routes
- `POST /api/contacts`
- `GET /api/contacts/:userId`
- `PUT /api/contacts/:id`
- `DELETE /api/contacts/:id`

### Document Routes
- `POST /api/documents`
- `GET /api/documents/:userId`
- `PUT /api/documents/:id`
- `DELETE /api/documents/:id`

### Medical Info Routes
- `POST /api/medical`
- `GET /api/medical/:userId`
- `PUT /api/medical/:id`

---

## 🧠 Key Functional Flow

### Signup and Login
The user creates an account and logs in securely.

### Create Emergency Locker
The user fills important personal, medical, and emergency details.

### Add Trusted Contacts
The user adds family members or trusted people.

### Store Important Records
The user stores details of insurance, identity, health, and emergency instructions.

### Manage and Update
All data can be edited anytime.

### Access During Emergency
In the basic version, the user logs in and accesses all data.
In future versions, trusted access and emergency unlock can be added.

---

## ✅ Hackathon Mandatory Features Covered

This project covers all major MERN stack hackathon requirements:

- React Router based navigation
- React Hooks:
  - `useState`
  - `useEffect`
  - `useRef`
  - `useContext`
- Global state management using Context API
- Authentication system using LocalStorage
- Protected routes
- Dark mode / Light mode
- Search, filtering, and sorting
- Debouncing for search inputs
- Pagination
- CRUD operations
- REST API integration
- Form handling and validation
- Responsive UI
- Frontend and backend error handling

---

## 📱 Real World Use Cases

### 1. Medical Emergency
A user or family member can quickly access:
- blood group
- allergies
- medication notes
- emergency doctor contact

### 2. Accident Situation
Trusted people can know:
- emergency contacts
- insurance details
- identity information
- hospital preference

### 3. Travel Emergency
Important IDs and contact information remain stored in one place.

### 4. Family Backup
Critical personal and emergency information is no longer dependent only on memory.
