# Task Management Application

A full-stack task management application built with React, Node.js, Express, and MongoDB. Features user authentication, task CRUD operations, and a modern, responsive UI.

## 🚀 Features

- **User Authentication**: Secure signup and login with JWT tokens
- **Task Management**: Create, read, update, and delete tasks
- **Task Filtering**: Filter tasks by status (all, pending, completed) and priority (high, medium, low)
- **Search Functionality**: Search tasks by title or description with debounced input
- **Responsive Design**: Modern UI built with Tailwind CSS
- **Real-time Updates**: Instant UI updates after task operations
- **Form Validation**: Client-side validation using React Hook Form and Yup
- **Toast Notifications**: User feedback with react-hot-toast

## 🏗️ Architecture

The project is organized into two main directories:

```
demo-project/
├── backend/          # Node.js/Express API server
├── frontend/         # React/Vite client application
└── README.md         # Project documentation
```

### Backend Structure
```
backend/
├── models/           # MongoDB schemas (User, Task)
├── routes/           # API routes (auth, tasks)
├── middleware/       # Authentication middleware
├── server.js         # Main server file
└── package.json      # Backend dependencies
```

### Frontend Structure
```
frontend/
├── src/
│   ├── components/   # React components (Login, Signup, Dashboard, etc.)
│   ├── context/      # React context for authentication
│   ├── App.jsx       # Main app component with routing
│   └── main.jsx      # App entry point
├── public/           # Static assets
└── package.json      # Frontend dependencies
```

## 🛠️ Tech Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - ODM for MongoDB
- **JWT** - JSON Web Tokens for authentication
- **bcryptjs** - Password hashing
- **CORS** - Cross-origin resource sharing

### Frontend
- **React 19** - UI library
- **Vite** - Build tool and dev server
- **React Router** - Client-side routing
- **Tailwind CSS** - Utility-first CSS framework
- **React Hook Form** - Form handling
- **Yup** - Schema validation
- **Axios** - HTTP client
- **React Hot Toast** - Toast notifications

## 📋 Prerequisites

- Node.js (v16 or higher)
- MongoDB (local or cloud instance)
- npm or yarn package manager

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd demo-project
```

### 2. Environment Setup

Create a `.env` file in the backend directory:

```env
MONGO_URI=mongodb://localhost:27017/taskmanager
JWT_SECRET=your-super-secret-jwt-key
PORT=5000
```

Create a `.env` file in the frontend directory:

```env
VITE_API_URL=http://localhost:5000/api
```

### 3. Install Dependencies

#### Backend
```bash
cd backend
npm install
```

#### Frontend
```bash
cd ../frontend
npm install
```

### 4. Start MongoDB

Make sure MongoDB is running on your system:

```bash
# Using MongoDB service (Linux/Mac)
sudo systemctl start mongod

# Or using brew (Mac)
brew services start mongodb-community

# Or using Windows service
net start MongoDB
```

### 5. Run the Application

#### Start Backend Server
```bash
cd backend
npm run dev  # For development with nodemon
# or
npm start    # For production
```

#### Start Frontend Development Server
```bash
cd frontend
npm run dev
```

The application will be available at:
- Frontend: http://localhost:5173
- Backend API: http://localhost:5000

## 📖 API Documentation

### Authentication Endpoints

#### POST /api/auth/register
Register a new user.

**Request Body:**
```json
{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "password123"
}
```

#### POST /api/auth/login
Login user.

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

### Task Endpoints

All task endpoints require authentication (Bearer token in Authorization header).

#### GET /api/tasks
Get all tasks for authenticated user.

**Query Parameters:**
- `search`: Search term for title/description
- `completed`: Filter by completion status (true/false)
- `priority`: Filter by priority (high/medium/low)

#### POST /api/tasks
Create a new task.

**Request Body:**
```json
{
  "title": "Complete project",
  "description": "Finish the task management app",
  "priority": "high"
}
```

#### PUT /api/tasks/:id
Update a task.

**Request Body:**
```json
{
  "title": "Updated project",
  "description": "Finish the task management app with new features",
  "priority": "medium",
  "completed": true
}
```

#### DELETE /api/tasks/:id
Delete a task.

## 🔧 Available Scripts

### Backend Scripts
```bash
npm start      # Start production server
npm run dev    # Start development server with nodemon
npm test       # Run tests (not implemented)
```

### Frontend Scripts
```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run preview  # Preview production build
npm run lint     # Run ESLint
```

## 🎨 UI Features

- **Modern Design**: Clean, professional interface with gradients and shadows
- **Responsive Layout**: Works on desktop, tablet, and mobile devices
- **Loading States**: Visual feedback during API calls
- **Error Handling**: User-friendly error messages
- **Form Validation**: Real-time validation with helpful error messages
- **Toast Notifications**: Success and error notifications
- **Debounced Search**: Optimized search input to reduce API calls

## 🔒 Security Features

- **Password Hashing**: bcryptjs for secure password storage
- **JWT Authentication**: Stateless authentication with JSON Web Tokens
- **Protected Routes**: Client-side route protection
- **Input Validation**: Both client and server-side validation
- **CORS Configuration**: Proper cross-origin resource sharing setup

## 🚀 Deployment

### Backend Deployment
1. Set environment variables for production
2. Use a process manager like PM2
3. Configure MongoDB connection string
4. Set up reverse proxy (nginx)

### Frontend Deployment
1. Build the application: `npm run build`
2. Serve static files from `dist` directory
3. Configure API base URL for production

## 🔄 Scaling Frontend-Backend Integration for Production

### Architecture Considerations

#### 1. **Load Balancing**
- Implement reverse proxy with Nginx/HAProxy for backend services
- Use round-robin or least-connection algorithms
- Horizontal scaling with multiple Node.js instances

#### 2. **API Gateway**
- Implement API Gateway (Kong, Express Gateway) for:
  - Request routing
  - Rate limiting
  - Authentication middleware
  - Request/response transformation

#### 3. **Caching Strategy**
- **Redis** for session storage and API response caching
- **CDN** (Cloudflare, AWS CloudFront) for static assets
- Browser caching with appropriate cache headers
- Database query result caching

#### 4. **Database Optimization**
- Connection pooling with MongoDB connection limits
- Database indexing on frequently queried fields
- Read replicas for read-heavy operations
- Database sharding for horizontal scaling

#### 5. **Frontend Optimizations**
- Code splitting and lazy loading with React
- Service workers for offline functionality
- Image optimization and WebP format usage
- Bundle analysis and tree shaking

#### 6. **Monitoring & Logging**
- Application monitoring (PM2, New Relic)
- Centralized logging (Winston + ELK stack)
- Error tracking (Sentry)
- Performance monitoring (Lighthouse, Web Vitals)

#### 7. **Security Enhancements**
- HTTPS with SSL/TLS certificates
- Helmet.js for security headers
- Input sanitization and validation
- CORS configuration for production domains
- API versioning strategy

#### 8. **Deployment Strategy**
- Containerization with Docker
- Orchestration with Kubernetes/Docker Compose
- CI/CD pipelines (GitHub Actions, Jenkins)
- Blue-green deployments for zero downtime
- Environment-specific configurations

### Performance Benchmarks

- **Response Time**: Target <200ms for API calls
- **Concurrent Users**: Support 1000+ concurrent users
- **Database Queries**: Optimize for <50ms average query time
- **Bundle Size**: Keep initial bundle <200KB gzipped

## 📚 API Documentation & Testing

### Postman Collection

Import the provided `TaskManager-API.postman_collection.json` file into Postman to test all API endpoints. The collection includes:

- Authentication requests (login/register)
- Task CRUD operations
- Environment variables for base URL and authentication tokens
- Pre-request scripts for automatic token handling

### API Testing with cURL

#### Register User
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser",
    "email": "test@example.com",
    "password": "password123"
  }'
```

#### Login
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "password123"
  }'
```

#### Get Tasks (Authenticated)
```bash
curl -X GET http://localhost:5000/api/tasks \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the ISC License.

## 📞 Support

For questions or issues, please open an issue on the GitHub repository.
