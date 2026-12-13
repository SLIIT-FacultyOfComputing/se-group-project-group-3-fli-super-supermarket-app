<div align="center">

# 🛒 FLI Super - Supermarket Web Application

[![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4.5-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-19.0.0-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactjs.org/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)

**A full-stack supermarket web application for browsing groceries, managing shopping carts, placing orders with email confirmation, and administering store inventory, orders, and promotions.**

[About](#-about) •
[Features](#-features) •
[Tech Stack](#-tech-stack) •
[Installation](#-installation) •
[Authentication](#-authentication--authorization) •
[Usage](#-usage) •
[API Endpoints](#-api-endpoints) •
[Project Structure](#-project-structure) •
[Contributing](#-contributing)

</div>

---

## 📋 About

FLI Super is a full-stack e-commerce web application built with React and Spring Boot for online grocery shopping. Customers can browse products by category, search and sort the catalog, manage a persistent shopping cart, view active promotions, and complete checkout with automated order confirmation emails. The application uses JWT-based authentication with `USER` and `ADMIN` roles and includes dedicated admin pages for managing products, orders, and promotional codes.

## ✨ Features

### Customer Features
- 🛍️ **Product Browsing** - Browse groceries by category with pagination and sorting (Featured, Price: Low to High / High to Low, Name: A–Z / Z–A)
- 🔍 **Search & Category Filtering** - Search products by name and filter by store category
- 🛒 **Shopping Cart** - Create a cart, add items, update quantities, remove items, clear the cart, and see live totals and navbar cart count updates
- 💳 **Checkout & Order Confirmation** - Enter delivery details, choose Home Delivery or Store Pickup, select Cash on Delivery (COD) or Credit/Debit Card (form-based entry), apply a promo code discount, automatically deduct product stock, view the order confirmation summary (`/orderconfirmation`), and receive an SMTP confirmation email
- 🎟️ **Promotions & Promo Codes** - View active offers and promo codes on the Promotions page (`/promotions`)
- 👤 **User Accounts & Profile** - Register (`/register`), log in (`/login`), view and update profile details (`/profile`), and log out
- 📱 **Responsive Navigation** - Desktop and mobile navigation bar with cart badge and profile access

### Admin Features
- 📊 **Admin Dashboard** - Central navigation panel (`/admin/dashboard`) linking to Manage Products, Manage Orders, Manage Discounts, and Admin Profile
- 📦 **Product Management** - Searchable product inventory table (`/products`) with add and update forms, local product image uploads, and product deletion
- 📋 **Order Management** - View Pending and Processed orders (`/orders`), inspect full order details in a modal, and toggle order status between `PENDING` and `PROCESSED`
- 🏷️ **Promo Code Management** - Create, edit, and delete promo codes (`/viewpromocodes`) with discount percentages, validity date ranges, and active/inactive status
- 🛡️ **Admin Registration & Role Assignment** - Dedicated admin registration page (`/admin/register`) backed by an `admin_emails` whitelist (`POST /admin/emails`) for assigning the `ADMIN` role

## 🚀 Tech Stack

### Frontend
- **React** `19.0.0` (`react-scripts` `5.0.1` / Create React App)
- **React Router** (`react-router-dom` `7.4.1`)
- **HTML5**, **CSS3**, **JavaScript (ES6+)**
- **Fetch API** for communicating with the REST backend

### Backend
- **Java** `21`
- **Spring Boot** `3.4.5`
- **Spring Web** (REST controllers & multipart file uploads)
- **Spring Security** & **JJWT** `0.11.5` (stateless JWT authentication)
- **Spring Data JPA** & **Hibernate**
- **Spring Boot Mail** (SMTP order confirmation emails)
- **Jakarta Validation** & **Lombok**
- **Apache Maven** (with Maven Wrapper `mvnw` / `mvnw.cmd`)

### Database
- **MySQL** `8.0` (primary relational database)
- **H2 Database** (optional in-memory database via the `dev` Spring profile)

## 📦 Installation

### Prerequisites
- **Java 21** or higher
- **Node.js 18+** and **npm**
- **MySQL 8.0+** (optional if running the backend with the `dev` H2 in-memory profile)

### Local Development Setup

1. **Clone the Repository**
   ```bash
   git clone https://github.com/SLIIT-FacultyOfComputing/se-group-project-group-3-fli-super-supermarket-app.git
   cd se-group-project-group-3-fli-super-supermarket-app
   ```

2. **Backend Setup**
   - Create a MySQL database named `flisuperdb`:
     ```sql
     CREATE DATABASE flisuperdb;
     ```
   - Update `backend/src/main/resources/application.properties` with your local MySQL credentials, JWT secret, and SMTP mail settings (for order confirmation emails):
     ```properties
     spring.datasource.url=jdbc:mysql://localhost:3306/flisuperdb
     spring.datasource.username=<your-mysql-username>
     spring.datasource.password=<your-mysql-password>

     spring.mail.host=smtp.gmail.com
     spring.mail.port=587
     spring.mail.username=<your-smtp-email>
     spring.mail.password=<your-smtp-app-password>
     ```
   - Run the backend using the Maven Wrapper:
     ```bash
     cd backend
     # macOS / Linux
     ./mvnw spring-boot:run

     # Windows (PowerShell / CMD)
     .\mvnw.cmd spring-boot:run
     ```
   - *(Optional)* To run locally without MySQL using the in-memory H2 database defined in `backend/src/main/resources/application-dev.properties`:
     ```bash
     ./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
     ```
   - The backend starts on `http://localhost:8080`. Uploaded product images are stored locally under `frontend/public/uploads/product-images/` and served at `/uploads/**`.

3. **Frontend Setup**
   ```bash
   cd frontend
   npm install
   npm start
   ```
   - The React development server starts on `http://localhost:3000` and sends API requests to `http://localhost:8080`.

## 🔐 Authentication & Authorization

### JWT Authentication Flow
1. **Register / Authenticate** - Users register via `POST /api/v1/auth/register` or sign in via `POST /api/v1/auth/authenticate`.
2. **Role Assignment** - If the user's email exists in the `admin_emails` table, `ADMIN` is assigned; otherwise, `USER` is assigned.
3. **Token Issuance** - The backend returns a signed JWT and the user's role (`USER` or `ADMIN`).
4. **Authenticated Requests** - Protected endpoints (`/user/**`, `/admin/**`) expect `Authorization: Bearer <token>` in the request header.

### Security Features
- Stateless session management (`SessionCreationPolicy.STATELESS`) via Spring Security
- Custom `JwtAuthenticationFilter` validating Bearer tokens on incoming requests
- BCrypt password hashing (`BCryptPasswordEncoder`)
- CORS configured for `http://localhost:3000`

## 🎯 Usage

### For Customers
1. **Register & Log In** - Create an account at `/register` and sign in at `/login`.
2. **Browse & Search** - Explore featured categories on `/home` or browse, search, filter by category, and sort products on `/productPage`.
3. **Manage Cart** - Add items to your cart and adjust quantities or clear items on `/cart`.
4. **View Promotions** - Check active promo codes on `/promotions`.
5. **Checkout** - Enter delivery information, select Home Delivery or Store Pickup, choose Cash on Delivery or Credit/Debit Card, optionally apply a promo code, and confirm the order on `/checkout`.
6. **Order Confirmation** - View your order summary on `/orderconfirmation` and check your inbox for the confirmation email.
7. **Profile** - View or edit your personal details on `/profile`.

### For Administrators
1. **Admin Sign-In** - Register at `/admin/register` (using an email registered in `admin_emails`) and log in at `/login`.
2. **Admin Dashboard** - Navigate store management tools from `/admin/dashboard`.
3. **Manage Products** - Add new products with images, edit product details, search inventory, or remove items at `/products`.
4. **Process Orders** - Review Pending and Processed orders, inspect order details, and update order status at `/orders`.
5. **Manage Promo Codes** - Create, edit, and delete promotional codes at `/viewpromocodes`.
6. **Admin Profile** - View and update account details at `/profile`.

## 🔌 API Endpoints

### Authentication
- `POST /api/v1/auth/register` - Register a new user
- `POST /api/v1/auth/authenticate` - Authenticate and receive a JWT

### User Profile *(JWT required)*
- `GET /user/profile` - Fetch the authenticated user's profile
- `PUT /user/profile` - Update the authenticated user's profile

### Products & Categories
- `GET /products` - List all products
- `GET /products/{id}` - Get product details by ID
- `GET /products/?query=<term>` - Search products by query
- `POST /products/add` - Create a product (`multipart/form-data` with optional image)
- `PUT /products/{id}` - Update a product (`multipart/form-data` with optional image)
- `DELETE /products/{id}` - Delete a product by ID
- `GET /categories` - List all product categories

### Cart & Checkout
- `POST /cart` - Create a new shopping cart
- `GET /cart/{id}` - Get cart contents and total price
- `POST /cart/{cartId}/items` - Add a product to the cart
- `PUT /cart/{cartId}/items/{productId}` - Update item quantity in the cart
- `DELETE /cart/{cartId}/items/{productId}` - Remove an item from the cart
- `DELETE /cart/{cartId}` - Clear all items from the cart
- `POST /cart/{cartId}/checkout` - Place an order, deduct stock, clear cart, and send confirmation email

### Orders
- `GET /orders` - List all orders
- `GET /orders/{orderId}` - Get detailed information for a specific order
- `PUT /orders/{orderId}` - Update order status (`PENDING` or `PROCESSED`)

### Promo Codes
- `GET /promocodes` - List all promo codes
- `GET /promocodes/active` - List active promo codes
- `GET /promocodes/{id}` - Get a promo code by ID
- `GET /promocodes/validate/{code}` - Validate a promo code against active flag and date range
- `POST /promocodes` - Create a new promo code
- `PUT /promocodes/{id}` - Update an existing promo code
- `DELETE /promocodes/{id}` - Delete a promo code

### Admin *(JWT required)*
- `POST /admin/emails` - Whitelist an email address for `ADMIN` role assignment

## 🏗️ Project Structure

```
se-group-project-group-3-fli-super-supermarket-app/
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/org/group3/backend/
│   │   │   │   ├── auth/            # Auth controller, service, and DTOs
│   │   │   │   ├── config/          # Security, JWT, CORS, and static resource config
│   │   │   │   ├── controller/      # REST controllers
│   │   │   │   ├── dto/             # Request/response DTOs
│   │   │   │   ├── model/           # JPA entities and enums
│   │   │   │   ├── repository/      # Spring Data JPA repositories
│   │   │   │   ├── service/         # Business logic and email service
│   │   │   │   └── BackendApplication.java
│   │   │   └── resources/
│   │   │       ├── application.properties
│   │   │       └── application-dev.properties
│   │   └── test/java/org/group3/backend/
│   ├── mvnw
│   ├── mvnw.cmd
│   └── pom.xml
├── frontend/
│   ├── public/                      # Static assets & uploaded product images
│   ├── src/
│   │   ├── assets/                  # Logos and background images
│   │   ├── components/              # Page and UI components + CSS
│   │   ├── utils/                   # Cart and category helpers
│   │   ├── App.js                   # React Router configuration
│   │   └── index.js
│   └── package.json
└── README.md
```

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. **Fork the Repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/se-group-project-group-3-fli-super-supermarket-app.git
   ```

2. **Create a Feature Branch**
   ```bash
   git checkout -b feature/amazing-feature
   ```

3. **Commit Your Changes**
   ```bash
   git commit -m "Add some amazing feature"
   ```

4. **Push to the Branch**
   ```bash
   git push origin feature/amazing-feature
   ```

5. **Open a Pull Request**

### Coding Standards
- Follow Java naming conventions for backend code
- Use ESLint for frontend code formatting
- Write meaningful commit messages
- Add comments for complex logic
- Update documentation as needed

## 👥 Team

Developed by **Group 3** as part of the Software Engineering module (SE2072) at SLIIT.

## 📞 Support

For support, please open an issue in the GitHub repository or contact the development team.

---

<div align="center">

**⭐ Star this repository if you find it helpful!**

Made with ❤️ by Group 3

</div>
