# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
# Employee Frontend

A React + Vite frontend for managing employee records. This app connects to the backend API to create, list, view, edit, and delete employees.

## Features

- Employee creation form
- Employee list with view, edit, and delete actions
- Employee detail page
- Edit employee form pre-filled with selected data
- React Router navigation with `createBrowserRouter`
- Tailwind CSS styling

## Project structure

- `src/App.jsx` — router configuration and route definitions
- `src/components/RootLayout.jsx` — page layout wrapper and `<Outlet />`
- `src/components/Header.jsx` — top navigation links
- `src/components/Home.jsx` — homepage content
- `src/components/CreateEmp.jsx` — employee creation form and POST request
- `src/components/ListOfEmps.jsx` — fetches and displays employee cards
- `src/components/Employee.jsx` — shows selected employee details
- `src/components/EditEmployee.jsx` — pre-populated edit form and PUT request

## Component structure

The frontend is organized around a simple page/component hierarchy:

- `RootLayout` renders the page frame and the active route content.
- `Header` provides navigation between Home, Create Employee, and List pages.
- `Home` is the default landing content for the root route.
- `CreateEmp` handles form input and employee creation.
- `ListOfEmps` loads employee data, renders employee cards, and exposes View / Edit / Delete actions.
- `Employee` receives employee data through React Router state and displays details.
- `EditEmployee` receives employee data through React Router state, pre-fills the form, and updates the record.

## Data schema

The application uses an employee object with the following shape:

- `name` — string
- `email` — string
- `mobile` — number
- `designation` — string
- `companyName` — string

## Requirements

- Node.js 18+ (recommended)
- npm
- Backend server running and accessible via `VITE_API_URL`

## Setup

1. Open a terminal in the `frontend` folder.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create or update `.env` with the backend API URL:
   ```env
   VITE_API_URL=http://localhost:4000
   ```
4. Start the development server:
   ```bash
   npm run dev
   ```
5. Open the local Vite URL shown in the terminal, usually `http://localhost:5173`.

## Scripts

- `npm run dev` — start development server
- `npm run build` — build production assets
- `npm run preview` — preview production build
- `npm run lint` — run ESLint

## API integration

The frontend uses the following backend endpoints:

- `POST /emp-api/employees` — create employee
- `GET /emp-api/employees` — list all employees
- `PUT /emp-api/employees/:id` — update employee
- `DELETE /emp-api/employees/:id` — delete employee

Requests are sent to `${import.meta.env.VITE_API_URL}/emp-api/employees` using `fetch` and `axios`.

## Notes

- The `ListOfEmps` page loads employee data on mount.
- The `Employee` and `EditEmployee` pages receive selected employee state via React Router navigation.
- If the backend URL is incorrect, API requests will fail.
