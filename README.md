<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:0c4a6e,100:06b6d4&height=180&section=header&text=DoctorLink%20(MediCare)&fontSize=44&fontColor=ffffff&fontAlignY=38&desc=Full-Stack%20Healthcare%20Appointment%20Management%20Portal&descAlignY=62&descSize=17&animation=fadeIn" alt="DoctorLink Banner" />

[![Live Demo](https://img.shields.io/badge/Live_Demo-medicare--xi--murex.vercel.app-06B6D4?style=for-the-badge&logo=vercel&logoColor=white)](https://medicare-xi-murex.vercel.app/)
[![GitHub Repo](https://img.shields.io/badge/GitHub-DoctorLink-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Pranshu1919/DoctorLink)
[![Stack](https://img.shields.io/badge/Stack-MERN-0ea5e9?style=for-the-badge)](https://github.com/Pranshu1919/DoctorLink)

A full-stack **MERN** healthcare appointment management platform connecting **patients**, **doctors**, and **administrators** — with session-based **Passport.js** authentication, doctor availability management, online booking, ratings & reviews, notifications, and a dedicated admin dashboard.

</div>

---

## ✨ Features

### 🧑‍🦱 Patient Portal
- Browse doctors, view full profiles, ratings, reviews, and live availability slots.
- Book appointments online, view appointment history (`/api/appointments/my`), and cancel upcoming visits.
- Submit ratings & reviews for doctors after appointments.
- Manage personal profile and receive real-time in-app notifications.

### 🩺 Doctor Portal
- Dedicated doctor registration and profile management (`DoctorProfile`, `EditDoctorProfile`).
- Configure and update consultation availability (`DoctorAvailability`).
- View incoming appointments (`/api/appointments/doctor`) and update appointment statuses.

### 🛡️ Admin Dashboard
- Centralized overview of platform metrics (`/api/admin/dashboard`).
- Manage and inspect all doctors, patients, and appointments, with delete controls.

### 🔐 Authentication & Validation
- Session-based authentication using **Passport.js** (`passport-local`, `passport-local-mongoose`) persisted in MongoDB via **connect-mongo**.
- Role-based middleware guards: `isLoggedIn`, `isPatient`, `isDoctor`, and `isAdmin`.
- Request schema validation powered by **Joi** (`authSchemas`, `doctorSchemas`).
- Cross-origin cookie support (`credentials: true`, `trust proxy` enabled in production).

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, Vite 8, Tailwind CSS v4, React Router v7, Axios, Lucide React, React Icons, React Hot Toast |
| **Backend** | Node.js, Express 5, Mongoose 9 (MongoDB), Passport.js, express-session, connect-mongo, Joi, CORS |
| **Tooling** | ESLint, Nodemon |
| **Deployment** | Vercel (Frontend), MongoDB Atlas |

---

## 📁 Project Structure

```text
DoctorLink/
├── backend/
│   ├── controllers/
│   │   ├── adminController/ # Dashboard, doctors, patients, appointments
│   │   ├── appointmentController.js
│   │   ├── authController.js
│   │   ├── doctorController.js
│   │   ├── notificationController.js
│   │   ├── reviewController.js
│   │   └── userController.js
│   ├── middleware/          # Auth validation, role guards, errorHandler
│   ├── models/              # User, Doctor, Appointment, Review, Notification
│   ├── routes/              # REST API routes
│   ├── schemas/             # Joi validation schemas
│   ├── scripts/             # createAdmin.js helper script
│   ├── seed/                # doctorData.js & seedDoctors.js
│   ├── utils/               # wrapAsync helper
│   ├── app.js               # Express app & Passport session setup
│   └── package.json
└── frontend/
    ├── src/
    │   ├── components/      # admin, doctor, patient, appointment, layout, common
    │   ├── context/         # AuthContext
    │   ├── pages/           # Home, Doctors, DoctorDetails, Login, Register, etc.
    │   ├── services/        # Axios API client & error helpers
    │   ├── utils/           # dateUtils
    │   ├── App.jsx
    │   └── main.jsx
    ├── vite.config.js
    └── package.json
```

---

## 🔌 API Endpoints

### Health
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/` | Public | Welcome message (`Welcome to MediCare`) |

### Auth (`/api/auth`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/auth/register` | Public | Register a patient |
| `POST` | `/api/auth/register-doctor` | Public | Register a doctor |
| `POST` | `/api/auth/login` | Public | Session login (Passport local) |
| `GET` | `/api/auth/me` | Logged In | Get current authenticated user |
| `POST` | `/api/auth/logout` | Logged In | Logout and clear session |

### Doctors (`/api/doctors`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/doctors` | Public | List all doctors |
| `GET` | `/api/doctors/:id` | Public | Get doctor profile by ID |
| `GET` | `/api/doctors/:id/availability` | Public | Get doctor availability |
| `POST` | `/api/doctors` | Doctor | Create doctor profile |
| `GET` | `/api/doctors/me` | Doctor | Get logged-in doctor profile |
| `PUT` | `/api/doctors/me` | Doctor | Update doctor profile |
| `PUT` | `/api/doctors/availability` | Doctor | Update doctor availability |

### Appointments (`/api/appointments`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/appointments` | Patient | Book an appointment |
| `GET` | `/api/appointments/my` | Patient | List patient's appointments |
| `GET` | `/api/appointments/:id` | Patient | Get appointment details |
| `PATCH` | `/api/appointments/:id/cancel` | Patient | Cancel an appointment |
| `GET` | `/api/appointments/doctor` | Doctor | List doctor's appointments |
| `PATCH` | `/api/appointments/:id/status` | Doctor | Update appointment status |

### Users, Reviews & Notifications
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/users/profile` | Logged In | Get own profile |
| `PATCH` | `/api/users/profile` | Logged In | Update own profile |
| `POST` | `/api/reviews` | Patient | Create a doctor review |
| `GET` | `/api/reviews/my` | Patient | Get patient's reviews |
| `GET` | `/api/reviews/doctor/:doctorId` | Public | Get reviews for a doctor |
| `GET` | `/api/notifications` | Logged In | List notifications |
| `PATCH` | `/api/notifications/:id/read` | Logged In | Mark notification as read |
| `DELETE` | `/api/notifications/:id` | Logged In | Delete notification |

### Admin (`/api/admin`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/admin/dashboard` | Admin | Dashboard stats |
| `GET` | `/api/admin/doctors` | Admin | List all doctors |
| `GET` | `/api/admin/doctors/:id` | Admin | Get doctor details |
| `DELETE` | `/api/admin/doctors/:doctorId` | Admin | Delete a doctor |
| `GET` | `/api/admin/patients` | Admin | List all patients |
| `GET` | `/api/admin/patients/:patientId` | Admin | Get patient details |
| `DELETE` | `/api/admin/patients/:patientId` | Admin | Delete a patient |
| `GET` | `/api/admin/appointments` | Admin | List all appointments |
| `DELETE` | `/api/admin/appointments/:appointmentId` | Admin | Delete an appointment |

---

## ⚙️ Local Setup

### Prerequisites
- **Node.js** (v18+ recommended)
- **MongoDB** (local or MongoDB Atlas)

### 1. Clone the repository
```bash
git clone https://github.com/Pranshu1919/DoctorLink.git
cd DoctorLink
```

### 2. Setup Backend
```bash
cd backend
npm install
```

Create `backend/.env`:
```env
PORT=8080
ATLASDB_URL=your_mongodb_connection_uri
SECRET=your_session_secret_key
FRONTEND_URL=http://localhost:5173
NODE_ENV=development
```

*(Optional)* Seed sample doctors or create an admin account:
```bash
node seed/seedDoctors.js
node scripts/createAdmin.js
```

Start the backend server:
```bash
npm run dev
```
The API will run at `http://localhost:8080`.

### 3. Setup Frontend
Open a second terminal:
```bash
cd frontend
npm install
```

Create `frontend/.env`:
```env
VITE_API_URL=http://localhost:8080
```
*(The Axios client automatically appends `/api` to `VITE_API_URL`.)*

Start the frontend dev server:
```bash
npm run dev
```
Open `http://localhost:5173` in your browser.

---

## 👤 Author

**Pranshu Kumar**
- GitHub: [@Pranshu1919](https://github.com/Pranshu1919)
- LinkedIn: [Pranshu Kumar](https://www.linkedin.com/in/pranshu-kumar-85615b318/)
- Email: pranshukumar1918@gmail.com
