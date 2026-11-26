# 📝 Blog Application – React.js & Appwrite

A modern, responsive, and full-stack Blog Application built using **React.js, Appwrite, Redux Toolkit, and Tailwind CSS**. This application allows users to register, log in, create, read, update, and delete blog posts with image uploads.

## 🚀 Features

- **User Authentication:** Secure user registration and login using Appwrite Authentication.
- **Create Blog Posts:** Authenticated users can publish their own blog posts.
- **Read Blog Posts:** Browse and view available blog articles.
- **Update Blog Posts:** Edit previously published blog posts.
- **Delete Blog Posts:** Remove blog posts when required.
- **Image Upload:** Upload and manage blog cover images using Appwrite Storage.
- **User Authorization:** Restrict blog management actions to authorized users.
- **Responsive Design:** User-friendly interface for desktop, tablet, and mobile devices.
- **State Management:** Manage application state using Redux Toolkit.
- **Rich Text Editor:** Create and format blog content using a rich text editor.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| JavaScript | Application logic |
| Tailwind CSS | Styling and responsive design |
| Appwrite | Backend services |
| Appwrite Authentication | User registration and login |
| Appwrite Database | Blog data management |
| Appwrite Storage | Image uploads |
| Redux Toolkit | State management |
| React Router DOM | Application routing |
| TinyMCE | Rich text editing |
| Vite | Development and build tool |
| Git & GitHub | Version control |

## 📂 Project Structure

```text
react-appwrite-blog/
│
├── public/
│
├── src/
│   ├── appwrite/
│   │   ├── auth.js
│   │   └── config.js
│   │
│   ├── app/
│   │   └── store.js
│   │
│   ├── components/
│   │   ├── Header.jsx
│   │   ├── Footer.jsx
│   │   ├── Container.jsx
│   │   ├── Button.jsx
│   │   ├── Input.jsx
│   │   ├── PostCard.jsx
│   │   └── RTE.jsx
│   │
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Login.jsx
│   │   ├── Signup.jsx
│   │   ├── AddPost.jsx
│   │   ├── EditPost.jsx
│   │   └── Post.jsx
│   │
│   ├── store/
│   │   └── authSlice.js
│   │
│   ├── conf/
│   │   └── conf.js
│   │
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
├── .env
├── .gitignore
├── package.json
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/react-appwrite-blog.git
```

### 2. Navigate to Project Folder

```bash
cd react-appwrite-blog
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Install Required Packages

```bash
npm install appwrite
npm install @reduxjs/toolkit react-redux
npm install react-router-dom
npm install react-hook-form
npm install @tinymce/tinymce-react
```

### 5. Configure Environment Variables

Create a `.env` file in the root directory:

```env
VITE_APPWRITE_URL=https://cloud.appwrite.io/v1
VITE_APPWRITE_PROJECT_ID=your_project_id
VITE_APPWRITE_DATABASE_ID=your_database_id
VITE_APPWRITE_COLLECTION_ID=your_collection_id
VITE_APPWRITE_BUCKET_ID=your_bucket_id
VITE_TINYMCE_API_KEY=your_tinymce_api_key
```

Replace the values with your actual Appwrite project credentials and TinyMCE API key.

### 6. Configure Appwrite

1. Create an account on [Appwrite](https://appwrite.io/).
2. Create a new Appwrite project.
3. Add a Web platform and configure your development hostname.
4. Enable Email/Password authentication.
5. Create a database and a collection for blog posts.
6. Configure collection attributes such as:
   - Title
   - Slug
   - Content
   - Featured Image
   - Status
   - User ID
7. Create a Storage bucket for blog images.
8. Configure appropriate database and storage permissions.

### 7. Run the Application

```bash
npm run dev
```

Open the local URL provided by Vite, usually:

```text
http://localhost:5173
```

## 📸 Screenshots

Add your application screenshots here:

- Home Page
- Login Page
- Signup Page
- Add Blog Page
- Blog Details Page
- Edit Blog Page

Example:

```markdown
![Home Page](screenshots/home.png)
![Login Page](screenshots/login.png)
![Add Blog](screenshots/add-blog.png)
```

## 🔐 Security

- Use Appwrite permissions to control access to blog documents and uploaded files.
- Keep sensitive credentials and API keys out of public repositories.
- Add `.env` to `.gitignore`.
- Validate user input before submitting blog content.

## 🎯 Learning Outcomes

- Learned how to integrate Appwrite with React.js.
- Implemented authentication and authorization.
- Practiced CRUD operations with a backend database.
- Learned image uploading and file management.
- Improved React component architecture and routing.
- Implemented centralized state management using Redux Toolkit.
- Built a responsive web application using Tailwind CSS.

## 🔮 Future Improvements

- Search and filter blog posts.
- Add comments and likes.
- Add user profile management.
- Add categories and tags.
- Implement pagination.
- Add a dark mode.

## 👨‍💻 Author

**Vishal Shivaji Hiwale**

B.Tech – Computer Science and Data Science

- LinkedIn: https://www.linkedin.com/in/vishal-hiwale-11a25a323
- GitHub: https://github.com/9370vishal
- Email: hiwalevishal812@gmail.com

## 📄 License

This project is developed for learning and educational purposes. You may modify and use it for personal projects.
