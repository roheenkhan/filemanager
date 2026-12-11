🚀 Smart Social Information File System (SIFS)

A Smart and Secure MERN Stack File Management Application

SIFS is a full-stack file management application designed to help users upload, organize, search, manage, and share files efficiently. It combines a modern React interface with a Node.js, Express, and MongoDB backend.

⸻

✨ Key Features

* 📤 File Upload: Upload files with metadata, tags, and contextual information.
* 🔍 Smart Search: Search files and identify duplicate files using SHA-256 hashing.
* 📁 File Organization: Manage files across content, archive, and deletion spaces.
* 🔗 File Sharing: Generate expiring and revocable file-sharing links.
* 📊 Activity History: Browse file activity and knowledge relationships.
* 🔐 Authentication: Secure access using JWT-based authentication.

🛠️ Tech Stack

Technology	Purpose
React.js	Frontend user interface
Vite	Frontend development and build
Node.js	Backend runtime
Express.js	REST API
MongoDB	Database
Mongoose	Database object modeling
JWT	Authentication
JavaScript	Application development

📂 Project Structure

filemanager/
│
├── backend/
│   ├── src/
│   ├── uploads/
│   ├── package.json
│   └── README.md
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── .gitignore
├── package.json
└── README.md

⚙️ Installation and Setup

Prerequisites

* Node.js 18 or newer
* MongoDB
* Git

1. Clone the repository

git clone https://github.com/roheenkhan/filemanager.git
cd filemanager

2. Set up the backend

cd backend
npm install

Create your environment file:

Copy-Item .env.example .env

Configure backend/.env with your MongoDB connection string and a strong JWT secret.

Start the backend:

npm run dev

3. Set up the frontend

Open another terminal:

cd frontend
npm install

Create the frontend environment file:

Copy-Item .env.example .env

Start the frontend:

npm run dev

Open the local URL displayed by Vite, normally:

http://localhost:5173

🔒 Security

* Environment files are excluded from Git.
* JWT secrets should be kept private.
* Uploaded files and database data should be backed up separately.

📸 Screenshots

Screenshots of the application’s interface will be added here.

👨‍💻 Project Repository

GitHub: https://github.com/roheenkhan/filemanager

⸻

⭐ If you find this project interesting, consider giving the repository a star!
