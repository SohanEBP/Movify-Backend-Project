# Movify 🎬

### A Social Streaming Platform Database Management System

Movify is a feature-rich **Database Management System (DBMS)** project that simulates the backend architecture of a modern movie streaming platform. The system combines **OTT streaming functionalities**, **social networking features**, and **user analytics** into a single scalable relational database application.

The project supports content streaming, subscription handling, watch history tracking, user interactions, and advanced analytical reports such as a personalized **“User Wrapped Summary.”** 

---

# 🚀 Features

## 👤 User Account Management

* Create and manage user accounts
* Store user information:

  * Name
  * Email
  * Date of Birth
  * Country
  * Account Type (General/Kids)
  * Banking Details
* Manage active devices and subscriptions

---

## 💳 Subscription Management

Supports multiple OTT subscription plans:

* Mobile
* Basic
* Standard
* Premium

Features include:

* Dynamic subscription pricing
* Country-wise subscription management
* Subscription renewal tracking
* Expiry monitoring
* Inactive subscription detection 

---

## 🎥 Content Management

Movify manages both:

* Movies
* TV Shows

### Content Information

* Title
* Description
* Country of Origin
* Ratings
* Genre

### Movie Details

* Release Year
* Duration
* Ratings

### Show Details

* Number of Seasons 

---

## 🎭 Actor & Genre Management

* Actor profiles
* Languages worked in
* Actor participation tracking
* Genre-based analysis
* Number of actors in specific content 

---

## 🌐 Social Networking Features

Movify also integrates social features:

* Follow other users
* Build follower networks
* Track popular accounts
* Improve engagement

Tables:

* `Account_Followers`
* `Account_Following` 

---

## 📊 Watch History & Analytics

Tracks:

* Watch history
* Viewing duration
* Viewing trends
* User ratings and reviews

### 🎁 User Wrapped Summary

A personalized analytics report showing:

* Total watch time
* Most watched content
* Favorite genres
* Most liked content
* Watch trends over time 

---

# 🛠️ Tech Stack

* **Python**
* **MySQL**
* **PyMySQL**
* **SQL**
* **MySQL Workbench**

---

# 📂 Project Structure

```bash
movify_db-main/
│
├── source_code/
│   └── project_code.py
│
├── bb.sql
├── README.md
└── Movify_Documentation.pdf
```

---

# ⚙️ Installation & Setup

## 1️⃣ Clone the Repository

```bash
git clone <your-repository-link>
cd movify_db-main
```

---

## 2️⃣ Install Dependencies

```bash
pip3 install pymysql
```

---

## 3️⃣ Install MySQL

Download and install:

* [MySQL Server](https://dev.mysql.com/downloads/mysql/?utm_source=chatgpt.com)
* [MySQL Workbench](https://dev.mysql.com/downloads/workbench/?utm_source=chatgpt.com)

---

## 4️⃣ Start MySQL Server

```bash
brew services start mysql
```

---

## 5️⃣ Create Database

Open MySQL terminal:

```bash
mysql -u root
```

Then run:

```sql
CREATE DATABASE bb;
```

---

## 6️⃣ Import Database

Open **MySQL Workbench**:

```text
Server → Data Import
```

* Select `bb.sql`
* Choose schema `bb`
* Click **Start Import**

---

## 7️⃣ Configure Database Connection

Open:

```bash
source_code/project_code.py
```

Update:

```python
username = "root"
password = ""

con = pymysql.connect(
    host='localhost',
    port=3306,
    user=username,
    password=password,
    db='bb',
    cursorclass=pymysql.cursors.DictCursor
)
```

---

## 8️⃣ Run the Project

```bash
python3 source_code/project_code.py
```

---

# 📌 Functionalities Implemented

## ✅ CRUD Operations

### Create

* Insert Accounts
* Insert Subscriptions
* Insert Movies
* Insert Shows
* Insert Actors

### Retrieve

* Movies by Genre
* Subscription Reports
* Highly Rated Content
* User Analytics
* Watch Statistics

### Update

* Email
* Subscription Pricing
* Account Type
* Bank Details

### Delete

* Accounts
* Subscriptions
* Movies
* Shows
* Following Relationships 

---

# 📈 Advanced SQL Concepts Used

* Joins
* Nested Queries
* Aggregate Functions
* GROUP BY
* HAVING Clauses
* Transaction Management
* Relational Modeling
* Primary & Foreign Keys
* Normalization
* Data Integrity Constraints 

---

# 📊 Sample Analytical Queries

* Most Followed Account
* Average Ratings by Genre & Country
* Total Watch Hours
* Most Watched Content
* Favorite Genres
* User Wrapped Analytics 

---

# 🧩 Entity Relationship Diagram

The project includes a complete ER Diagram representing:

* Accounts
* Content
* Subscriptions
* Movies
* Shows
* Actors
* Followers
* Watch History
* Reviews

(Refer to the documentation PDF page 6.) 

---

# 🎯 Learning Outcomes

This project demonstrates:

* Real-world DBMS design
* Backend database architecture
* SQL optimization techniques
* Analytical query building
* Relational database normalization
* Social platform modeling
* Streaming platform simulation

---

# 📖 Documentation

Detailed project documentation is available in:

```text
Movify_Documentation.pdf
```



---

# 👨‍💻 Author

**Sohan Saha**
B.Tech CSE Student
Heritage Institute Of Technology

---

# ⭐ Future Enhancements

* GUI/Web Interface
* Recommendation System
* AI-based Content Suggestions
* Real-time Streaming Analytics
* Cloud Database Deployment
* REST API Integration

---

# 📜 License

This project is developed for educational and academic purposes.
