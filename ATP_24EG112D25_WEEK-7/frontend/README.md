# Blog Application Frontend

A modern, responsive React application for a multi-role blogging platform. Users can browse articles, authors can create and manage content, and the platform supports secure authentication with role-based access control.

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Features](#features)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Available Scripts](#available-scripts)
- [Routes & Pages](#routes--pages)
- [Components](#components)
- [State Management](#state-management)
- [Styling](#styling)

## Overview

This is a full-featured blogging platform frontend built with React and Vite. It provides:
- **Authentication System** with role-based access (USER, AUTHOR, ADMIN)
- **Article Discovery** for all users with comment functionality
- **Author Dashboard** for creating, editing, and managing articles
- **User Profiles** with personalized experiences based on roles
- **Responsive Design** that works on all screen sizes
- **Real-time Notifications** using React Hot Toast

## Tech Stack

- **React 19.2** - UI library
- **Vite 8.0** - Build tool and dev server
- **React Router 7.13** - Client-side routing
- **Axios 1.14** - HTTP client
- **Zustand 5.0** - State management
- **React Hook Form 7.72** - Form handling
- **React Hot Toast 2.6** - Notifications
- **TailwindCSS 4.2** - Utility-first CSS framework
- **ESLint 9.39** - Code quality

## Features

### Authentication
- ✅ User registration (USER and AUTHOR roles)
- ✅ Secure login with JWT tokens
- ✅ Protected routes based on user roles
- ✅ Logout functionality
- ✅ Automatic session persistence
- ✅ Profile image upload

### For All Users
- ✅ Browse all published articles
- ✅ View article details
- ✅ Search and filter articles
- ✅ Responsive navigation

### For Users
- ✅ View personal profile
- ✅ Add comments to articles
- ✅ View comment history

### For Authors
- ✅ Create new articles with categories
- ✅ Edit existing articles
- ✅ Delete/deactivate articles
- ✅ View all personal articles
- ✅ Manage published content
- ✅ Author profile with article showcase

### For Admins
- ✅ Access admin profile (future implementations)

## Project Structure

```
frontend/
├── src/
│   ├── components/
│   │   ├── AdminProfile.jsx       # Admin dashboard
│   │   ├── ArticleByID.jsx        # Single article view with comments
│   │   ├── Articles.jsx           # Articles list display
│   │   ├── AuthorArticles.jsx     # Author's article management
│   │   ├── AuthorProfile.jsx      # Author dashboard with nav
│   │   ├── EditArticle.jsx        # Article editing form
│   │   ├── Footer.jsx             # Application footer
│   │   ├── Header.jsx             # Navigation header
│   │   ├── Home.jsx               # Landing page
│   │   ├── Login.jsx              # Login form
│   │   ├── ProtectedRoute.jsx     # Role-based route protection
│   │   ├── Register.jsx           # Registration form
│   │   ├── RootLayout.jsx         # Root layout wrapper
│   │   ├── Unauthorized.jsx       # Access denied page
│   │   ├── UserProfile.jsx        # User dashboard
│   │   └── WriteArticles.jsx      # Article creation form
│   ├── store/
│   │   └── authStore.js           # Zustand authentication store
│   ├── styles/
│   │   └── common.js              # Common style utilities
│   ├── assets/                    # Images and static files
│   ├── App.jsx                    # Main app component with routes
│   ├── index.css                  # Global styles
│   └── main.jsx                   # React DOM entry point
├── public/                        # Static files
├── vite.config.js                 # Vite configuration
├── eslint.config.js               # ESLint configuration
└── package.json                   # Dependencies and scripts
```

## Installation

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn package manager
- Backend server running on `http://localhost:5000`

### Setup Steps

1. **Navigate to frontend directory**
   ```bash
   cd frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```
   The app will run on `http://localhost:5173`

## Available Scripts

### Development
```bash
npm run dev
```
Starts the development server with hot module replacement (HMR)

### Build
```bash
npm run build
```
Creates an optimized production build in the `dist/` directory

### Preview
```bash
npm run preview
```
Preview the production build locally before deployment

### Lint
```bash
npm run lint
```
Run ESLint to check code quality and style

## Routes & Pages

### Public Routes
- `/` - **Home Page** - Landing page with featured articles
- `/register` - **Registration** - Sign up as USER or AUTHOR
- `/login` - **Login** - Authenticate existing users
- `/unauthorized` - **Unauthorized** - Access denied page

### Protected Routes (USER)
- `/user-profile` - **User Profile** - Personal dashboard and comments

### Protected Routes (AUTHOR)
- `/author-profile` - **Author Profile** - Dashboard and management
  - `/author-profile/my-articles` - View/manage own articles
  - `/author-profile/write` - Create new article
  - `/author-profile/edit/:id` - Edit existing article

### Protected Routes (ADMIN)
- `/admin-profile` - **Admin Profile** - Admin dashboard (future features)

### Dynamic Routes
- `/articles/:id` - **Article Detail** - View full article with comments

## Components

### Layout Components
- **Header** - Navigation bar with role-aware menu
- **Footer** - Application footer with links
- **RootLayout** - Main wrapper with Header and Footer
- **ProtectedRoute** - Higher-order component for role-based access

### Page Components
- **Home** - Landing page displaying featured articles
- **Register** - User registration form with validation
- **Login** - Authentication form
- **UserProfile** - User dashboard and article browser
- **AuthorProfile** - Author dashboard with sub-navigation
- **AdminProfile** - Admin dashboard placeholder
- **Unauthorized** - Access denied notification page

### Feature Components
- **Articles** - Reusable article list display
- **ArticleByID** - Single article view with comments section
- **AuthorArticles** - Author's article management interface
- **WriteArticles** - Article creation form
- **EditArticle** - Article editing form

## State Management

The application uses **Zustand** for global state management via `authStore.js`:

### Store Structure
```javascript
{
  currentUser: null,          // Logged-in user object
  loading: false,             // Loading state for async operations
  isAuthenticated: boolean,   // Auth status
  error: null,                // Error messages
  
  // Methods
  login(credentials),         // Login user with email/password
  logout(),                   // Logout and clear session
  checkAuth()                 // Restore auth on app load
}
```

### Key State Functions
- **login()** - Authenticates user and stores JWT token
- **logout()** - Clears user session
- **checkAuth()** - Verifies token validity on app initialization

## Styling

### TailwindCSS
- Utility-first CSS framework
- Responsive design with breakpoints
- Custom color schemes
- Pre-defined component classes

### Common Styles
Reusable style utilities defined in `styles/common.js`

### Global Styles
Base styles and resets in `index.css`

## API Integration

The frontend communicates with the backend API at `http://localhost:5000`:

### Axios Configuration
- Base URL: `http://localhost:5000`
- Credentials: enabled for cookie-based authentication
- Interceptors for token management

### Key Endpoints Used
- `POST /auth/users` - Register
- `POST /auth/login` - Login
- `GET /auth/logout` - Logout
- `GET /user-api/articles` - Get all articles
- `PUT /user-api/articles` - Add comment
- `POST /author-api/article` - Create article
- `GET /author-api/articles` - Get author's articles
- `PUT /author-api/articles` - Update article
- `PATCH /author-api/articles` - Delete article

## User Experience Features

### Notifications
- Success messages for completed actions
- Error alerts for failed operations
- Loading states during async operations

### Form Handling
- React Hook Form for efficient form management
- Client-side validation
- Server-side error display

### Responsive Design
- Mobile-first approach
- Breakpoints for tablet and desktop
- Flexible layouts with Tailwind

## Development Workflow

1. **Start Backend Server**
   ```bash
   cd backend
   node server.js
   ```

2. **Start Frontend Dev Server**
   ```bash
   cd frontend
   npm run dev
   ```

3. **Open Browser**
   Navigate to `http://localhost:5173`

## Building for Production

```bash
# Build the application
npm run build

# Preview production build
npm run preview

# Deploy the dist/ folder to your hosting service
```

## Troubleshooting

### CORS Issues
- Ensure backend CORS is configured for frontend origin
- Backend should allow `http://localhost:5173`

### Token Expiration
- JWT tokens expire after 1 hour
- Users need to re-login for a new token

### Session Persistence
- Uses HTTP-only cookies for secure token storage
- `checkAuth()` on app load restores user session

## Future Enhancements

- Article search and filtering
- Article categories and tags
- User follow system
- Article recommendations
- Admin user management dashboard
- Comment moderation system
- Social sharing features
