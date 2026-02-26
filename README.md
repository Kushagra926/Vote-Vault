## Vote-Vault

A secure, role-based voting system backend built with **Node.js**, **Express**, and **MongoDB**.  
Designed with production-grade architecture, authentication, and strict voting integrity enforcement.

---

## Overview

Vote-Vault is a secure backend system that enables role-based voting functionality with strict enforcement of:

- One-person-one-vote policy

- Role-based access control (Admin / Voter)

- Secure authentication using JWT

- Password hashing using bcrypt

- Real-time vote result aggregation

- This project focuses on backend architecture, security, and data integrity.

---


## Features

### User Management

- User registration with unique Aadhar number

- Secure login using JWT

- Password hashing with bcrypt

- Profile retrieval

- Password update with old password verification

### Role-Based Access Control

Two roles:

- 'voter'

- 'admin'

- Admin - only candidate management

- Voters restricted to a single vote

- Admins are not allowed to vote

### Voting System

-  Enforces one vote per voter

-  Prevents admin voting

-  Atomic vote count updates

-  Tracks voter history with timestamps

### Live Results

-  Public endpoint for vote counts

-  Sorted by popularity (descending)

--- 

## Tech Stack

- **Node.js**
- **Express.js**
- **MongoDB**
- **Mongoose**
- **JWT (jsonwebtoken)**
- **Bcrypt**
- **Dotenv**

---

## Project Structure

### Vote-Vault/
│
├── src/
│   ├── config/
│   ├── models/
│   ├── controllers/
│   ├── services/
│   ├── routes/
│   ├── middlewares/
│   ├── utils/
│   └── app.js
│
├── server.js
├── .env
└── package.json

The architecture follows a clean modular pattern inspired by enterprise backend systems.

---

## Authentication Flow

- User logs in using Aadhar number + password

- Server validates credentials
 
- JWT token is generated
 
- Protected routes require valid JWT
 
- Role-based middleware enforces permissions

---

## Database Models

### User

- Name  
- Age (>18 required)  
- Email (unique)  
- Mobile  
- Address  
- Aadhar Number (unique)  
- Password (hashed)  
- Role (`voter` / `admin`)  
- isVoted (boolean) 

### Candidate

- Name  
- Party  
- Age  
- voters (array of user references + timestamp)  
- voteCount (auto-incremented) 

---

## Installation

- git clone https://github.com/Kushagra926/Vote-Vault.git
- cd VoteVault
- npm install

---


## API Endpoints

## User Routes

| Method | Endpoint               | Description                |
| ------ | ---------------------- | -------------------------- |
| POST   | /user/signup           | Register new user          |
| POST   | /user/login            | Login & receive JWT        |
| GET    | /user/profile          | Get logged-in user profile |
| PUT    | /user/profile/password | Update password            |



## Candidate Routes

| Method | Endpoint              | Access     |
| ------ | --------------------- | ---------- |
| POST   | /candidate            | Admin only |
| PUT    | /candidate/:id        | Admin only |
| DELETE | /candidate/:id        | Admin only |
| POST   | /candidate/vote/:id   | Voter only |
| GET    | /candidate/vote/count | Public     |


---

## Core Engineering Highlights

- Enforced single-vote constraint

- Role-based middleware protection

- Secure password hashing using pre-save hooks

- JWT-based stateless authentication

- Clean separation of concerns (Controller-Service pattern)

- Environment-based configuration

---

## Security Considerations

- Passwords are hashed before storage
 
- JWT secret stored in environment variables
 
- Role verification middleware
 
- Validation to prevent underage voting
 
- Unique Aadhar enforcement at DB level


