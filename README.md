# 🛒 VoKart - MERN E-Commerce Application

VoKart is a full-stack e-commerce web application built using the MERN stack with Firebase authentication and modern UI.

---

## 🚀 Features

- 🔐 User Authentication (Firebase)
- 🛍️ Product Listing & Management
- 🛒 Add to Cart & Checkout
- 📦 Product Management
- 🔑 Token-based Authentication
- ⚡ Fast UI with Vite + React
- 🎨 Styled using Tailwind CSS
-  Payment Integration (Razorpay)

---

## 🧑‍💻 Tech Stack

### Frontend
- React (Vite)
- Redux Toolkit
- Tailwind CSS
- Axios

### Backend
- Node.js
- Express.js
- MongoDB (Atlas)
- Mongoose

### Other Tools
- Firebase (Authentication)

---

## 📁 Project Structure

VoKart/
│
├── VoKart-Ui/        # Frontend (React + Vite)
├── VoKart-Api/       # Backend (Node + Express)

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the repo

git clone [https://github.com/your-username/vokart.git  ](https://github.com/asifmohamed491-code/vokart.git) <br>
cd vokart

---

### 2️⃣ Setup Backend

cd VoKart-Api  
npm install  

Create `.env` file:

MONGO_URI=your_mongodb_uri  
PORT=8080  

Run backend:

npm start  

---

### 3️⃣ Setup Frontend

cd VoKart-Ui  
npm install  

Create `.env` file:

VITE_LOCAL_URL=http://localhost:8080/  
VITE_FIREBASE_API_KEY=your_key  
VITE_FIREBASE_AUTH_DOMAIN=your_domain  

Run frontend:

npm run dev  

---

## 🌐 API Endpoints

- POST /api/user/register  
- POST /api/user/login  
- GET /api/product  
- POST /api/product  

---


## ✨ Future Improvements

- Image Upload (Cloudinary)
- Order Tracking
- Admin Dashboard

---

## 💙 Author

Developed by **Asif**
