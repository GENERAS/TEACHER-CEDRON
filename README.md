# Car Repair Payment Management System (CRPMS)

A full-stack web application for managing car repair services, payments, and reporting. Built for the 2024-2025 Technical Secondary Schools National Practical Examination.

![Project Status](https://img.shields.io/badge/status-ready_for_presentation-green)
![Frontend](https://img.shields.io/badge/frontend-React.js-blue)
![Backend](https://img.shields.io/badge/backend-Node.js%2FExpress-green)
![Database](https://img.shields.io/badge/database-MySQL-orange)

## System Overview

CRPMS is a complete car repair management solution that allows users to:
- **Manage vehicles** (add, edit, delete cars)
- **Track services** (create and manage service offerings)
- **Record payments** (track customer payments)
- **Service records** (full CRUD operations - exam requirement)
- **Generate reports** (daily reports, bills, revenue)
- **User authentication** (secure login/signup)

## Project Structure

```
TEACHER-CEDRO/
├── backend-project/          # Node.js/Express API
│   ├── index.js             # Main server file
│   ├── connection.js          # Database connection
│   ├── package.json         # Dependencies
│   ├── crpms1.sql          # Database schema (see database/ folder)
│   └── README.md           # Detailed backend docs
├── frontend-project/         # React.js Application
│   ├── src/
│   │   ├── pages/          # All page components
│   │   ├── component/      # Shared components
│   │   ├── App.jsx         # Main app component
│   │   └── main.jsx        # Entry point
│   ├── package.json        # Dependencies
│   └── README.md           # Detailed frontend docs
├── database/                # Database files
│   └── crpms1.sql          # Complete database schema
├── PRESENTATION_GUIDE.md   # Presentation walkthrough
└── README.md               # This file
```

## Quick Start

### Prerequisites
- Node.js (v14+)
- MySQL Server (XAMPP/WAMP/MAMP)
- npm or yarn

### 1. Database Setup
```bash
# Start MySQL server (via XAMPP/WAMP)
# Create database and import schema
mysql -u root -p crpms1 < database/crpms1.sql
```

### 2. Backend Setup
```bash
cd backend-project
npm install
node index.js
# Server runs on http://localhost:4000
```

### 3. Frontend Setup
```bash
cd frontend-project
npm install
npm run dev
# App opens on http://localhost:5173
```

## Features Demo

| Feature | Page | Description |
|---------|------|-------------|
| Car Management | `/car` | Add, edit, delete vehicles |
| Services | `/service` | Manage service offerings |
| Payments | `/payment` | Record payments with dropdowns |
| Service Records | `/service-record` | Full CRUD (exam requirement) |
| Reports | `/report` | Daily reports & bills |
| Authentication | `/login` | Secure JWT-based login |

## Key Technical Highlights

### Backend (Node.js/Express)
- **RESTful API** with 15+ endpoints
- **JWT Authentication** for security
- **MySQL Database** with proper relationships
- **bcrypt** password hashing
- **CORS** enabled for frontend communication

### Frontend (React.js)
- **React Router** for navigation
- **Axios** for API calls
- **Tailwind CSS** for styling
- **Dropdown menus** for foreign key selection
- **Responsive design** for all screens

### Database (MySQL)
- 5 tables: `car`, `services`, `payment`, `servicerecord`, `users`
- Proper primary keys and auto-increment
- Foreign key relationships
- Sample data included

## Exam Requirements Met

✅ **Service Records - Full CRUD Operations**
- Create: Add new service records
- Read: Display all records in table
- Update: Edit existing records
- Delete: Remove records with confirmation

✅ **User-Friendly Interface**
- Dropdown menus prevent invalid foreign keys
- Clear success/error messages
- Intuitive navigation

✅ **Database Integration**
- All data persisted in MySQL
- Proper table relationships
- Joined queries for reports

## Presentation Tips

1. **Start with login** (show authentication)
2. **Add a car** (show create operation)
3. **Add a service** (setup for payment)
4. **Create service record** (exam requirement - full CRUD)
5. **Add payment** (show dropdown improvements)
6. **Show reports** (demonstrate joins)

See `PRESENTATION_GUIDE.md` for detailed walkthrough.

## Documentation

- [Backend README](./backend-project/README.md) - API documentation
- [Frontend README](./frontend-project/README.md) - Component details
- [Presentation Guide](./PRESENTATION_GUIDE.md) - Demo walkthrough

## System Flow

```
User Login → Dashboard → Car/Service/Payment Management → Reports
                ↓
         Service Records (CRUD)
```

## Screenshots

*Add screenshots here before presentation*

## License

2024-2025 Technical Secondary Schools National Practical Examination

---

**Ready for presentation!** 🎉
