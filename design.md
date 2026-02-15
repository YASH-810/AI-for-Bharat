# System Design Document: AI Career Navigation Platform

## 1. High-Level System Architecture

The detailed system architecture follows a **Microservices-based approach**, separating concerns between the core application logic, the AI processing engine, and the frontend user interface. This ensures scalability, maintainability, and independent deployment cycles.

### Architecture Diagram Overview

```mermaid
graph TD
    Client[Web/Mobile Client (Next.js)]
    CDN[CDN / Edge Network]
    LB[Load Balancer]
    API_Gateway[API Gateway / Ingress]
    
    subgraph "Core Services (Node.js)"
        Auth[Auth Service]
        User[User Service]
        Progress[Progress Tracking Service]
        Roadmap[Roadmap Management Service]
    end
    
    subgraph "AI Engine (Python/FastAPI)"
        Rec_Engine[Recommendation Engine]
        Skill_Analyzer[Skill Gap Analyzer]
        Market_Intel[Market Intelligence Service]
    end
    
    subgraph "Data Layer"
        Mongo[(MongoDB Primary)]
        Redis[(Redis Cache)]
        VectorDB[(Vector DB for AI)]
    end
    
    subgraph "External Integrations"
        LLM[LLM API (OpenAI/Gemini)]
        Job_Portal[Job Market APIs]
        Learning_Platform[Learning Content APIs]
    end

    Client --> CDN
    CDN --> LB
    LB --> API_Gateway
    API_Gateway --> Auth
    API_Gateway --> User
    API_Gateway --> Rec_Engine
    
    Rec_Engine --> LLM
    Rec_Engine --> Market_Intel
    Rec_Engine --> VectorDB
    
    User --> Mongo
    Progress --> Mongo
    Rec_Engine --> Mongo
    
    Market_Intel --> Job_Portal
    Roadmap --> Learning_Platform
```

---

## 2. Component Breakdown

### 2.1 Frontend (Next.js)
-   **Framework**: Next.js 14+ (App Router)
-   **Styling**: Tailwind CSS + Shadcn UI for component library.
-   **State Management**: Zustand or React Context for local state; React Query for server state.
-   **Hosting**: Vercel or AWS Amplify.
-   **Key Features**:
    -   Responsive Dashboard for Students/Mentors.
    -   Interactive Assessment UI (Forms, Drag-and-drop).
    -   Real-time Progress Visualization (Charts using Recharts/Chart.js).

### 2.2 Backend Core (Node.js / NestJS)
-   **Framework**: NestJS (TypeScript) for strict typing and modular architecture.
-   **Responsibilities**:
    -   User Authentication & Authorization (Auth0 / Clerk integration or custom JWT).
    -   Profile Management.
    -   Orchestration of assessment flows.
    -   Roadmap CRUD operations.
    -   Progress tracking and notification dispatch.

### 2.3 AI Engine (Python / FastAPI)
-   **Framework**: FastAPI (high performance, async support).
-   **Responsibilities**:
    -   **Assessment Analysis**: Processing raw assessment data using NLP.
    -   **Scoring Logic**: Implementing the weighted scoring algorithms.
    -   **Recommendation Generation**: Interfacing with LLMs to generate personalized career paths.
    -   **Market Data Processing**: Aggregating and normalizing external job market data.

### 2.4 Database Layer
-   **Primary Database**: **MongoDB**. Ideal for storing unstructured data like:
    -   User Profiles (JSON documents).
    -   Assessment Results (Hierarchical data).
    -   Learning Roadmaps (Nested steps/resources).
    -   Career Metadata.
-   **Caching**: **Redis**. For caching frequent API responses (e.g., career details, market trends) and session management.
-   **Vector Search**: **Pinecone / MongoDB Atlas Vector Search** for semantic search capabilities in the recommendation engine (matching user profiles to career embeddings).

---

## 3. Data Flow

### 3.1 User Onboarding & Assessment
1.  **User Registration**: User signs up via Next.js Frontend -> Auth Service (Node.js). Data stored in MongoDB.
2.  **Assessment Submission**: User completes psychometric/skill tests. Frontend sends payload -> Backend Core -> Stored in MongoDB.
3.  **Analysis Trigger**: Backend Core publishes an event (e.g., RabbitMQ/Kafka or direct gRPC call) to AI Engine.
4.  **AI Processing**: 
    -   AI Engine retrieves answers.
    -   Calls LLM API for qualitative analysis.
    -   Calculates scores based on the **Weighted Scoring Model**.
5.  **Result Storage**: AI Engine updates the User Profile in MongoDB with derived insights and triggers a notification.

### 3.2 Roadmap Generation
1.  **Request**: User requests a roadmap for a specific career path.
2.  **Gap Analysis**: AI Engine retrieves User Skill Profile vs. Target Career Requirements.
3.  **Content Aggregation**: AI Engine queries Learning Resource APIs (or internal database of resources).
4.  **LLM Synthesis**: LLM structures the roadmap into phases (Foundation -> Advanced).
5.  **Delivery**: Structured JSON roadmap returned to Frontend for rendering.

---

## 4. AI Recommendation Engine Logic

The core logic uses a proprietary **Weighted Scoring Algorithm** augmented by Large Language Models.

### Algorithm Steps:
1.  **Input Vectorization**: Convert user inputs (Interest, Skills, Grades) into a normalized feature vector.
    -   *Example*: `User_Vector = [Interest_Coding: 0.9, Skill_Math: 0.8, Grade_12th: 0.85, ...]`
2.  **Career Embedding Matching**: Compare `User_Vector` against pre-computed `Career_Vectors` using Cosine Similarity.
    -   *Weight Application*: Apply the defined weights (30% Interest, 30% Skills, 20% Academics, 20% Market).
3.  **LLM Refinement**: 
    -   Top 10 statistical matches are sent to the LLM with user contest (biodata, soft skills).
    -   **Prompt**: "Given user profile X and top 10 statistical matches Y, rank them based on long-term suitability and provide reasoning."
4.  **Output**: Top 3 recommendations with specific "Why this fits you" explanations generated by GenAI.

---

## 5. Skill Gap Analyzer Design

### Logic
1.  **Target Profile Definition**: Every Career Option has a predefined "Ideal Skill Matrix".
    -   *Example Data Science*: `{Python: 5/5, Statistics: 4/5, SQL: 4/5, Communication: 3/5}`
2.  **User Profile Assessment**: Quantify user current level based on assessment results.
    -   *User Level*: `{Python: 2/5, Statistics: 3/5, SQL: 0/5}`
3.  **Gap Calculation**:
    -   Calculate `Delta = Target - Current`.
    -   If `Delta > 0`: Gap exists.
    -   **Classification**:
        -   `Delta >= 3`: **Critical/Red** (Missing skill).
        -   `Delta == 1-2`: **Improvement/Yellow** (Needs work).
        -   `Delta <= 0`: **Strong/Green**.

---

## 6. Roadmap Generator Workflow

1.  **Identify Gaps**: Input from Skill Gap Analyzer.
2.  **Module Selection**: Select learning modules for each "Gap".
    -   *Source*: Internal database of curated courses + Real-time search from Coursera/Udemy APIs.
3.  **Sequencing**:
    -   **Prerequisite Check**: Ensure "Python Basics" is scheduled before "Advanced AI Algorithms".
    -   **Time Allocation**: Distribute modules across weeks based on user's `hours_per_week` availability.
4.  **Generation**: Create a timeline object.
    ```json
    {
      "Phase 1: Foundations",
      "Duration": "4 Weeks",
      "Items": [
        {"Topic": "Python Syntax", "Resource": "Link...", "Time": "10h"}
      ]
    }
    ```

---

## 7. Database Schema Overview (MongoDB)

### **Collections**
-   **Users**: 
    -   `_id`, `email`, `role`, `auth_provider_id`, `created_at`
-   **Profiles**:
    -   `user_id`, `academic_history`, `preferences`, `demographics`
-   **AssessmentResults**:
    -   `user_id`, `type` (interest/skill), `raw_responses`, `scores`, `timestamp`
-   **Careers**: (Master Data)
    -   `_id`, `title`, `description`, `required_skills` (Map), `salary_trends`, `market_outlook`
-   **Roadmaps**:
    -   `user_id`, `target_career_id`, `generated_at`, `phases` (Array), `progress` (Map)
-   **LearningResources**:
    -   `_id`, `title`, `url`, `type`, `cost`, `rating`, `tags`

---

## 8. Integration with External APIs

### **Market Data**
-   **LinkedIn API / Indeed / Naukri**: (Official APIs or Scraping Microservice)
    -   *Use Case*: Fetch number of open positions, average salary, top keywords in job descriptions.
-   **Glassdoor API**: Salary insights and company reviews.

### **Learning Resources**
-   **Udemy Affiliate API**: Search courses by keyword/category.
-   **YouTube Data API**: Fetch top-rated tutorial playlists.
-   **Coursera/edX APIs**: Course catalogs and catalog matching.

### **AI & NLP**
-   **OpenAI API (GPT-4o)**: Complex reasoning, roadmap generation, and qualitative feedback.
-   **HuggingFace Inference API**: Dedicated specialized models for sentiment analysis or keyword extraction if cost optimization is needed.

---

## 9. Security Architecture

-   **Authentication**: 
    -   **JWT (JSON Web Tokens)**: Used for stateless session management.
    -   **OAuth 2.0**: Integration with Google/LinkedIn for easy sign-up.
-   **Data Protection**:
    -   **Encryption at Rest**: MongoDB Atlas Encryption (AES-256).
    -   **Encryption in Transit**: TLS 1.3 for all API communication.
    -   **PII Handling**: Strict separation of Personal Identifiable Information (PII) from assessment data where possible (pseudonymization).
-   **Access Control**:
    -   **RBAC (Role-Based Access Control)**: Middleware in NestJS to enforce roles (`ADMIN`, `STUDENT`, `COUNSELOR`).
    -   *Example*: Only `ADMIN` can update Career Master Data.

---

## 10. Scalability Considerations

-   **Horizontal Scaling**:
    -   Both Node.js (Backend) and Python (AI Engine) services are stateless and containerized (Docker).
    -   Deployed on **Kubernetes (EKS/GKE)** or **AWS ECS Fargate** with auto-scaling policies based on CPU/Memory usage.
-   **Database Scalability**:
    -   MongoDB Sharding enabled for `AssessmentResults` and `Roadmaps` collections as they grow rapidly.
    -   Read Replicas to handle high read traffic for Career Browsing.
-   **Asynchronous Processing**:
    -   Heavy operations (Reasoning with LLM, generating 6-month roadmap) are offloaded to **Background Workers** (BullMQ/Celery) to keep the API responsive (< 500ms).
-   **Caching Strategy**:
    -   Implement **Redis** caching for "Career Details" and "Market Trends" to reduce DB hits and external API costs.
