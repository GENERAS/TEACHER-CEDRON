# CRPMS Presentation Guide

**Car Repair Payment Management System - Demo Walkthrough**

## Pre-Presentation Checklist

- [ ] Start XAMPP/WAMP (Apache & MySQL)
- [ ] Verify database `crpms1` exists
- [ ] Backend running on `localhost:4000`
- [ ] Frontend running on `localhost:5173`
- [ ] Browser open with app ready
- [ ] Sample data visible

## Demo Script (5-7 Minutes)

### 1. Introduction (30 seconds)

**Say:**
> "This is the Car Repair Payment Management System. It's a full-stack web application built with React.js frontend, Node.js/Express backend, and MySQL database. The system manages cars, services, payments, and service records with full CRUD operations as required."

**Show:**
- Login page (if not logged in)
- Or Home page dashboard

### 2. Authentication (30 seconds)

**Action:**
1. Show login page
2. Enter credentials:
   - Email: `cedrick@gmail.com`
   - Password: (your password)
3. Click Login

**Say:**
> "The system uses JWT token-based authentication for security. All passwords are hashed with bcrypt."

### 3. Car Management (1 minute)

**Navigate:** Home → Add Car

**Action:**
1. Add a new car:
   - Type: `Toyota`
   - Model: `Corolla`
   - Mechanic: `Cedrick`
2. Click Submit
3. Show success message
4. View car in table

**Say:**
> "We can add cars with type, model, and mechanic information. The system supports full CRUD - Create, Read, Update, Delete."

### 4. Service Management (45 seconds)

**Navigate:** Home → Services

**Action:**
1. Add a service:
   - Service Name: `Oil Change`
   - Service Price: `50000`
2. Click Submit
3. Show service in table

**Say:**
> "Services define what we offer and their pricing. These will be used when recording payments."

### 5. Service Records - EXAM REQUIREMENT (1.5 minutes)

**Navigate:** Home → Service Records

**Action:**
1. **CREATE:** Add new service record
   - Select date
   - Select car from dropdown
   - Select service from dropdown
   - Click Submit
   - Show success message

2. **READ:** Show table with all records

3. **UPDATE:** Click Edit on a record
   - Change the date
   - Click Update
   - Show updated record

4. **DELETE:** Click Delete
   - Confirm deletion
   - Show record removed

**Say:**
> "This is the core exam requirement - FULL CRUD operations on service records. Users can Create, Read, Update, and Delete service records. Notice the dropdown menus that ensure valid data selection."

### 6. Payment Recording (1 minute)

**Navigate:** Home → Payments

**Action:**
1. Add payment:
   - Amount Paid: `50000`
   - Payment Date: (today's date)
   - Service: Select from dropdown
   - Car: Select from dropdown
2. Click Submit
3. Show in payment table

**Say:**
> "Payments link services to cars. The dropdown menus prevent invalid foreign keys - users can only select existing services and cars from the database."

### 7. Reports (45 seconds)

**Navigate:** Home → Reports

**Action:**
1. Show daily report for today's date
2. Show bill generation
3. Show revenue calculation

**Say:**
> "The system generates reports using SQL JOIN queries to combine data from multiple tables - cars, services, payments, and service records."

### 8. Technical Overview (1 minute)

**Say:**
> "Technical highlights:
> - Frontend: React.js with Vite, Tailwind CSS, Axios
> - Backend: Node.js, Express.js, RESTful API
> - Database: MySQL with proper relationships
> - Security: JWT tokens, bcrypt password hashing
> - Features: Dropdown validation, responsive design, error handling"

**Show:**
- Project structure (briefly)
- Code quality

### 9. Conclusion (15 seconds)

**Say:**
> "This system demonstrates full-stack development with proper database design, RESTful API, and modern frontend practices. All exam requirements for CRUD operations have been implemented. Thank you!"

## Common Questions & Answers

**Q: How is data validation handled?**
A: Dropdown menus ensure only valid foreign keys are selected. Backend validates required fields.

**Q: What security measures are in place?**
A: JWT authentication, bcrypt password hashing, CORS protection.

**Q: How does the database relate tables?**
A: Foreign keys link payments to services and cars. Service records track which service was done on which car.

**Q: Can multiple users use the system?**
A: Yes, user authentication system allows multiple accounts with secure login.

## Troubleshooting During Demo

### If database error occurs:
- Check XAMPP is running
- Verify `crpms1` database exists
- Re-import SQL if needed: `mysql -u root -p crpms1 < database/crpms1.sql`

### If backend won't start:
- Check port 4000 not in use
- Run `node index.js` again
- Check MySQL connection in `connection.js`

### If frontend won't load:
- Check backend is running first
- Verify `npm install` was done
- Try different browser

## Key Points to Emphasize

1. **Full CRUD on Service Records** - This is the exam requirement
2. **Dropdown Menus** - Improved UX, prevents errors
3. **Database Relationships** - Show how tables connect
4. **Security** - JWT and bcrypt implementation
5. **Modern Stack** - React, Node.js, MySQL

## Backup Plan

If live demo fails, show:
1. Screenshots in README
2. Code structure
3. Database schema
4. API documentation

---

**Good luck with your presentation!** 🎓
