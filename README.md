# College TechFest Website

A dynamic and responsive College TechFest Management Website developed using PHP and MySQL. The platform allows students to explore technical events, register for competitions, and stay updated with fest activities.

## 🚀 Project Overview

The College TechFest Website simplifies the management of college technical festivals. It provides a centralized platform for students, organizers, and administrators to manage events and registrations.

Students can browse available events, register for competitions, and view event information. Administrators can manage events, participants, and registrations through an admin dashboard.

## 🎯 Objectives

- Provide an online platform for college technical festivals.
- Simplify student event registration.
- Manage technical and non-technical events.
- Maintain participant information in a centralized database.
- Provide an admin dashboard for event management.
- Reduce manual registration and paperwork.

## ✨ Features

### Student Module
- Student registration and login.
- Browse available TechFest events.
- View event descriptions, dates, venues, and fees.
- Register for events.
- View registered events.
- Contact the organizing team.

### Admin Module
- Secure admin login.
- Dashboard with registration statistics.
- Add, update, and delete events.
- View registered participants.
- Manage student registrations.
- Update event information.

### Website Features
- Responsive homepage.
- Event categories and details.
- Contact page.
- MySQL database connectivity.
- Form validation.
- Secure password storage.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling |
| Bootstrap 5 | Responsive UI |
| JavaScript | Client-side functionality |
| PHP | Backend development |
| MySQL | Database management |
| XAMPP | Local development server |

## 📁 Project Structure

```text
College-techfest-website/
│
├── admin/
│   ├── login.php
│   ├── dashboard.php
│   ├── add-event.php
│   ├── edit-event.php
│   ├── delete-event.php
│   ├── manage-events.php
│   ├── participants.php
│   └── registrations.php
│
├── student/
│   ├── register.php
│   ├── login.php
│   ├── profile.php
│   └── my-registrations.php
│
├── config/
│   └── database.php
│
├── includes/
│   ├── header.php
│   ├── footer.php
│   ├── auth.php
│   └── admin-auth.php
│
├── assets/
│   ├── css/
│   │   ├── style.css
│   │   └── admin.css
│   ├── js/
│   │   └── script.js
│   └── images/
│
├── database/
│   └── techfest.sql
│
├── index.php
├── events.php
├── event-details.php
├── contact.php
├── logout.php
└── README.md
```

> This is the proposed structure. Add each file as you implement its module.

## 🗄️ Database

The project uses a MySQL database named `techfest`.

Main tables:

| Table | Purpose |
|---|---|
| `users` | Stores student and administrator accounts |
| `events` | Stores TechFest event details |
| `registrations` | Connects students with the events they register for |
| `contact_messages` | Stores messages submitted through the contact form |

The SQL setup script is located at `database/techfest.sql`.

## ⚙️ Installation and Setup

### Prerequisites

- PHP 8.x
- MySQL
- XAMPP
- A web browser

### Steps

1. Install and open XAMPP.
2. Start **Apache** and **MySQL**.
3. Clone this repository into the XAMPP `htdocs` directory:

```bash
git clone https://github.com/YOUR_USERNAME/College-techfest-website.git
```

4. Open phpMyAdmin at `http://localhost/phpmyadmin`.
5. Create a database named `techfest`, or import `database/techfest.sql` (the script creates the database itself).
6. Configure your database credentials in `config/database.php`.
7. Open the project in your browser:

```text
http://localhost/College-techfest-website/
```

### Database Configuration

Example local XAMPP configuration:

```php
<?php
$host = "localhost";
$username = "root";
$password = "";
$database = "techfest";

$conn = new mysqli($host, $username, $password, $database);

if ($conn->connect_error) {
    die("Database connection failed: " . $conn->connect_error);
}

$conn->set_charset("utf8mb4");
?>
```

Change these values if your local MySQL configuration uses different credentials. Do not commit production credentials to GitHub.

## 👥 Suggested Team Task Distribution

| Role | Responsibilities |
|---|---|
| Frontend Developer | Homepage, navigation, event pages, responsive styling |
| PHP Backend Developer | Database connection, authentication, sessions, form handling |
| Database Developer | Schema design, relationships, SQL queries, data integrity |
| Admin Panel Developer | Admin login, dashboard, event CRUD, participant management |
| Testing & Integration | Module integration, testing, bug fixes, documentation |

For a smaller team, combine related responsibilities.

## ✅ Development Checklist

- [ ] Create the GitHub repository and project folders.
- [ ] Configure XAMPP and MySQL.
- [ ] Create the database and tables.
- [ ] Build the homepage and navigation.
- [ ] Create student registration and login.
- [ ] Build the events listing and details pages.
- [ ] Implement event registration.
- [ ] Build the admin dashboard.
- [ ] Implement event CRUD operations.
- [ ] Test forms, authentication, and database relationships.
- [ ] Update documentation and push the completed project to GitHub.

## 🔐 Security

- Store passwords using PHP `password_hash()`.
- Verify passwords using `password_verify()`.
- Use prepared statements to help prevent SQL injection.
- Validate input on the server, not only in the browser.
- Protect student and admin pages with session-based authentication and authorization.
- Add CSRF protection to state-changing forms.
- Do not commit passwords, API keys, or production database credentials.

## 🔮 Future Enhancements

- Online payment integration.
- QR-code-based event check-in.
- Email registration confirmations.
- Certificate generation.
- Live event updates.
- Event feedback and ratings.

## 👨‍💻 Contributors

Add the names and GitHub profiles of project contributors here.

## 📄 License

This project is developed for educational purposes as a college academic project.

---

**College TechFest Website — Bringing Technology, Innovation and Students Together!**
