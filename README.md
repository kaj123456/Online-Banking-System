Online Banking System (MERN Stack)

This is an Online Banking System built using the MERN stack (MongoDB, Express.js, React.js, Node.js). The project allows users to perform banking operations like account management, money transfers, transaction history, and more.

Features

- User authentication and authorization
- View account details
- Perform money transfers between accounts
- Transaction history with timestamps
- Responsive and user-friendly interface
- RESTful API architecture
- Secure data storage using MongoDB

Technologies Used

- Frontend: React.js, HTML, CSS
- Backend: Node.js, Express.js
- Database: MongoDB
- Authentication: JWT (JSON Web Tokens)

Installation and Setup

Prerequisites

You need to have the following installed on your computer:

- Node.js
- MongoDB
- Git

Steps to Run Locally

1. Clone the repository

   git clone https://github.com/kaj123456/online-banking-system.git
   cd online-banking-system

2. Install dependencies for both client and server

   cd server
   npm install
   cd ../client
   npm install

3. Set up environment variables

   Create a .env file inside the server folder with the following:

   PORT=5000
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_secret_key

4. Run the backend server

   cd server
   npm start

5. Run the frontend server

   cd client
   npm start

6. Open http://localhost:3000 in your browser to use the app.

How to Contribute

- Fork the repository
- Create a new branch
- Make your changes
- Submit a pull request


