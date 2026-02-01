# React + Convex Auth App

A React application with Convex backend featuring username/password authentication and role-based access control.

## Features

- **Authentication**: Username/password login using Convex backend
- **Role-Based Access**: Different users have access to different pages
- **Real-time Sync**: Uses Convex queries and mutations for live data
- **Tailwind CSS**: Modern, responsive UI
- **TypeScript**: Full type safety

## User Credentials

| Username | Password | Accessible Pages |
|----------|----------|-----------------|
| ahmad_kahaleh | ahmad123 | order, management, cost, last_order |
| anas_alhamwi | anas123 | damas, cost, last_order |
| youssef_almasri | youssef123 | damas |
| obada_alhamwi | obada123 | data, process, last_order |
| hamza | hamza123 | order, management |

## Setup Instructions

### 1. Install Dependencies
```bash
bun install
```

### 2. Set up Convex
The Convex URL is already configured in `.env`.

### 3. Seed Users
To create the users in the database, run the seed mutation in the Convex dashboard:

1. Go to https://dashboard.convex.dev
2. Select your project
3. Go to the "Functions" tab
4. Run: `seed:seedUsers`

This will create all 5 users with their passwords and page permissions.

### 4. Start Development Server
```bash
bunx convex dev  # In one terminal (already running)
bun dev          # In another terminal
```

### 5. Open the App
Visit http://localhost:5173 and log in with one of the credentials above.

## Project Structure

```
src/
  contexts/
    AuthContext.tsx      # Authentication context and provider
  pages/
    LoginPage.tsx        # Login form
    DashboardPage.tsx    # Role-based navigation
  App.tsx                # Main app with routing
  main.tsx               # Entry point
  index.css              # Tailwind styles

convex/
  schema.ts              # Database schema (users, sessions)
  auth.ts                # Login/logout mutations
  users.ts               # User queries
  seed.ts                # User seeding mutation
  _generated/            # Auto-generated Convex types
```

## Technologies Used

- React 19
- TypeScript
- Vite
- Convex (backend)
- Tailwind CSS
- React Router DOM
