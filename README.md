# Virtual Try-On Platform — Backend API

Node.js + Express REST API backend for the Virtual Try-On Saree Platform. Handles authentication, user management, store management, clothing image catalogues, and usage analytics. Pairs with the [`frontend`](../frontend) React application.

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: Supabase (PostgreSQL)
- **Authentication**: JWT (JSON Web Tokens) + bcryptjs
- **Dev Server**: Nodemon

## Features

- JWT-based user authentication (register, login)
- Role-based access control (`user`, `admin`, `super-admin`)
- Multi-store management
- Clothing image catalogue (upload, retrieve, manage)
- Usage analytics tracking
- Supabase integration for database operations

## Project Structure

```
backend/
├── server.js                   # Express app entrypoint
├── supabaseService.js          # Supabase client setup
├── middleware/
│   └── authMiddleware.js       # JWT authentication middleware
├── routes/
│   ├── authRoutes.js           # POST /api/auth/register, /login
│   ├── userRoutes.js           # GET/PUT /api/users
│   ├── storeRoutes.js          # CRUD /api/stores
│   ├── clothingImageRoutes.js  # CRUD /api/clothing-images
│   └── analyticsRoutes.js      # GET /api/analytics
├── database/
│   ├── schema.sql              # Database table definitions
│   ├── setup.js                # DB connection test script
│   ├── seed.js                 # Seed script for sample data
│   └── README.md               # Database setup guide
└── package.json
```

## Prerequisites

- Node.js 16+
- A [Supabase](https://supabase.com) project

## Installation

```bash
cd backend
npm install
```

## Environment Variables

Create a `.env` file in the **project root** (one level up from `backend/`):

```env
REACT_APP_SUPABASE_URL=your_supabase_project_url
REACT_APP_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
JWT_SECRET=your_jwt_secret_key
PORT=5000
```

## Database Setup

1. Go to your Supabase project → SQL Editor
2. Run the contents of `database/schema.sql`
3. Verify your connection:

```bash
npm run db:setup
```

4. (Optional) Seed with sample data:

```bash
npm run db:seed
```

## Running the Server

```bash
# Development (with auto-reload)
npm run dev

# Production
npm start
```

Server starts at `http://localhost:5000`.

## API Endpoints

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login and receive JWT |

### Users

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/users` | List all users (admin) |
| GET | `/api/users/:id` | Get user by ID |
| PUT | `/api/users/:id` | Update user |

### Stores

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/stores` | List all stores |
| POST | `/api/stores` | Create a store (admin) |
| GET | `/api/stores/:id` | Get store details |
| PUT | `/api/stores/:id` | Update store |
| DELETE | `/api/stores/:id` | Delete store |

### Clothing Images

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/clothing-images` | List all clothing images |
| POST | `/api/clothing-images` | Upload a clothing image |
| GET | `/api/clothing-images/:id` | Get image details |
| DELETE | `/api/clothing-images/:id` | Delete image |

### Analytics

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/analytics` | Get analytics events |
| POST | `/api/analytics` | Record an analytics event |

## Authentication

Protected routes require a `Bearer` token in the `Authorization` header:

```
Authorization: Bearer <your_jwt_token>
```

## Database Schema

### `stores`
| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| name | VARCHAR | Unique store name |
| credits | INTEGER | Try-on credits balance |
| created_at | TIMESTAMP | Creation timestamp |

### `users`
| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| username | VARCHAR | Unique username |
| password_hash | VARCHAR | bcrypt hashed password |
| role | VARCHAR | `user`, `admin`, or `super-admin` |
| store_id | UUID | FK → stores |

### `clothing_images`
| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| image_url | TEXT | Supabase Storage URL |
| clothing_number | VARCHAR | Catalogue number |
| version | VARCHAR | Version tag |
| name | VARCHAR | Display name |
| uploaded_by | UUID | FK → users |

### `analytics`
| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| user_id | UUID | FK → users |
| store_id | UUID | FK → stores |
| event_type | VARCHAR | Event category |
| event_data | JSONB | Event payload |

## Related Repositories

- **Frontend**: [`../frontend`](../frontend) — React web app for virtual try-on
