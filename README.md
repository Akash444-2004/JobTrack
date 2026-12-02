# JobTrack – Job Application Tracking System

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-black?style=flat-square&logo=vercel)](https://job-track-fy35.vercel.app)
![Database](https://img.shields.io/badge/Database-PostgreSQL%2018-336791?style=flat-square&logo=postgresql&logoColor=white)
![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1.2-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)

**Live app:** https://job-track-fy35.vercel.app

JobTrack keeps track of a job search in one place. You add each application, move it through the hiring stages, schedule interview rounds, and see how the search is going on a dashboard.

Each user only sees their own data. The app is a React frontend, a Spring Boot API, and a PostgreSQL database.

## Project structure

```text
JobTrack/
├── backend/
│   ├── src/main/java/com/jobtrack/
│   │   ├── config/        # security and CORS
│   │   ├── controller/    # auth, user, application, interview, dashboard
│   │   ├── dto/           # request and response records with validation
│   │   ├── entity/        # user, application, status history, interview
│   │   ├── exception/     # global error handler
│   │   ├── mapper/        # entity to DTO mapping
│   │   ├── repository/    # JPA repositories and specifications
│   │   ├── security/      # JWT provider, JWT filter, rate limiter
│   │   └── service/       # business logic
│   ├── src/test/java/com/jobtrack/
│   ├── Dockerfile
│   └── pom.xml
├── frontend/
│   ├── src/
│   │   ├── components/    # sidebar, navbar, cards, tables, charts
│   │   ├── context/       # auth context
│   │   ├── hooks/         # useAuth, useDebounce
│   │   ├── layouts/       # main layout
│   │   ├── pages/         # login, register, dashboard, applications, interviews, profile
│   │   ├── services/      # axios client and API modules
│   │   ├── styles/        # CSS design system
│   │   └── utils/         # constants and formatters
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── vercel.json        # SPA fallback for React Router
│   └── package.json
├── postman/
│   └── JobTrack_API_Collection.json
├── docker-compose.yml
└── .env.example
```

## Running locally

You need Java 21, Node 20 or newer, and PostgreSQL 18.

Create the database:

```sql
CREATE DATABASE jobtrack_db;
```

Set the environment variables in the backend terminal. Only `DB_PASSWORD` and `JWT_SECRET` really need changing:

```powershell
$env:DB_URL = "jdbc:postgresql://localhost:5432/jobtrack_db"
$env:DB_USERNAME = "postgres"
$env:DB_PASSWORD = "your_postgres_password"
$env:JWT_SECRET = "a_long_random_secret_of_at_least_256_bits"
```

Start the backend:

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

Start the frontend in a second terminal:

```powershell
cd frontend
npm install
npm run dev
```

- Frontend: `http://localhost:5173`
- API: `http://localhost:8080`

The frontend reads `VITE_API_BASE_URL` and appends `/api` if it is missing, so both `http://localhost:8080` and `http://localhost:8080/api` work.

The schema is created by Hibernate on startup (`ddl-auto=update`), so there are no migration files to run.
