# גשר-סריאלי-tcp

> גשר סריאלי-TCP: גשר C מסריאל ל-TCP לתקשורת מכשירים תעשייתיים

##  Features
- JWT authentication with access + refresh tokens
- Role-based access control (admin/user)
- Full CRUD with pagination, search, and filtering
- Premium responsive UI with dark/light mode
- Real-time validation and error handling
- Audit logging and activity history
- Background jobs for long-running workflows
- Admin analytics dashboard with operational metrics
- Docker Compose for one-command startup
- Comprehensive README with API documentation
- Database migrations with Alembic/Flyway
- Health checks, readiness checks, and structured logging
- Production-oriented environment configuration

##  Tech Stack
C, FreeRTOS, SQLite, CMake

##  Architecture
Three-tier architecture: C, FreeRTOS backend, native frontend, PostgreSQL database. Containerized with Docker.

##  Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/גשר-סריאלי-tcp
cd גשר-סריאלי-tcp

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
