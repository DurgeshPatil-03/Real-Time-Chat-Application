# 💬 Real-Time Chat Application

A modern **Real-Time Chat Application** built using **Python, Django, Django Channels, WebSockets, Bootstrap, JavaScript, HTML, CSS, and SQLite**.

The application allows users to create chat rooms, communicate instantly in real-time, upload files, share images, edit and delete messages, view online users, and enjoy a modern responsive interface with Dark Mode.

---

## 📸 Project Preview

> Add screenshots here after deployment.

### Home Page
![Home Screenshot](https://github.com/DurgeshPatil-03/Real-Time-Chat-Application/blob/88df3ef350b3fcec9dd2a042427f53a4fc479196/screenshots/Home.png)

### Chat Room
![Chat Screenshot](https://github.com/DurgeshPatil-03/Real-Time-Chat-Application/blob/88df3ef350b3fcec9dd2a042427f53a4fc479196/screenshots/Chatroom.png)

### Dashboard
![Dashboard Screenshot](https://github.com/DurgeshPatil-03/Real-Time-Chat-Application/blob/88df3ef350b3fcec9dd2a042427f53a4fc479196/screenshots/Dashboard.png)

---

# 🚀 Features

## 👤 User Authentication

- User Registration
- User Login
- User Logout
- Secure Authentication
- Password Protection

---

## 👨‍💼 User Profile

- Update Profile
- Upload Profile Picture
- View User Profile

---

## 💬 Chat Rooms

- Create Chat Room
- Join Chat Room
- Search Rooms
- View Existing Rooms

---

## ⚡ Real-Time Chat

- Instant Messaging using WebSockets
- Live Message Delivery
- Chat History
- Auto Scroll
- Real-Time Updates

---

## 🟢 Online Users

- Live Online User List
- Automatic Join Notification
- Automatic Leave Notification

---

## ⌨ Typing Indicator

- Displays

```
Rahul is typing...
```

while another user is typing.

---

## 😀 Emoji Picker

Users can insert emojis directly into messages.

Example

```
Hello 😊😂❤️🔥
```

---

## ✏ Message Editing

- Edit Own Messages
- Real-Time Update
- Edited Label

---

## 🗑 Message Delete

- Delete Own Messages
- Real-Time Remove

---

## 📁 File Sharing

Supports

- Images
- PDF
- DOC
- DOCX
- TXT
- ZIP

Features

- Upload Files
- Open Files
- Download Files
- Image Preview

---

## 🌙 Dark Mode

- Light Theme
- Dark Theme
- Theme saved using Local Storage

---

## 📊 Analytics Dashboard

Dashboard includes

- Total Users
- Total Rooms
- Total Messages
- Shared Files
- Online Users
- Most Active Room
- Most Active User
- Today's Messages
- Recently Created Rooms
- Top 5 Active Rooms
- Top 5 Active Users
- Message Analytics Chart
- Project Overview Chart

---

## 🎨 UI Enhancements

- Responsive Design
- Bootstrap UI
- Smooth Animations
- Loading Screen
- Toast Notifications
- Form Validation
- Empty State Screens

---

## ⚠ Custom Error Pages

- Custom 404 Page
- Custom 500 Page

---

# 🛠 Technologies Used

### Backend

- Python
- Django
- Django Channels
- ASGI
- WebSocket

### Frontend

- HTML5
- CSS3
- JavaScript (ES6)
- Bootstrap 5

### Database

- SQLite

### Charts

- Chart.js

### Other Libraries

- Bootstrap Icons
- Emoji Picker
- Local Storage API

---

# 📂 Project Structure

```
chatproject/
│
├── chat/
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── consumers.py
|   ├── create_profiles.py
|   ├── signals.py
|   ├── tests.py
│   ├── models.py
│   ├── views.py
│   ├── forms.py
│   ├── urls.py
│   ├── routing.py
│
├── chatproject/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
|   ├── __init__.py
|   ├── wsgi.py
│
├── media/
├── static/
├── templates/
├── screenshots/
├── README.md
├── .gitignore
├── manage.py
└── requirements.txt
```

---

# ⚙ Installation

## Clone Repository

```bash
https://github.com/DurgeshPatil-03/Real-Time-Chat-Application
```

---

## Go to Project

```bash
cd realtime-chat-app
```

---

## Create Virtual Environment

Windows

```bash
python -m venv venv
```

Activate

```bash
venv\Scripts\activate
```

Linux / Mac

```bash
source venv/bin/activate
```

---

## Install Requirements

```bash
pip install -r requirements.txt
```

---

## Apply Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

---

## Create Superuser

```bash
python manage.py createsuperuser
```

---

## Run Server

```bash
python manage.py runserver
```

Visit

```
http://127.0.0.1:8000/
```

---

# 📊 Dashboard

Dashboard provides

- User Statistics
- Message Statistics
- Room Statistics
- File Statistics
- Activity Charts

---

# 🔐 Authentication

- Django Authentication System
- Login Required Pages
- Secure Sessions
- CSRF Protection

---

# 📸 Screenshots

Add screenshots after deployment.


screenshots/

### Home Page
![Home Screenshot](https://github.com/DurgeshPatil-03/Real-Time-Chat-Application/blob/88df3ef350b3fcec9dd2a042427f53a4fc479196/screenshots/Home.png)

### Login Page
![Login Screenshot](https://github.com/DurgeshPatil-03/Real-Time-Chat-Application/blob/dea1ddf4af2479e57f68977a8878d5abe9e76579/screenshots/Login.png)

### Register Page
![Register Screenshot](https://github.com/DurgeshPatil-03/Real-Time-Chat-Application/blob/dea1ddf4af2479e57f68977a8878d5abe9e76579/screenshots/Register.png)

### Dashboard Page
![Dashboard Screenshot](https://github.com/DurgeshPatil-03/Real-Time-Chat-Application/blob/dea1ddf4af2479e57f68977a8878d5abe9e76579/screenshots/Dashboard.png)

### Chatroom Page
![Chatroom Screenshot](https://github.com/DurgeshPatil-03/Real-Time-Chat-Application/blob/dea1ddf4af2479e57f68977a8878d5abe9e76579/screenshots/Chatroom.png)

### Profile Page
![Profile Screenshot](https://github.com/DurgeshPatil-03/Real-Time-Chat-Application/blob/dea1ddf4af2479e57f68977a8878d5abe9e76579/screenshots/Profilepage.png)

### Darkmode

### Home Page
![Darkmode Screenshot](https://github.com/DurgeshPatil-03/Real-Time-Chat-Application/blob/88df3ef350b3fcec9dd2a042427f53a4fc479196/screenshots/Home-Darkmode.png)

### Dashboard
![Darkmode Screenshot](https://github.com/DurgeshPatil-03/Real-Time-Chat-Application/blob/88df3ef350b3fcec9dd2a042427f53a4fc479196/screenshots/Dashboard-Darkmode.png)

### Chat Room
![Darkmode Screenshot](https://github.com/DurgeshPatil-03/Real-Time-Chat-Application/blob/88df3ef350b3fcec9dd2a042427f53a4fc479196/screenshots/Chatroom-Darkmode.png)

---

# 🎯 Learning Outcomes

This project helped in understanding

- Django Framework
- Django ORM
- Authentication
- CRUD Operations
- Django Channels
- WebSockets
- Real-Time Communication
- JavaScript DOM Manipulation
- AJAX / Fetch API
- File Upload
- Bootstrap UI
- Chart.js
- Responsive Design
- Project Architecture

---

# 🚀 Future Improvements

- Private Chat
- Voice Messages
- Video Calling
- Message Reactions
- Push Notifications
- Read Receipts
- Redis Channel Layer
- PostgreSQL Database
- Docker Deployment

---

# 👨‍💻 Developed By

**Durgesh Shewale**

Full Stack Python/Django Developer

📧 Email: your-email@example.com

🔗 LinkedIn:
https://www.linkedin.com/in/durgesh-shewale

💻 GitHub:
https://github.com/DurgeshPatil-03

---

# ⭐ If you like this project

Please give it a ⭐ on GitHub.

---

## License

This project is created for educational and portfolio purposes.
