# Employee Backend

A simple Express + MongoDB backend for managing employee records.

## Features

- Create employee records
- Read all employee records
- Update employee records by ID
- Delete employee records by ID
- MongoDB schema validation via Mongoose
- CORS enabled for frontend access
- Environment-based configuration

## Project structure

- `server.js` — application entrypoint and middleware setup
- `API/empApp.js` — employee CRUD routes
- `models/EmpModel.js` — Mongoose schema and model
- `.env` — environment configuration

## Requirements

- Node.js 18+ (recommended)
- npm
- MongoDB running locally or accessible via connection string

## Setup

1. Open a terminal in the `employee-backend` folder.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create or update `.env` with your settings:
   ```env
   PORT=4000
   MONGO_URI=mongodb://localhost:27017/empDB
   FRONTEND_URL=http://localhost:5173
   ```
4. Start the server:
   ```bash
   npm start
   ```
5. The server listens on the port defined by `PORT`, defaulting to `4000`.

## API Endpoints

### Create employee

- `POST /emp-api/employees`
- Request body example:
  ```json
  {
    "name": "John Doe",
    "email": "john@example.com",
    "mobile": 1234567890,
    "designation": "Developer",
    "companyName": "Acme Corp"
  }
  ```

### Get all employees

- `GET /emp-api/employees`

### Update employee

- `PUT /emp-api/employees/:id`
- Request body example: same fields as create

### Delete employee

- `DELETE /emp-api/employees/:id`

## Database schema

The backend uses a Mongoose schema defined in `models/EmpModel.js`.

```js
const empSchema = new Schema(
  {
    name: {
      type: String,
      required: [true, "Name of employee is required"],
    },
    email: {
      type: String,
      required: [true, "Email of employee is required"],
      unique: true,
    },
    mobile: {
      type: Number,
    },
    designation: {
      type: String,
      required: [true, "Designation of employee is required"],
    },
    companyName: {
      type: String,
      required: [true, "Name of company is required"],
    },
  },
  { strict: "throw", versionKey: false, timestamps: true },
);
```

### Field details

- `name` — required string
- `email` — required unique string
- `mobile` — optional number
- `designation` — required string
- `companyName` — required string

## Notes

- CORS is configured using `FRONTEND_URL` to allow requests from the frontend.
- Error handling middleware returns JSON with `message` and `reason`.
- Make sure MongoDB is running and `MONGO_URI` is valid before starting the server.
