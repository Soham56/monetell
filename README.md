# Monetell

> **Talk to Your Money. Understand Every Rupee.**

Monetell is a privacy-focused personal finance platform that transforms a **bank statement PDF into structured financial insights** without requiring users to manually enter individual transactions.

Instead of asking users to record every expense, Monetell uses an **event-driven processing pipeline** to progressively parse, analyze, normalize, categorize, and persist transactions.

This repository acts as the **central project repository** for all Monetell services and provides links, workflows, architecture, development instructions, and deployment information.

---

## 🏗️ Project Architecture

Monetell is divided into independently deployable repositories, with each repository responsible for a specific part of the system.

```text
                         ┌─────────────────────┐
                         │      Frontend       │
                         │   React + Vite      │
                         │   Cloudflare Pages  │
                         └──────────┬──────────┘
                                    │
                              REST / SSE
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │       Backend       │
                         │ Express + TypeScript│
                         │       REST API      │
                         └──────────┬──────────┘
                                    │
                         Upload / Events / DB
                                    │
                 ┌──────────────────┴──────────────────┐
                 │                                     │
                 ▼                                     ▼
        ┌──────────────────┐                  ┌──────────────────┐
        │  Lambda Services │                  │    PostgreSQL    │
        │                  │                  │                  │
        │ PDF Parser       │                  │ Transactions     │
        │ AI Analyzer      │                  │ Users            │
        │ DB Inserter      │                  │ Merchants        │
        └────────┬─────────┘                  │ Categories       │
                 │                            └────────┬─────────┘
                 │                                     │
                 ▼                                     │
        ┌──────────────────┐                           │
        │ Object Storage   │                           │
        │                  │                           │
        │ raw/             │                           │
        │ parsed/          │                           │
        │ analysed/        │                           │
        └──────────────────┘                           │
                                                       │
                                                       ▼
                                            ┌─────────────────────┐
                                            │   DB Migration Repo │
                                            │                     │
                                            │ Alembic migrations  │
                                            │ Schema management   │
                                            └─────────────────────┘
```

---

# 📦 Repositories

Monetell consists of four primary repositories.

| Repository           | Responsibility                                        | Main Technologies                            |
| -------------------- | ----------------------------------------------------- | -------------------------------------------- |
| **Frontend**         | User interface and financial dashboards               | React, Vite, TypeScript, Tailwind, shadcn/ui |
| **Backend**          | API, authentication, business logic and orchestration | Node.js, Express, TypeScript, PostgreSQL     |
| **Lambda Functions** | Asynchronous PDF processing and AI analysis           | Python, Cloud Functions/Lambda, LLMs         |
| **DB Migration**     | Database schema and migration management              | Python, Alembic, PostgreSQL                  |

### 1. Frontend

**Repository:**
`[MONETELL FRONTEND REPOSITORY](https://github.com/Soham56/monetell-frontend)`

The frontend provides the user-facing Monetell application.

Responsibilities include:

* Authentication flow
* Bank statement upload
* Transaction dashboards
* Expense categorization
* Monthly/yearly spending analysis
* Savings insights
* Financial projections
* AI-powered financial analysis
* Streaming/chat interfaces
* Data visualization

**Technology stack**

```text
React
Vite
TypeScript
Tailwind CSS
shadcn/ui
```

---

### 2. Backend

**Repository:**
`[MONETELL BACKEND REPOSITORY](https://github.com/Soham56/monetell-backend)`

The backend acts as the primary application API and orchestration layer.

Responsibilities include:

* Authentication and authorization
* User management
* Statement upload handling
* Transaction APIs
* Financial aggregation APIs
* Merchant/category APIs
* Dashboard APIs
* AI/chat orchestration
* Database access
* Object-storage integration
* Event triggering
* Security middleware
* Request validation and rate limiting

**Technology stack**

```text
Node.js
Express.js
TypeScript
PostgreSQL
Prisma / SQL tooling
JWT / Supabase Auth
Docker
```

---

### 3. Lambda Functions

**Repository:**
`[MONTELL LAMBDA FUNCTION REPOSITORY](https://github.com/Soham56/monetell-python)`

This repository contains the asynchronous processing pipeline responsible for converting uploaded bank statements into structured transaction data.

The processing is intentionally separated from the synchronous backend API so that expensive PDF parsing and AI operations do not block normal API requests.

Main processing stages:

```text
PDF Upload
    │
    ▼
PDF Parser
    │
    ▼
Parsed Transactions
    │
    ▼
AI Analyzer
    │
    ▼
Merchant Extraction
    │
    ▼
Transaction Normalization
    │
    ▼
Transaction Categorization
    │
    ▼
Database Inserter
    │
    ▼
PostgreSQL
```

**Technology stack**

```text
Python
PDF parsing
LLM / structured output
Event-driven functions
Object storage
PostgreSQL
```

---

### 4. Database Migration

**Repository:**
`[MONETELL DATABASE MIGRATION REPOSITORY](https://github.com/Soham56/monetell-database-migration)`

This repository is responsible for managing Monetell's database schema independently from the backend application.

Database changes are managed using **Alembic migrations**.

Responsibilities include:

* Database schema definition
* Versioned migrations
* Table creation/modification
* Index management
* Constraints
* Foreign keys
* Production schema upgrades

The migration repository has its own CI/CD workflow so that schema changes can be automatically applied to the production database when approved changes are pushed.

```text
Developer
    │
    ▼
Create Alembic Migration
    │
    ▼
Commit / Push
    │
    ▼
GitHub Actions
    │
    ▼
Migration Validation
    │
    ▼
Production Database
```

---

# 🔄 End-to-End Monetell Workflow

The primary Monetell workflow is designed around **zero manual transaction entry**.

A user only needs to upload their bank statement.

```text
                    USER
                      │
                      │ Upload PDF
                      ▼
              ┌───────────────┐
              │   Frontend    │
              └───────┬───────┘
                      │
                      │ API Request
                      ▼
              ┌───────────────┐
              │    Backend    │
              └───────┬───────┘
                      │
                      │ Store PDF
                      ▼
              ┌───────────────┐
              │ Object Storage│
              └───────┬───────┘
                      │
                      │ Event
                      ▼
              ┌───────────────┐
              │  PDF Parser   │
              └───────┬───────┘
                      │
                      ▼
              ┌───────────────┐
              │  AI Analyzer  │
              └───────┬───────┘
                      │
                      ▼
              ┌───────────────┐
              │ DB Inserter   │
              └───────┬───────┘
                      │
                      ▼
              ┌───────────────┐
              │  PostgreSQL   │
              └───────┬───────┘
                      │
                      │ Query
                      ▼
              ┌───────────────┐
              │    Backend    │
              └───────┬───────┘
                      │
                      ▼
              ┌───────────────┐
              │   Frontend    │
              └───────────────┘
```

---

# ⚡ Event-Driven Processing

Monetell does not process the entire bank statement synchronously inside the upload request.

Instead, processing is broken into independent stages.

For example:

```text
raw/
 └── statement.pdf

        ↓ PDF Parser

parsed/
 └── statement.json

        ↓ AI Analyzer

analysed/
 └── statement.json

        ↓ DB Inserter

PostgreSQL
 └── transactions
```

This provides several advantages:

* Non-blocking user requests
* Independent processing stages
* Better scalability
* Fault isolation
* Easier retries
* Easier monitoring
* Ability to process large statements progressively
* Independent deployment of processing services

---

# 🧠 Transaction Intelligence Pipeline

After extracting transactions from the PDF, Monetell performs additional processing before storing them.

```text
Raw Transaction
      │
      ▼
Transaction Parsing
      │
      ▼
Date / Amount / Description Extraction
      │
      ▼
Merchant Extraction
      │
      ▼
Merchant Normalization
      │
      ▼
Merchant Alias Matching
      │
      ▼
Category Detection
      │
      ▼
Transaction Classification
      │
      ▼
Database
```

Monetell maintains merchant and category information to avoid repeatedly relying on an LLM for known transactions.

Example:

```text
"SWIGGY*ORDER123"
        │
        ▼
     Swiggy
        │
        ▼
      FOOD
```

This approach helps improve consistency, cost efficiency, and processing speed.

---

# 🗄️ Database Architecture

PostgreSQL is the primary persistent data store.

Typical logical entities include:

```text
users
accounts
transactions
merchants
merchant_aliases
categories
```

The database schema is **not manually modified in production**.

All schema changes should go through the migration repository.

### Database change workflow

```text
Modify Schema
     │
     ▼
Generate Alembic Migration
     │
     ▼
Test Locally
     │
     ▼
Commit Migration
     │
     ▼
Push to GitHub
     │
     ▼
GitHub Actions
     │
     ▼
Apply Migration
     │
     ▼
Production Database
```

---

# 🚀 Development Workflow

Clone the repositories separately:

```bash
git clone https://github.com/Soham56/monetell-frontend
git clone https://github.com/Soham56/monetell-backend
git clone https://github.com/Soham56/monetell-python
git clone https://github.com/Soham56/monetell-database-migration
```

Recommended local directory structure:

```text
monetell/
│
├── frontend/
│
├── backend/
│
├── lambdas/
│
└── db-migration/
```

Each repository contains its own detailed README with repository-specific setup instructions.

---

# 🔧 Local Development

## 1. Start PostgreSQL

The backend development environment can run PostgreSQL locally using Docker.

```bash
docker compose up database
```

Verify that the database is healthy before starting dependent services.

---

## 2. Apply Database Migrations

Navigate to the migration repository:

```bash
cd db-migration
```

Run the migration process according to the repository instructions.

For example:

```bash
alembic upgrade head
```

The database should always be brought to the latest migration before starting application development.

---

## 3. Start Backend

```bash
cd backend
npm install
npm run dev
```

The backend exposes the REST API consumed by the frontend.

---

## 4. Start Frontend

```bash
cd frontend
npm install
npm run dev
```

The frontend communicates with the backend through the configured API URL.

---

## 5. Run Lambda Functions

```bash
cd lambdas
```

Install the required Python dependencies and configure the required environment variables according to the Lambda repository README.

---

# 🔐 Environment Variables

Each repository maintains its own environment configuration.

Typical categories include:

### Frontend

```text
VITE_API_URL
VITE_SUPABASE_URL
VITE_SUPABASE_ANON_KEY
```

### Backend

```text
DATABASE_URL
SUPABASE_URL
SUPABASE_SERVICE_ROLE_KEY
STORAGE_BUCKET
CORS_ORIGIN
```

### Lambda

```text
DATABASE_URL
STORAGE_BUCKET
LLM_API_KEY
```

### Migration

```text
DATABASE_URL
```

**Never commit secrets, API keys, database credentials, or production environment files to Git.**

Use `.env.example` files to document required variables.

---

# 🔁 Repository Dependency Flow

The repositories are independent but communicate through well-defined interfaces.

```text
Frontend
   │
   │ HTTP / SSE
   ▼
Backend
   │
   ├──────────────► PostgreSQL
   │
   └──────────────► Object Storage
                         │
                         │ Event
                         ▼
                    Lambda Functions
                         │
                         ▼
                    PostgreSQL
```

The database migration repository is intentionally separated:

```text
DB Migration Repository
          │
          │ Alembic
          ▼
     PostgreSQL Schema
```

This prevents application deployments and database schema management from being tightly coupled.

---

# 🧪 Testing

Each repository should maintain its own test suite.

### Backend

```text
Unit Tests
Integration Tests
API Tests
```

### Lambda

```text
Parser Tests
Analyzer Tests
Transaction Normalization Tests
Database Integration Tests
```

### Frontend

```text
Component Tests
UI Tests
API Integration Tests
```

### Database

```text
Migration Validation
Schema Compatibility
Migration Upgrade Tests
```

---

# 🔄 CI/CD

Each repository can be independently built, tested, and deployed.

General application workflow:

```text
Developer
    │
    ▼
Git Push
    │
    ▼
GitHub Actions
    │
    ├── Lint
    ├── Test
    ├── Build
    └── Deploy
             │
             ▼
        Cloud Platform
```

Database workflow:

```text
Migration Change
       │
       ▼
GitHub Actions
       │
       ├── Validate
       ├── Test
       └── Upgrade Production DB
```

This allows application code and database schema to evolve independently while still maintaining a controlled deployment process.

---

# 🌐 Deployment

The current deployment architecture consists of independently deployed services.

```text
Frontend
   │
   └── Cloudflare Pages
           │
           ▼
Backend
   │
   └── Containerized Deployment
           │
           ├── PostgreSQL
           │
           └── Object Storage
                    │
                    ▼
              Cloud Functions
```

Update the following section with your actual production URLs:

| Service           | Environment | URL              |
| ----------------- | ----------- | ---------------- |
| Frontend          | Production  | `[FRONTEND_URL](https://monetell.monetell.workers.dev/)` |
| Backend API       | Production  | `[BACKEND_URL](https://monetell-backend-latest.onrender.com)`  |
| API Documentation | Production  | Coming Soon |
| Database          | Production  | Private          |
| Object Storage    | Production  | Private          |

---

# 📚 Repository Documentation

For implementation-specific information, refer to the README of each repository.

* **Frontend:** `[MONETELL FRONTEND REPOSITORY](https://github.com/Soham56/monetell-frontend)`
* **Backend:** `[MONETELL BACKEND REPOSITORY](https://github.com/Soham56/monetell-backend)`
* **Lambda Functions:** `[MONTELL LAMBDA FUNCTION REPOSITORY](https://github.com/Soham56/monetell-python)`
* **Database Migration:** `[MONETELL DATABASE MIGRATION REPOSITORY](https://github.com/Soham56/monetell-database-migration)`

This root repository should contain the **system-level documentation**, while each individual repository should document its own implementation details.

---

# 🛠️ Recommended Development Order

When setting up Monetell from scratch:

```text
1. PostgreSQL
       ↓
2. Database Migrations
       ↓
3. Backend
       ↓
4. Lambda Functions
       ↓
5. Frontend
```

For feature development:

```text
Requirement
    │
    ▼
Database changes?
    │
    ├── Yes ──► Migration Repository
    │
    ▼
Backend API / Business Logic
    │
    ▼
Lambda / AI Processing (if required)
    │
    ▼
Frontend
    │
    ▼
Tests
    │
    ▼
Commit + Push
    │
    ▼
CI/CD
```

---

# 📌 Important Development Principles

### 1. No manual production schema changes

Every database change must be represented by an Alembic migration.

### 2. Keep services independently deployable

Frontend, backend, Lambda functions, and migrations should be deployable without unnecessarily coupling their release cycles.

### 3. Prefer asynchronous processing for expensive workloads

PDF parsing, AI analysis, and other potentially long-running operations should not block normal API requests.

### 4. Protect financial data

Bank statements and transaction information are highly confidential.

Never commit:

```text
.env
API keys
Database credentials
JWT secrets
Service account credentials
Production logs containing financial information
```

### 5. Keep contracts stable

Changes between:

```text
Frontend ↔ Backend
Backend ↔ Database
Storage ↔ Lambda
```

should be treated as API/data-contract changes and tested accordingly.

---

# 🎯 Project Goal

Monetell aims to eliminate the repetitive process of manually recording personal expenses.

Instead of:

```text
Purchase
   ↓
Open Finance App
   ↓
Enter Transaction
   ↓
Select Category
   ↓
Save
```

Monetell follows:

```text
Download Bank Statement
          ↓
      Upload PDF
          ↓
   Automatic Processing
          ↓
   Transaction Extraction
          ↓
   Merchant Recognition
          ↓
    Categorization
          ↓
      Financial DB
          ↓
   Automatic Insights
```

The goal is to make personal finance tracking **automatic, scalable, and significantly less dependent on manual data entry**.

---

# 🗺️ Future Architecture

The architecture is designed to evolve beyond PDF-based ingestion.

Potential future ingestion sources include:

```text
             ┌───────────────┐
             │ Bank Statement│
             │      PDF      │
             └───────┬───────┘
                     │
             ┌───────▼────────┐
             │                │
             │ Monetell       │
             │ Ingestion Layer│
             │                │
             └───────┬────────┘
                     │
        ┌────────────┼────────────┐
        │            │            │
        ▼            ▼            ▼
      PDF         Bank APIs    Other Sources
        │            │            │
        └────────────┼────────────┘
                     ▼
             Transaction Engine
                     │
                     ▼
               Intelligence
                     │
                     ▼
              User Insights
```

The distributed architecture allows new ingestion mechanisms to be added without fundamentally changing the frontend or core financial analysis system.

---

# 👨‍💻 Project Structure

At the organizational level:

```text
Monetell
│
├── monetell-frontend
│   └── React application
│
├── monetell-backend
│   └── Express API
│
├── monetell-lambdas
│   └── Event-driven processing
│
└── monetell-db-migration
    └── Alembic database migrations
```

Each repository has a single responsibility while collectively forming the complete Monetell platform.

---

## 🔗 Quick Links

| Resource                    | Link                            |
| --------------------------- | ------------------------------- |
| 🌐 Monetell Application     | `[APPLICATION_URL](https://monetell.monetell.workers.dev/)`                |
| 🎨 Frontend Repository      | `[MONETELL FRONTEND REPOSITORY](https://github.com/Soham56/monetell-frontend)`     |
| ⚙️ Backend Repository       | `[MONETELL BACKEND REPOSITORY](https://github.com/Soham56/monetell-backend)`      |
| 🤖 Lambda Repository        | `[MONTELL LAMBDA FUNCTION REPOSITORY](https://github.com/Soham56/monetell-python)`       |
| 🗄️ DB Migration Repository | `[MONETELL DATABASE MIGRATION REPOSITORY](https://github.com/Soham56/monetell-database-migration)` |
| 📖 API Documentation        | Coming Soon                |

---

## 📄 License

Add your project license here.

---

**Monetell — Talk to Your Money. Understand Every Rupee.**
