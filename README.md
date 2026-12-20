# SocialApp

A full-stack social application with a separate React frontend and Node.js backend. It gives users accounts and a shared feed, with real-time interactions powered by Socket.IO.

## Features

- User accounts with hashed passwords (bcrypt) and JWT authentication in cookies
- Posts with media uploads handled through Cloudinary
- Real-time updates and interactions with Socket.IO
- Input validation with Validator.js
- REST API built with Express, organized into controllers, routes, models, middleware, and shared library code

## Tech stack

- Frontend: React (in `Frontend/`)
- Backend: Node.js, Express (in `Backend/`)
- Database: MongoDB with Mongoose
- Real-time: Socket.IO
- Media: Cloudinary
- Auth: JSON Web Tokens, bcrypt, cookie-based sessions

## How it works

The React client talks to the Express API for account and post data. The API validates requests, stores records in MongoDB through Mongoose models, and uploads media to Cloudinary. Socket.IO keeps connected clients in sync for real-time interactions.

## Getting started

Backend:

```bash
cd Backend
npm install
npm run dev
```

The backend reads its configuration (database connection, JWT secret, and Cloudinary keys) from environment variables in a `.env` file.

Frontend:

```bash
cd Frontend
npm install
npm run dev
```
