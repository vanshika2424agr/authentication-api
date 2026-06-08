# Authentication API

A beginner-friendly REST API built with Node.js, Express, MongoDB, and JWT Authentication.

## Features

* User Registration
* User Login
* Password Hashing using bcrypt
* JWT Authentication
* Protected Routes
* User Profile Endpoint
* MongoDB Database Integration

## Tech Stack

* Node.js
* Express.js
* MongoDB Atlas
* Mongoose
* bcrypt
* JSON Web Token (JWT)
* dotenv

## Project Structure

```text
src
├── controllers
├── middlewares
├── models
├── routes
└── app.js

server.js
.env
```

## Installation

1. Clone the repository

```bash
git clone <repository-url>
```

2. Install dependencies

```bash
npm install
```

3. Create a `.env` file

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

4. Start the server

```bash
npm run dev
```

## API Endpoints

### Register User

```http
POST /api/auth/register
```

Request Body:

```json
{
  "username": "vanshika",
  "email": "vanshika@gmail.com",
  "password": "123456"
}
```

### Login User

```http
POST /api/auth/login
```

Request Body:

```json
{
  "email": "vanshika@gmail.com",
  "password": "123456"
}
```

### Get Profile (Protected Route)

```http
GET /api/auth/profile
```

Headers:

```http
Authorization: Bearer <jwt_token>
```

## Authentication Flow

1. User registers with email and password.
2. Password is hashed using bcrypt before storing in MongoDB.
3. User logs in with valid credentials.
4. Server generates a JWT token.
5. Client sends the token in the Authorization header.
6. Middleware verifies the token before allowing access to protected routes.

## Learning Outcomes

This project helped me understand:

* REST API Development
* Express Routing
* MVC Architecture
* MongoDB & Mongoose
* Password Hashing
* JWT Authentication
* Middleware
* Error Handling
* Environment Variables

```
```
