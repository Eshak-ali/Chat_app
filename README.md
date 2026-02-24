[Site](https://chat-desktop-promo.lovable.app) Chat_app
Features as send a message group chat send images photos amnd couments
💬 Chat Desktop Application

A real-time desktop chat application built with Electron + Angular (Frontend) and Express.js (Backend).
The app supports private chat, group chat, reactions, authentication, notifications, auto-updates, and real-time communication using Socket.IO.

🖥 Desktop Application (Electron)

The desktop version is built using Electron, which wraps the Angular frontend and provides native desktop capabilities.

🔹 Electron Features

Runs Angular frontend inside Electron

IPC communication between Angular and Electron (send/receive data & trigger functions)

Local data storage using electron-store

App notifications

Auto update support using electron-updater

GitHub integration for publishing and checking updates

📦 Electron Packages

electron – Core framework to build cross-platform desktop apps.

electron-store – Stores login/session data securely on the user’s system.

electron-updater – Enables automatic application updates.

@types/electron – Type definitions for Electron (TypeScript support).

🎨 Frontend – Angular (v19)

The frontend is developed using Angular 19 and communicates with Electron via IPC and with the backend via REST APIs and Socket.IO.

🔐 Authentication

Login with validation

Register with validation

Forgot password functionality

Auth Guard protects:

Chat Page

People Page

Group Page

Auth Guard uses Login Service

Login Service communicates with Electron via IPC

Electron stores session data using electron-store

💬 Chat Page (Private Messaging)

Features:

Real-time messaging using socket.io

Send & receive messages

Edit message

Delete message

Block / Unblock users

Reactions on hover

Emoji picker (external emoji API)

Rich text editor using Quill

Supports bold, italic, lists

Copy-paste images

Image sending support

👥 People Page

Shows:

All users

Active users (online/offline)

Displays only users:

Who sent you a message

Or whom you sent a message

Real-time status using Socket.IO

Protected by Auth Guard

👨‍👩‍👧 Group Page

Features:

Create group

Leave group

Remove member (Admin only)

Group messaging via Socket.IO

Messages received only when user is inside group

Protected by Auth Guard

🔔 Activity Page

Displays reactions for:

Private chats

Group chats

Real-time updates using Socket.IO

Option to send message directly to private chat

📌 Sidebar

Navigation icons for:

Chat

People

Groups

Activity

Red notification badges

Real-time unread message count via Socket.IO

🔎 Header

Search bar (search users via backend API)

User profile popup

View profile details

Edit profile

Email OTP verification

OTP sent using SendGrid

📦 Angular Dependencies Explanation
Core Angular Packages

@angular/core – Main Angular framework.

@angular/common – Common directives (ngIf, ngFor).

@angular/forms – Template-driven & reactive forms.

@angular/router – Routing between pages.

@angular/platform-browser – Browser support.

@angular/platform-browser-dynamic – Dynamic rendering.

@angular/compiler – Angular template compilation.

UI & Chat Enhancements

ngx-quill – Angular wrapper for Quill editor.

quill – Rich text editor.

@ctrl/ngx-emoji-mart – Emoji picker component.

marked – Markdown parser.

@fortawesome/fontawesome-free – Icons.

Real-Time & Utilities

socket.io-client – Real-time communication with backend.

rxjs – Reactive programming (observables).

zone.js – Angular change detection support.

tslib – TypeScript runtime helpers.

Dev Dependencies

@angular/cli – Angular command-line tool.

@angular-devkit/build-angular – Build system.

@angular/compiler-cli – Angular compiler for AOT.

typescript – TypeScript language support.

karma / jasmine – Unit testing framework.

karma-chrome-launcher – Run tests in Chrome.

karma-coverage – Code coverage reports.

⚙ Backend – Express.js

The backend is built using Express.js with MySQL database and Socket.IO for real-time communication.

Hosted on:

Railway (Backend + MySQL)

🗂 Backend Architecture

Database Configuration

Routes

Controllers

Services

Models

Utilities

☁ Storage Services

Cloudinary – Image storage

Supabase – Video storage

SendGrid – Email & OTP

Multer – File uploads

🔐 Backend Features

JWT Authentication

Password hashing using bcrypt

Private messaging

Group messaging

Message reactions

Block / Unblock system

OTP email verification

Real-time communication using Socket.IO

MySQL database (Railway hosted)

📦 Backend Dependencies Explanation

express – Web framework.

mysql2 – MySQL database driver.

socket.io – Real-time communication.

jsonwebtoken – JWT authentication.

bcryptjs – Password hashing.

cors – Cross-origin resource sharing.

dotenv – Environment variable management.

multer – File upload handling.

multer-storage-cloudinary – Upload directly to Cloudinary.

cloudinary – Image cloud storage.

@supabase/supabase-js – Video storage management.

@sendgrid/mail – Send emails & OTP.

nodemailer – Email service alternative.

axios – HTTP requests.

nodemon – Development auto-restart.

railway – Railway deployment CLI.

🚀 Deployment

Backend: Railway

Database: Railway MySQL

Auto Updates: GitHub Releases via Electron Updater

🔄 Real-Time Communication

All real-time features use:

Socket.IO

Private chat

Group chat

Online/offline status

Reactions

Notification badges

Activity updates

🛠 Tech Stack Summary
Layer	Technology
Desktop	Electron
Frontend	Angular 19
Backend	Express.js
Database	MySQL (Railway)
Real-time	Socket.IO
Image Store	Cloudinary
Video Store	Supabase
Email OTP	SendGrid
Updates	Electron Updater + GitHub
