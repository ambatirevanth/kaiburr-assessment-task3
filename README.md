# Task Management System

A full-stack web application for managing and executing shell commands with a modern React frontend and Spring Boot backend.

##  System Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   React Frontend │    │  Spring Boot    │    │   MongoDB Atlas │
│   (Port 3000)   │◄──►│   (Port 8080)   │◄──►│   (Cloud DB)    │
│                 │    │                 │    │                 │
│ • Task List      │    │ • REST API      │    │ • Task Storage  │
│ • Task Form      │    │ • Command Exec  │    │ • Execution Log │
│ • Search         │    │ • CORS Support  │    │ • Data Persist │
│ • Execution View  │    │ • Validation   │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## 🚀 Quick Start

### Prerequisites
- **Java 17+** (for backend)
- **Node.js 16+** (for frontend)
- **MongoDB Atlas account** (or local MongoDB)

### 1. Clone Repository
```bash
git clone <repository-url>
cd task3
```

### 2. Start Backend
```bash
cd task1
gradlew.bat build
gradlew.bat bootRun
```
Backend will run on: `http://localhost:8080`

### 3. Start Frontend
```bash
cd task3-frontend
npm install
npm start
```
Frontend will run on: `http://localhost:3000`

### 4. Access Application
Open your browser and go to: `http://localhost:3000`

## 📋 Features

### ✅ Core Functionality
- **Create Tasks**: Add new tasks with unique IDs
- **View Tasks**: Display all tasks in a clean table
- **Search Tasks**: Find tasks by name, owner, or command
- **Edit Tasks**: Update existing task details
- **Delete Tasks**: Remove tasks with confirmation
- **Execute Tasks**: Run shell commands and capture output
- **View History**: See execution logs and results


### 🎨 UI/UX Features
- **Modern Design**: Clean, professional interface
- **Responsive Layout**: Works on desktop, tablet, and mobile
- **Real-time Updates**: Live task execution feedback
- **Intuitive Navigation**: Easy-to-use interface
- **Accessibility**: ARIA labels and keyboard navigation

## 🛠️ Technology Stack

### Backend (Spring Boot)
- **Java 17** - Programming language
- **Spring Boot 3.5.6** - Application framework
- **Spring Data MongoDB** - Database integration
- **MongoDB Atlas** - Cloud database
- **Gradle** - Build tool
- **Lombok** - Code generation

### Frontend (React)
- **React 19.2.0** - UI framework
- **TypeScript 4.9.5** - Type safety
- **Ant Design 5.21.0** - UI components
- **Axios 1.7.9** - HTTP client
- **React Router DOM 6.28.0** - Routing

### Database
- **MongoDB Atlas** - Cloud-hosted database

## 📁 Project Structure

```
task3/
├── task1/                          # Backend (Spring Boot)
│   ├── src/main/java/com/task1/
│   │   ├── controller/             # REST controllers
│   │   ├── model/                  # Data models
│   │   ├── repository/             # Data repositories
│   │   ├── service/                # Business logic
│   │   └── config/                 # Configuration
│   ├── src/main/resources/
│   │   └── application.properties  # App configuration
│   ├── build.gradle               # Build configuration
│   └── README.md                  # Backend documentation
│
├── task3-frontend/                 # Frontend (React)
│   ├── src/
│   │   ├── components/             # React components
│   │   ├── services/               # API services
│   │   ├── types/                  # TypeScript types
│   │   ├── App.tsx                 # Main app component
│   │   └── index.tsx              # App entry point
│   ├── public/                     # Static assets
│   ├── package.json               # Dependencies
│   └── README.md                  # Frontend documentation
│
└── README.md                       # This file
```

## 🔧 Configuration

### Backend Configuration
Update `task1/src/main/resources/application.properties`:
```properties
spring.data.mongodb.uri=mongodb+srv://username:password@cluster.mongodb.net/database
server.port=8080
```

### Frontend Configuration
Update `task3-frontend/src/services/TaskService.ts`:
```typescript
const API_BASE_URL = process.env.REACT_APP_API_URL || 'http://localhost:8080';
```

### Environment Variables
Create `.env` file in frontend directory:
```env
REACT_APP_API_URL=http://localhost:8080
```

## 🧪 Testing the System

### 1. Test Backend API
```bash
# Get all tasks
curl -X GET http://localhost:8080/tasks

# Create a task
curl -X PUT http://localhost:8080/tasks \
  -H "Content-Type: application/json" \
  -d '{"id":"test-001","name":"Test Task","owner":"User","command":"echo Hello World"}'

# Execute a task
curl -X PUT http://localhost:8080/tasks/test-001/execute
```

### 2. Test Frontend
1. Open `http://localhost:3000`
2. Create a new task
3. Search for tasks
4. Execute a task
5. View execution history

### 3. Test Full Integration
1. Create task in frontend
2. Verify it appears in backend API
3. Execute task from frontend
4. Check execution results

## 🚀 Deployment

### Development Environment
```bash
# Terminal 1 - Backend
cd task1
gradlew.bat bootRun

# Terminal 2 - Frontend  
cd task3-frontend
npm start
```
## 📸 Screenshots Submission

<img width="1083" height="470" alt="Screenshot 2025-10-20 081537" src="https://github.com/user-attachments/assets/a41b8074-25c6-449d-bb37-71a2a81a2617" />

<img width="1083" height="517" alt="Screenshot 2025-10-20 081459" src="https://github.com/user-attachments/assets/14e1a4db-08b3-498b-8550-c81e5d882382" />

<img width="1919" height="1079" alt="Screenshot 2025-10-20 080658" src="https://github.com/user-attachments/assets/c8a258fc-f351-4d0d-bc48-65a78a680a1f" />

<img width="1919" height="1079" alt="Screenshot 2025-10-20 081131" src="https://github.com/user-attachments/assets/1f8b6ad7-5e95-47dd-bc77-518d88abb2cf" />

<img width="1919" height="1079" alt="Screenshot 2025-10-20 081117" src="https://github.com/user-attachments/assets/7f33ace8-aded-4c3d-a054-4b81969d851e" />

<img width="1919" height="1079" alt="Screenshot 2025-10-20 081029" src="https://github.com/user-attachments/assets/55409294-4227-4d34-bfb4-a571f344f47f" />

<img width="1919" height="1079" alt="Screenshot 2025-10-20 081007" src="https://github.com/user-attachments/assets/a4ff613f-0623-4e91-ac39-b04dccc9ea09" />

<img width="1919" height="1079" alt="Screenshot 2025-10-20 080932" src="https://github.com/user-attachments/assets/ed65ae74-ecab-42a5-9218-26b809c6239e" />

<img width="1919" height="1079" alt="Screenshot 2025-10-20 080807" src="https://github.com/user-attachments/assets/479beecf-9e32-42e6-b90a-ec5ae370b2c9" />

<img width="1918" height="1079" alt="Screenshot 2025-10-20 080717" src="https://github.com/user-attachments/assets/3db17c29-732c-4b51-949f-8e73a9bb95f2" />








