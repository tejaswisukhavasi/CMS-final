# 🎓 Complaint Management System for Colleges

A beautiful, modern MERN stack application for managing complaints in educational institutions with role-based dashboards, smooth animations, and comprehensive analytics.

![MERN Stack](https://img.shields.io/badge/Stack-MERN-green)
![React](https://img.shields.io/badge/React-18-blue)
![Node.js](https://img.shields.io/badge/Node.js-Express-green)
![MongoDB](https://img.shields.io/badge/Database-MongoDB-brightgreen)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## ✨ Features

### 🎨 Beautiful Modern UI
- Gradient backgrounds with smooth animations
- Framer Motion powered transitions
- Fully responsive design (mobile, tablet, desktop)
- Custom CSS with modern styling
- Toast notifications for all actions
- Interactive charts and analytics

### 🔐 Secure Authentication
- JWT token-based authentication
- bcrypt password hashing
- Role-based access control
- Protected routes on frontend and backend

### 👥 Three User Roles

**👨‍🎓 Student Dashboard**
- Submit complaints with file attachments
- Track complaint status in real-time
- View feedback from staff
- Personal statistics overview

**👨‍💼 Staff Dashboard**
- View assigned complaints
- Update complaint status
- Provide feedback to students
- Track workload statistics

**👨‍💻 Admin Dashboard**
- View all complaints system-wide
- Assign complaints to staff members
- Interactive analytics charts
- Manage users and priorities
- Delete complaints

---

## 🚀 Quick Start

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- npm or yarn

### Installation

**Windows:**
```bash
setup.bat
```

**Mac/Linux:**
```bash
npm run install-all
```

### Configuration

1. Create `backend/.env` file:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/complaint_management
JWT_SECRET=your_super_secret_jwt_key_change_this
NODE_ENV=development
```

2. Start MongoDB:
```bash
# Windows
net start MongoDB

# Mac
brew services start mongodb-community

# Linux
sudo systemctl start mongod
```

3. Run the application:
```bash
# Windows
start.bat

# Mac/Linux
npm run dev
```

4. Open browser:
- Frontend: http://localhost:3000
- Backend: http://localhost:5000

---

## 📚 Documentation

We've created comprehensive documentation to help you:

| Document | Description |
|----------|-------------|
| **[WELCOME.txt](WELCOME.txt)** | ASCII art welcome with quick overview |
| **[QUICK_START.md](QUICK_START.md)** | Get running in 5 minutes ⚡ |
| **[SETUP.md](SETUP.md)** | Detailed installation and configuration |
| **[FEATURES.md](FEATURES.md)** | Complete features list with explanations |
| **[PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md)** | Code organization and architecture |
| **[DEMO_GUIDE.md](DEMO_GUIDE.md)** | Visual walkthrough and demo script |
| **[TROUBLESHOOTING.md](TROUBLESHOOTING.md)** | Common issues and solutions |
| **[DEPLOYMENT.md](DEPLOYMENT.md)** | Production deployment guide |
| **[CHECKLIST.md](CHECKLIST.md)** | Step-by-step setup checklist |
| **[SUMMARY.md](SUMMARY.md)** | Complete project summary |
| **[INDEX.md](INDEX.md)** | Documentation navigation guide |

**Start here:** [QUICK_START.md](QUICK_START.md) for fastest setup!

---

## 🎯 Tech Stack

### Frontend
- **React 18** - UI library
- **React Router 6** - Navigation
- **Framer Motion** - Animations
- **Recharts** - Charts & graphs
- **Axios** - HTTP client
- **React Toastify** - Notifications
- **Context API** - State management

### Backend
- **Node.js** - Runtime
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM
- **JWT** - Authentication
- **bcrypt** - Password hashing
- **Multer** - File uploads

---

## 📁 Project Structure

```
complaint-management-system/
│
├── 📂 backend/                    # Express.js Backend
│   ├── middleware/                # Auth & upload middleware
│   ├── models/                    # MongoDB schemas
│   ├── routes/                    # API endpoints
│   ├── uploads/                   # File storage
│   └── server.js                  # Entry point
│
├── 📂 frontend/                   # React Frontend
│   ├── public/                    # Static files
│   └── src/
│       ├── components/            # Reusable components
│       ├── context/               # State management
│       ├── pages/                 # Page components
│       └── App.js                 # Main app
│
├── 📄 Documentation Files         # 11 comprehensive guides
├── 📄 package.json               # Root scripts
├── 📄 setup.bat                  # Windows setup
└── 📄 start.bat                  # Windows start
```

---

## 🎨 Screenshots & Features

### Login & Registration
- Beautiful gradient background
- Smooth animations
- Form validation
- Auto-redirect based on role

### Student Dashboard
- 4 statistics cards with icons
- Complaint submission with file upload
- Real-time status tracking
- Staff feedback display

### Staff Dashboard
- Assigned complaints view
- Status update modal
- Feedback form
- Student contact information

### Admin Dashboard
- System-wide statistics
- Interactive pie chart (status distribution)
- Bar chart (category breakdown)
- Complaint assignment
- User management

---

## 🔐 Security Features

- ✅ JWT token authentication
- ✅ Password hashing with bcrypt
- ✅ Role-based authorization
- ✅ Protected API routes
- ✅ Protected frontend routes
- ✅ Input validation ready
- ✅ File type validation
- ✅ CORS configuration

---

## 📊 Database Schema

### Users Collection
```javascript
{
  name: String,
  email: String (unique),
  password: String (hashed),
  role: String (student/staff/admin),
  department: String,
  phone: String,
  isActive: Boolean,
  timestamps: true
}
```

### Complaints Collection
```javascript
{
  title: String,
  description: String,
  category: String (enum),
  priority: String (enum),
  status: String (enum),
  student: ObjectId (ref: User),
  assignedTo: ObjectId (ref: User),
  attachments: Array,
  feedback: String,
  resolvedAt: Date,
  timestamps: true
}
```

---

## 🎓 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user

### Complaints
- `GET /api/complaints` - Get complaints (role-filtered)
- `POST /api/complaints` - Create complaint (Student)
- `GET /api/complaints/:id` - Get single complaint
- `PUT /api/complaints/:id` - Update complaint (Staff/Admin)
- `DELETE /api/complaints/:id` - Delete complaint (Admin)

### Users (Admin only)
- `GET /api/users` - Get all users
- `GET /api/users/staff` - Get staff members
- `PUT /api/users/:id` - Update user
- `DELETE /api/users/:id` - Delete user

### Analytics (Admin only)
- `GET /api/analytics/dashboard` - Dashboard stats
- `GET /api/analytics/staff-performance` - Staff metrics

---

## 🚀 Deployment

Ready to deploy? Check out our comprehensive [DEPLOYMENT.md](DEPLOYMENT.md) guide!

**Recommended Stack:**
- Frontend: Vercel (free)
- Backend: Railway (free tier)
- Database: MongoDB Atlas (free tier)

---

## 🐛 Troubleshooting

Having issues? Check [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for solutions to common problems:
- MongoDB connection errors
- Port conflicts
- Module not found errors
- CORS issues
- Authentication problems
- File upload issues

---

## 📝 Development

### Available Scripts

```bash
# Install all dependencies
npm run install-all

# Run both servers concurrently
npm run dev

# Run backend only
npm run server

# Run frontend only
npm run client
```

### Adding New Features

1. Read [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md) to understand the codebase
2. Check [FEATURES.md](FEATURES.md) for existing features
3. Follow the established patterns
4. Test thoroughly
5. Update documentation

---

## 🎯 What Makes This Special

1. **Complete Solution** - Not just code, but comprehensive documentation
2. **Production Ready** - Security, error handling, validation included
3. **Beautiful UI** - Modern design with smooth animations
4. **Well Organized** - Clean code structure, easy to understand
5. **Fully Responsive** - Works perfectly on all devices
6. **Role-Based** - Three different user experiences
7. **Interactive** - Charts, animations, real-time updates
8. **Documented** - Every feature explained in detail
9. **Troubleshooting** - Common issues covered
10. **Extensible** - Easy to add new features

---

## 📈 Project Stats

- **Total Files**: 49
- **Documentation Files**: 11
- **Backend Files**: 11
- **Frontend Files**: 28
- **Lines of Code**: ~3000+
- **Components**: 8
- **API Endpoints**: 15+
- **Database Models**: 2

---

## 💡 Learning Outcomes

This project demonstrates:
- Modern web development practices
- Clean code architecture
- User-centric design
- Security best practices
- Comprehensive documentation
- Professional presentation

Perfect for:
- Learning MERN stack
- Portfolio projects
- College projects
- Real-world applications
- Interview preparation

---

## 🤝 Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 🙏 Acknowledgments

Built with:
- React team for amazing framework
- MongoDB team for excellent database
- Express.js team for robust backend
- Framer Motion for smooth animations
- Recharts for beautiful charts
- All open-source contributors

---

## 📞 Support

Need help?
1. Check [TROUBLESHOOTING.md](TROUBLESHOOTING.md)
2. Review [SETUP.md](SETUP.md)
3. Read [INDEX.md](INDEX.md) for navigation
4. Check browser console for errors
5. Verify MongoDB is running
6. Ensure all dependencies are installed

---

## 🎉 Ready to Start?

1. Read [WELCOME.txt](WELCOME.txt) for a quick overview
2. Follow [QUICK_START.md](QUICK_START.md) to get running in 5 minutes
3. Use [CHECKLIST.md](CHECKLIST.md) to verify everything works
4. Explore [FEATURES.md](FEATURES.md) to see what you can do
5. Check [DEMO_GUIDE.md](DEMO_GUIDE.md) for visual walkthrough

---

<div align="center">

**Built with ❤️ using the MERN Stack**

⭐ Star this repo if you find it helpful!

[Quick Start](QUICK_START.md) • [Documentation](INDEX.md) • [Features](FEATURES.md) • [Deploy](DEPLOYMENT.md)

</div>
