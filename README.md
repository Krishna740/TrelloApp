# Trello Lite

A full-stack Trello-like project management tool built with the MERN stack. Features drag-and-drop kanban boards, role-based access control, real-time collaboration, and comprehensive card management.

## Features

- User authentication (register/login) with JWT + bcrypt
- Create multiple boards with custom backgrounds
- Drag and drop lists and cards (react-beautiful-dnd)
- Role-based board membership (admin/member roles)
- Card management: title, description, labels, due dates, checklists, attachments, cover colors
- Activity logs and comments on cards and boards
- Search boards and cards by title
- Fully responsive Trello-like design

## Tech Stack

| Server Side       | Client Side             | Development    |
|------------------|------------------------|----------------|
| Express.js       | React 17               | nodemon        |
| Mongoose (MongoDB) | Redux Toolkit        |                |
| JSON Web Token   | react-beautiful-dnd     |                |
| bcryptjs         | Material UI (MUI)       |                |
| cors / dotenv    | styled-components       |                |
| express-unless   | axios / date-fns        |                |
|                   | react-router-dom        |                |

## Getting Started

### Prerequisites
- Node.js >= 18
- MongoDB (local or [Atlas](https://mongodb.com))

### Setup

1. **Clone the repo**
   ```
   git clone <repo-url>
   cd Trello Lite
   ```

2. **Server setup**
   ```
   cd server
   npm install
   ```
   Create `server/.env`:
   ```
   PORT=5000
   MONGO_URI=mongodb+srv://<user>:<pass>@cluster.mongodb.net/trello
   JWT_SECRET=your-secret-key
   ```

3. **Client setup**
   ```
   cd client
   npm install
   ```

4. **Run (two terminals)**
   ```
   # Terminal 1 — Server
   cd server
   npm start

   # Terminal 2 — Client
   cd client
   npm start
   ```

   > On Node.js 17+, use `NODE_OPTIONS=--openssl-legacy-provider npm start` for the client.

## Environment Variables

| Variable    | Description                | Default  |
|------------|----------------------------|----------|
| `PORT`     | Server port                | `5000`   |
| `MONGO_URI`| MongoDB connection string  | required |
| `JWT_SECRET`| JWT signing secret        | required |

## Project Structure

```
├── client/                  # React frontend
│   ├── src/
│   │   ├── Components/     # UI components
│   │   ├── Redux/          # Redux store & slices
│   │   ├── Services/       # API calls
│   │   ├── Utils/          # Helpers
│   │   └── Images/         # Static assets
│   └── public/
├── server/                  # Express backend
│   ├── Controllers/        # Route handlers
│   ├── Models/             # Mongoose schemas
│   ├── Routes/             # Express routes
│   ├── Middlewares/        # Auth middleware
│   └── Services/           # Business logic
└── README.md
```

## API Endpoints

| Method | Endpoint              | Description            |
|--------|-----------------------|------------------------|
| POST   | /user/register        | Register a new user    |
| POST   | /user/login           | Login                  |
| GET    | /board                | Get user's boards      |
| POST   | /board                | Create a board         |
| GET    | /board/:id            | Get board details      |
| PUT    | /board/:id            | Update board           |
| DELETE | /board/:id            | Delete board           |
| POST   | /list                 | Create a list          |
| PUT    | /list/:id             | Update list            |
| DELETE | /list/:id             | Delete list            |
| POST   | /card                 | Create a card          |
| GET    | /card/:id             | Get card details       |
| PUT    | /card/:id             | Update card            |
| DELETE | /card/:id             | Delete card            |
