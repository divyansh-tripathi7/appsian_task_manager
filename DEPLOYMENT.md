# 🚀 Deployment Guide

This guide covers multiple deployment options for the Task Manager application, from simple hosting to production-ready solutions.

## 📋 Prerequisites

- Node.js (v16+)
- Git
- Account on chosen hosting platform
- Basic understanding of deployment concepts

## 🎯 Deployment Options

### 1. 🟢 Heroku (Recommended for Beginners)

**Pros**: Easy setup, free tier, automatic deployments
**Cons**: Limited free tier, slower cold starts

#### Backend Deployment

1. **Install Heroku CLI**
```bash
# macOS
brew install heroku/brew/heroku

# Or download from https://devcenter.heroku.com/articles/heroku-cli
```

2. **Prepare Backend for Heroku**
```bash
cd backend
```

Create `Procfile`:
```bash
echo "web: node server.js" > Procfile
```

Update `package.json`:
```json
{
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  },
  "engines": {
    "node": "18.x"
  }
}
```

3. **Deploy to Heroku**
```bash
# Login to Heroku
heroku login

# Create app
heroku create task-manager-api

# Deploy
git add .
git commit -m "Deploy backend"
git push heroku main

# Check logs
heroku logs --tail
```

#### Frontend Deployment

1. **Build for Production**
```bash
cd frontend
npm run build
```

2. **Deploy to Heroku**
```bash
# Create new Heroku app for frontend
heroku create task-manager-frontend

# Add buildpack for static sites
heroku buildpacks:set https://github.com/heroku/heroku-buildpack-static

# Create static.json
echo '{
  "root": "build",
  "clean_urls": false,
  "routes": {
    "/**": "index.html"
  }
}' > static.json

# Deploy
git add .
git commit -m "Deploy frontend"
git push heroku main
```

### 2. 🔵 Vercel (Frontend) + Railway (Backend)

**Pros**: Excellent performance, easy setup, great for React
**Cons**: Separate platforms for frontend/backend

#### Backend on Railway

1. **Connect Repository**
   - Go to [Railway.app](https://railway.app)
   - Connect your GitHub repository
   - Select the `backend` folder

2. **Configure Environment**
   - Railway auto-detects Node.js
   - Set `PORT` environment variable (Railway provides this)

3. **Deploy**
   - Railway automatically deploys on git push
   - Get your API URL from Railway dashboard

#### Frontend on Vercel

1. **Prepare Frontend**
```bash
cd frontend
```

Create `vercel.json`:
```json
{
  "version": 2,
  "builds": [
    {
      "src": "package.json",
      "use": "@vercel/static-build",
      "config": {
        "distDir": "build"
      }
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "/index.html"
    }
  ]
}
```

2. **Deploy to Vercel**
```bash
# Install Vercel CLI
npm i -g vercel

# Login and deploy
vercel login
vercel --prod
```

3. **Update API URL**
```bash
# In frontend/src/services/api.ts
const API_BASE_URL = process.env.REACT_APP_API_URL || 'https://your-railway-url.railway.app/api';
```

### 3. 🟡 Netlify (Frontend) + Render (Backend)

**Pros**: Great free tiers, easy setup
**Cons**: Backend has cold starts on free tier

#### Backend on Render

1. **Create render.yaml**
```yaml
# render.yaml
services:
  - type: web
    name: task-manager-api
    env: node
    buildCommand: npm install
    startCommand: npm start
    envVars:
      - key: NODE_ENV
        value: production
```

2. **Deploy to Render**
   - Connect GitHub repository
   - Select backend folder
   - Render auto-detects Node.js

#### Frontend on Netlify

1. **Build Configuration**
Create `netlify.toml`:
```toml
[build]
  publish = "build"
  command = "npm run build"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

2. **Deploy to Netlify**
   - Connect GitHub repository
   - Set build command: `npm run build`
   - Set publish directory: `build`

### 4. 🐳 Docker Deployment

**Pros**: Consistent environment, scalable
**Cons**: More complex setup

#### Create Dockerfile for Backend

```dockerfile
# backend/Dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 5000

CMD ["node", "server.js"]
```

#### Create Dockerfile for Frontend

```dockerfile
# frontend/Dockerfile
FROM node:18-alpine as build

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

#### Docker Compose

```yaml
# docker-compose.yml
version: '3.8'

services:
  backend:
    build: ./backend
    ports:
      - "5000:5000"
    environment:
      - NODE_ENV=production

  frontend:
    build: ./frontend
    ports:
      - "3000:80"
    depends_on:
      - backend
```

#### Deploy with Docker

```bash
# Build and run
docker-compose up --build

# Deploy to production
docker-compose -f docker-compose.prod.yml up -d
```

## 🔧 Environment Configuration

### Backend Environment Variables

Create `backend/.env.example`:
```env
NODE_ENV=production
PORT=5000
CORS_ORIGIN=http://localhost:3000
```

### Frontend Environment Variables

Create `frontend/.env.example`:
```env
REACT_APP_API_URL=http://localhost:5000/api
```

## 📊 Production Optimizations

### Backend Optimizations

1. **Add Production Middleware**
```javascript
// server.js
if (process.env.NODE_ENV === 'production') {
  app.use(compression());
  app.use(helmet());
}
```

2. **Add Logging**
```javascript
const morgan = require('morgan');
app.use(morgan('combined'));
```

3. **Add Rate Limiting**
```javascript
const rateLimit = require('express-rate-limit');
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100 // limit each IP to 100 requests per windowMs
});
app.use('/api/', limiter);
```

### Frontend Optimizations

1. **Add Service Worker**
```bash
cd frontend
npm install workbox-webpack-plugin
```

2. **Optimize Bundle Size**
```bash
npm install --save-dev webpack-bundle-analyzer
```

## 🔍 Monitoring and Logging

### Health Checks

Add to backend:
```javascript
app.get('/api/health', (req, res) => {
  res.json({
    status: 'OK',
    timestamp: new Date().toISOString(),
    uptime: process.uptime()
  });
});
```

### Error Tracking

1. **Sentry Integration**
```bash
npm install @sentry/node @sentry/react
```

2. **Logging Service**
```bash
npm install winston
```

## 🚨 Troubleshooting

### Common Issues

1. **CORS Errors**
```javascript
app.use(cors({
  origin: process.env.CORS_ORIGIN || 'http://localhost:3000',
  credentials: true
}));
```

2. **Port Issues**
```javascript
const PORT = process.env.PORT || 5000;
```

3. **Build Failures**
```bash
# Clear cache
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

### Debugging Commands

```bash
# Check logs
heroku logs --tail
vercel logs
railway logs

# Test endpoints
curl https://your-api-url.com/api/health
curl https://your-api-url.com/api/tasks
```

## 📈 Performance Monitoring

### Backend Metrics
- Response times
- Memory usage
- CPU usage
- Error rates

### Frontend Metrics
- Page load times
- Bundle size
- Core Web Vitals
- User interactions

## 🔐 Security Checklist

- [ ] HTTPS enabled
- [ ] CORS configured
- [ ] Input validation
- [ ] Rate limiting
- [ ] Security headers
- [ ] Environment variables
- [ ] No sensitive data in logs

## 📚 Additional Resources

- [Heroku Node.js Guide](https://devcenter.heroku.com/articles/getting-started-with-nodejs)
- [Vercel Deployment Guide](https://vercel.com/docs/concepts/deployments/overview)
- [Railway Documentation](https://docs.railway.app/)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)

---

**Choose the deployment option that best fits your needs and experience level!**
