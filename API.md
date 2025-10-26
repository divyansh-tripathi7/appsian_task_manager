# 📚 API Documentation

Complete API reference for the Task Manager backend service.

## 🌐 Base Information

- **Base URL**: `http://localhost:5000/api` (development)
- **Content-Type**: `application/json`
- **Authentication**: None (public API)
- **Rate Limiting**: None (development)

## 📋 Endpoints Overview

| Method | Endpoint | Description | Status |
|--------|----------|-------------|---------|
| `GET` | `/health` | Health check | ✅ |
| `GET` | `/tasks` | Get all tasks | ✅ |
| `POST` | `/tasks` | Create new task | ✅ |
| `PUT` | `/tasks/:id` | Toggle task completion | ✅ |
| `DELETE` | `/tasks/:id` | Delete task | ✅ |

## 🔍 Detailed Endpoints

### Health Check

**GET** `/api/health`

Check if the API is running and healthy.

#### Response
```json
{
  "status": "OK",
  "message": "Task Manager API is running"
}
```

#### Example
```bash
curl http://localhost:5000/api/health
```

---

### Get All Tasks

**GET** `/api/tasks`

Retrieve all tasks from the system.

#### Response
```json
[
  {
    "id": "1",
    "description": "Complete the task manager assignment",
    "isCompleted": false,
    "createdAt": "2025-10-25T19:01:03.884Z"
  },
  {
    "id": "2", 
    "description": "Learn React and TypeScript",
    "isCompleted": true,
    "createdAt": "2025-10-25T19:01:03.885Z"
  }
]
```

#### Example
```bash
curl http://localhost:5000/api/tasks
```

---

### Create New Task

**POST** `/api/tasks`

Create a new task with the provided description.

#### Request Body
```json
{
  "description": "Learn TypeScript"
}
```

#### Validation
- `description` (required): String, non-empty, max 500 characters

#### Response
```json
{
  "id": "3",
  "description": "Learn TypeScript",
  "isCompleted": false,
  "createdAt": "2025-10-25T19:15:30.123Z"
}
```

#### Error Responses
```json
// 400 Bad Request
{
  "error": "Description is required"
}
```

#### Example
```bash
curl -X POST http://localhost:5000/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"description":"Learn TypeScript"}'
```

---

### Toggle Task Completion

**PUT** `/api/tasks/:id`

Toggle the completion status of a specific task.

#### Parameters
- `id` (required): Task ID (string)

#### Response
```json
{
  "id": "1",
  "description": "Complete the task manager assignment", 
  "isCompleted": true,
  "createdAt": "2025-10-25T19:01:03.884Z"
}
```

#### Error Responses
```json
// 404 Not Found
{
  "error": "Task not found"
}
```

#### Example
```bash
curl -X PUT http://localhost:5000/api/tasks/1
```

---

### Delete Task

**DELETE** `/api/tasks/:id`

Delete a specific task from the system.

#### Parameters
- `id` (required): Task ID (string)

#### Response
```json
{
  "id": "1",
  "description": "Complete the task manager assignment",
  "isCompleted": false,
  "createdAt": "2025-10-25T19:01:03.884Z"
}
```

#### Error Responses
```json
// 404 Not Found
{
  "error": "Task not found"
}
```

#### Example
```bash
curl -X DELETE http://localhost:5000/api/tasks/1
```

## 📊 Data Models

### Task Object

```typescript
interface Task {
  id: string;           // UUID v4, auto-generated
  description: string;  // Task description, user-provided
  isCompleted: boolean; // Completion status, default: false
  createdAt: string;    // ISO 8601 timestamp, auto-generated
}
```

### Error Object

```typescript
interface ErrorResponse {
  error: string;        // Error message
}
```

## 🔧 HTTP Status Codes

| Code | Description | Usage |
|------|-------------|-------|
| `200` | OK | Successful GET, PUT, DELETE |
| `201` | Created | Successful POST |
| `400` | Bad Request | Invalid request body |
| `404` | Not Found | Task not found |
| `500` | Internal Server Error | Server error |

## 🧪 Testing Examples

### Complete Workflow Test

```bash
# 1. Check API health
curl http://localhost:5000/api/health

# 2. Get all tasks
curl http://localhost:5000/api/tasks

# 3. Create a new task
curl -X POST http://localhost:5000/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"description":"Test task from API"}'

# 4. Toggle the task (replace ID with actual ID from step 3)
curl -X PUT http://localhost:5000/api/tasks/REPLACE_WITH_ACTUAL_ID

# 5. Delete the task
curl -X DELETE http://localhost:5000/api/tasks/REPLACE_WITH_ACTUAL_ID
```

### JavaScript/TypeScript Examples

#### Using Fetch API

```javascript
// Get all tasks
const response = await fetch('http://localhost:5000/api/tasks');
const tasks = await response.json();

// Create a new task
const newTask = await fetch('http://localhost:5000/api/tasks', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    description: 'New task from JavaScript'
  })
});
const task = await newTask.json();

// Toggle task completion
const updatedTask = await fetch(`http://localhost:5000/api/tasks/${taskId}`, {
  method: 'PUT'
});
const result = await updatedTask.json();

// Delete a task
await fetch(`http://localhost:5000/api/tasks/${taskId}`, {
  method: 'DELETE'
});
```

#### Using Axios

```javascript
import axios from 'axios';

const api = axios.create({
  baseURL: 'http://localhost:5000/api'
});

// Get all tasks
const tasks = await api.get('/tasks');

// Create a new task
const newTask = await api.post('/tasks', {
  description: 'New task from Axios'
});

// Toggle task completion
const updatedTask = await api.put(`/tasks/${taskId}`);

// Delete a task
await api.delete(`/tasks/${taskId}`);
```

## 🔒 Security Considerations

### CORS Configuration
The API is configured to accept requests from:
- `http://localhost:3000` (development frontend)
- Production domains (when deployed)

### Input Validation
- Description must be non-empty string
- Description length limited to 500 characters
- Task IDs must be valid UUIDs

### Rate Limiting
Currently no rate limiting implemented (development mode).
For production, consider implementing:
- Request rate limiting per IP
- API key authentication
- Request size limits

## 🚀 Production Considerations

### Environment Variables
```env
NODE_ENV=production
PORT=5000
CORS_ORIGIN=https://your-frontend-domain.com
```

### Monitoring
- Health check endpoint for load balancers
- Error logging and monitoring
- Performance metrics collection

### Scaling
- Consider database integration for persistence
- Implement caching for frequently accessed data
- Add request/response compression

## 🐛 Common Issues

### CORS Errors
**Problem**: Browser blocks requests due to CORS policy
**Solution**: Ensure CORS_ORIGIN environment variable is set correctly

### Task Not Found (404)
**Problem**: Trying to access non-existent task
**Solution**: Check task ID exists before making requests

### Invalid Request Body (400)
**Problem**: Missing or invalid description
**Solution**: Ensure request body contains valid description string

## 📞 Support

For API-related issues:
1. Check the health endpoint: `GET /api/health`
2. Verify request format matches documentation
3. Check server logs for detailed error messages
4. Ensure all required fields are provided

---

**API Version**: 1.0.0  
**Last Updated**: October 2025
