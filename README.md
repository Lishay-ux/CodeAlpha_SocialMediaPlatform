# 📱 MiniSocial — Full-Stack Social Media Platform

## 📌 Project Description

MiniSocial is a lightweight, full-stack social media web application that allows users to share their thoughts, photos, and moments — similar to Instagram/Twitter but in a simplified version.

Built as Task 2 for **CodeAlpha Full Stack Development Internship**.
<img width="1894" height="999" alt="image" src="https://github.com/user-attachments/assets/b8bc3f7c-7c5f-4328-807b-d3989d1d88ed" />

---

## 🏗️ Architecture (Full Stack)

| Layer | Tech | Role |
|-------|------|------|
| **Frontend** | HTML5 + CSS3 + Vanilla JavaScript | Responsive SPA, no page reloads |
| **Backend** | Node.js + Express.js | REST API server, JWT auth, file handling |
| **Database** | SQLite3 | File-based relational DB |
| **File Storage** | Multer (disk storage) | Local image uploads (avatars & post photos) |

---

## ✨ Key Features

| Feature | Detail |
|---------|--------|
| 🔐 **Authentication** | Secure register/login with bcrypt password hashing + JWT tokens |
| 👤 **User Profiles** | Custom display name, bio, profile photo upload |
| 📝 **Posts** | Create text/image posts, delete own posts |
| 💬 **Comments** | Comment on any post, threaded view |
| ❤️ **Likes** | Like/unlike posts with live count |
| ➕ **Follow System** | Follow/unfollow users, personalized feed |
| 🔍 **Search** | Real-time user search with dropdown |
| 📱 **Responsive** | Mobile + desktop friendly UI |

---

## 🗄️ Database Schema

```
users        → id, username, password, display_name, bio, avatar_url
posts        → id, user_id, content, image_url, created_at
comments     → id, post_id, user_id, content, created_at
likes        → id, post_id, user_id (unique combo)
followers    → id, follower_id, following_id (unique combo)
```

---

## 🚀 How It Works

1. User **register/login** karta hai → JWT token localStorage mein save hota hai
2. **Feed page** pe apne + followed users ke posts dikhte hain
3. **"Add Photo"** se image upload hoti hai (`public/uploads/` mein save)
4. **Profile page** pe stats (posts, followers, following) real-time update hote hain
5. **"Edit Profile"** se name, bio, aur avatar change kar sakta hai

---

## 📦 Installation & Setup

### Prerequisites
- Node.js (v16+)
- npm

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/Lishay-ux/CodeAlpha_SocialMediaPlatform.git
cd CodeAlpha_SocialMediaPlatform

# 2. Install dependencies
npm install

# 3. Start the server
npm start
```

Server will run on `http://localhost:3000`

---

## 🛠️ API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login user |
| GET | `/api/posts/feed` | Get feed posts |
| POST | `/api/posts` | Create new post |
| DELETE | `/api/posts/:id` | Delete post |
| POST | `/api/comments` | Add comment |
| POST | `/api/likes/toggle` | Like/unlike post |
| POST | `/api/follow/toggle` | Follow/unfollow user |
| GET | `/api/users/search?q=` | Search users |
| GET | `/api/users/:id` | Get user profile |

---

## 📁 Project Structure

```
mini-social/
├── public/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── app.js
│   ├── uploads/          # Uploaded images
│   └── index.html
├── routes/
│   ├── auth.js
│   ├── posts.js
│   └── users.js
├── database.js           # SQLite setup
├── server.js
├── package.json
└── README.md
```

---

## 🎯 Perfect For

- ✅ Portfolio project
- ✅ Learning full-stack development
- ✅ Understanding JWT auth, REST APIs, file uploads
- ✅ SQLite + Node.js practice

---

## 📸 Screenshots

*(Add screenshots here)*

---

## 🔗 Links

| Link | URL |
|------|-----|
| **GitHub Repository** | https://github.com/Lishay-ux/CodeAlpha_SocialMediaPlatform |
| **Live Demo** | (Coming soon) |
| **Task** | CodeAlpha Full Stack Internship – Task 2 |

---

## 👩‍💻 Author

**Alishba Arshad**  
BS Computer Science Student | Full Stack Developer  
[GitHub](https://github.com/Lishay-ux) | [LinkedIn](https://linkedin.com/in/alishba-arshad)

---

## 📜 License

This project is created for educational purposes as part of the CodeAlpha internship program.

---

## 🙏 Acknowledgments

- **CodeAlpha** – For providing this internship opportunity
- **Mentors** – For guidance and support throughout the project
