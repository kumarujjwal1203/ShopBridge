# ShopBridge

A full-stack e-commerce web application built with React and FastAPI. ShopBridge provides separate admin and user panels with a clean dashboard experience for authentication, user management, product management, cart flow, payment UI, and profile handling.

## Live Modules

- Frontend: React + Vite + Tailwind CSS
- Backend: FastAPI + SQLAlchemy
- Database: SQLite
- Authentication: JWT-based role access

## Core Features

- Admin and user login with role-based redirection
- User registration with profile photo upload
- Active/inactive user status control
- Admin dashboard with user management
- Product add, list, and delete functionality
- User dashboard with product browsing
- Cart and payment UI flow
- Profile page with profile photo update
- Toast notifications for key actions
- Responsive dashboard layout for desktop, tablet, and mobile

## Admin Login Credentials

Use these default admin credentials after running the backend:

- Email: `admin@shopbridge.com`
- Password: `Admin@123`

## Project Structure

```text
ShopBridge/
├── backend/
│   ├── app/
│   │   ├── auth.py
│   │   ├── database.py
│   │   ├── main.py
│   │   ├── models.py
│   │   ├── schemas.py
│   │   └── routes/
│   │       ├── auth_routes.py
│   │       ├── cart_routes.py
│   │       ├── product_routes.py
│   │       └── user_routes.py
│   ├── uploads/
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── services/
│   ├── package.json
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   └── vite.config.js
└── README.md
```

## Tech Stack

### Frontend

- React
- React Router DOM
- Axios
- Tailwind CSS
- React Hot Toast
- Vite

### Backend

- FastAPI
- SQLAlchemy
- Passlib with bcrypt
- Python JOSE (JWT)
- Python Multipart

### Database

- SQLite

## How to Run Locally

Clone the repository:

```bash
git clone <your-repo-url>
cd ShopBridge
```

### Run Backend

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

Backend will run on:

```text
http://localhost:8000
```

### Run Frontend

Open a new terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend will run on:

```text
http://localhost:5173
```

## Environment Variables

Create `backend/.env` using `backend/.env.example`.

Example:

```env
PORT=8000
DATABASE_URL=sqlite:///./shopbridge.db
JWT_SECRET=your_secret_key
ADMIN_EMAIL=admin@shopbridge.com
ADMIN_PASSWORD=Admin@123
```

## Main API Endpoints

### Auth

- `POST /api/auth/register`
- `POST /api/auth/login`

### Users

- `GET /api/users`
- `PUT /api/users/status/{id}`
- `GET /api/users/profile`
- `PUT /api/users/profile-photo`

### Products

- `GET /api/products`
- `POST /api/products`
- `DELETE /api/products/{id}`

### Cart

- `POST /api/cart`
- `GET /api/cart`

## Notes

- Frontend API integration is configured for local development and can be switched to deployed backend through frontend config.
- Uploaded images are stored in `backend/uploads/`.
- SQLite database is created locally at runtime.
- `.env`, `node_modules`, `dist`, local DB files, and generated uploads are excluded from Git.

## Screenshots

You can add frontend screenshots here before final GitHub submission.

## Author

Ujjwal Kumar
