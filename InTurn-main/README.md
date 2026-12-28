<p align="center">
  <img src="InTurn_pfa/Frontend/inturnLast/my-app/public/images/inturn.png" alt="InTurn logo" width="180" />
</p>

<h1 align="center">InTurn</h1>

<p align="center">
  Internship Management Platform
</p>

<p align="center">
  A full-stack web application connecting students with companies for internship opportunities.
</p>

---

## Overview

InTurn brings internship recruitment into one platform. Students can browse offers, submit applications, and track their status. Companies can publish internship offers and manage applications from their dashboard.

We built InTurn as a team of four over three months for our second-year final project in the Computer Science bachelor's program at the University of Tunis El Manar.

## Features

### Students
- Create an account and manage their profile
- Browse, search, and filter internship offers
- Upload a CV and apply for internships
- Track application status from a personal dashboard

### Companies
- Create and manage a company account
- Publish and manage internship offers
- Review student applications
- Update application statuses

### Platform
- Authentication and role-based access
- Separate dashboards for students and companies
- RESTful API connecting the frontend and backend

## Tech Stack

| Component | Technologies |
|---|---|
| Frontend | React, Next.js |
| Backend | Node.js, Express.js |
| Database | MySQL |
| API testing | Postman |
| Version control | Git, GitHub |

## Screenshots

### Login and Student Homepage

<p align="center">
  <img src="screenshots/screenshot1.png" alt="Login page" width="49%" />
  <img src="screenshots/screenshot2.png" alt="Student homepage" width="49%" />
</p>

### Internship Offers and Student Dashboard

<p align="center">
  <img src="screenshots/screenshot3.png" alt="Internship offer page" width="49%" />
  <img src="screenshots/screenshot4.jpg" alt="Student dashboard" width="49%" />
</p>

<p align="center">
  <img src="screenshots/screenshot5.png" alt="Internship offer page" width="49%" />
  <img src="screenshots/screenshot6.png" alt="Student dashboard" width="49%" />
</p>

<details>
  <summary>More screenshots</summary>

  <p align="center">
    <img src="screenshots/screenshot7.png" alt="Internship offer page" width="49%" />
    <img src="screenshots/screenshot8.png" alt="Student dashboard" width="49%" />
  </p>

  <p align="center">
    <img src="screenshots/screenshot9.png" alt="Internship offer page" width="49%" />
    <img src="screenshots/screenshot10.png" alt="Student dashboard" width="49%" />
  </p>
</details>

## Getting Started

### Prerequisites

- Node.js and npm
- MySQL Server
- Git

### 1. Clone the repository

```bash
git clone https://github.com/MontassarBr/InTurn.git
cd InTurn
```

### 2. Set up the database

Create a MySQL database named `inturn_db`, then import the provided SQL file:

```bash
mysql -u root -p inturn_db < database.sql
```

### 3. Set up the backend

```bash
cd InTurn_pfa/backend
npm install
```

Create a `.env` file in the `backend` directory:

```env
DB_HOST=localhost
DB_USER=your_mysql_user
DB_PASSWORD=your_mysql_password
DB_NAME=inturn_db
PORT=5000
```

Start the backend server:

```bash
node src/server
```

### 4. Set up the frontend

Open a new terminal from the repository root:

```bash
cd InTurn_pfa/Frontend/inturnLast/my-app
npm install
npm run dev
```

### 5. Open the application

Visit [http://localhost:3000](http://localhost:3000) in your browser.

## Team

**Duration:** 3 months  
**Team size:** 4 students

### Backend
- Mohamed Yessin Zeddini
- Yassine Ouali

### Frontend
- Mohamed Yessin Benali
- Montassar Braiek

## Future Improvements

- [ ] Admin dashboard for managing users and offers
- [ ] AI-based internship recommendations
- [ ] Notifications and direct messaging
- [ ] English and French language support
- [ ] Further performance and responsive design improvements

## License

This project was developed for academic and educational purposes.