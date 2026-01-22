Awesome project 👌
Below is a **clean, professional `README.md`** you can directly use for your **Cloud Storage / Google-Drive-like project**.

You can **copy–paste this as `README.md`** in the root of your GitHub repository.

---

# ☁️ Cloud Storage Project (Google Drive Clone)

A full-stack **Cloud Storage / Drive-like web application** built using **React, Node.js, PostgreSQL, and AWS S3**.
Users can securely upload, organize, share, and manage files and folders with authentication.

---

## 🚀 Features

### 🔐 Authentication

* User registration & login (JWT based)
* Secure password hashing using **bcrypt**
* Protected routes with middleware

### 📁 Folder Management

* Auto-created **Root folder**
* Create sub-folders
* Rename / delete folders
* Navigate back to parent folders

### 📄 File Management

* Upload files (Drag & Drop supported)
* Download files securely
* Rename files
* Move files between folders
* Delete files

### 🔗 File Sharing

* Generate **public share links**
* Time-limited **pre-signed URLs** using AWS S3
* No authentication required to access shared files

### ☁️ Cloud Storage

* Files stored securely in **AWS S3**
* Private bucket (no public access)
* Access controlled via IAM policies

### 🔍 UI Features

* Google Drive-like UI
* Search files & folders
* Three-dot context menu for file/folder actions
* Profile section with logout
* Responsive layout

---

## 🛠️ Tech Stack

### Frontend

* **React (Vite)**
* Axios
* CSS (Custom UI)
* Drag & Drop API

### Backend

* **Node.js**
* Express.js
* JWT Authentication
* Multer (file uploads)

### Database

* **PostgreSQL**
* Folder & file hierarchy

### Cloud

* **AWS S3**
* Pre-signed URLs
* IAM secure access

---

## 📂 Project Structure

```bash
cloud-storage-project/
│
├── apps/
│   ├── api/                  # Backend (Node.js)
│   │   ├── src/
│   │   │   ├── routes/
│   │   │   │   ├── auth.js
│   │   │   │   ├── folders.js
│   │   │   │   └── files.js
│   │   │   ├── middleware/
│   │   │   │   └── auth.js
│   │   │   ├── db.js
│   │   │   ├── s3.js
│   │   │   └── server.js
│   │   └── .env
│   │
│   └── web/                  # Frontend (React)
│       ├── src/
│       │   ├── Auth.jsx
│       │   ├── Drive.jsx
│       │   ├── api.js
│       │   └── drive.css
│       └── vite.config.js
│
└── README.md
```

---

## ⚙️ Environment Variables

### Backend `.env`

```env
PORT=8081
DATABASE_URL=postgresql://user:password@localhost:5432/cloud_storage
JWT_SECRET=your_jwt_secret

AWS_ACCESS_KEY_ID=xxxx
AWS_SECRET_ACCESS_KEY=xxxx
AWS_REGION=ap-south-1
AWS_S3_BUCKET=cloud-storage-harshith-2026
```

---

## 🧪 Database Schema (PostgreSQL)

### Users

```sql
users (
  id UUID PRIMARY KEY,
  email TEXT UNIQUE,
  password_hash TEXT,
  created_at TIMESTAMP
)
```

### Folders

```sql
folders (
  id UUID PRIMARY KEY,
  name TEXT,
  parent_id UUID,
  owner_id UUID,
  created_at TIMESTAMP
)
```

### Files

```sql
files (
  id UUID PRIMARY KEY,
  name TEXT,
  s3_key TEXT,
  size BIGINT,
  mime_type TEXT,
  folder_id UUID,
  owner_id UUID,
  share_token UUID,
  created_at TIMESTAMP
)
```

---

## ▶️ Running the Project

### 1️⃣ Backend

```bash
cd apps/api
npm install
npm run dev
```

Backend runs on:

```
http://localhost:8081
```

---

### 2️⃣ Frontend

```bash
cd apps/web
npm install
npm run dev
```

Frontend runs on:

```
http://localhost:5173
```

---

## 🔐 Security Highlights

* Passwords hashed with **bcrypt**
* JWT-based authentication
* Private S3 bucket
* Pre-signed URLs for downloads
* IAM policy-restricted access

---

## 📸 Screenshots

* Login UI
* Drive UI
* Folder navigation
* File share link
* Drag & Drop upload

*(Add screenshots in GitHub repo if required)*

---

## 🌱 Future Improvements

* Folder sharing
* File preview (PDF / Images)
* Storage usage indicator
* Trash / Restore feature
* Expiring share links
* OAuth login (Google)

---

## 👨‍💻 Author

**THEJASWI CK**
B.Tech – Computer Science & Engineering
Cloud Storage Project

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!
Feel free to fork and improve.

---

