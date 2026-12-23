# Week 6 Assignments
## Project Structure

| Directory/File | Description |
| :--- | :--- |
| `AddingUsers/` | React application focused on form handling and dynamic list updates. |
| `context-app/` | Demonstration of React Context API for global state management. |
| `userList/` | React application for fetching, searching, and displaying user data. |
| `employee/` | A full-stack MERN application (MongoDB, Express, React, Node). |

## Detailed Breakdown

### 1. React State & Lists (`AddingUsers`, `userList`)
- **State Management**: Using `useState` to manage user inputs and list data.
- **Dynamic Rendering**: Mapping through arrays to render UI components dynamically.
- **Form Handling**: Capturing and validating user data before adding to the state.

### 2. Global State Management (`context-app`)
- **Context API**: Implementing `createContext`, `Provider`, and `useContext` to avoid prop drilling.
- **Theming/Auth**: Practical examples of data sharing across nested components.

### 3. Full-Stack Integration (`employee`)
- **Backend (`employee-backend`)**:
  - Express server with Mongoose models for Employee data.
  - RESTful endpoints for CRUD operations.
  - Environment configuration using `.env`.
- **Frontend (`frontend`)**:
  - React application built with Vite.
  - Axios/Fetch integration to communicate with the backend API.
  - Responsive UI for managing employee records.

## How to Run

### React Projects (`AddingUsers`, `context-app`, `userList`)
1. Navigate to the project folder.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```

### Full-Stack Project (`employee`)
1. **Backend**:
   ```bash
   cd employee/employee-backend
   npm install
   # Configure .env with DB_URL
   node server.js
   ```
2. **Frontend**:
   ```bash
   cd employee/frontend
   npm install
   npm run dev
   ```

Week 6: Advanced React Hooks, Context API & Full-Stack Integration

Advanced React Hooks: Mastering useEffect, useRef, and useContext.
Implementing Context API to avoid prop drilling.
FGlobal State Management: orm Handling: Creating controlled components and managing user input.
Side Effects & API Integration: Fetching and displaying data from external REST APIs.
Tailwind CSS Integration: Using utility-first CSS for rapid UI development in React.
Full-Stack Development: Connecting a React frontend to a Node/Express backend.
React Deep Dive (React1/) Focused on core functional component features:
APIDemo.jsx: Demonstrates data fetching using useEffect.
FormDemo.jsx: Implements complex form validation and submission.
TestReference.jsx: Practical use cases for the useRef hook.
UserList.jsx: Refined list rendering and conditional UI.
State Management with Context (React2/ & React3/)
ContextProvider.jsx: Centralized state storage and management logic.
Global Counters: Sharing numeric state across multiple disparate components (React2).
User Dashboard: Sharing user data and counts globally without passing props manually (React3).
Integrated Full-Stack Project (Employee/) A multi-tier application architecture:
Employee-backend: Node.js/Express server handling database requests.
Employee-frontend: React application consuming the backend APIs to manage employee records.
Features & Implementation:

Functional Enhancements
Dynamic Data: Transitioned from static arrays to real-time API consumption.
Persistence & Refs: Used useRef to handle focus management and value persistence across renders.
Form Control: Full control over input states, enabling real-time validation feedback.
Architecture & Styling
Context API: Decoupled state from the component tree, significantly improving maintainability.
Tailwind CSS: Implemented responsive, modern designs using utility classes directly in JSX.
Unified Full-Stack: Bridged the gap between frontend and backend, handling CORS and API connectivity.
