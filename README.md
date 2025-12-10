# Book Shop API

A complete REST API for a book shop with user authentication and a Node.js client demonstrating different asynchronous programming patterns.

## 📋 Project Overview

This project implements:
- **Backend API Server**: Express.js REST API with 9 endpoints (5 public + 2 auth + 2 authenticated)
- **Node.js Client**: Demonstrates 4 different async patterns (callbacks, promises, async/await)
- **Authentication**: JWT-based authentication for protected routes
- **In-Memory Database**: Simple data storage for books and users

## 🚀 Quick Start

### Prerequisites
- Node.js (v14 or higher)
- npm

### Installation

1. **Navigate to project directory:**
```bash
cd "c:/Users/meixu/OneDrive/Desktop/coursera task"
```

2. **Install dependencies:**
```bash
npm install
```

### Running the Application

**Start the API Server:**
```bash
npm run start:server
```
Server will run on `http://localhost:5000`

**Run the Client (in a new terminal):**
```bash
npm run start:client
```

## 📚 API Documentation

### Base URL
```
http://localhost:5000
```

---

## Public Endpoints

### Task 1: Get All Books
```http
GET /books
```

**Response:**
```json
{
  "success": true,
  "books": [
    {
      "isbn": "978-0-13-468599-1",
      "author": "Robert C. Martin",
      "title": "Clean Code: A Handbook of Agile Software Craftsmanship",
      "reviews": []
    }
  ]
}
```

---

### Task 2: Get Book by ISBN
```http
GET /isbn/:isbn
```

**Example:**
```bash
curl http://localhost:5000/isbn/978-0-13-468599-1
```

**Response:**
```json
{
  "success": true,
  "book": {
    "isbn": "978-0-13-468599-1",
    "author": "Robert C. Martin",
    "title": "Clean Code: A Handbook of Agile Software Craftsmanship",
    "reviews": []
  }
}
```

---

### Task 3: Get Books by Author
```http
GET /author/:author
```

**Example:**
```bash
curl http://localhost:5000/author/Martin
```

**Response:**
```json
{
  "success": true,
  "books": [...],
  "count": 3
}
```

---

### Task 4: Get Books by Title
```http
GET /title/:title
```

**Example:**
```bash
curl http://localhost:5000/title/Clean
```

**Response:**
```json
{
  "success": true,
  "books": [...],
  "count": 2
}
```

---

### Task 5: Get Book Reviews
```http
GET /review/:isbn
```

**Example:**
```bash
curl http://localhost:5000/review/978-0-13-468599-1
```

**Response:**
```json
{
  "success": true,
  "isbn": "978-0-13-468599-1",
  "title": "Clean Code: A Handbook of Agile Software Craftsmanship",
  "reviews": [
    {
      "username": "john_doe",
      "review": "Excellent book!",
      "createdAt": "2024-12-10T08:30:00.000Z"
    }
  ]
}
```

---

### Task 6: Register New User
```http
POST /register
Content-Type: application/json

{
  "username": "john_doe",
  "password": "password123"
}
```

**Response:**
```json
{
  "success": true,
  "message": "User registered successfully",
  "username": "john_doe"
}
```

---

### Task 7: Login as Registered User
```http
POST /login
Content-Type: application/json

{
  "username": "john_doe",
  "password": "password123"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Login successful",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "username": "john_doe"
}
```

---

## Authenticated Endpoints

> **Note:** These endpoints require a valid JWT token in the Authorization header:
> ```
> Authorization: Bearer <your_token_here>
> ```

### Task 8: Add/Modify Book Review
```http
PUT /auth/review/:isbn
Authorization: Bearer <token>
Content-Type: application/json

{
  "review": "This is an excellent book on software craftsmanship!"
}
```

**Response (New Review):**
```json
{
  "success": true,
  "message": "Review added successfully",
  "review": {
    "username": "john_doe",
    "review": "This is an excellent book on software craftsmanship!",
    "createdAt": "2024-12-10T08:30:00.000Z"
  }
}
```

**Response (Modified Review):**
```json
{
  "success": true,
  "message": "Review updated successfully",
  "review": {
    "username": "john_doe",
    "review": "Updated review text",
    "updatedAt": "2024-12-10T09:00:00.000Z"
  }
}
```

---

### Task 9: Delete Book Review
```http
DELETE /auth/review/:isbn
Authorization: Bearer <token>
```

**Response:**
```json
{
  "success": true,
  "message": "Review deleted successfully"
}
```

---

## 🖥️ Node.js Client Program

The client program demonstrates 4 different asynchronous patterns:

### Task 10: Get All Books (Async Callback)
Uses traditional callback pattern with error-first convention.

```javascript
getAllBooks((error, data) => {
  if (error) {
    console.error('Error:', error);
  } else {
    console.log('Books:', data.books);
  }
});
```

### Task 11: Search by ISBN (Promises)
Uses Promise-based approach with `.then()` and `.catch()`.

```javascript
searchByISBN('978-0-13-468599-1')
  .then(data => console.log('Book:', data.book))
  .catch(error => console.error('Error:', error));
```

### Task 12: Search by Author (Async/Await)
Uses modern async/await syntax with try-catch.

```javascript
async function search() {
  try {
    const data = await searchByAuthor('Martin');
    console.log('Books:', data.books);
  } catch (error) {
    console.error('Error:', error);
  }
}
```

### Task 13: Search by Title (Async/Await)
Similar to Task 12, demonstrates async/await pattern.

```javascript
async function search() {
  try {
    const data = await searchByTitle('Clean');
    console.log('Books:', data.books);
  } catch (error) {
    console.error('Error:', error);
  }
}
```

---

## 🧪 Testing Guide

### 1. Test Server Endpoints

**Start the server:**
```bash
npm run start:server
```

**Test public endpoints:**
```bash
# Get all books
curl http://localhost:5000/books

# Get book by ISBN
curl http://localhost:5000/isbn/978-0-13-468599-1

# Search by author
curl http://localhost:5000/author/Martin

# Search by title
curl http://localhost:5000/title/Clean

# Get reviews
curl http://localhost:5000/review/978-0-13-468599-1
```

**Test authentication:**
```bash
# Register a user
curl -X POST http://localhost:5000/register \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","password":"test123"}'

# Login
curl -X POST http://localhost:5000/login \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","password":"test123"}'
```

**Test authenticated endpoints:**
```bash
# Save the token from login response
TOKEN="your_token_here"

# Add a review
curl -X PUT http://localhost:5000/auth/review/978-0-13-468599-1 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"review":"Great book!"}'

# Delete a review
curl -X DELETE http://localhost:5000/auth/review/978-0-13-468599-1 \
  -H "Authorization: Bearer $TOKEN"
```

### 2. Test Client Program

**Ensure server is running, then:**
```bash
npm run start:client
```

**Expected output:**
- Task 10: List of all books using callback
- Task 11: Single book details using promises
- Task 12: Books by author using async/await
- Task 13: Books by title using async/await

---

## 📁 Project Structure

```
coursera-task/
├── server/
│   ├── index.js              # Main server file
│   ├── data/
│   │   └── books.js          # In-memory database
│   ├── routes/
│   │   ├── public.js         # Public routes (Tasks 1-7)
│   │   └── auth.js           # Authenticated routes (Tasks 8-9)
│   ├── middleware/
│   │   └── auth.js           # JWT authentication middleware
│   └── utils/
│       └── jwt.js            # JWT utilities
├── client/
│   ├── index.js              # Main client program
│   ├── methods/
│   │   ├── getAllBooks.js    # Task 10: Async callback
│   │   ├── searchByISBN.js   # Task 11: Promises
│   │   ├── searchByAuthor.js # Task 12: Async/await
│   │   └── searchByTitle.js  # Task 13: Async/await
│   └── config.js             # API configuration
├── package.json
└── README.md
```

---

## 🔑 Key Features

- ✅ **9 REST API Endpoints**: Complete CRUD operations for books and reviews
- ✅ **JWT Authentication**: Secure token-based authentication
- ✅ **4 Async Patterns**: Callbacks, Promises, and Async/Await
- ✅ **In-Memory Storage**: Simple and fast data storage
- ✅ **Error Handling**: Comprehensive error handling throughout
- ✅ **Clean Code**: Well-organized and documented codebase

---

## 📝 Task Completion Checklist

- [x] Task 1: Get all books
- [x] Task 2: Get book by ISBN
- [x] Task 3: Get books by Author
- [x] Task 4: Get books by Title
- [x] Task 5: Get book reviews
- [x] Task 6: Register new user
- [x] Task 7: Login as registered user
- [x] Task 8: Add/Modify book review (authenticated)
- [x] Task 9: Delete book review (authenticated)
- [x] Task 10: Get all books using async callback
- [x] Task 11: Search by ISBN using Promises
- [x] Task 12: Search by Author using Async/Await
- [x] Task 13: Search by Title using Async/Await
- [ ] Task 14: Submit GitHub link

---

## 🛠️ Technologies Used

- **Node.js**: JavaScript runtime
- **Express.js**: Web framework
- **Axios**: HTTP client
- **jsonwebtoken**: JWT authentication
- **cors**: Cross-Origin Resource Sharing
- **body-parser**: Request body parsing

---

## 📄 License

ISC

---

## 👨‍💻 Author

Created for Coursera Book Shop API Assignment
"# book-shop" 
