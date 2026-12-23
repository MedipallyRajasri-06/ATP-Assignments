# Blog Application Backend

A full-featured blog application backend built with Express.js and MongoDB. This API supports multi-role authentication (USER, AUTHOR, ADMIN), article management, commenting system, and secure image uploads to Cloudinary.

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Environment Variables](#environment-variables)
- [API Endpoints](#api-endpoints)
- [Database Models](#database-models)
- [Authentication & Security](#authentication--security)
- [Error Handling](#error-handling)

## Overview

This backend serves as the API server for a multi-role blogging platform where:
- **Users** can view articles and leave comments
- **Authors** can create, edit, and manage their articles
- **Admins** have elevated privileges for platform management

The application implements JWT-based authentication, password hashing with bcryptjs, and image uploads to Cloudinary.

## Tech Stack

- **Node.js & Express.js** - Server framework
- **MongoDB & Mongoose** - Database and ODM
- **JWT (jsonwebtoken)** - Authentication tokens
- **bcryptjs** - Password hashing
- **Cloudinary** - Image storage and CDN
- **Multer** - File upload handling
- **Cors** - Cross-origin resource sharing
- **Cookie-parser** - HTTP cookie handling
- **Dotenv** - Environment variable management

## Project Structure

```
backend/
├── APIs/
│   ├── UserAPI.js          # User routes (view articles, add comments)
│   ├── AuthorAPI.js        # Author routes (create, edit, delete articles)
│   ├── AdminAPI.js         # Admin routes (future implementations)
│   └── CommonAPI.js        # Auth routes (register, login, logout)
├── config/
│   ├── cloudinary.js       # Cloudinary configuration
│   ├── cloudinaryUpload.js # Cloudinary upload utility
│   └── multer.js           # Multer file upload configuration
├── middlewares/
│   └── VerifyToken.js      # JWT verification middleware
├── models/
│   ├── UserModel.js        # User schema and model
│   └── ArticleModel.js     # Article and Comment schema
├── server.js               # Main application entry point
└── package.json            # Project dependencies
```

## Installation

### Prerequisites
- Node.js (v14 or higher)
- MongoDB instance (local or MongoDB Atlas)
- Cloudinary account for image uploads

### Setup Steps

1. **Clone and navigate to backend directory**
   ```bash
   cd backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Create .env file**
   ```bash
   touch .env
   ```

4. **Configure environment variables** (see [Environment Variables](#environment-variables))

5. **Start the server**
   ```bash
   node server.js
   ```
   The server will run on `http://localhost:5000` (or the port specified in .env)

## Environment Variables

Create a `.env` file in the backend directory with the following variables:

```env
# Database
DB_URL=mongodb+srv://username:password@cluster.mongodb.net/blog-app

# Server
PORT=5000

# JWT Secret
SECRET_KEY=your_jwt_secret_key_here

# Cloudinary Configuration
CLOUD_NAME=your_cloudinary_cloud_name
API_KEY=your_cloudinary_api_key
API_SECRET=your_cloudinary_api_secret
```

## API Endpoints

### Authentication Routes (`/auth`)

#### Register User/Author
```http
POST /auth/users
Content-Type: multipart/form-data

{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@example.com",
  "password": "securePassword123",
  "role": "USER" | "AUTHOR",
  "profileImageUrl": [File] (optional)
}

Response: { "message": "User created" }
```

#### Login
```http
POST /auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "securePassword123"
}

Response: {
  "message": "Login successful",
  "payload": {
    "_id": "user_id",
    "firstName": "John",
    "email": "john@example.com",
    "role": "USER",
    "profileImageUrl": "cloudinary_url"
  }
}
```

#### Logout
```http
GET /auth/logout

Response: { "message": "Logout successful" }
```

### User Routes (`/user-api`)
Authentication Required: USER role

#### Get All Active Articles
```http
GET /user-api/articles
Headers: { "Authorization": "Bearer token" }

Response: {
  "message": "articles",
  "payload": [...articles]
}
```

#### Add Comment to Article
```http
PUT /user-api/articles
Headers: { "Authorization": "Bearer token" }
Content-Type: application/json

{
  "articleId": "article_id",
  "comment": "Great article!"
}

Response: {
  "message": "Comment added successfully",
  "payload": {...updatedArticle}
}
```

### Author Routes (`/author-api`)
Authentication Required: AUTHOR role

#### Create New Article
```http
POST /author-api/article
Headers: { "Authorization": "Bearer token" }
Content-Type: application/json

{
  "author": "author_id",
  "title": "Article Title",
  "category": "Technology",
  "content": "Article content..."
}

Response: { "message": "Article published successfully" }
```

#### Get Author's Articles
```http
GET /author-api/articles
Headers: { "Authorization": "Bearer token" }

Response: {
  "message": "articles",
  "payload": [...author_articles]
}
```

#### Update Article
```http
PUT /author-api/articles
Headers: { "Authorization": "Bearer token" }
Content-Type: application/json

{
  "articleId": "article_id",
  "title": "Updated Title",
  "category": "Updated Category",
  "content": "Updated content..."
}

Response: {
  "message": "Article modified",
  "payload": {...updatedArticle}
}
```

#### Delete/Deactivate Article (Soft Delete)
```http
PATCH /author-api/articles
Headers: { "Authorization": "Bearer token" }
Content-Type: application/json

{
  "articleId": "article_id",
  "isArticleActive": false
}

Response: {
  "message": "Article modified",
  "payload": {...updatedArticle}
}
```

### Admin Routes (`/admin-api`)
Authentication Required: ADMIN role
*Future implementations for admin panel functionality*

## Database Models

### User Model
```javascript
{
  _id: ObjectId (auto-generated)
  firstName: String (required)
  lastName: String (optional)
  email: String (required, unique)
  password: String (required, hashed)
  role: String (enum: ["USER", "AUTHOR", "ADMIN"], required)
  profileImageUrl: String (Cloudinary URL, optional)
  isUserActive: Boolean (default: true)
  createdAt: Date (auto-generated)
  updatedAt: Date (auto-generated)
}
```

### Article Model
```javascript
{
  _id: ObjectId (auto-generated)
  author: ObjectId (ref: User, required)
  title: String (required)
  category: String (required)
  content: String (required)
  comments: [
    {
      user: ObjectId (ref: User)
      comment: String
    }
  ]
  isArticleActive: Boolean (default: true)
  createdAt: Date (auto-generated)
  updatedAt: Date (auto-generated)
}
```

## Authentication & Security

### JWT Token Implementation
- Tokens are signed with `SECRET_KEY` and expire in **1 hour**
- Tokens are stored as **HTTP-only cookies** for security
- Token contains: `id`, `email`, `role`, `firstName`, `lastName`, `profileImageUrl`

### Middleware: VerifyToken
- Verifies JWT token from cookies
- Checks user role authorization
- Attaches user info to request object
- Returns 401 for invalid tokens, 403 for unauthorized access

### Password Security
- Passwords are hashed using **bcryptjs** with salt rounds of 12
- Plain passwords are never stored in database

### CORS Configuration
- Origin: `http://localhost:5173` (Frontend dev server)
- Credentials: enabled for cookie-based authentication

## Error Handling

The application includes comprehensive error handling:

- **Validation Errors** (400): Schema validation failures
- **Cast Errors** (400): Invalid MongoDB object IDs
- **Duplicate Entry Errors** (409): Email or unique field conflicts
- **Not Found Errors** (404): Invalid resource paths
- **Authorization Errors** (403): Insufficient permissions
- **Server Errors** (500): Unexpected server-side issues

## File Upload Configuration

### Cloudinary Integration
- Image files are temporarily stored in memory by Multer
- Uploaded to Cloudinary for CDN storage
- Secure URL returned to client
- Failed uploads trigger automatic cleanup from Cloudinary

## API Testing

HTTP request files are included for testing:
- `user-req.http` - User API endpoints
- `author-req.http` - Author API endpoints
- `admin-req.http` - Admin API endpoints

Use REST Client extension in VS Code or tools like Postman to test endpoints.

cloudinaryUpload.js
-------------------
import cloudinary from "./cloudinary.js";

export const uploadToCloudinary = (buffer) => {
  return new Promise((resolve, reject) => {
    const stream = cloudinary.uploader.upload_stream({ folder: "blog_users" }, (err, result) => {
      if (err) return reject(err);
      resolve(result);
    });
    stream.end(buffer);
  });
};
