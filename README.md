# 🛒 E-Commerce Web Application

A full-stack **E-Commerce Web Application** built using **Spring Boot** for the backend and **HTML, CSS, and JavaScript** for the frontend. This project demonstrates core concepts of REST APIs, MVC architecture, database integration, and responsive UI design.

---

## 📌 Project Overview

This E-Commerce application allows users to browse products, register/login, add items to cart, and place orders. It is designed to showcase backend development skills using Spring Boot along with frontend technologies.

---

## 🛠️ Technologies Used

### 🔹 Backend

* Java (Core Java, Java 8)
* Spring Boot
* Spring MVC
* Spring Data JPA (Hibernate)
* RESTful APIs
* MySQL Database
* Maven

### 🔹 Frontend

* HTML5
* CSS3
* JavaScript (ES6)
* Bootstrap (optional, if used)

### 🔹 Tools

* Eclipse / IntelliJ IDEA
* Postman (API testing)
* Git & GitHub

---

## 📂 Project Structure

```
E-COMMERCEproject
│
├── src/main/java
│   └── com.example.ecommerce
│       ├── controller
│       ├── service
│       ├── repository
│       ├── entity
│       └── EcommerceApplication.java
│
├── src/main/resources
│   ├── static
│   │   ├── css
│   │   ├── js
│   │   └── images
│   ├── templates
│   │   └── *.html
│   └── application.properties
│
├── pom.xml
└── README.md
```

---

## ⚙️ Features

* User Registration & Login
* Product Listing
* Add to Cart
* Order Placement
* REST API integration
* Responsive UI

---

## 🗄️ Database Configuration

Update `application.properties` file:

```
spring.datasource.url=jdbc:mysql://localhost:3306/ecommerce_db
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

## ▶️ How to Run the Project

### Backend (Spring Boot)

1. Clone the repository:

   ```
   git clone https://github.com/your-username/ECOMMERCEproject.git
   ```
2. Open the project in Eclipse or IntelliJ
3. Update database credentials in `application.properties`
4. Run the application:

   ```
   mvn spring-boot:run
   ```
5. Server will start at:

   ```
   http://localhost:8080
   ```

### Frontend

* Open `.html` files from `src/main/resources/templates`
* Static files (CSS/JS) are inside `static` folder

---

## 🔗 API Testing

Use **Postman** to test APIs:

* GET Products
* POST Create User
* POST Orders

---

## 🚀 Future Enhancements

* Payment Gateway Integration
* Admin Dashboard
* Product Search & Filters
* JWT Authentication

---

## 👩‍💻 Developer

**Neha Waghmare**
Aspiring Java Backend Developer
Skills: Java, Spring Boot, HTML, CSS, JavaScript

---

## 📜 License

This project is for learning and educational purposes.

---

✨ *Feel free to fork this repository and contribute!*
