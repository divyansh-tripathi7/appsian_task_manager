# ⚡ Quick Start Guide

Get the Task Manager application running in under 5 minutes!

## 🚀 One-Command Setup

```bash
# Clone/download the project, then:
cd TaskManager
npm run install-all && npm start
```

That's it! Your app will be running at:
- **Frontend**: http://localhost:3000
- **Backend**: http://localhost:5000

## 📋 What You'll See

1. **Modern Task Manager Interface**
   - Clean, responsive design
   - Two sample tasks already loaded
   - Add new tasks instantly

2. **Full Functionality**
   - ✅ Add tasks
   - ✅ Mark complete/incomplete
   - ✅ Delete tasks
   - ✅ Filter (All/Active/Completed)
   - ✅ Offline support

## 🧪 Test the Features

### 1. Add a New Task
- Type in the input field
- Click "Add Task"
- Task appears immediately

### 2. Toggle Completion
- Click the checkbox next to any task
- Task shows as completed (strikethrough)

### 3. Filter Tasks
- Click "All" to see all tasks
- Click "Active" to see incomplete tasks
- Click "Completed" to see finished tasks

### 4. Delete Tasks
- Click "Delete" button next to any task
- Task is removed instantly

## 🔧 Troubleshooting

### Port Already in Use
```bash
# Kill processes on ports 3000 and 5000
lsof -ti:3000 | xargs kill -9
lsof -ti:5000 | xargs kill -9
```

### Dependencies Issues
```bash
# Clear cache and reinstall
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

### API Not Working
- Check if backend is running: http://localhost:5000/api/health
- App will work offline using localStorage

## 📱 Mobile Testing

The app is fully responsive! Test on:
- Mobile browsers
- Tablet devices
- Desktop browsers

## 🎯 Next Steps

1. **Explore the Code**
   - `backend/server.js` - API endpoints
   - `frontend/src/App.tsx` - Main React app
   - `frontend/src/components/` - UI components

2. **Customize**
   - Modify task descriptions
   - Change styling in components
   - Add new features

3. **Deploy**
   - See [DEPLOYMENT.md](./DEPLOYMENT.md) for hosting options
   - Try Heroku for easy deployment

## 🆘 Need Help?

- **Documentation**: [README.md](./README.md)
- **API Reference**: [API.md](./API.md)
- **Deployment**: [DEPLOYMENT.md](./DEPLOYMENT.md)
- **Contributing**: [CONTRIBUTING.md](./CONTRIBUTING.md)

---

**Happy task managing! 🎉**
