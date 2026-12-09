Blog Management System

About the Project

Blog Management System is a full-stack web application that allows users to create, manage, edit, delete, and search blog posts. It provides a simple and user-friendly interface for managing articles.

Features

- User Registration and Login
- JWT Authentication
- Create Blog Posts
- View Blog Posts
- Edit Blog Posts
- Delete Blog Posts
- Search Articles
- Filter by Category
- Pagination
- MongoDB Database Integration

Technologies Used

Frontend:

- React.js
- HTML
- CSS
- JavaScript

Backend:

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT
- bcryptjs

Project Structure

Blog-Management-System/
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── package.json
│
├── .gitignore
└── README.md

Installation and Setup

1. Clone the Repository

git clone YOUR_REPOSITORY_URL

2. Navigate to the Project

cd Blog-Management-System

3. Install Frontend Dependencies

cd frontend
npm install

4. Run Frontend

npm run dev

5. Install Backend Dependencies

Open another terminal:

cd backend
npm install

6. Configure Environment Variables

Create a ".env" file inside the backend folder:

PORT=5001
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key

7. Run Backend

   Image Upload Functionality

BlogSphere supports image uploads using Cloudinary and Multer.

Technologies Used

- Cloudinary – Cloud-based image storage.
- Multer – Handles file uploads in the backend.
- Express.js – Manages upload API routes.

Installation

Install the required dependencies:

npm install cloudinary multer

Environment Variables

Add the following variables to your backend ".env" file:

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

Never upload your actual ".env" file to GitHub.

Image Upload API

Endpoint:

POST /api/upload

Functionality:

1. Accepts image files from the frontend.
2. Multer handles the uploaded file.
3. Cloudinary stores the image.
4. The API returns the uploaded image URL.
5. The image URL can be used when creating or updating blog articles.

File Validation

The application includes the following validation:

Validation| Requirement
Maximum file size| 5 MB
Allowed formats| JPEG, PNG, WebP
File type| Image files only
Storage| Cloudinary

Invalid file types and files exceeding the maximum size are rejected.

Backend Implementation

The upload functionality is implemented using:

- Multer middleware for handling files.
- Cloudinary configuration for image storage.
- Express upload route for processing requests.
- File validation for security and reliability.

Features

- Upload blog article images.
- Store images in Cloudinary.
- Validate image formats.
- Restrict uploads to 5 MB.
- Return image URLs to the frontend.

npm run dev

📸 Screenshots

Homepage

!["Homepage"](screenshots/homepage.png)

Signup Page

!["Signup"](screenshots/signup.png)

Login Page

!["Login"](screenshots/loginpage.png)

Article Page

!["Article"](screenshots/articles.png)

Project Objective

The objective of this project is to develop a full-stack web application and gain practical experience in React, REST APIs, authentication, database integration, and CRUD operations.

Developed By

Khairunnisa Ladkhan Athani

Computer Science and Engineering
