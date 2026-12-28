# ✍️ Blogify – Blogging Application

A full-stack blogging application built using Node.js, Express.js, MongoDB, and EJS. It allows users to create, read, and manage blog posts with user authentication and image upload functionality.

## 🚀 Features

- **User Authentication:** User signup and login functionality.
- **Blog Creation:** Create and publish blog posts.
- **Blog Management:** View and manage blog posts.
- **Image Upload:** Upload images along with blog posts.
- **Dynamic Rendering:** Render dynamic web pages using EJS.
- **Database Integration:** Store user and blog data in MongoDB.
- **Password Security:** Secure password handling using bcrypt.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js | Backend framework |
| MongoDB | NoSQL database |
| Mongoose | MongoDB object modeling |
| EJS | Server-side templating |
| JavaScript | Application logic |
| Multer | File upload handling |
| JWT | Authentication |

## 📁 Project Structure

```text
Blogify/
│
├── controllers/
├── middleware/
├── models/
├── routes/
├── services/
├── views/
├── public/
│
├── index.js
├── package.json
└── .gitignore
```

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone <YOUR_REPOSITORY_URL>
```

**2. Navigate to the project directory**

```bash
cd Blogify
```

**3. Install dependencies**

```bash
npm install
```

**4. Configure environment variables**

Create a `.env` file in the root directory and configure the required environment variables, such as:

- MongoDB connection URL
- Authentication secret
- Other application-specific configuration

**5. Start the application**

Run the start command defined in `package.json`.

## 🔄 How It Works

1. Users create an account or log in.
2. Authenticated users can create blog posts.
3. Blog content and uploaded images are processed by the backend.
4. Blog data is stored in MongoDB.
5. Users can view and manage published blog posts.

## 🗄️ Database

The application uses MongoDB to store user information and blog-related data.

## 🧪 Testing

APIs and application functionality can be tested using Postman and through the application interface.

## 💡 Key Concepts Used

- RESTful API development
- MVC architecture
- User authentication
- Middleware
- Database operations using Mongoose
- File upload handling
- Server-side rendering with EJS

---

⭐ If you find this project useful, consider giving it a star!