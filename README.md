# 🏆 CarpeDiem – SportsHub

**A Premium College Event Management Platform**

CarpeDiem SportsHub is a web-based college event management platform designed to simplify event discovery, participation, registration, and administration. It provides an organized digital experience for students and administrators through a modern and responsive interface.

---

## 🚀 Features

- **User Authentication:** Secure registration, login, and JWT-based authentication.
- **User Dashboard:** Personalized dashboard for users.
- **Event Management:** Browse and manage college events.
- **Event Registration:** Register for available events.
- **Admin Dashboard:** Administrative overview and management.
- **User Profiles:** View and update profile information.
- **Responsive Interface:** Modern UI designed for different screen sizes.
- **Token Management:** Access and refresh token functionality.

---

## 🛠️ Technology Stack

### Frontend
- React.js
- Vite
- JavaScript
- Tailwind CSS
- Framer Motion
- Lucide React

### Backend
- Python
- Django
- Django REST Framework
- MongoEngine
- JWT Authentication

### Database
- MongoDB
- SQLite (Django internal database configuration)

### Tools
- Git & GitHub
- Visual Studio Code
- Postman
- Render
- MongoDB Atlas

---

## 🏗️ Project Architecture

The application follows a frontend-backend architecture.

```text
CarpeDiem/
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   └── ...
│   ├── package.json
│   └── ...
│
├── backend/
│   ├── api/
│   │   ├── documents.py
│   │   ├── serializers.py
│   │   ├── urls.py
│   │   ├── views.py
│   │   └── utils.py
│   │
│   ├── carpedium/
│   │   └── settings.py
│   └── ...
│
├── render.yaml
└── README.md
```

---

## 🔗 API Endpoints

The backend exposes REST API endpoints for authentication, user profiles, events, registrations, and administration.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Authenticate a user |
| POST | `/api/auth/refresh` | Refresh authentication token |
| GET | `/api/users/profile` | Retrieve user profile |
| PUT | `/api/users/profile` | Update user profile |
| GET | `/api/events` | Retrieve events |
| POST | `/api/events` | Create an event |
| POST | `/api/registrations` | Register for an event |
| GET | `/api/admin/dashboard` | Retrieve admin dashboard data |

---

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Nishtha-Megha/Carpediem-.git
cd Carpediem
```

### 2. Frontend Setup

```bash
cd frontend
npm install
```

Create a `.env` file in the frontend directory:

```env
VITE_API_URL=http://127.0.0.1:8000
```

Start the frontend development server:

```bash
npm run dev
```

### 3. Backend Setup

Open another terminal:

```bash
cd backend
```

Create and activate a virtual environment:

**Windows:**

```bash
python -m venv .venv
.venv\Scripts\activate
```

Install the backend dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file in the backend directory:

```env
SECRET_KEY=your-secret-key
DEBUG=True
ALLOWED_HOSTS=127.0.0.1,localhost
MONGO_URI=your-mongodb-connection-string
CORS_ALLOWED_ORIGINS=http://localhost:5173
```

Start the Django development server:

```bash
python manage.py runserver
```

Make sure the backend dependencies and `manage.py` are available at the specified project locations before running these commands.

---

## ☁️ Deployment

The repository includes a `render.yaml` Blueprint configuration for deploying the frontend and backend as separate Render services.

### Deployment Steps

1. Create a MongoDB Atlas database.
2. Copy the MongoDB connection string.
3. Open Render and select **New → Blueprint**.
4. Connect the CarpeDiem GitHub repository.
5. Apply the `render.yaml` configuration.
6. Set the `MONGO_URI` secret for the `carpediem-api` service.
7. Configure `ALLOWED_HOSTS`, `CORS_ALLOWED_ORIGINS`, and `VITE_API_URL` with the appropriate deployed service URLs.
8. Deploy and verify both services.

**Deployment Notes:**
- The frontend uses an SPA rewrite to support client-side routes such as `/dashboard`, `/admin`, and `/entry/...`.
- The backend runs using Gunicorn.
- Uploaded media stored on the service filesystem may not persist across deployments. Use object storage for persistent media in production.

---

## 🔐 Security

- JWT-based authentication.
- Environment variables for sensitive configuration.
- Configurable CORS origins.
- Separate frontend and backend services.

---

## 🎯 Learning Outcomes

This project provides practical experience with:

- Building React-based user interfaces.
- Developing REST APIs using Django REST Framework.
- Implementing JWT authentication.
- Integrating MongoDB using MongoEngine.
- Managing frontend-backend communication.
- Working with environment variables and deployment configurations.
- Using Git and GitHub for version control.

---

## 🌐 Live Demo

🚀 **Explore CarpeDiem SportsHub:**  
[https://carpediem-web.onrender.com](https://carpediem-web.onrender.com)

## 👩‍💻 Developer

**Nishtha Megha**

Computer Engineering Student

- GitHub: [Nishtha-Megha](https://github.com/Nishtha-Megha)
- LinkedIn: [Nishtha Megha](https://www.linkedin.com/in/nishtha-megha-228825378/)

---

⭐ If you find this project interesting, feel free to explore the repository and its implementation.

