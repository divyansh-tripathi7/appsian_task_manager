# 📋 Task Manager - Full Stack Application

A modern, responsive task management application built with Node.js/Express backend and React/TypeScript frontend. This project demonstrates full-stack development skills with modern web technologies.

## 🚀 Live Demo

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000
- **API Documentation**: http://localhost:5000/api/health

## ✨ Features

### Core Functionality
- ✅ **Task Management**: Create, read, update, delete tasks
- ✅ **Task Filtering**: View all, active, or completed tasks
- ✅ **Real-time Updates**: Immediate UI updates
- ✅ **Offline Support**: Works without internet connection
- ✅ **Persistent Storage**: Tasks saved locally and on server

### Technical Features
- ✅ **RESTful API**: Clean, RESTful backend architecture
- ✅ **TypeScript**: Full type safety across the stack
- ✅ **Modern React**: Hooks-based functional components
- ✅ **Responsive Design**: Bootstrap-powered mobile-first UI
- ✅ **Error Handling**: Graceful fallbacks and user feedback
- ✅ **Development Tools**: Hot reload, linting, and debugging

## 🏗️ Architecture

```
┌─────────────────┐    HTTP/REST    ┌─────────────────┐
│   React App     │◄──────────────►│   Express API   │
│   (Frontend)    │                │   (Backend)     │
│   Port: 3000    │                │   Port: 5000     │
└─────────────────┘                └─────────────────┘
         │                                   │
         ▼                                   ▼
┌─────────────────┐                ┌─────────────────┐
│  localStorage   │                │  In-Memory DB   │
│  (Fallback)     │                │  (Primary)      │
└─────────────────┘                └─────────────────┘
```

## 📁 Project Structure

```
TaskManager/
├── 📁 backend/                 # Node.js/Express API
│   ├── 📄 server.js          # Main server file
│   ├── 📄 package.json       # Backend dependencies
│   └── 📄 .env.example       # Environment variables template
├── 📁 frontend/              # React TypeScript app
│   ├── 📁 src/
│   │   ├── 📁 components/    # React components
│   │   │   ├── 📄 AddTask.tsx
│   │   │   ├── 📄 TaskItem.tsx
│   │   │   └── 📄 TaskList.tsx
│   │   ├── 📁 services/      # API service layer
│   │   │   └── 📄 api.ts
│   │   ├── 📁 types/         # TypeScript interfaces
│   │   │   └── 📄 Task.ts
│   │   └── 📄 App.tsx        # Main app component
│   ├── 📄 package.json       # Frontend dependencies
│   └── 📄 public/            # Static assets
├── 📄 package.json           # Root package.json
├── 📄 start.sh              # Startup script
├── 📄 README.md             # This file
├── 📄 DEPLOYMENT.md          # Deployment guide
├── 📄 API.md                 # API documentation
└── 📄 CONTRIBUTING.md        # Contribution guidelines
```

## 🛠️ Quick Start

### Prerequisites
- **Node.js** (v16 or higher)
- **npm** (v8 or higher)
- **Git** (for version control)

### Installation

1. **Clone or download the project**
```bash
# If using git
git clone <repository-url> task-manager
cd task-manager

# Or navigate to the project directory
cd /path/to/TaskManager
```

2. **Install all dependencies**
```bash
npm run install-all
```

3. **Start the application**
```bash
npm start
```

4. **Open your browser**
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000

### Alternative: Individual Services

```bash
# Terminal 1 - Backend
npm run backend

# Terminal 2 - Frontend
npm run frontend
```

## 🔧 Development

### Available Scripts

| Command | Description |
|---------|-------------|
| `npm start` | Start both backend and frontend |
| `npm run backend` | Start backend server only |
| `npm run frontend` | Start frontend server only |
| `npm run install-all` | Install all dependencies |
| `npm run build` | Build frontend for production |

### Backend Development

```bash
cd backend
npm run dev          # Start with nodemon (auto-restart)
npm run start         # Start production server
npm test             # Run tests (if available)
```

### Frontend Development

```bash
cd frontend
npm start            # Start development server
npm run build        # Build for production
npm test             # Run tests
npm run eject        # Eject from Create React App
```

## 📚 API Documentation

### Base URL
```
http://localhost:5000/api
```

### Endpoints

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|-------------|--------------|----------|
| `GET` | `/tasks` | Get all tasks | - | `Task[]` |
| `POST` | `/tasks` | Create task | `{description: string}` | `Task` |
| `PUT` | `/tasks/:id` | Toggle task | - | `Task` |
| `DELETE` | `/tasks/:id` | Delete task | - | `Task` |
| `GET` | `/health` | Health check | - | `{status: string}` |

### Task Model

```typescript
interface Task {
  id: string;           // UUID v4
  description: string;   // Task description
  isCompleted: boolean;  // Completion status
  createdAt: string;     // ISO 8601 date string
}
```

### Example Requests

```bash
# Get all tasks
curl http://localhost:5000/api/tasks

# Create a new task
curl -X POST http://localhost:5000/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"description":"Learn TypeScript"}'

# Toggle task completion
curl -X PUT http://localhost:5000/api/tasks/1

# Delete a task
curl -X DELETE http://localhost:5000/api/tasks/1
```

## 🎨 Frontend Components

### Component Hierarchy
```
App
├── AddTask (form for new tasks)
└── TaskList
    ├── FilterButtons (All/Active/Completed)
    └── TaskItem[] (individual tasks)
        ├── Checkbox (toggle completion)
        └── DeleteButton (remove task)
```

### Key Features
- **Responsive Design**: Mobile-first Bootstrap layout
- **State Management**: React hooks (useState, useEffect)
- **Type Safety**: Full TypeScript implementation
- **Error Handling**: User-friendly error messages
- **Loading States**: Spinner and skeleton screens
- **Offline Support**: localStorage fallback

## 🚀 Deployment

See [DEPLOYMENT.md](./DEPLOYMENT.md) for detailed deployment instructions.

### Quick Deploy Options

1. **Heroku** (Recommended for beginners)
2. **Vercel** (Frontend) + **Railway** (Backend)
3. **Netlify** (Frontend) + **Render** (Backend)
4. **Docker** (Full-stack containerization)

## 🧪 Testing

### Manual Testing Checklist

- [ ] Add new tasks
- [ ] Toggle task completion
- [ ] Delete tasks
- [ ] Filter tasks (All/Active/Completed)
- [ ] Test offline functionality
- [ ] Test responsive design
- [ ] Test error handling

### API Testing

```bash
# Test all endpoints
curl http://localhost:5000/api/health
curl http://localhost:5000/api/tasks
```

## 🔒 Security Considerations

- Input validation on backend
- CORS configuration
- XSS protection
- No sensitive data in localStorage
- Environment variables for configuration

## 🤝 Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for contribution guidelines.

## 📄 License

This project is licensed under the MIT License.

## 📞 Support

For questions or issues:
1. Check the [API Documentation](./API.md)
2. Review the [Deployment Guide](./DEPLOYMENT.md)
3. Open an issue in the repository
4. Contact the development team

---

**Built with ❤️ using React, TypeScript, Node.js, and Express**
