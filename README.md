# 🌐 RevenueHub - Multi-Tenant SaaS Platform

RevenueHub is a high-performance, multi-tenant SaaS analytics platform designed for enterprises to track revenue, user growth, and product performance.

## 📂 Project Structure

- **[revenuehub-backend/](./revenuehub-backend/)**: FastAPI backend with PostgreSQL and JWT authentication.
- **[revenuehub-frontend/](./revenuehub-frontend/)**: React (Vite) frontend with Tailwind CSS and a modern "Cyber-Executive" design system.
- **[docs/](./docs/)**: Project documentation, integration reports, and development summaries.
- **[database/](./database/)**: SQL scripts and data for initialization.

## 🛠️ Tech Stack

### Backend
- **Framework**: FastAPI
- **Database**: PostgreSQL with SQLAlchemy
- **Security**: JWT, Bcrypt, Role-Based Access Control (RBAC)
- **Tooling**: Uvicorn, Pydantic v2

### Frontend
- **Framework**: React 18 (Vite)
- **Styling**: Tailwind CSS, Lucide Icons
- **Typography**: Montserrat
- **State Management**: Zustand / Local Storage
- **Charts**: Recharts

## 🚀 Quick Start

### 1. Backend Setup
```bash
cd revenuehub-backend
# Install dependencies
pip install -r requirements.txt
# Run the server
uvicorn app.main:app --reload
```
*API documentation available at `http://localhost:8000/docs`*

### 2. Frontend Setup
```bash
cd revenuehub-frontend
# Install dependencies
npm install
# Start development server
npm run dev
```
*Frontend available at `http://localhost:5173`*

## 🧑‍💻 Default Credentials
- **Admin Identity**: `admin@revenuehub.com`
- **Secure Key**: `password123`

---
© 2025 RevenueHub. Built for Excellence.
