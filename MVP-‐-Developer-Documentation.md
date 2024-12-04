Here’s the updated **Developer Documentation** with your requested additions: Future Enhancements, Troubleshooting Guide, and Deployment Process with cPanel, while removing the file structure section. The document is written in a **wiki-friendly language** for easy copy-paste.

---

# Developer Documentation: Raami - A Wedding Planning Tool

## Project Overview

### **Purpose and Scope**
Raami is a comprehensive wedding planning tool designed to streamline and simplify the wedding planning process. The platform serves both couples and vendors, enabling users to manage tasks, budgets, and vendor services in one place.

### **Key Components**
- **User Dashboard**: Manage tasks, track budgets, and view planning progress.
- **Admin Panel**: Oversee vendor requests, approve/reject submissions, and view statistics.
- **Vendor Service Requests**: Vendors can submit service showcase requests, reviewed by the admin.
- **Task, Budget Management & Process Tracker**: Users can track tasks, progress, and budgets.

---

## Tech Stack

### **Frontend**
- **HTML**: Structure and layout.
- **CSS**: Styling and responsiveness.
- **JavaScript**: Interactivity.
- **Libraries/Frameworks**:
  - **Bootstrap**: Responsive design.
  - **jQuery**: AJAX and DOM manipulation.

### **Backend**
- **PHP**: Server-side scripting.
- **AJAX**: Seamless frontend-backend communication.

### **Database**
- **MySQL**: Stores user, vendor, task, and budget data.

### **Version Control**
- **Git**: Code tracking.
- **GitHub**: Repository hosting and issue tracking.

---

## Installation and Setup

### **System Requirements**
- **Server**: Apache or similar.
- **PHP Version**: 7.4+.
- **Database**: MySQL 5.7+.

### **Installation Steps**
1. Clone or download the repository.
2. Set up XAMPP/WAMP.
3. Import the database schema.
4. Configure `db.php` with database credentials.
5. Start the server and access `localhost/Raami/index.php`.

---

## Deployment Process with cPanel

### **Prerequisites**
1. A cPanel hosting account.
2. The Raami project files.
3. A MySQL database created within cPanel.

### **Steps for Deployment**
1. **Upload Files**:
   - Compress all project files into a `.zip` file.
   - Log in to cPanel and navigate to the **File Manager**.
   - Upload the `.zip` file to the `public_html` directory and extract it.

2. **Set Up the Database**:
   - Go to **MySQL Databases** in cPanel.
   - Create a new database and note the database name, username, and password.
   - Use **phpMyAdmin** to import the provided SQL file to set up the schema and data.

3. **Configure Database Connection**:
   - Open the `db.php` file in the project.
   - Update the database credentials to match the cPanel configuration:
     ```php
     $servername = "localhost";
     $username = "your_cpanel_db_username";
     $password = "your_cpanel_db_password";
     $dbname = "your_cpanel_database_name";
     ```

4. **Test the Application**:
   - Navigate to your domain (e.g., `www.yourdomain.com`) to verify that the application works as intended.
   - Debug any issues using the **Error Logs** feature in cPanel.

---

## Troubleshooting Guide

### **Common Issues and Solutions**

#### **1. Database Connection Error**
- **Error Message**: `Could not connect to the database.`
- **Solution**:
  - Verify the `db.php` configuration for correct credentials.
  - Ensure the database exists and matches the imported schema.

#### **2. File Upload Issues**
- **Error**: Files not found or broken links.
- **Solution**:
  - Check if files are uploaded in the correct `public_html` directory.
  - Verify file permissions are set to `755` for directories and `644` for files.

#### **3. Login Issues**
- **Error**: Login fails despite correct credentials.
- **Solution**:
  - Confirm that the database has the default admin credentials inserted.
  - Use this SQL query to reset the admin password:
    ```sql
    UPDATE users SET password = MD5('newpassword') WHERE email = 'admin@outlook.com';
    ```

#### **4. Missing CSS or JavaScript**
- **Issue**: Website appears unstyled or JavaScript features don’t work.
- **Solution**:
  - Ensure all paths to CSS and JS files are relative and correct.
  - Check the browser console for errors and resolve missing file paths.

---

## Future Enhancements

### **Planned Features**
1. **Payment Gateway Integration**:
   - Enable users to make secure payments for vendor services directly on the platform.
   - Use APIs like PayPal or Stripe for seamless transactions.

2. **Advanced Analytics for Admin**:
   - Provide insights into user engagement, vendor performance, and budget trends.
   - Include charts and data visualizations in the admin panel.

3. **Mobile App Development**:
   - Extend Raami’s reach by developing a mobile application for iOS and Android.
   - Synchronize data with the web platform for a unified experience.

4. **Vendor Ratings and Reviews**:
   - Allow users to rate and review vendors to improve the vendor selection process.
   - Display reviews on vendor profiles.

5. **AI-Based Recommendations**:
   - Implement machine learning algorithms to suggest vendors and budgets based on user preferences.

---

## Appendix: Database Queries

### **Create Database**
```sql
CREATE DATABASE raami;
USE raami;
```

### **Create Tables**

#### Users Table
```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    role ENUM('user', 'vendor', 'admin') DEFAULT 'user',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### Vendors Table
```sql
CREATE TABLE vendors (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    business_name VARCHAR(255) NOT NULL,
    category VARCHAR(255) NOT NULL,
    contact_info VARCHAR(255),
    status ENUM('pending', 'approved', 'rejected') DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

#### Tasks Table
```sql
CREATE TABLE tasks (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    task_name VARCHAR(255) NOT NULL,
    is_completed BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

#### Budgets Table
```sql
CREATE TABLE budgets (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    total_budget DECIMAL(10,2) NOT NULL,
    amount_spent DECIMAL(10,2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

### **Insert Default Admin**
```sql
INSERT INTO users (name, email, password, role) VALUES
('Admin', 'admin@outlook.com', MD5('admin123'), 'admin');
```