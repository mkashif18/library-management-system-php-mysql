# 📚 Library Management System (PHP & MySQL)

A web-based Library Management System built with **PHP** and **MySQL**.  
This system allows both **Users** and **Admins** to manage and access library resources easily.

---

## 🚀 How to Run the Project

### 1️⃣ Download & Setup
1. Download and unzip the project files on your local system.
2. Copy the `library` folder into your local server's root directory:
   - **XAMPP:** `xampp/htdocs`
   - **WAMP:** `wamp/www`
   - **LAMP:** `/var/www/html`

---

### 2️⃣ Database Configuration
1. Open **phpMyAdmin** in your browser.
2. Create a new database named **`library`**.
3. Import the file **`library.sql`** (found inside the project’s `sql-file`).

---

### 3️⃣ Run the Project

#### **For Users**
- Open: `http://localhost/lms-php-mysql`

**Login Details (User):**
```
Username: test@gmail.com
Password: Test@123
```

#### **For Admin Panel**
- Open: `http://localhost/lms-php-mysql/admin`

**Login Details (Admin):**
```
Username: admin
Password: Test@123
```

---

## 📄 Features
- User authentication (Login/Registration)
- Admin panel for library management
- Book issue & return tracking
- Database-driven operations
- Simple and responsive design

---

## 🛠️ Tech Stack
- **Backend:** PHP
- **Database:** MySQL
- **Frontend:** HTML, CSS, Bootstrap
