<h1 align="center">Monetell</h1>

<p align="center">
  <strong>Talk to Your Money. Understand Every Rupee.</strong>
</p>

<p align="center">
  An AI-powered personal finance platform that turns bank statements into meaningful financial insights — automatically.
</p>

<p align="center">
  <img
    src="monetell-homepage.png"
    alt="Monetell Homepage Preview"
    width="100%"
  />
</p>

<p align="center">
  <a href="https://monetell.monetell.workers.dev/">
    <img src="https://img.shields.io/badge/🚀_Live_Demo-Visit_Monetell-16A34A?style=for-the-badge" />
  </a>
  <a href="https://github.com/Soham56/monetell-frontend">
    <img src="https://img.shields.io/badge/Frontend-React-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  </a>
  <a href="https://github.com/Soham56/monetell-backend">
    <img src="https://img.shields.io/badge/Backend-Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
  </a>
  <a href="https://github.com/Soham56/monetell-python">
    <img src="https://img.shields.io/badge/Processing-Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  </a>
</p>


## 📌 Overview

Monetell is an AI-powered personal finance platform designed to simplify how individuals track, understand and manage their money.

Traditional expense trackers require users to manually record transactions, select categories and maintain their financial records. Monetell eliminates this repetitive process.

Users simply upload their bank statement PDF. An automated, event-driven pipeline extracts transactions, identifies merchants, categorizes expenses using AI and stores the resulting financial data.

Once processing is complete, users can explore their financial activity through interactive dashboards or ask the AI financial assistant questions in natural language.

**The idea is simple: upload once, understand everything.**

---

## ✨ Key Features

### 📄 Automated Bank Statement Processing

- Upload bank statement PDFs without manually entering transactions.
- Chunked file uploads for handling larger statements.
- Automatic transaction extraction and structured data generation.
- Event-driven processing from upload to database persistence.

### 🧠 Intelligent Transaction Categorization

- Automatic merchant extraction and recognition.
- Merchant name normalization and alias matching.
- AI-powered expense category classification.
- Consistent transaction classification using merchant intelligence.

### 📊 Financial Analytics Dashboard

- Daily, monthly and yearly spending analysis.
- Category-wise expense breakdown.
- Merchant-level spending insights.
- Financial summaries and spending trends.
- Savings insights and financial projections.

### 🤖 AI Financial Assistant

- Ask questions about personal expenses using natural language.
- Retrieve spending insights without manually navigating multiple dashboards.
- Analyze spending by date range, category or merchant.
- Compare financial activity across different periods.
- Receive contextual answers backed by transaction data.

### 🔐 Security & Privacy

- Authentication and authorization.
- Protected financial data and controlled API access.
- Input validation and request protection.
- Secure handling of uploaded statements and application credentials.

---

## 🏗️ System Architecture

Monetell follows an **event-driven, asynchronous architecture** where each processing stage is triggered automatically after the previous stage completes.

The user performs only one action — uploading a bank statement. The rest of the workflow is handled by independent processing stages.

### End-to-End Architecture

```mermaid
flowchart TD
    USER(["👤 User"])

    subgraph UPLOAD["1. Statement Upload"]
        A["Upload Bank Statement PDF"]
        B["Chunked / Multipart Upload"]
        C[("Object Storage")]
        A --> B --> C
    end

    subgraph PARSING["2. PDF Processing"]
        D["File Upload Completion Event"]
        E["PDF Parsing & Analysis"]
        F["Extract Transaction Details"]
        G["Generate Structured JSON"]
        H[("Parsed JSON in Object Storage")]
        D --> E --> F --> G --> H
    end

    subgraph INTELLIGENCE["3. AI Transaction Analysis"]
        I["JSON Upload Event"]
        J["Merchant Extraction"]
        K["Merchant Recognition & Normalization"]
        L["AI-powered Category Classification"]
        M["Enriched Transaction Records"]
        I --> J --> K --> L --> M
    end

    subgraph DATABASE["4. Data Persistence"]
        N[("PostgreSQL")]
        O["Processing Completed"]
        M --> N --> O
    end

    subgraph EXPERIENCE["5. Financial Experience"]
        P["User Notification"]
        Q["Financial Dashboard"]
        R["AI Financial Assistant"]
        S["Natural Language Questions"]
        T["Financial Analytics & Insights"]

        O --> P
        N --> Q
        N --> R
        R --> S --> T
    end

    USER --> A
    C --> D
    H --> I

    classDef storage fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef event fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef output fill:#dcfce7,stroke:#16a34a,color:#14532d

    class C,H,N storage
    class D,I event
    class P,Q,T output
```

### ⚙️ How the Processing Pipeline Works

**1. Statement Upload**

The user uploads a bank statement PDF through the frontend. The file is transferred using chunked upload and stored in object storage.

**2. PDF Processing Event**

Once the upload is completed, an event triggers the PDF processing stage.

The processing function:

- Reads the uploaded PDF.
- Extracts transaction information.
- Structures the extracted details into JSON.
- Stores the parsed JSON in object storage.

**3. AI Transaction Analysis Event**

The successful upload of the parsed JSON triggers another event, initiating the transaction intelligence pipeline.

The AI analysis stage:

- Extracts merchant information from transaction descriptions.
- Recognizes and normalizes merchant names.
- Matches known merchants and aliases.
- Uses AI to classify transactions into appropriate expense categories.
- Produces enriched and structured transaction records.

**4. Database Persistence**

The enriched transaction records are inserted into PostgreSQL.

Once the database operation completes successfully, the processing workflow is marked as completed.

**5. User Notification & Financial Analytics**

The user is notified when their statement has been successfully processed.

Their financial dashboard can now display updated transactions, spending summaries and analytics.

**6. AI Financial Assistant**

Users can interact with their financial data using natural language.

The AI assistant interprets questions, invokes relevant financial analytics tools and retrieves information from the user's transaction records.

This allows users to understand their spending without manually constructing filters or navigating multiple reports.

---

## 🤖 AI-Powered Financial Assistant

Monetell goes beyond traditional expense tracking by providing a conversational interface to personal financial data.

Instead of manually navigating dashboards, users can ask questions such as:

| User Question                                   | What Monetell Provides                        |
| ----------------------------------------------- | --------------------------------------------- |
| How much did I spend on food last month?        | Category-wise spending analysis               |
| Which merchant received the most money?         | Merchant-level spending insights              |
| Compare my spending over the last three months. | Period-based spending comparison              |
| How much did I spend this year?                 | Yearly financial summary                      |
| What are my biggest spending categories?        | Category-wise expense breakdown               |
| How much could I potentially save?              | Financial insights based on spending patterns |

### Under the Hood

The conversational assistant uses an agent-based architecture to understand user intent and select the appropriate financial analytics tools.

Its responsibilities include:

- Natural language understanding.
- Date and time range interpretation.
- Merchant and category identification.
- Financial data retrieval through dedicated tools.
- Aggregation and analysis of transaction records.
- Contextual response generation.

The assistant is designed to answer questions using the user's actual financial records rather than generic financial assumptions.

---

## 🚀 Architecture & Scalability

Monetell separates application APIs, file processing, AI analysis and data persistence into independently deployable components.

This allows different workloads to evolve and scale without making the entire application dependent on a single processing service.

| Architectural Principle    | Implementation                                         | Benefit                             |
| -------------------------- | ------------------------------------------------------ | ----------------------------------- |
| Event-driven processing    | Independent events between processing stages           | Decoupled execution                 |
| Asynchronous workloads     | Separate PDF and AI processing functions               | Non-blocking API requests           |
| Object storage             | Stores uploaded PDFs and intermediate JSON             | Independent file management         |
| Independent services       | Separate frontend, backend and processing repositories | Independent deployments             |
| Structured persistence     | PostgreSQL                                             | Centralized financial data          |
| Tool-based AI architecture | Dedicated financial analytics tools                    | Extensible conversational analytics |

### Why Event-Driven Processing?

Instead of executing the entire workflow inside a single API request, Monetell divides statement processing into independent stages.

```mermaid
flowchart TD
    A(["📄 Bank Statement Upload"])
    B[("☁️ Object Storage")]
    C["⚡ PDF Processing Event"]
    D["📑 Extract Transactions"]
    E["Generate Structured JSON"]
    F[("📦 Parsed JSON Storage")]
    G["⚡ AI Analysis Event"]
    H["🏪 Merchant Recognition & Normalization"]
    I["🤖 AI Category Classification"]
    J["Enriched Transactions"]
    K[("🗄️ PostgreSQL")]

    A --> B --> C --> D --> E --> F
    F --> G --> H --> I --> J --> K

    classDef storage fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef event fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef output fill:#dcfce7,stroke:#16a34a,color:#14532d

    class B,F,K storage
    class C,G event
    class J output
```

This architecture provides:

- Independent scaling of processing workloads.
- Better isolation between processing stages.
- Non-blocking application APIs.
- Easier retries and failure recovery.
- Flexibility to introduce additional processing stages.
- Support for increasing statement-processing workloads.

---

## 🛠️ Technology Stack

| Component               | Technologies                    |
| ----------------------- | ------------------------------- |
| Frontend                | React, Vite, TypeScript         |
| UI & Styling            | Tailwind CSS, shadcn/ui         |
| Backend                 | Node.js, Express.js, TypeScript |
| Database                | PostgreSQL, Neon                |
| ORM / Database Access   | Prisma                          |
| PDF Processing          | Python                          |
| Cloud Infrastructure    | Google Cloud Platform           |
| Application Deployment  | Cloud Run                       |
| Event-driven Processing | Cloud Functions, Eventarc       |
| Object Storage          | Google Cloud Storage            |
| AI Orchestration        | LangGraph, LangChain            |
| LLM Integration         | Gemini, Groq                    |
| Authentication          | Supabase Auth, JWT              |
| Database Migrations     | Alembic                         |
| Containerization        | Docker                          |
| CI/CD                   | GitHub Actions                  |

---

## 📦 Repository Structure

Monetell is organized into four independent repositories, each responsible for a specific part of the platform.

| Repository         | Responsibility                                            | Technologies                 |
| ------------------ | --------------------------------------------------------- | ---------------------------- |
| Frontend           | User interface and financial dashboards                   | React, TypeScript            |
| Backend            | APIs, authentication, business logic and AI orchestration | Node.js, Express, TypeScript |
| Processing Engine  | PDF parsing and event-driven transaction analysis         | Python, Cloud Functions      |
| Database Migration | Database schema and version management                    | Python, Alembic              |

### 1. Frontend

[Monetell Frontend Repository](https://github.com/Soham56/monetell-frontend)

Responsible for the user-facing application.

Main responsibilities:

- Authentication and user interface.
- Bank statement uploads.
- Transaction management.
- Financial dashboards and visualizations.
- AI financial assistant interface.
- Streaming conversational responses.

### 2. Backend

[Monetell Backend Repository](https://github.com/Soham56/monetell-backend)

Acts as the central application API and orchestration layer.

Main responsibilities:

- Authentication and authorization.
- Statement upload handling.
- Transaction and merchant APIs.
- Financial aggregation APIs.
- Dashboard data retrieval.
- AI assistant orchestration.
- Database access and storage integration.
- Request validation and security middleware.

### 3. Processing Engine

[Monetell Processing Repository](https://github.com/Soham56/monetell-python)

Responsible for asynchronous bank statement processing.

Main responsibilities:

- PDF parsing and transaction extraction.
- Structured JSON generation.
- Merchant extraction and normalization.
- AI-powered transaction categorization.
- Event-triggered processing.
- Database persistence.

### 4. Database Migration

[Monetell Database Migration Repository](https://github.com/Soham56/monetell-database-migration)

Responsible for managing database schema changes independently from application code.

Main responsibilities:

- Database schema management.
- Version-controlled migrations.
- Table and index management.
- Constraints and relationships.
- Controlled database upgrades.

---

## 🗄️ Database Management

PostgreSQL is the primary persistent data store for Monetell.

It maintains structured financial information required by the application, including:

```text
users
accounts
transactions
merchants
merchant_aliases
categories
```

Database schema changes are managed through Alembic migrations.

### Migration Workflow

```mermaid
flowchart TD
    A(["👨‍💻 Schema Change"])
    B["Create Alembic Migration"]
    C["Test Migration"]
    D["Commit & Push"]
    E["GitHub Actions"]
    F{"Validation Passed?"}
    G["Apply Migration"]
    H[("Production Database")]
    I["Fix Migration"]

    A --> B --> C --> D --> E --> F
    F -->|Yes| G --> H
    F -->|No| I --> B

    classDef success fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef decision fill:#fef3c7,stroke:#d97706,color:#78350f

    class H success
    class F decision
```

Production database schemas should not be modified manually. All structural changes should be represented through version-controlled migrations.

---

## 🔄 CI/CD & Deployment

Monetell maintains separate repositories and deployment workflows for its application components.

The general application deployment process follows:

```mermaid
flowchart TD
    A(["👨‍💻 Developer"])
    B["Git Push"]
    C["GitHub Actions"]
    D["Lint & Test"]
    E["Build Application"]
    F["Deploy Service"]
    G["Cloud Platform"]

    A --> B --> C --> D --> E --> F --> G

    classDef success fill:#dcfce7,stroke:#16a34a,color:#14532d
    class G success
```

Database migrations follow an independent workflow to validate and apply schema changes.

Independent deployment allows individual components to be updated without requiring the entire platform to be redeployed.

---

## 🔧 Local Development

### Prerequisites

- Node.js and npm.
- Python.
- PostgreSQL.
- Docker.
- Git.

### Clone the Repositories

```bash
git clone https://github.com/Soham56/monetell-frontend.git

git clone https://github.com/Soham56/monetell-backend.git

git clone https://github.com/Soham56/monetell-python.git

git clone https://github.com/Soham56/monetell-database-migration.git
```

### Project Directory

```text
monetell/
│
├── monetell-frontend/
│
├── monetell-backend/
│
├── monetell-python/
│
└── monetell-database-migration/
```

Each repository maintains its own setup instructions and environment configuration.

### Start the Backend

```bash
cd monetell-backend

npm install
npm run dev
```

### Start the Frontend

```bash
cd monetell-frontend

npm install
npm run dev
```

For database migrations and Python processing setup, refer to the respective repository documentation.

> Configure the required environment variables and credentials using each repository's `.env.example` file or setup instructions. Never commit production credentials.

---

## 🔐 Security Principles

Financial information requires careful handling throughout the application.

Monetell follows these development principles:

- Protect user-specific financial information through authentication and authorization.
- Validate uploaded files and API inputs.
- Keep application secrets and credentials outside source control.
- Restrict access to financial data based on user ownership.
- Avoid exposing sensitive transaction information in logs.
- Use controlled database migrations.
- Protect uploaded bank statements and intermediate processing data.

---

## 🗺️ Future Roadmap

Monetell is designed to evolve beyond traditional PDF-based expense tracking.

Potential future capabilities include:

- Additional bank statement formats and ingestion sources.
- More advanced financial intelligence and spending recommendations.
- Improved recurring expense and subscription detection.
- Deeper merchant-level analytics.
- Enhanced savings and financial forecasting.
- More conversational financial planning capabilities.

The underlying ingestion and intelligence architecture can be extended to support new financial data sources without fundamentally changing the user-facing experience.

---

## 🎯 Project Vision

Personal finance tracking should not require users to spend time maintaining their own transaction records.

Monetell aims to make financial understanding effortless.

```mermaid
flowchart TD
    subgraph TRADITIONAL["Traditional Expense Tracking"]
        A["Make a Purchase"] --> B["Open Finance App"]
        B --> C["Manually Enter Transaction"]
        C --> D["Select Expense Category"]
        D --> E["Save Transaction"]
    end

    subgraph MONETELL["Monetell"]
        F["Download Bank Statement"] --> G["Upload PDF"]
        G --> H["Automatic Transaction Processing"]
        H --> I["AI-Powered Analysis & Categorization"]
        I --> J[("Structured Financial Data")]
        J --> K["Financial Analytics & Insights"]
        K --> L["Ask Anything About Your Money"]
    end

    style TRADITIONAL fill:#fef2f2,stroke:#dc2626,color:#7f1d1d
    style MONETELL fill:#ecfdf5,stroke:#16a34a,color:#14532d
```

**One upload is all it takes to start understanding your money.**

---

## 🔗 Quick Links

| Resource               | Link                                                                        |
| ---------------------- | --------------------------------------------------------------------------- |
| 🌐 Live Application    | [Monetell](https://monetell.monetell.workers.dev/)                          |
| 🎨 Frontend            | [GitHub Repository](https://github.com/Soham56/monetell-frontend)           |
| ⚙️ Backend             | [GitHub Repository](https://github.com/Soham56/monetell-backend)            |
| 🤖 Processing Engine   | [GitHub Repository](https://github.com/Soham56/monetell-python)             |
| 🗄️ Database Migration | [GitHub Repository](https://github.com/Soham56/monetell-database-migration) |

---

\<p align="center">   \<strong>Monetell — Talk to Your Money. Understand Every Rupee.\</strong> \</p>
