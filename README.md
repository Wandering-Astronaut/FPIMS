# FPIMS — Facility & Parking Information Management System

A web-based reservation system for Columban College, Inc. that handles facility bookings (classrooms, seminar rooms, auditoriums) and parking slot reservations for students, faculty, and staff.

## Tech Stack

- **Backend:** PHP, CodeIgniter
- **Frontend:** HTML, CSS, JavaScript
- **Database:** MySQL (XAMPP)
- **IDE:** Visual Studio Code

## Features

- Role-based access — Student, Admin, Guard
- Facility and parking slot reservation with approval workflow
- Real-time reservation status notifications
- First-come, first-served parking policy
- Reservation modification and cancellation
- Inventory management per facility
- Date-categorized report generation

## User Roles

| Role | Description |
|------|-------------|
| Student | Make, view, modify, or cancel reservations |
| System Admin | Full access — manage accounts, facilities, inventory, approve/reject all reservations, generate reports |
| Guard (Lower Admin) | Manage parking reservations only, view vehicle details, generate parking reports |

## Database Tables

- `Account` — user accounts
- `Reservation` — facility and parking bookings
- `ReservationApprovalLog` — approval/rejection history
- `ParkingSlot` — parking slot records
- `Vehicle` — vehicle info per reservation
- `Facilities` — campus facilities
- `Equipment` — inventory per facility

## Getting Started

### Requirements

- PHP 7.x or higher
- MySQL / XAMPP
- A modern browser (Chrome, Firefox, Opera)

### Setup

```bash
# Clone the repo
git clone https://github.com/your-username/fpims.git

# Move to your XAMPP htdocs folder
mv fpims /xampp/htdocs/

# Import the database
# Open phpMyAdmin and import the provided .sql file

# Start Apache and MySQL in XAMPP, then visit:
http://localhost/fpims
```

## Project Structure

```
fpims/
├── application/
│   ├── controllers/
│   ├── models/
│   └── views/
├── assets/
│   ├── css/
│   └── js/
└── database/
    └── fpims.sql
```

## Team

| Name | GitHub |
|------|--------|
| John Gabriel M. Milka | — |
| Joshua Adrian M. Mortel | — |
| Edwin T. Padiernos III | — |
| Jared Nathan S. Palma | — |

> BSCS 2-A, Group 3 — Columban College, Inc. | App Dev & Emerging Technologies (CSM223N)
