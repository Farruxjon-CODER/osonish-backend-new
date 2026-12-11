# 💼 Osonish — Job Portal Backend

REST API for **Osonish**, a job search platform for Uzbekistan. Job seekers create resumes and apply to vacancies; employers post vacancies and review applications.

![Java](https://img.shields.io/badge/Java_17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.5-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?logo=jsonwebtokens&logoColor=white)

## ✨ Features

- 🔐 Registration and login with **JWT** authentication (Spring Security, role-based access)
- 📄 Resumes: full CRUD, including education and work experience
- 📢 Vacancies: create, home-page search and advanced filtered search (JPA Specifications)
- 📨 Job applications with status tracking
- 🏢 Employer profile with logo upload (local file storage)
- 📊 Public platform statistics endpoint
- 🗺 Uzbekistan regions, employment types, work modes, experience and education levels
- 📘 Interactive API docs with Swagger / OpenAPI
- 🐳 Docker Compose setup with PostgreSQL and Redis

## 🧰 Tech stack

| Layer | Tools |
|-------|-------|
| Language | Java 17 |
| Framework | Spring Boot 3.5 (Web, Data JPA, Security, Validation) |
| Auth | JWT (jjwt 0.12) |
| Database | PostgreSQL 15, SQL migration scripts |
| Mapping | MapStruct, Lombok |
| Docs | springdoc-openapi (Swagger UI) |
| DevOps | Docker (multi-stage build, non-root user), Docker Compose |

## 📁 Project structure

```
src/main/java/uz/osonish/backend/
├── config/        # security, OpenAPI / Swagger
├── controller/    # Auth, Resume, Vacancy, Employer, PublicStats
├── dto/           # request / response objects
├── entity/        # User, Resume, Vacancy, Application, Education, Experience
├── enums/         # Role, Region, WorkMode, EmploymentType...
├── exception/     # global exception handler
├── mapper/        # MapStruct mappers
├── repository/    # Spring Data repositories + specifications
├── security/      # JWT filter, utils, user details service
└── service/       # business logic
```

## 🔌 API overview

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Log in, returns a JWT |
| GET / POST | `/api/resumes` | List / create resumes |
| GET / PUT / DELETE | `/api/resumes/{id}` | Read / update / delete a resume |
| POST | `/api/vacancies` | Create a vacancy |
| GET | `/api/vacancies/home-search` | Quick vacancy search |
| GET | `/api/vacancies/search` | Filtered vacancy search |
| POST | `/api/employer/logo` | Upload employer logo |
| GET | `/api/public/stats` | Public platform statistics |

Full documentation: **http://localhost:8080/swagger-ui.html** after starting the app.

## 🚀 Getting started

### With Docker (recommended)

```bash
docker compose up --build
```

The API starts on `http://localhost:8080` together with PostgreSQL and Redis.
Copy `.env.example` to `.env` and set `DB_PASSWORD` and `JWT_SECRET` first: Compose refuses to start without a JWT secret.

### Locally

Requirements: JDK 17, PostgreSQL running with a database named `osonish_db`.

```bash
export DB_PASSWORD=your_db_password
export JWT_SECRET=$(openssl rand -hex 32)
./mvnw spring-boot:run
```

All secrets are read from environment variables (see `.env.example`); nothing sensitive is stored in the repository.

## 👤 Author

**Farruxjon Yusupjanov**, full-stack developer · [GitHub](https://github.com/Farruxjon-CODER)
