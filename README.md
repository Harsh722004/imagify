# Imagify

Imagify is a full-stack web application designed for image generation and manipulation, featuring user authentication, a credit system, and integration with payment gateways.

## Table of Contents

- [Features](#features)
- [Technologies Used](#technologies-used)
  - [Client-Side](#client-side)
  - [Server-Side](#server-side)
- [Setup Instructions](#setup-instructions)
  - [Prerequisites](#prerequisites)
  - [Client Setup](#client-setup)
  - [Server Setup](#server-setup)
- [Usage](#usage)

## Features

- **User Authentication:** Secure user registration, login, and verification.
- **Image Generation/Manipulation:** Core functionality for generating and modifying images.
- **Credit System:** Users can purchase credits to utilize image processing features.
- **Payment Gateway Integration:** Seamless payment processing via Razorpay and Stripe.
- **Responsive User Interface:** A modern and intuitive design built with React and Tailwind CSS.

## Technologies Used

### Client-Side

- **React.js:** A JavaScript library for building user interfaces.
- **Vite:** A fast build tool for modern web projects.
- **Tailwind CSS:** A utility-first CSS framework for rapid UI development.
- **React Router DOM:** For declarative routing in React applications.
- **Axios:** Promise-based HTTP client for making API requests.
- **Framer Motion:** A production-ready motion library for React.
- **React Toastify:** For easy toast notifications.
- **ESLint:** For code linting.

### Server-Side

- **Node.js & Express.js:** A robust backend framework for building RESTful APIs.
- **MongoDB & Mongoose:** A NoSQL database and an elegant MongoDB object modeling for Node.js.
- **JWT (JSON Web Tokens):** For secure user authentication.
- **Bcrypt:** For hashing passwords.
- **Dotenv:** For managing environment variables.
- **CORS:** Middleware for enabling Cross-Origin Resource Sharing.
- **Nodemon:** A tool that helps develop Node.js based applications by automatically restarting the node application when file changes in the directory are detected.
- **Razorpay:** A payment gateway for processing online payments.
- **Stripe:** Another popular payment gateway for online transactions.

## Setup Instructions

### Prerequisites

Before you begin, ensure you have the following installed:

- Node.js (v18 or higher recommended)
- npm (Node Package Manager)
- MongoDB (local installation or a cloud service like MongoDB Atlas)

### Client Setup

1.  **Navigate to the client directory:**

    ```bash
    cd client
    ```

2.  **Install dependencies:**

    ```bash
    npm install
    ```

3.  **Create a `.env` file in the `client` directory and add your environment variables.**

    Example `.env` file:

    ```
    VITE_SERVER_URL=http://localhost:5000
    ```

4.  **Start the client development server:**

    ```bash
    npm run dev
    ```

    The client application should now be running at `http://localhost:5173` (or another port if 5173 is in use).

### Server Setup

1.  **Navigate to the server directory:**

    ```bash
    cd server
    ```

2.  **Install dependencies:**

    ```bash
    npm install
    ```

3.  **Create a `.env` file in the `server` directory and add your environment variables.**

    Example `.env` file:

    ```
    PORT=5000
    MONGO_URI=your_mongodb_connection_string
    JWT_SECRET=your_jwt_secret_key
    RAZORPAY_KEY_ID=your_razorpay_key_id
    RAZORPAY_KEY_SECRET=your_razorpay_key_secret
    STRIPE_SECRET_KEY=your_stripe_secret_key
    ```

    - `MONGO_URI`: Your MongoDB connection string (e.g., `mongodb://localhost:27017/imagify` or your MongoDB Atlas connection string).
    - `JWT_SECRET`: A strong, random string for JWT signing.
    - `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET`: Your Razorpay API keys.
    - `STRIPE_SECRET_KEY`: Your Stripe secret key.

4.  **Start the server:**

    ```bash
    npm run server
    ```

    The server should now be running at `http://localhost:5000` (or the port specified in your `.env` file).

## Usage

Once both the client and server are running, you can access the Imagify application through your web browser. Register a new account, log in, and start exploring the image generation and manipulation features. You can purchase credits to unlock full functionality.
