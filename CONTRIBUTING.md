# 🤝 Contributing Guide

Thank you for your interest in contributing to the Task Manager project! This guide will help you get started with contributing to the codebase.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [Contributing Process](#contributing-process)
- [Code Standards](#code-standards)
- [Testing](#testing)
- [Pull Request Guidelines](#pull-request-guidelines)

## 📜 Code of Conduct

### Our Pledge

We are committed to providing a welcoming and inspiring community for all. Please be respectful and considerate in all interactions.

### Expected Behavior

- Use welcoming and inclusive language
- Be respectful of differing viewpoints and experiences
- Accept constructive criticism gracefully
- Focus on what's best for the community
- Show empathy towards other community members

## 🚀 Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm (v8 or higher)
- Git
- Basic knowledge of React, TypeScript, and Node.js

### Fork and Clone

1. **Fork the repository**
   - Click the "Fork" button on GitHub
   - Clone your fork locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/TaskManager.git
   cd TaskManager
   ```

2. **Add upstream remote**
   ```bash
   git remote add upstream https://github.com/ORIGINAL_OWNER/TaskManager.git
   ```

3. **Install dependencies**
   ```bash
   npm run install-all
   ```

## 🔧 Development Setup

### Project Structure

```
TaskManager/
├── backend/           # Node.js/Express API
│   ├── server.js     # Main server file
│   ├── package.json  # Backend dependencies
│   └── tests/        # Backend tests (future)
├── frontend/         # React TypeScript app
│   ├── src/
│   │   ├── components/    # React components
│   │   ├── services/     # API service layer
│   │   ├── types/        # TypeScript interfaces
│   │   └── utils/        # Utility functions
│   └── tests/            # Frontend tests (future)
└── docs/             # Documentation
```

### Development Workflow

1. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/issue-description
   ```

2. **Start development servers**
   ```bash
   # Terminal 1 - Backend
   npm run backend

   # Terminal 2 - Frontend
   npm run frontend
   ```

3. **Make your changes**
   - Follow the coding standards
   - Write tests for new features
   - Update documentation

4. **Test your changes**
   ```bash
   # Test backend
   curl http://localhost:5000/api/health
   curl http://localhost:5000/api/tasks

   # Test frontend
   # Open http://localhost:3000 and test functionality
   ```

## 📝 Contributing Process

### Types of Contributions

- 🐛 **Bug Fixes**: Fix existing issues
- ✨ **New Features**: Add new functionality
- 📚 **Documentation**: Improve docs and guides
- 🧪 **Tests**: Add or improve test coverage
- 🎨 **UI/UX**: Improve user interface
- ⚡ **Performance**: Optimize code performance

### Issue Guidelines

Before starting work, please:

1. **Check existing issues** to avoid duplicates
2. **Create an issue** for significant changes
3. **Use descriptive titles** and clear descriptions
4. **Add labels** when appropriate (bug, enhancement, etc.)

### Branch Naming

Use descriptive branch names:
- `feature/add-task-priority`
- `fix/cors-error`
- `docs/update-api-docs`
- `refactor/component-structure`

## 📏 Code Standards

### TypeScript/JavaScript

```typescript
// ✅ Good
interface Task {
  id: string;
  description: string;
  isCompleted: boolean;
  createdAt: string;
}

const handleAddTask = async (description: string): Promise<void> => {
  try {
    const newTask = await taskApi.createTask(description);
    setTasks(prevTasks => [...prevTasks, newTask]);
  } catch (error) {
    console.error('Failed to add task:', error);
    setError('Failed to add task. Please try again.');
  }
};

// ❌ Bad
const handleAddTask = (desc) => {
  taskApi.createTask(desc).then(task => {
    setTasks([...tasks, task]);
  });
};
```

### React Components

```typescript
// ✅ Good - Functional component with TypeScript
interface TaskItemProps {
  task: Task;
  onToggle: (id: string) => void;
  onDelete: (id: string) => void;
}

const TaskItem: React.FC<TaskItemProps> = ({ task, onToggle, onDelete }) => {
  return (
    <ListGroup.Item className="d-flex justify-content-between align-items-center">
      {/* Component JSX */}
    </ListGroup.Item>
  );
};

export default TaskItem;
```

### API Endpoints

```javascript
// ✅ Good - RESTful endpoint with error handling
app.post('/api/tasks', (req, res) => {
  const { description } = req.body;
  
  if (!description || description.trim() === '') {
    return res.status(400).json({ error: 'Description is required' });
  }

  const newTask = {
    id: uuidv4(),
    description: description.trim(),
    isCompleted: false,
    createdAt: new Date().toISOString()
  };

  tasks.push(newTask);
  res.status(201).json(newTask);
});
```

### Naming Conventions

- **Variables**: `camelCase` (e.g., `taskDescription`, `isLoading`)
- **Functions**: `camelCase` (e.g., `handleAddTask`, `toggleTask`)
- **Components**: `PascalCase` (e.g., `TaskItem`, `AddTask`)
- **Files**: `PascalCase` for components, `camelCase` for utilities
- **Constants**: `UPPER_SNAKE_CASE` (e.g., `API_BASE_URL`)

## 🧪 Testing

### Manual Testing Checklist

Before submitting a PR, test:

- [ ] **Add Task**: Create new tasks with various descriptions
- [ ] **Toggle Task**: Mark tasks as complete/incomplete
- [ ] **Delete Task**: Remove tasks from the list
- [ ] **Filter Tasks**: Test All/Active/Completed filters
- [ ] **Offline Mode**: Test without backend running
- [ ] **Responsive Design**: Test on different screen sizes
- [ ] **Error Handling**: Test with invalid inputs

### API Testing

```bash
# Test all endpoints
curl http://localhost:5000/api/health
curl http://localhost:5000/api/tasks
curl -X POST http://localhost:5000/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"description":"Test task"}'
```

### Future: Automated Testing

When adding tests, follow these patterns:

```typescript
// Frontend test example
import { render, screen, fireEvent } from '@testing-library/react';
import TaskItem from '../TaskItem';

describe('TaskItem', () => {
  const mockTask = {
    id: '1',
    description: 'Test task',
    isCompleted: false,
    createdAt: '2025-10-25T19:01:03.884Z'
  };

  it('renders task description', () => {
    render(<TaskItem task={mockTask} onToggle={jest.fn()} onDelete={jest.fn()} />);
    expect(screen.getByText('Test task')).toBeInTheDocument();
  });
});
```

## 📤 Pull Request Guidelines

### Before Submitting

1. **Update your branch**
   ```bash
   git checkout main
   git pull upstream main
   git checkout your-branch
   git rebase main
   ```

2. **Run tests and linting**
   ```bash
   npm run lint
   npm test
   ```

3. **Test your changes thoroughly**

### PR Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Refactoring
- [ ] Performance improvement

## Testing
- [ ] Manual testing completed
- [ ] API endpoints tested
- [ ] Frontend functionality verified
- [ ] No console errors

## Screenshots (if applicable)
Add screenshots for UI changes

## Checklist
- [ ] Code follows project standards
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] No breaking changes (or documented)
```

### PR Review Process

1. **Automated Checks**: CI/CD pipeline runs
2. **Code Review**: Maintainers review code
3. **Testing**: Manual testing by reviewers
4. **Approval**: At least one approval required
5. **Merge**: Squash and merge preferred

## 🏷️ Labels and Milestones

### Issue Labels
- `bug`: Something isn't working
- `enhancement`: New feature or request
- `documentation`: Improvements to documentation
- `good first issue`: Good for newcomers
- `help wanted`: Extra attention needed

### Priority Labels
- `priority: high`: Critical issues
- `priority: medium`: Important but not urgent
- `priority: low`: Nice to have

## 🎯 Roadmap

### Short Term (Next Release)
- [ ] Add task priority levels
- [ ] Implement task categories
- [ ] Add due dates for tasks
- [ ] Improve mobile responsiveness

### Long Term
- [ ] User authentication
- [ ] Database integration
- [ ] Real-time collaboration
- [ ] Mobile app (React Native)

## 📞 Getting Help

### Communication Channels
- **GitHub Issues**: Bug reports and feature requests
- **GitHub Discussions**: General questions and ideas
- **Pull Request Comments**: Code-specific discussions

### Resources
- [React Documentation](https://reactjs.org/docs)
- [TypeScript Handbook](https://www.typescriptlang.org/docs)
- [Express.js Guide](https://expressjs.com/guide)
- [Bootstrap Documentation](https://getbootstrap.com/docs)

## 🏆 Recognition

Contributors will be recognized in:
- README.md contributors section
- Release notes
- Project documentation

---

**Thank you for contributing to Task Manager! 🎉**

Every contribution, no matter how small, helps make this project better for everyone.
