# 🎓 ScholarHub - Student Scholarship Management System

A modern, responsive web application for managing student scholarship applications. Built with React and Vite, this platform enables students to apply for scholarships and administrators to manage applications efficiently.

## ✨ Features

### 🏠 Home Page
- Welcoming hero section with call-to-action
- Feature highlights showcasing platform benefits
- Available scholarships showcase
- Easy navigation for authenticated and non-authenticated users

### 👨‍🎓 Student Dashboard
- View available scholarships
- Submit scholarship applications
- Track application status (Pending, Approved, Rejected)
- View application history
- Modal-based application form with validation

### 👨‍💼 Admin Panel
- Dashboard with statistics (Total, Pending, Approved, Rejected applications)
- Filter applications by status
- View detailed application information
- Approve or reject applications
- Responsive table with sortable data

### 🔐 Authentication System
- User login and registration
- Role-based access control (Student & Admin)
- Persistent session management
- Protected routes

## 🛠️ Technology Stack

- **Frontend Framework**: React 19
- **Build Tool**: Vite
- **Routing**: React Router v7
- **State Management**: React Context API
- **Styling**: CSS3 with Flexbox and Grid
- **Storage**: LocalStorage for user sessions

## 📦 Installation

1. **Clone or navigate to the project directory**
   ```bash
   cd schollarship
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

## 🚀 Running the Project

### Development Mode
```bash
npm run dev
```
This starts both:
- Frontend at `http://localhost:5173/`
- Backend API at `http://localhost:3001/`

### Backend Only
```bash
npm run server
```

### Vercel API Mode
```bash
npm run dev:vercel
```

### Build for Production
```bash
npm run build
```

### Preview Build
```bash
npm run preview
```

## 🔑 Demo Credentials

Use these credentials to test the application:

### Student Account
- **Email**: student@example.com
- **Password**: password

### Admin Account
- **Email**: admin@example.com
- **Password**: admin123

## 📁 Project Structure

```
src/
├── components/           # Reusable components
│   ├── Navbar.jsx       # Navigation bar
│   ├── Login.jsx        # Login form
│   ├── Signup.jsx       # Signup form
│   └── ProtectedRoute.jsx # Route protection component
├── pages/               # Page components
│   ├── Home.jsx         # Home page
│   ├── Student.jsx      # Student dashboard
│   └── Admin.jsx        # Admin panel
├── context/             # React Context
│   └── AuthContext.jsx  # Authentication context
├── styles/              # CSS files
│   ├── Navbar.css
│   ├── Auth.css
│   ├── Home.css
│   ├── Student.css
│   └── Admin.css
├── App.jsx              # Main app component with routing
├── App.css              # Global app styles
├── main.jsx             # Entry point
└── index.css            # Global styles

```

## 🎨 Color Scheme

- **Primary**: #3498db (Sky Blue)
- **Accent**: #667eea → #764ba2 (Purple Gradient)
- **Success**: #27ae60 (Green)
- **Danger**: #e74c3c (Red)
- **Warning**: #f39c12 (Orange)
- **Dark**: #2c3e50
- **Light**: #ecf0f1

## 🔄 Application Flow

1. **Landing** → Home page with scholarship overview
2. **Authentication** → Login or Sign up
3. **Student Journey** → View scholarships → Apply → Track status
4. **Admin Journey** → Login as admin → View applications → Manage status

## ✅ Features Checklist

- [x] Home page with scholarship listing
- [x] Student registration & login
- [x] Student dashboard with applications
- [x] Application submission form
- [x] Admin login
- [x] Admin dashboard with statistics
- [x] Application management (Approve/Reject)
- [x] Responsive design
- [x] Authentication context
- [x] Protected routes
- [x] Application status tracking

## 🌐 Responsive Design

The application is fully responsive and works on:
- 📱 Mobile devices (320px+)
- 📱 Tablets (768px+)
- 💻 Desktop (1024px+)
- 🖥️ Large screens (1200px+)

## 🔒 Security Notes

This is a demo application. In production:
- Use a secure backend authentication system
- Implement password hashing and encryption
- Use secure session management
- Add CSRF protection
- Implement proper validation and sanitization
- Use HTTPS/SSL

## 📝 Backend Data

The project now includes a file-based backend:
- `backend/server.js` - Node HTTP API for local development
- `backend/data.json` - Persistent data store
- `api/` - Vercel-style API routes for deployment/serverless mode
- `src/lib/api.js` - Frontend API client

Student profile, authentication, scholarships, and applications are served from the backend API.

## 🚀 Future Enhancements

- [ ] Database migration (MongoDB/PostgreSQL)
- [ ] Email notifications
- [ ] File uploads for applications
- [ ] Advanced filtering and search
- [ ] Payment/Fee management
- [ ] Analytics dashboard
- [ ] Multi-language support

## 📖 Available Scripts

- `npm run dev` - Start development server
- `npm run server` - Start backend API only
- `npm run dev:client` - Start frontend only
- `npm run dev:vercel` - Run Vercel API routes locally
- `npm run build` - Build for production
- `npm run lint` - Run ESLint
- `npm run preview` - Preview production build

## 🤝 Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

## 📄 License

This project is open source and available under the MIT License.

## 👥 Contact & Support

For support or questions about the ScholarHub platform, please reach out through the project repository.

---

**Built with ❤️ using React and Vite**
