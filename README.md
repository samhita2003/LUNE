# LUNE – AI-Powered Fashion E-Commerce Website

LUNE is an AI-powered fashion e-commerce web application focused on minimal and elegant women's dresses. It allows users to browse products, search and filter dresses, manage their shopping cart and wishlist, and complete purchases using Razorpay test payments.

The application also includes an AI Fashion Assistant powered by Ollama and the Qwen3:4B language model to provide a conversational shopping experience.

## Features

### User Authentication
- User registration and login.
- Secure authentication using JWT.
- Protected routes for authenticated users.

### Product Browsing
- Browse available dresses.
- Search products by name.
- Filter products based on category, color, price, and other available attributes.
- View individual product details.

### Shopping Cart
- Add products to the cart.
- Update product quantities.
- Remove products from the cart.
- View cart items and total price.

### Wishlist
- Add products to the wishlist.
- Remove products from the wishlist.

### Checkout and Payments
- Proceed to checkout.
- Razorpay integration in test mode.
- Test payments without processing real transactions.

### AI Fashion Assistant
- Answer general fashion-related questions.
- Understand natural-language product searches.
- Recommend matching products.
- Add requested products directly to the shopping cart.
- Ask for confirmation before logging out.
- Ask for confirmation before proceeding to checkout.

### AI Integration
- Ollama for running a local language model.
- Qwen3:4B for understanding user requests.
- FastAPI integration for processing AI shopping requests.

## Tech Stack

**Frontend**
- React.js
- Vite
- JavaScript
- HTML5
- CSS3
- Axios

**Backend**
- Python
- FastAPI
- REST APIs
- JWT Authentication

**Database**
- MySQL

**Generative AI**
- Ollama
- Qwen3:4B

**Payment Integration**
- Razorpay (Test Mode)

**Development Tools**
- Git
- GitHub
- Visual Studio Code
- Postman

## Project Structure

```text
LUNE/
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   └── .env
│
└── README.md
```

*The structure above represents the main project folders; individual files may vary.*

## Prerequisites

Make sure you have the following installed:

- Node.js and npm
- Python
- MySQL Server
- Ollama
- Git

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd LUNE
```

### 2. Set Up the Backend

Navigate to the backend folder:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment on Windows:

```bash
venv\Scripts\activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Configure your backend environment variables in the `.env` file, including the database connection, JWT secret, and Razorpay test credentials.

### 3. Set Up MySQL

- Start your MySQL server.
- Create the database required by the application.
- Configure the database connection details in the backend `.env` file.
- Ensure the required tables are available.

### 4. Set Up Ollama

Install Ollama and download the Qwen3:4B model:

```bash
ollama pull qwen3:4b
```

Ensure the Ollama service is running before using the AI Fashion Assistant.

### 5. Start the Backend Server

From the backend directory, run:

```bash
uvicorn main:app --reload
```

The FastAPI server will be available at:

```text
http://127.0.0.1:8000
```

### 6. Set Up the Frontend

Open another terminal and navigate to the frontend folder:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL displayed in your terminal to access LUNE.

## Payment Testing

LUNE uses Razorpay in test mode.

- No real money is charged.
- Use Razorpay's test credentials and test payment methods.
- Live payment processing is not enabled.

## AI Shopping Assistant Workflow

1. The user enters a message in the AI chat interface.
2. The frontend sends the request to the FastAPI backend.
3. The backend uses Ollama with the Qwen3:4B model to understand the user's intent.
4. Based on the intent, the backend searches for matching products or handles the requested action.
5. The frontend displays the response and performs the appropriate action, such as adding a product to the cart.

## Future Improvements

- Expand AI-powered product discovery.
- Improve product recommendations.
- Add more personalized shopping experiences.
- Enhance the overall user interface and shopping experience.

## Author

Developed as a full-stack e-commerce project with Generative AI integration.

---

**LUNE – Discover Your Style.**
