# ATP Assignments

A collection of weekly web-development and JavaScript assignments completed as part of the ATP learning program. The repository progresses from core JavaScript and HTML to Express/MongoDB APIs, React applications, Tailwind CSS, and a role-based full-stack blog application.

## Repository Overview

| Week | Focus | Main deliverables |
| --- | --- | --- |
| [Week 1](./ATP_24EG112D25_WEEK-1/) | JavaScript fundamentals | Comparisons, array sums/minimums, reusable functions, linear search, employee-object editing |
| [Week 2](./ATP_24EG112D25_WEEK-2/) | ES modules and validation | Modular task-management exercise with validators |
| [Week 3](./ATP_24EG112D25_WEEK-3/) | Express, MongoDB, authentication | JWT-authenticated user and product APIs with Mongoose models |
| [Week 4](./ATP_24EG112D25_WEEK-4/) | HTML fundamentals | Paragraph formatting, lists, links, nested lists, and a cat profile page |
| [Week 5](./ATP_24EG112D25_WEEK-5/) | CSS, Tailwind, and React | HTML/CSS layouts, tables, Tailwind page, and two Vite React demos |
| [Week 6](./ATP_24EG112D25_WEEK-6/) | React state and full-stack CRUD | Context/Zustand examples and an employee CRUD MERN application |
| [Week 7](./ATP_24EG112D25_WEEK-7/) | Role-based full-stack application | React + Express blog application with USER, AUTHOR, and ADMIN roles |

## Learning Progression

1. **JavaScript basics:** conditional logic, loops, arrays, functions, and object manipulation.
2. **Modular JavaScript:** importing/exporting functions and validating task data.
3. **Backend APIs:** Express routing, Mongoose schemas, password hashing, JWT cookies, and protected routes.
4. **HTML:** semantic structure, text formatting, links, images, ordered/unordered lists, and nested lists.
5. **Frontend styling and React:** CSS layouts, tables, utility-first Tailwind CSS, JSX, components, props, lists, and state.
6. **React state and integration:** Context API, Zustand, React Router, forms, Axios, and employee CRUD.
7. **Complete application:** authentication, authorization, role-based routing, article CRUD, comments, user management, and Cloudinary uploads.

---

## Week 1: JavaScript Fundamentals

Location: [`ATP_24EG112D25_WEEK-1`](./ATP_24EG112D25_WEEK-1/)

The first-week exercises are plain Node.js scripts.

### Day 1 assignments

| File | Exercise |
| --- | --- |
| [`1st.js`](./ATP_24EG112D25_WEEK-1/week-1-Assignments/day1Assignments/1st.js) | Find the larger of two numbers using an `if` statement |
| [`2nd.js`](./ATP_24EG112D25_WEEK-1/week-1-Assignments/day1Assignments/2nd.js) | Find the largest of three numbers |
| [`3rd.js`](./ATP_24EG112D25_WEEK-1/week-1-Assignments/day1Assignments/3rd.js) | Calculate the sum of an array |
| [`4th.js`](./ATP_24EG112D25_WEEK-1/week-1-Assignments/day1Assignments/4th.js) | Find the smallest array element |
| [`5th.js`](./ATP_24EG112D25_WEEK-1/week-1-Assignments/day1Assignments/5th.js) | Reusable function that finds the largest of three numbers |
| [`6th.js`](./ATP_24EG112D25_WEEK-1/week-1-Assignments/day1Assignments/6th.js) | Reusable function that adds array elements |
| [`7th.js`](./ATP_24EG112D25_WEEK-1/week-1-Assignments/day1Assignments/7th.js) | Linear search that returns an index or `"not found"` |

### Day 2 assignment

[`day2Ques.js`](./ATP_24EG112D25_WEEK-1/week-1-Assignments/day2Assignment/day2Ques.js) works with an array of employee objects. It demonstrates:

- inserting a new employee with `splice()`
- deleting an employee record
- replacing a mark inside an employee's marks array

Run an exercise:

```bash
cd ATP_24EG112D25_WEEK-1/week-1-Assignments/day1Assignments
node 1st.js
```

---

## Week 2: Modular JavaScript and Validation

Location: [`ATP_24EG112D25_WEEK-2`](./ATP_24EG112D25_WEEK-2/)

The checked-in Week 2 source contains a modular task-management exercise.

- [`validator.js`](./ATP_24EG112D25_WEEK-2/modularQues/validator.js) contains title, priority, and due-date validation functions.
- [`task.js`](./ATP_24EG112D25_WEEK-2/modularQues/task.js) imports validators, stores tasks, adds tasks, and exposes task retrieval.
- [`app.js`](./ATP_24EG112D25_WEEK-2/modularQues/app.js) is the entry point that adds sample tasks and prints the task list.

The exercise demonstrates ES module imports/exports and separating validation, data operations, and application entry-point logic.

```bash
cd ATP_24EG112D25_WEEK-2/modularQues
node app.js
```

> The Week 2 folder's existing README describes additional historical exercises, but those files are not currently present in the checked-in source.

---

## Week 3: Express, MongoDB, and JWT Authentication

Location: [`ATP_24EG112D25_WEEK-3`](./ATP_24EG112D25_WEEK-3/)

This project is a Node/Express backend for users, products, authentication, and a user cart.

### Features

- Express JSON body parsing and cookie parsing
- MongoDB connection through Mongoose
- Password hashing with `bcryptjs`
- Login with a signed JWT stored in an HTTP-only cookie
- Token verification middleware for protected routes
- User registration, read, update, delete, and cart operations
- Product create, read, update, and delete operations
- Mongoose validation and centralized error handling

### Project files

- [`server.js`](./ATP_24EG112D25_WEEK-3/server.js) creates the app, connects to MongoDB, mounts routers, starts the server, and handles errors.
- [`userAPI.js`](./ATP_24EG112D25_WEEK-3/API's/userAPI.js) contains authentication and user/cart routes.
- [`productAPI.js`](./ATP_24EG112D25_WEEK-3/API's/productAPI.js) contains product CRUD routes.
- [`userModel.js`](./ATP_24EG112D25_WEEK-3/models/userModel.js) defines the user schema and cart product references.
- [`productModel.js`](./ATP_24EG112D25_WEEK-3/models/productModel.js) defines product fields and validation.
- [`verifyToken.js`](./ATP_24EG112D25_WEEK-3/middleWare/verifyToken.js) verifies the JWT cookie.
- [`req.http`](./ATP_24EG112D25_WEEK-3/req.http) contains sample API requests.

### API routes

| Method | Route | Access |
| --- | --- | --- |
| `POST` | `/user-api/users` | Public registration |
| `POST` | `/user-api/auth` | Public login |
| `GET` | `/user-api/users` | JWT protected |
| `GET` | `/user-api/user` | JWT protected; current user with populated cart |
| `PUT` | `/user-api/users/:id` | JWT protected |
| `DELETE` | `/user-api/users/:id` | JWT protected |
| `PUT` | `/user-api/cart/product-id/:pid` | JWT protected |
| `POST` | `/product-api/products` | JWT protected |
| `GET` | `/product-api/products` | JWT protected |
| `GET` | `/product-api/products/:id` | JWT protected; product ID |
| `PUT` | `/product-api/products/:id` | JWT protected |
| `DELETE` | `/product-api/products/:id` | JWT protected |

### Run

```bash
cd ATP_24EG112D25_WEEK-3
npm install
```

Create a `.env` file:

```env
PORT=4000
DB_URL=mongodb://localhost:27017/your_database
SECRET_KEY=replace_with_a_long_random_secret
```

Then start:

```bash
node server.js
```

---

## Week 4: HTML Fundamentals

Location: [`ATP_24EG112D25_WEEK-4`](./ATP_24EG112D25_WEEK-4/)

The Week 4 projects are static HTML pages.

### `project1`

- [`index.html`](./ATP_24EG112D25_WEEK-4/project1/index.html) practices paragraphs, bold/italic formatting, links, and an unordered fruit list.
- [`index2.html`](./ATP_24EG112D25_WEEK-4/project1/index2.html) practices nested unordered lists for fruits, vegetables, cereals, and nuts.

### `project2`

[`index.html`](./ATP_24EG112D25_WEEK-4/project2/index.html) creates a "Pochi the Cat" profile with headings, a local image, introduction text, an ordered profile list, links, and a horizontal rule.

Open either `index.html` in a browser.

---

## Week 5: CSS, Tailwind, and React

Location: [`ATP_24EG112D25_WEEK-5`](./ATP_24EG112D25_WEEK-5/)

This week combines static HTML/CSS practice with Tailwind CSS and Vite React projects.

### Static HTML/CSS projects

- `project3`: table structures and table-specific CSS (`index.html`, `table2.html`, `table3.html`)
- `project4`: CSS layout and styling exercise
- `project5`: additional HTML/CSS page exercise
- `project6`: further layout/styling practice

Open the relevant `index.html` or table HTML file directly in a browser.

### Tailwind project

[`tailwind-Project`](./ATP_24EG112D25_WEEK-5/tailwind-Project/) contains a responsive "Best City Guide" page built with Tailwind utility classes.

```bash
cd ATP_24EG112D25_WEEK-5/tailwind-Project
npm install
```

The project has a Tailwind CLI dependency and source/output CSS files. Rebuild `src/output.css` with the Tailwind command defined by your local setup before opening `src/BestCity.html`.

### React projects

#### `react-app-1`

A Vite React demo that practices:

- reusable components (`Navbar`, `Footer`, `User`, `UsersList`, `Product`)
- component composition
- list rendering
- props and static data

#### `react-app-2`

A smaller Vite React demo focused on product-card rendering and component props.

Run either React project:

```bash
cd ATP_24EG112D25_WEEK-5/react-app-1
npm install
npm run dev
```

The React folders do not contain `package.json` in the current repository, so they require a Vite React package setup before they can be run as standalone projects.

---

## Week 6: React State and Employee CRUD

Location: [`ATP_24EG112D25_WEEK-6`](./ATP_24EG112D25_WEEK-6/)

Week 6 contains a full-stack employee-management application plus React state examples.

### Frontend

Location: [`FrontEnd-emp`](./ATP_24EG112D25_WEEK-6/FrontEnd-emp/)

The Vite React frontend uses:

- React Router for `/`, `/create`, `/list`, `/employee`, and `/edit-emp`
- React Hook Form for employee forms
- Axios for backend requests
- React Context for shared counter state
- Zustand for a separate global counter/user store
- Tailwind CSS and custom CSS

Key components:

- `CreateEmp` and `EditEmployee` manage form input
- `ListOfEmps` displays employee records
- `Employee` displays an employee
- `ContextProvider` demonstrates Context API state
- `CounterStore.js` demonstrates Zustand actions

### Backend

Location: [`backend-emp`](./ATP_24EG112D25_WEEK-6/backend-emp/)

The Express/Mongoose backend connects to `mongodb://localhost:27017/empDB` and exposes employee CRUD under `/empApi`.

| Method | Route | Purpose |
| --- | --- | --- |
| `POST` | `/empApi/emps` | Create employee |
| `GET` | `/empApi/emps` | Read all employees |
| `PUT` | `/empApi/emps/:id` | Update employee |
| `DELETE` | `/empApi/emps/:id` | Delete employee |

The employee model includes name, email, mobile, designation, and company fields.

### Run the employee application

Start MongoDB locally, then run the backend:

```bash
cd ATP_24EG112D25_WEEK-6/backend-emp
npm install
node server.js
```

The backend listens on port `8000`.

In another terminal:

```bash
cd ATP_24EG112D25_WEEK-6/FrontEnd-emp
npm install
npm run dev
```

The frontend is configured for the Vite development server and allows CORS from `http://localhost:5173`.

---

## Week 7: Full-Stack Blog Application

Location: [`ATP_24EG112D25_WEEK-7`](./ATP_24EG112D25_WEEK-7/)

The final project is a full-stack blog platform with authentication, role-based authorization, article management, comments, profile images, and admin account controls.

### Architecture

- [`frontend`](./ATP_24EG112D25_WEEK-7/frontend/) — React 19 + Vite client
- [`backend`](./ATP_24EG112D25_WEEK-7/backend/) — Express 5 + Mongoose API

### Frontend

The frontend uses:

- React Router for page navigation and protected routes
- Zustand for persisted authentication state
- Axios for API calls
- React Hook Form for registration/login/forms
- React Hot Toast for notifications
- Tailwind CSS 4

Frontend routes include:

- `/` — home
- `/register` and `/login` — public authentication pages
- `/user-profile` — protected USER dashboard
- `/author-profile` — protected AUTHOR dashboard
- `/author-profile/articles` — author's article list
- `/author-profile/write-article` — create article
- `/article/:id` — article details/comments
- `/edit-article` — edit article
- `/unauthorized` — access-denied page

The `ProtectedRoute` component checks the current user's role before rendering a page.

### Backend

The backend mounts:

- `/auth` — registration, login, logout, authentication check, password update
- `/user-api` — article access and user comments
- `/author-api` — article creation, editing, and soft-delete/restore
- `/admin-api` — user/account management

Authorization middleware verifies JWT cookies and allowed roles.

### User roles

| Role | Permissions |
| --- | --- |
| `USER` | Read articles, view article details, add comments, and delete own comments |
| `AUTHOR` | Create, edit, soft-delete, restore, and view own articles |
| `ADMIN` | View users/authors and block or unblock accounts |

### Data and uploads

- Mongoose models represent users and articles/comments.
- Passwords are hashed with `bcryptjs`.
- JWTs are stored in HTTP-only cookies.
- Multer handles in-memory profile image uploads.
- Cloudinary stores uploaded profile images.
- Article actions use soft-delete flags rather than permanently deleting documents.

### Backend environment

Create `ATP_24EG112D25_WEEK-7/backend/.env`:

```env
PORT=5000
DB_URL=mongodb://localhost:27017/blog_app
SECRET_KEY=replace_with_a_long_random_secret
FRONTEND_URL=http://localhost:5173
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

### Run locally

Backend:

```bash
cd ATP_24EG112D25_WEEK-7/backend
npm install
node server.js
```

Frontend:

```bash
cd ATP_24EG112D25_WEEK-7/frontend
npm install
npm run dev
```

The frontend currently uses `http://localhost:5000` in its API calls, so the backend must run on port `5000` for local development.

### Available frontend scripts

```bash
npm run dev       # Vite development server
npm run build     # Production build
npm run preview   # Preview production build
npm run lint      # ESLint
```

The backend package currently has no `start`/`dev` script and is run directly with `node server.js`.

---

## General Prerequisites

- Node.js 18 or newer
- npm
- MongoDB locally or a MongoDB Atlas connection
- A modern browser
- Cloudinary credentials only for Week 7 image uploads

Some folders contain checked-in `node_modules` directories. For a clean setup, remove those directories and run `npm install` inside the project that has a `package.json`.

## Security and Configuration Notes

- Never commit real database URLs, JWT secrets, Cloudinary credentials, or other secrets.
- The repository's `.gitignore` excludes `.env` files, but existing local `.env` files should still be reviewed before sharing.
- JWT cookies in the Week 7 project are intended for cross-origin HTTPS deployment. Local HTTP development may require adjusting cookie settings.
- The Week 7 frontend currently contains hard-coded localhost API URLs. A centralized API base URL would make deployment and local development easier.
- The Week 6 backend uses a fixed local MongoDB URL, while Week 3 and Week 7 use environment-based database URLs.

## Suggested Validation

For the Vite projects:

```bash
npm run build
npm run lint
```

For backend projects:

- verify MongoDB connectivity
- run the server and test routes from the included `.http` files
- confirm protected routes reject missing/invalid JWT cookies
- confirm role-specific routes reject unauthorized roles

## Repository Notes

- Weekly README files exist inside several folders, but this root README is the repository-wide guide.
- The repository is assignment-oriented: some projects are intentionally incomplete or demonstrate a specific concept rather than provide production-ready software.
- Week 5's React folders are present as source code but do not currently include their own `package.json`; they need a Vite React setup to run independently.
- Week 2's current source is a modular task exercise; the additional assignment names in its existing README are not all present in the checked-in folder.
