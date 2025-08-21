# 🚍 Bus Pass Management System (PHP + MySQL)

A web-based **Bus Pass Management System** built using **PHP** and **MySQL**.  
This project helps in managing bus passes for users efficiently, providing both **Admin** and **User** modules.

---

## ✨ Features

- 🔑 **User Authentication** – Login/Registration system  
- 🎫 **Bus Pass Generation** – Apply for new bus passes  
- 📋 **Pass Management** – View, renew, update, or delete passes  
- 📊 **Admin Dashboard** – Manage users, passes, and view reports  
- 📂 **Organized Structure** – Separate folders for CSS, JS, images, plugins  

 🛠️ Tech Stack

- **Frontend:** HTML, CSS, JavaScript  
- **Backend:** PHP  
- **Database:** MySQL / MariaDB  
- **Server:** XAMPP / WAMP / LAMP  

📂 Project Structure

Bus-Pass-Management-by-using-SQL-PHP/
│── css/ # Stylesheets
│── img/ # Images and icons
│── plugins/ # External JS/CSS plugins
│── scripts/ # Custom JS files
│── index.php # Entry point
│── dashboard.php # Admin/User dashboard
│── connection.php # Database connection
│── README.md # Documentation



## ⚙️ Installation & Setup

1. **Clone the Repository**
   ```bash
   git clone https://github.com/DeepTandel01/Bus-Pass-Management-by-using-SQL-PHP.git
Move Project to Server Directory

For XAMPP: place inside C:\xampp\htdocs\

For WAMP: place inside C:\wamp\www\

Create Database

Open phpMyAdmin

Create a new database, e.g., bus_pass_db

Import the provided SQL file (if included) to create tables

Update Database Config

Edit connection.php

Update:

php
Copy
Edit
$host = "localhost";
$user = "root";
$pass = "";
$db   = "bus_pass_db";
Run Project

Start Apache & MySQL in XAMPP/WAMP

Open in browser:

pgsql
Copy
Edit
http://localhost/Bus-Pass-Management-by-using-SQL-PHP
