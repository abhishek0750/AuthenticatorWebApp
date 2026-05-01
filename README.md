# 📋 Team Task Manager

A modern, feature-rich task management application built with React that enables teams to collaborate efficiently. Track projects, manage tasks, and organize work seamlessly with an intuitive interface.

## ✨ Features

### 📊 Dashboard
- **Statistics Overview**: View total projects, tasks, in-progress work, and overdue tasks at a glance
- **Task Status Summary**: Track tasks by status (To Do, In Progress, Done, High Priority)
- **Recent Activity**: See recently created tasks across all projects
- **User-Specific Insights**: View pending tasks assigned to the current user

### 📁 Projects Management
- **Create & Manage Projects**: Add new projects with descriptions and status
- **Project Details**: View comprehensive project information including tasks, team members, and timeline
- **Team Assignment**: Assign team members to projects
- **Project Status**: Track project status (Active, Completed, Archived)
- **Quick Access**: Access project details and tasks from a single interface

### ✅ Task Management
- **Create & Update Tasks**: Add tasks with title, description, priority, and due date
- **Task Assignment**: Assign tasks to team members
- **Priority Levels**: Categorize tasks by priority (Low, Medium, High)
- **Status Tracking**: Update task status (To Do, In Progress, Done)
- **Deadline Management**: Set and track task deadlines
- **Filter & Sort**: Filter tasks by project, status, and priority

### 👥 User Roles & Permissions
- **Admin Role**: Full access to all features and user management
- **Member Role**: Can view and manage assigned tasks and projects
- **User Authentication**: Secure login and registration system
- **Profile Management**: View user information and role

### 🎨 Modern UI/UX
- **Top Navigation Bar**: Sticky navigation with quick access to all sections
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Professional Styling**: Clean, modern design with blue and gray color scheme
- **Interactive Elements**: Smooth transitions, hover effects, and intuitive interactions
- **Status Badges**: Visual indicators for task and project status

## 🚀 Getting Started

### Prerequisites
- **Node.js** (v14 or higher)
- **npm** (v6 or higher)

### Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd projectAssing\ 1
```

2. **Install dependencies**
```bash
npm install
```

3. **Start the development server**
```bash
npm start
```

The application will automatically open in your browser at `http://localhost:3000`

### Building for Production

```bash
npm build
```

This creates an optimized production build in the `build/` directory.

## 🔐 Demo Credentials

The application comes with pre-populated demo accounts for testing:

### Admin Account
- **Email**: `admin@demo.com`
- **Password**: `admin123`
- **Role**: Admin (full access)

### Member Account
- **Email**: `john@demo.com`
- **Password**: `john123`
- **Role**: Member (limited access)

## 📁 Project Structure

```
src/
├── App.jsx                    # Main app component with routing
├── index.css                  # Global styles and design system
├── index.js                   # React entry point
├── data.js                    # Local storage data service
├── components/
│   ├── Layout.jsx            # Main layout with top navigation
│   └── Modal.jsx             # Reusable modal component
├── context/
│   └── AuthContext.jsx       # Authentication context and state
└── pages/
    ├── Dashboard.jsx         # Dashboard with statistics
    ├── Projects.jsx          # Projects list and management
    ├── ProjectDetail.jsx     # Individual project details
    ├── Tasks.jsx             # Tasks list and management
    ├── Login.jsx             # Login page
    └── Register.jsx          # Registration page
```

## 🏗️ Architecture

### State Management
- **React Context API**: Used for global authentication state
- **Local Component State**: React `useState` for UI state management

### Data Persistence
- **Browser LocalStorage**: All data is persisted locally in the browser
- **JSON Format**: Data is stored and retrieved as JSON objects

### Authentication Flow
```
Registration → Login → Auth Context → Protected Routes → Dashboard
```

### Data Models

**User**
```javascript
{
  id: string,
  name: string,
  email: string,
  role: 'admin' | 'member',
  createdAt: ISO8601 timestamp
}
```

**Project**
```javascript
{
  id: string,
  name: string,
  description: string,
  status: 'active' | 'completed' | 'archived',
  teamMembers: string[],
  createdAt: ISO8601 timestamp
}
```

**Task**
```javascript
{
  id: string,
  title: string,
  description: string,
  projectId: string,
  assignedTo: string,
  priority: 'low' | 'medium' | 'high',
  status: 'todo' | 'in-progress' | 'done',
  dueDate: ISO8601 timestamp,
  createdAt: ISO8601 timestamp
}
```

## 🎯 Core Features Breakdown

### Authentication System
- User registration with email validation
- Secure login with credentials
- Session management via localStorage
- Protected routes for authenticated users

### Dashboard Analytics
- Real-time statistics calculation
- Project and task aggregations
- Status distribution analysis
- Overdue task detection

### Project Management
- CRUD operations for projects
- Team member assignment
- Project status lifecycle
- Quick statistics per project

### Task Management
- Full task lifecycle management
- Priority-based filtering and sorting
- Deadline tracking
- User-specific task assignment

### User Experience
- Top sticky navigation bar
- Modal dialogs for forms
- Toast notifications for actions
- Loading states and empty states
- Responsive grid layouts

## 🎨 Design System

### Color Palette
- **Primary Blue**: `#0066ff`
- **Dark Blue**: `#0052cc`
- **Light Blue**: `#3385ff`
- **Success Green**: `#10b981`
- **Warning Yellow**: `#f59e0b`
- **Danger Red**: `#ef4444`
- **Neutral Grays**: `#f8fafc` to `#0f172a`

### Typography
- **Font Family**: System fonts (Segoe UI, Roboto, etc.)
- **Primary Font Size**: 0.85rem
- **Headings**: 1.5rem to 1.75rem with 700-800 font weight

### Spacing
- **Base Unit**: 4px
- **Card Padding**: 24px
- **Gap/Margin**: 12px to 32px

### Border Radius
- **Default**: 12px
- **Buttons**: 12px
- **Cards**: 12px
- **Form Controls**: 12px

## 📱 Responsive Breakpoints

- **Desktop**: 1200px+ (full sidebar/navbar)
- **Tablet**: 768px - 1199px (compact layout)
- **Mobile**: < 768px (stack layout, minimal navbar)

## 🔄 Data Flow

```
User Action
    ↓
Component Event Handler
    ↓
Update Local State / Context
    ↓
Persist to LocalStorage
    ↓
Re-render Component
    ↓
Display Updated UI
```

## 🛠️ Technology Stack

- **Frontend Framework**: React 18.3.1
- **Routing**: React Router DOM 6.26.2
- **State Management**: React Context API
- **Styling**: Vanilla CSS with CSS Variables
- **Storage**: Browser LocalStorage
- **Build Tool**: Create React App (react-scripts 5.0.1)
- **Utilities**: UUID for ID generation

## 📝 Usage Guidelines

### Creating a Project
1. Navigate to **Projects** page
2. Click **+ New Project** button
3. Fill in project details (name, description)
4. Select team members to assign
5. Click **Create**

### Creating a Task
1. Navigate to **Tasks** page or open a project
2. Click **+ New Task** button
3. Enter task details (title, description, priority, due date)
4. Assign to a team member
5. Click **Create**

### Managing Tasks
1. Go to **Tasks** or **Dashboard**
2. Update task status by clicking on the task
3. Change priority or reassign if needed
4. Mark as complete when finished

### Viewing Statistics
1. Open **Dashboard** to see all statistics
2. View breakdown of tasks by status
3. Check recent tasks and activity
4. Monitor your pending tasks

## 🚧 Future Enhancements

- **Backend Integration**: Connect to a real database (MongoDB, PostgreSQL)
- **User Notifications**: Email and in-app notifications for updates
- **File Attachments**: Attach files to tasks and projects
- **Comments & Discussion**: Task comments and team discussions
- **Time Tracking**: Track time spent on tasks
- **Advanced Filtering**: More complex search and filter options
- **Analytics & Reports**: Detailed project and team analytics
- **Dark Mode**: Dark theme support
- **Team Management**: Admin interface for managing team members
- **Activity Log**: Track all user actions

## 🐛 Known Limitations

- Data is stored only in browser localStorage (lost on browser data clear)
- No real-time collaboration features
- Limited to single-browser access
- No backup or export functionality
- No email notifications

## 📚 API Reference

### Data Service Methods

```javascript
// Authentication
login(email, password)
register({name, email, password, role})
logout()
getCurrentUser()

// Projects
getProjects()
createProject(data)
updateProject(id, data)
deleteProject(id)

// Tasks
getTasks()
createTask(data)
updateTask(id, data)
deleteTask(id)

// Dashboard
getDashboardStats(userId, userRole)
```

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 💬 Support

For support, please open an issue on the GitHub repository or contact the development team.

## 👨‍💻 Author

Created as a team task management solution for efficient project and task collaboration.

---

**Happy Task Managing! 🚀**
