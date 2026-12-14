# OfferForge 🚀
### AI-Powered Career Intelligence Platform

OfferForge is a full-stack career intelligence platform designed to help students and early-career professionals discover relevant job opportunities, identify skill gaps and make informed career decisions.

It combines a Java Spring Boot backend, a React frontend and a dedicated Python AI service to deliver job recommendations and AI-powered career guidance through a modular architecture.

**GitHub:** [Renuka-Ratnala/OfferForge](https://github.com/Renuka-Ratnala/OfferForge)

---

## ✨ Key Features

- **Intelligent Job Recommendations:** Discover relevant opportunities based on candidate skills and job requirements.
- **Semantic Job Matching:** Retrieve relevant jobs using vector embeddings and semantic similarity.
- **Skill Gap Analysis:** Identify differences between candidate skills and job requirements.
- **AI Career Guidance:** Support career-related queries through an AI-powered service.
- **Job Data Ingestion:** Integrate external job sources and process job information into a consistent format.
- **Secure Authentication:** Protect user operations using JWT-based authentication and BCrypt password hashing.
- **Modular Architecture:** Separate frontend, core backend and AI processing responsibilities.

---

## 🏗️ System Architecture

OfferForge follows a modular, service-oriented architecture with three primary application components.

```text
                 USER
                   |
                   v
           REACT FRONTEND
                   |
              REST APIs
                   |
                   v
          JAVA SPRING BOOT
             BACKEND
                   |
          +--------+--------+
          |                 |
          v                 v
      PostgreSQL       Python FastAPI
      Database          AI SERVICE
                            |
                    +-------+-------+
                    |       |       |
                    v       v       v
                 LangGraph Gemini Embeddings
                            |
                            v
                       pgvector
```

### Component Responsibilities

**1. React Frontend**
- Provides the user interface.
- Communicates with backend REST APIs.
- Displays job recommendations and career-related information.

**2. Java Spring Boot Backend**
- Handles application business logic.
- Manages user authentication and protected operations.
- Exposes REST APIs.
- Manages application data and database interactions.
- Communicates with the Python AI service.

**3. Python FastAPI AI Service**
- Handles AI-related processing.
- Integrates Gemini-based language and embedding capabilities.
- Supports semantic job retrieval and recommendation workflows.
- Uses LangGraph to structure AI workflows.

**4. PostgreSQL Database**
- Stores application data.
- Supports persistent job and candidate-related information.
- Uses pgvector for vector-based retrieval.

---

## 🧠 Semantic Job Matching

OfferForge combines semantic similarity with skill overlap to identify relevant job opportunities.

### Embedding Generation

Job information is converted into vector representations using Google's Gemini embedding model.

The embedding configuration uses:

- Model: `gemini-embedding-001`
- Embedding dimensions: `1536`
- Vector storage: PostgreSQL with pgvector

### Matching Strategy

The matching workflow combines two signals:

| Component | Weight |
|---|---:|
| Semantic Similarity | 70% |
| Skill Overlap | 30% |

The conceptual matching formula is:

```text
Final Match Score =
    (Semantic Similarity × 0.70)
  + (Skill Overlap × 0.30)
```

Semantic similarity helps identify jobs with relevant contextual meaning, while skill overlap measures the relationship between candidate skills and job requirements.

The combined score supports more meaningful job discovery than relying only on exact keyword matches.

---

## 🔄 Job Ingestion Workflow

OfferForge integrates external job sources to expand available opportunities.

The ingestion workflow includes:

1. Retrieve job information from external job APIs.
2. Normalize incoming job records into a consistent structure.
3. Extract relevant skills from job descriptions.
4. Detect duplicate job records.
5. Generate embeddings for job information.
6. Persist job information and corresponding embeddings.
7. Make processed jobs available for recommendation and retrieval workflows.

External job sources used include:

- [Himalayas](https://himalayas.app/)
- [Remotive](https://remotive.com/)

---

## 🔐 Authentication and Security

The Spring Boot backend implements authentication using Spring Security.

Key mechanisms include:

- JWT-based authentication.
- BCrypt password hashing.
- Protected backend operations.
- REST API-based communication.

This separates authentication responsibilities from AI processing and keeps application security within the core backend.

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, JavaScript |
| Backend | Java 21, Spring Boot |
| Security | Spring Security, JWT, BCrypt |
| AI Service | Python, FastAPI |
| AI Workflow | LangGraph |
| Embeddings | Gemini `gemini-embedding-001` |
| Database | PostgreSQL |
| Vector Search | pgvector |
| API Communication | REST APIs, JSON |
| Build Tool | Maven |
| Deployment | Render |

---

## ⚙️ Running the Project Locally

OfferForge consists of independently managed frontend, backend and AI service components.

### Prerequisites

- Java 21
- Python 3.11+
- Node.js and npm
- PostgreSQL
- Maven
- Gemini API credentials

### 1. Clone the Repository

```bash
git clone https://github.com/Renuka-Ratnala/OfferForge.git

cd OfferForge
```

### 2. Configure the Database

Create a PostgreSQL database and configure the backend database connection using your local application configuration.

Provide the required database credentials through your environment configuration.

### 3. Configure the AI Service

Configure the required Gemini API credentials and database/vector connection settings for the Python AI service.

Install the Python dependencies using the dependency file provided in the AI service directory.

### 4. Configure the Frontend

Navigate to the frontend directory and install the dependencies:

```bash
npm install
```

Configure the backend API URL according to your local environment.

### 5. Start the Services

Start the Spring Boot backend, Python FastAPI service and React frontend using the commands and entry points defined in their respective project directories.

Ensure that the configured service URLs and database connection settings match your local environment.

---

## 🧩 Engineering Highlights

OfferForge demonstrates the integration of multiple technologies into a single application:

- **Backend Integration:** Connecting a Java Spring Boot application with an independent Python FastAPI service.
- **Service Separation:** Keeping core application logic and AI processing in separate components.
- **Vector Retrieval:** Using Gemini embeddings and PostgreSQL pgvector for semantic job retrieval.
- **Data Processing:** Normalizing external job records, extracting skills and detecting duplicates.
- **Authentication:** Implementing JWT-based authentication with Spring Security.
- **AI Workflow Design:** Structuring AI-related operations using LangGraph.

---

## 🚀 Future Enhancements

Potential areas for further development include:

- Advanced candidate profile analysis.
- Improved recommendation ranking and personalization.
- Expanded job-source integrations.
- Recommendation evaluation and retrieval performance monitoring.
- Enhanced career progression insights.
- Automated integration and backend testing.

---

## 👩‍💻 Author

**Renuka Devi Ratnala**

B.Tech Information Technology  
Shri Vishnu Engineering College for Women

- [GitHub](https://github.com/Renuka-Ratnala)
- [LinkedIn](https://www.linkedin.com/in/devi-ratnala-1761b1330)
- [Portfolio](https://portfolio-au56.onrender.com/)

---

*OfferForge brings together backend engineering, AI-powered retrieval and career intelligence to make job discovery more relevant and structured.*
