# Frontend Case Study

A full-stack registration and user-details flow built with React, Express, and SQLite.

Users can register or sign in, enter and save their details, view a welcome page with sample users from JSONPlaceholder, and complete the flow on a thank-you page. Authentication is handled with JWTs, and the application database is stored locally in SQLite.

## Features

- Email and password registration
- Login with JWT authentication
- Protected user-details form
- Step-by-step route guards
- Session persistence after page refresh
- SQLite storage for users and submitted details
- Responsive React interface
- External demo-user listing

## Technology

- React 19
- React Router
- Axios
- Create React App
- Node.js
- Express
- SQLite
- JSON Web Tokens
- bcryptjs

## Project Structure

```text
my-app/
|-- public/
|-- server/
|   |-- config/         Database setup
|   |-- controllers/    Request handlers
|   |-- middleware/     JWT authentication
|   |-- models/         SQLite queries
|   |-- routes/         API route definitions
|   `-- server.js       Express entry point
|-- src/
|   |-- components/     Page and form components
|   |-- services/       API and storage configuration
|   `-- App.js          Application routes and flow state
|-- package.json        Frontend dependencies and scripts
`-- README.md
```

## Requirements

- Node.js 18 or newer (recommended)
- npm

## Setup

From the project root, install the frontend packages:

```bash
npm install
```

Install the backend packages:

```bash
cd server
npm install
cd ..
```

### Backend environment

Create `server/.env` if it does not already exist:

```env
PORT=5000
JWT_SECRET=replace-with-a-long-random-value
CLIENT_ORIGIN=http://localhost:3000
DB_PATH=./database.sqlite
```

Variable descriptions:

- `PORT`: Express server port. It defaults to `5000`.
- `JWT_SECRET`: Secret used to sign and verify login tokens. Keep this private.
- `CLIENT_ORIGIN`: React application origin allowed by CORS. It defaults to `http://localhost:3000`.
- `DB_PATH`: SQLite database path. Relative values are resolved from `server/config/`, so `./database.sqlite` creates `server/database.sqlite`. It defaults to `./database.sqlite`.

### Frontend environment

The frontend uses `http://localhost:5000/api` by default. To use another backend URL, create a `.env` file in the project root:

```env
REACT_APP_API_URL=http://localhost:5000/api
```

Restart the React development server after changing environment variables.

## Running the Application

Start the backend from the project root:

```bash
cd server
npm start
```

The API is available at `http://localhost:5000`. Its health endpoint is:

```text
http://localhost:5000/api/health
```

In a second terminal, start the frontend:

```bash
npm start
```

Open `http://localhost:3000` in a browser.

For backend development with automatic restarts, use:

```bash
cd server
npm run dev
```

## User Flow

1. Register with a valid email and password of at least six characters.
2. Sign in to receive a two-hour JWT.
3. Enter a full name, 10-digit phone number, city, and role.
4. Continue to the welcome page.
5. Review the submitted details and the sample user table.
6. Complete the flow on the thank-you page.

The current step is kept in the browser's session storage. Refreshing the browser preserves the flow in the current tab until the session is closed or the user logs out. The JWT also expires after two hours.

The welcome page loads sample users from JSONPlaceholder, so an internet connection is required for that table.

## API Endpoints

| Method | Endpoint | Description | Authentication |
| --- | --- | --- | --- |
| GET | `/api/health` | Checks whether the server is running | No |
| POST | `/api/auth/register` | Creates a user account | No |
| POST | `/api/auth/login` | Signs in and returns a JWT | No |
| GET | `/api/user-details` | Returns details for the signed-in user | JWT |
| POST | `/api/user-details` | Saves details for the signed-in user | JWT |

Protected endpoints require this header:

```text
Authorization: Bearer <token>
```

## Frontend Scripts

Run the development server:

```bash
npm start
```

Run tests in watch mode:

```bash
npm test
```

Create a production build:

```bash
npm run build
```

The production files are written to the `build/` directory.

## Database

SQLite tables are created automatically when the backend starts.

- `users` stores account email addresses and password hashes.
- `user_details` stores the submitted profile information for each user.

The generated database file is `server/database.sqlite` by default.

## Production Build

Build the frontend:

```bash
npm run build
```

Deploy the `build/` directory to a static hosting provider and configure `REACT_APP_API_URL` to point to the deployed Express API. The Express and static React applications must use compatible CORS settings and HTTPS URLs in production.
