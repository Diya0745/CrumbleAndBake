# 🍰 CrumbleAndBake – Online Bakery Website

CrumbleAndBake is a full-stack online bakery website that allows customers to explore a variety of bakery products, add their favourite items to a shopping cart, and place orders online.

The website also includes an admin dashboard that helps the bakery manage products, track customer orders, and view customer messages.

The project aims to provide a simple, attractive, and user-friendly online shopping experience for bakery customers.

## 🌐 Live Demo

- **Live Website:** https://crumbleandbake.onrender.com
- **Admin Login:** https://crumbleandbake.onrender.com/admin.html
- **GitHub Repository:** https://github.com/Diya0745/CrumbleAndBake

## ✨ Features

### 🛍️ Customer Features
- Browse bakery products across different categories.
- Explore cakes, cookies, chocolates, brownies, and pastries.
- Add products to the shopping cart.
- Update product quantities in the cart.
- View the total order amount.
- Place orders online.
- Send messages through the contact form.

### 🔐 Admin Features
- Admin login and authentication.
- View customer orders.
- Add new bakery products.
- Edit existing product details.
- Delete products.
- Update order statuses.
- View customer messages.

## 🛠️ Technologies Used

### Frontend
- HTML5 – Website structure
- CSS3 – Styling and responsive design
- JavaScript – Dynamic functionality and user interactions

### Backend
- Node.js – Server-side runtime environment
- Express.js – Backend framework and API development

### Database
- MongoDB Atlas – Cloud database for storing products, orders, and customer messages

### Tools & Deployment
- Visual Studio Code – Code editor
- Git & GitHub – Version control and source code management
- Render – Frontend and backend deployment

## 🏗️ Project Architecture

CrumbleAndBake follows a full-stack architecture consisting of three main components:

1. **Frontend:** Built using HTML, CSS, and JavaScript. It provides the customer interface and admin dashboard.
2. **Backend:** Built using Node.js and Express.js. It handles API requests, user authentication, product management, and order processing.
3. **Database:** MongoDB Atlas stores product information, customer orders, and contact messages.

### Application Workflow

- Customers interact with the frontend to browse products and place orders.
- The frontend sends requests to the backend through REST APIs.
- The backend processes the requests and communicates with MongoDB Atlas.
- The database stores and retrieves the required information.
- The backend sends responses back to the frontend.

## 🚀 Run Locally

Follow these steps to run CrumbleAndBake on your local machine.

### 1. Clone the Repository

```bash
git clone https://github.com/Diya0745/CrumbleAndBake.git
```

### 2. Open the Project

Open the cloned project folder in Visual Studio Code.

### 3. Install Backend Dependencies

Navigate to the backend folder and run:

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the backend folder and configure the required environment variables, including the MongoDB connection string and admin credentials.

### 5. Start the Backend Server

Run the backend using the start command configured in `package.json`.

### 6. Open the Frontend

Run the frontend using a local development server.

**Note:** Do not upload your `.env` file or expose database credentials and secret keys.

## 📁 Project Structure

```text
## 📁 Project Structure

```text
CrumbleAndBake/
│
├── assets/
├── backend/
│   ├── models/
│   ├── auth.js
│   ├── seed.js
│   ├── server.js
│   └── package.json
│
├── css/
├── js/
│
├── about.html
├── admin.html
├── categories.html
├── checkout.html
├── contact.html
├── gallery.html
├── index.html
├── menu.html
│
├── package.json
├── .gitignore
└── README.md
```

## 👩‍💻 Author

**CrumbleAndBake** was developed as a full-stack web development project.

**GitHub:** [Diya0745](https://github.com/Diya0745)

---

⭐ If you like this project, feel free to explore the repository!