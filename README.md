# Hotel Management System

A full‑stack **Hotel Management System** built using **Java EE technologies** to streamline hotel operations such as room booking, availability checking, staff management, facilities, and feedback handling. The system provides secure admin authentication, real‑time validations, and a responsive UI for efficient management.

🚀 Features

👤 User Module

* User registration and login
* Profile management
* Room browsing and booking
* Room availability checking based on date range and quantity
* Feedback submission (only for logged‑in users)

🏨 Hotel & Room Management

* Room CRUD operations (with image upload)
* Hotel details management (multiple images supported)
* Room availability validation to prevent overbooking

🧑‍💼 Admin Module

* Secure admin login (Session / JWT based)
* Manage users and roles
* Manage rooms, facilities, staff, and features
* Booking management with status flow:

  * PENDING
  * CONFIRMED
  * CANCEL REQUEST
  * FINALIZED
* Invoice generation

🧾 Additional Modules

* Facilities management
* Staff management
* Features management
* Feedback management

---
🛠️ Tech Stack

 Backend

* Java EE
* JPA (Hibernate)
* EJB (Local)
* Servlets
* REST APIs (where applicable)

Frontend

* JSP
* HTML5 / CSS3
* Bootstrap (consistent responsive layout)

Database

* MySQL
* phpMyAdmin

Tools & IDE

* NetBeans 24
* Maven
* Apache Tomcat / GlassFish

---

Project Structure (Simplified)

```
Hotel-Management-System/
│
├── src/main/java/
│   ├── controller/        # Servlets
│   ├── ejb/               # EJB Beans
│   ├── entity/            # JPA Entities
│   └── util/              # Utility classes
│
├── src/main/webapp/
│   ├── admin/             # Admin JSP pages
│   ├── user/              # User JSP pages
│   ├── assets/            # CSS, JS, Images
│   └── WEB-INF/
│
├── pom.xml
└── README.md
```

---

⚙️ Setup & Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/your-username/Hotel-Management-System.git
   ```

2. **Import project**

   * Open NetBeans
   * Import as *Maven Web Project*

3. **Configure Database**

   * Create a MySQL database
   * Import provided `.sql` file (if available)
   * Update database credentials in `persistence.xml`

4. **Add Server**

   * Configure Apache Tomcat / GlassFish in NetBeans

5. **Run the Project**

   * Clean & Build
   * Deploy and run on server

---

🔐 Authentication & Security

* Session‑based authentication for JSP modules
* JWT‑based authentication for REST APIs
* Role‑based access control (Admin / User)

---

📌 Future Enhancements

* Online payment gateway integration
* Email/SMS booking notifications
* Advanced search and filtering
* Reports & analytics dashboard

---

 👨‍💻 Author

**Ansh Patel**
M.Sc. IT – VNSGU

---

📄 License

This project is created for **educational purposes**. Feel free to use and modify it.
