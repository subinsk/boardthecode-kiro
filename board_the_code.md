# Board The Code

## Project Overview

**Name:** Board The Code

**Tagline:** "Understand any codebase in minutes, not months."

**Track:** Student Track 1 — AI for Learning & Developer Productivity

**Problem Statement:** Build an AI-powered solution that helps people learn faster, work smarter, or become more productive while building or understanding technology.

---

## Hackathon Context

### AI for Bharat Hackathon

| Detail | Information |
|--------|-------------|
| **Event** | AI for Bharat |
| **Powered by** | Amazon Web Services (AWS) |
| **Organized by** | Hack2skill |
| **Prize Pool** | ₹40,00,000 (₹40 Lakhs) |
| **Team Size** | 1–4 members |
| **Format** | Online, Nationwide (India) |

### Key Dates

| Milestone | Date |
|-----------|------|
| Prototype Development Phase Begins | February 10, 2026 |
| Prototype Development Phase Ends | February 22, 2026 |
| Final Shortlist Announcement | March 10, 2026 |
| Virtual Pitching — Student Track | March 16, 2026 |

### Evaluation Criteria (Prototype Phase)

| Criteria | Weight | What Judges Look For |
|----------|--------|---------------------|
| **Technical Excellence** | 30% | Effective AWS service use, code quality, scalability, architecture |
| **Innovation & Creativity** | 30% | Uniqueness of idea, novelty of approach, cleverness in solving problem |
| **Impact & Relevance** | 25% | Real-world impact in India, clarity on addressing problem, growth potential |
| **Completeness & Presentation** | 15% | Video pitch quality, submission deck, documentation, prototype polish |

### Submission Requirements

| Deliverable | Requirement |
|-------------|-------------|
| **Prototype** | Functional code using Amazon Bedrock and/or Amazon Q |
| **Code Repository** | GitHub link |
| **Video Pitch** | Max 3 minutes, public video hosting |
| **Technical Blog** | AWS Builder Center |
| **Presentation** | 10–12 slides covering problem, solution, AWS services, roadmap |

---

## The Problem

### The Pain Point

New developers joining a team spend **3-6 months** before becoming fully productive. The biggest bottleneck is not learning syntax or frameworks — it's understanding **why the codebase exists the way it does**.

### The Numbers

- Average onboarding cost per developer: **$30,000+** (salary during ramp-up)
- Time spent by senior developers explaining code: **20-30%** of their workweek
- Developer turnover in India's tech industry: **21%** annually
- Open source contributors who abandon projects due to complexity: **60%+**

### Why This Happens

1. **Documentation is outdated or missing** — README was written 2 years ago
2. **No structured learning path** — "Just read the code" is not a strategy
3. **Can't get it running locally** — Setup instructions are incomplete or broken
4. **Domain vocabulary is unclear** — Every codebase has its own terms
5. **Tribal knowledge is locked in people** — The original author left the company
6. **No way to track progress** — Am I ready to contribute or not?

---

## The Solution

### What Board The Code Does

Board The Code is an AI-powered onboarding agent that transforms any GitHub repository into a comprehensive, interactive onboarding experience.

**Input:** Any public or private GitHub repository URL (with OAuth for private)

**Output:**
1. Executive summary of the project
2. Architecture overview with visual diagrams
3. Role-based guided learning path (frontend/backend/devops/fullstack)
4. Smart setup assistant (get running locally)
5. Codebase glossary (domain-specific terms explained)
6. Quick lookup mode (instant answers)
7. Interactive Q&A chat grounded in the actual codebase

### The Core Insight

The biggest gap in developer onboarding isn't documentation — it's **structure**. New developers don't need more information dumped on them. They need:
- **A clear starting point** — Where do I begin?
- **A guided path** — What should I learn in what order?
- **Role-relevant content** — I'm a frontend dev, I don't need to understand the entire backend
- **Verification** — Did I actually learn enough to start contributing?
- **Quick answers** — Where is X handled in this codebase?

Board The Code transforms any codebase into a **structured learning experience** with progressive levels, role-based paths, and instant answers.

### The One-Liner

> **"Other tools document codebases. We onboard developers."**

### Why Board The Code?

| USP | Description |
|-----|-------------|
| **We Solve Day 0 First** | Other tools assume you can run the project. We don't. Setup assistant gets you running before anything else. |
| **Onboarding is a Journey, Not a Document** | Levels. Checkpoints. Progress tracking. You always know where you are and what's next. |
| **Role-Based = Respect for Your Time** | Frontend dev? See frontend. Backend dev? See backend. No drowning in irrelevant docs. |
| **Community Cache = Network Effect** | Every analyzed repo benefits everyone. Popular repos load instantly. More users = faster for all. |

### Before vs After

| Timeline | Before Board The Code | After Board The Code |
|----------|----------------------|---------------------|
| Day 0 | "I can't get it running" | Running in 10 minutes |
| Day 1 | "Where do I start?" | Following my role-based path |
| Week 1 | "What does this term mean?" | Glossary lookup, instant |
| Week 2 | "Am I ready?" | Level 3 complete — yes |
| Month 1 | Still figuring things out | Already shipped PRs |

---

## Features

### Core Features (MVP)

#### 1. Repository Ingestion
- Paste any public GitHub repo URL
- System clones, indexes, and analyzes the entire codebase
- Supports all major languages (Python, JavaScript, TypeScript, Java, Go, Rust, etc.)
- Handles monorepos and multi-package structures

#### 2. Project Executive Summary
- One-page overview of what the project does
- Tech stack detection and explanation
- Key dependencies and why they're used
- Target audience and use cases

#### 3. Architecture Overview
- Auto-generated architecture diagram (Mermaid)
- Module/package relationship map
- Data flow visualization
- Entry points and critical paths identified

#### 4. File & Folder Explanations
- Click any file → get explanation of its purpose
- Explains what the file does and how it fits in the architecture
- Shows which other files depend on it
- Highlights key functions/classes to understand

#### 5. Guided Learning Path
- AI-generated ordered list: "Read this first, then this, then this"
- Difficulty progression (easy → complex)
- Concept dependencies mapped
- Estimated time per section

#### 6. Interactive Codebase Chat
- Ask any question about the codebase
- Answers grounded in actual code (RAG)
- Citations to specific files and lines
- Follow-up questions supported

#### 7. Quick Lookup Mode
- Instant answers for common questions without full chat
- Pre-built queries:
  - "Where is authentication handled?"
  - "Where are API routes defined?"
  - "Where is the database schema?"
  - "Where are environment variables configured?"
- Single-click file navigation
- Searchable function/class index

#### 8. Journey Tracker with Learning Levels
- **Pre-built learning path** generated automatically after repo analysis
- **Multiple understanding levels:**
  - **Level 1: Quick Overview (5 min)** — What does this project do? Minimal essentials only.
  - **Level 2: Basic Understanding (30 min)** — Core architecture, main entry points, key files.
  - **Level 3: Working Knowledge (2 hrs)** — Enough to make small changes confidently.
  - **Level 4: Deep Understanding (1 day)** — Full system comprehension, design decisions, edge cases.
  - **Level 5: Expert (Comprehensive)** — Everything including advanced patterns, optimization areas, contribution guidelines.
- **Progress tracking** — User sees completion percentage per level
- **Checkpoints** — Mark sections as "understood" to track journey
- **Resume anytime** — Pick up where you left off across sessions

#### 9. Role-Based Learning Paths
- **Select your role when starting:**
  - **Frontend Developer** → UI components, state management, routing, styling
  - **Backend Developer** → APIs, database, services, authentication
  - **DevOps Engineer** → CI/CD, deployment, infrastructure, monitoring
  - **Full-Stack Developer** → Comprehensive path covering all areas
- **Filtered content** — Only see what's relevant to your role
- **Role-specific journey** — Level 3 for frontend ≠ Level 3 for backend
- **Switch roles anytime** — Expand learning as needed

#### 10. Smart Setup Assistant
- **Parses README** and detects setup instructions automatically
- **System compatibility check:**
  - Required: Node.js 18+, Docker, PostgreSQL
  - Your system: Node.js 16.4 ⚠️ (upgrade needed)
- **Prerequisites installer** — One-click install missing dependencies
- **Environment setup:**
  - Auto-generates `.env` file from `.env.example`
  - Prompts for required values (API keys, database URLs)
- **Guided setup flow:**
  - Step 1: Clone repo ✓
  - Step 2: Install dependencies ●
  - Step 3: Setup database ○
  - Step 4: Run dev server ○
- **Troubleshooting:** Common errors and fixes
  - "Port 3000 already in use" → Kill process or change port
  - "Module not found" → Run npm install
- **Verification:** "Setup complete! App running at localhost:3000"

#### 11. Codebase Glossary
- **Auto-extracted domain terms** from code (variable names, function names, comments)
- **Context-specific definitions:**
  - "hydrator" in this codebase means: "Function that populates entity relationships from database"
  - "saga" in this codebase means: "Redux-saga for handling async side effects"
- **Searchable dictionary** with usage examples
- **Shows where each term is used** (linked to files)
- **Learn as you go** — Click any unfamiliar term in code view to see definition

#### 12. Progressive Loading Experience
- **Instant feedback** — After submitting repo URL, immediately show:
  - Repository name, description, stars, language
  - README content (fetched in <2 seconds)
  - Basic file structure
- **Background worker processing** — Heavy analysis runs asynchronously
- **Real-time sidebar updates** — Modules appear one-by-one as worker completes:
  - ✓ Introduction (instant)
  - ✓ Executive Summary (30 sec)
  - ● Architecture Overview (processing...)
  - ○ File Explanations (queued)
  - ○ Learning Path (queued)
  - ○ Glossary (queued)
- **No waiting required** — User can start reading available sections while others load

#### 13. Global Repository Cache
- **Shared knowledge base** — Any repo analyzed by any user is cached in our database
- **Instant loading for popular repos** — If someone already analyzed `vercel/next.js`, next user gets results in <3 seconds
- **Incremental updates** — Cache is refreshed only when new commits are detected
- **Community benefit** — More users = faster experience for everyone
- **Storage optimization** — Only store analysis results, not raw code (code fetched from GitHub on-demand)

#### 14. Private Repository Support
- **GitHub OAuth integration** — Login with your GitHub account
- **Access any repo you have permission to** — If you can view it on GitHub, Board The Code can analyze it
- **Permission levels respected:**
  - Read access → Can generate onboarding materials
  - Write access → Can save notes, annotations
  - Admin access → Can configure team settings
- **Secure processing:**
  - Code analyzed in isolated AWS Lambda functions
  - No code stored permanently (only analysis results)
  - Option to use your own AWS account (enterprise)
- **Organization support:**
  - Invite team members
  - Shared progress tracking
  - Team-wide glossary additions

### Advanced Features (Post-MVP)

#### 15. Team Knowledge Graph
- Who knows what in the codebase
- Bus factor analysis (risky single-contributor areas)
- Expertise mapping for team leads
- "Ask @alice about authentication" suggestions

#### 16. Onboarding Progress Dashboard (For Managers)
- Track which parts new developer has reviewed
- See time spent on each section
- Identify where developers get stuck
- Compare onboarding speed across team members

#### 17. Checkpoint Quizzes
- Quick 2-3 question quiz after each section
- Multiple choice based on actual codebase content
- Must pass to unlock next section (optional strict mode)
- Tracks weak areas for review

#### 18. "Before You Change This" Advisor
- Select a file you need to modify
- Shows dependency graph (what depends on this, what this depends on)
- Lists tests that cover this file
- Suggests related files to check
- Warns about potential side effects

#### 19. Custom Onboarding Templates
- Create role-specific templates beyond defaults
- Seniority-based depth (junior, mid, senior)
- Team-specific sections (coding standards, deployment process)
- Reusable across multiple repos

#### 20. Slack/Teams Integration
- Ask questions about codebase directly in Slack
- Daily "code tip" for new team members
- @mention bot for instant explanations
- Onboarding reminders and progress nudges

#### 21. VS Code Extension
- View onboarding content directly in editor
- Hover over files to see explanations
- Quick lookup panel in sidebar
- "Explain this" context menu option

---

## Technical Architecture

### High-Level Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                         USER INTERFACE                          │
│                      (Next.js Web App)                          │
└─────────────────────────┬───────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                     AWS CLOUD BOUNDARY                          │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                   API Gateway                              │  │
│  │              (REST + WebSocket)                            │  │
│  └─────────────────────────┬─────────────────────────────────┘  │
│                            │                                     │
│                            ▼                                     │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │              Amazon Cognito (Auth)                         │  │
│  └─────────────────────────┬─────────────────────────────────┘  │
│                            │                                     │
│                            ▼                                     │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │           Lambda: Orchestrator Service                     │  │
│  │     (Project lifecycle, routing, coordination)             │  │
│  └───────┬─────────────┬─────────────┬───────────────────────┘  │
│          │             │             │                           │
│          ▼             ▼             ▼                           │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐                    │
│  │  Lambda:  │  │  Lambda:  │  │  Lambda:  │                    │
│  │ Ingestion │  │ Analysis  │  │   Chat    │                    │
│  │  Service  │  │  Service  │  │  Service  │                    │
│  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘                    │
│        │              │              │                           │
│        ▼              ▼              ▼                           │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    Amazon SQS                              │  │
│  │         (Async job queue for heavy processing)             │  │
│  └─────────────────────────┬─────────────────────────────────┘  │
│                            │                                     │
│                            ▼                                     │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                  AI EXECUTION LAYER                        │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │              Amazon Bedrock                          │  │  │
│  │  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │  │  │
│  │  │  │ Foundation  │  │  Knowledge  │  │   Agents    │  │  │  │
│  │  │  │   Models    │  │    Bases    │  │  (Workflows)│  │  │  │
│  │  │  │ (Claude 3)  │  │   (RAG)     │  │             │  │  │  │
│  │  │  └─────────────┘  └─────────────┘  └─────────────┘  │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │              Amazon Q                                │  │  │
│  │  │       (Conversational assistant layer)               │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────┘  │
│                            │                                     │
│                            ▼                                     │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                   STORAGE LAYER                            │  │
│  │  ┌─────────────────┐  ┌─────────────────┐                 │  │
│  │  │   Amazon S3     │  │ Amazon DynamoDB │                 │  │
│  │  │ (Code, vectors, │  │   (Metadata,    │                 │  │
│  │  │  artifacts)     │  │  user data)     │                 │  │
│  │  └─────────────────┘  └─────────────────┘                 │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Technology Stack

### AWS Services (Primary)

| Service | Purpose | Why This Service |
|---------|---------|------------------|
| **Amazon Bedrock** | Foundation models for all AI tasks | Claude 3 Sonnet/Haiku for code understanding, managed service, no infrastructure |
| **Bedrock Knowledge Bases** | RAG over codebase | Vector storage + retrieval in one managed service, automatic chunking |
| **Bedrock Agents** | Multi-step onboarding workflows | Orchestrates complex analysis pipelines, tool use support |
| **Bedrock Guardrails** | Filter sensitive code/secrets | Prevents leaking API keys, passwords in explanations |
| **Amazon Q** | Conversational codebase assistant | Built-in code understanding, IDE-like experience |
| **AWS Lambda** | Serverless compute | Pay-per-use, auto-scaling, no server management |
| **Amazon API Gateway** | REST + WebSocket APIs | Managed API layer, authentication integration |
| **Amazon SQS** | Async job processing | Decouples heavy analysis from user requests |
| **Amazon S3** | Object storage | Code storage, vector embeddings, generated artifacts |
| **Amazon DynamoDB** | NoSQL database | User data, project metadata, analysis results |
| **Amazon Cognito** | Authentication | User management, OAuth with GitHub |
| **AWS IAM** | Authorization | Fine-grained access control |
| **Amazon CloudWatch** | Monitoring & logging | Observability, debugging, metrics |

### External APIs

| Service | Purpose |
|---------|---------|
| **GitHub API** | Repository cloning, commit history, PR/issue data |
| **GitHub OAuth** | User authentication, private repo access (future) |

### Frontend

| Technology | Purpose |
|------------|---------|
| **Next.js 14** | React framework with App Router |
| **TypeScript** | Type safety |
| **Tailwind CSS** | Styling |
| **shadcn/ui** | Component library |
| **React Query** | Server state management |
| **Mermaid.js** | Architecture diagrams |
| **Monaco Editor** | Code display with syntax highlighting |

### DevOps & Infrastructure

| Technology | Purpose |
|------------|---------|
| **AWS CDK / SAM** | Infrastructure as Code |
| **GitHub Actions** | CI/CD pipeline |
| **Vercel** | Frontend hosting (or AWS Amplify) |

### Why These Choices?

| Decision | Reasoning |
|----------|-----------|
| **Bedrock over OpenAI** | AWS-native, no data leaves AWS, managed infrastructure, required for hackathon |
| **Lambda over EC2** | Pay-per-use, auto-scaling, no server management, cost-efficient for variable load |
| **DynamoDB over RDS** | Serverless, fast reads for cache lookups, no connection management |
| **SQS for async** | Decouples heavy analysis from user requests, handles spikes gracefully |
| **Cognito + GitHub OAuth** | Seamless private repo access, AWS-native auth, no separate auth service |
| **Next.js over plain React** | SSR for SEO, App Router, better DX, easy Vercel deployment |

---

## Data Flow

### 0. Cache Check Flow (First Step for Every Request)

```
User inputs GitHub URL (e.g., vercel/next.js)
        │
        ▼
Lambda: Orchestrator
        │
        ▼
DynamoDB: Check Global Repository Cache
        │
        ├──► CACHE HIT (repo was analyzed before)
        │           │
        │           ▼
        │    Return cached results instantly (<3 sec)
        │           │
        │           ▼
        │    Background: Check if new commits exist
        │           │
        │           ├──► No new commits → Done
        │           │
        │           └──► New commits found → Queue incremental update
        │
        └──► CACHE MISS (first time analyzing this repo)
                    │
                    ▼
             Continue to Ingestion Flow
                    │
                    ▼
             After analysis, save to Global Cache
```

### 1. Progressive Loading Flow (Instant Feedback)

```
User submits GitHub URL
        │
        ▼
API Gateway → Lambda: Orchestrator
        │
        ├──► IMMEDIATE RESPONSE (< 2 seconds)
        │           │
        │           ▼
        │    GitHub API: Fetch repo metadata
        │           │
        │           ├──► Name, description, stars, language
        │           │
        │           ├──► README.md content
        │           │
        │           └──► Top-level directory structure
        │           │
        │           ▼
        │    Return "Introduction" to user immediately
        │           │
        │           ▼
        │    User can START READING while rest loads
        │
        └──► BACKGROUND WORKER (async via SQS)
                    │
                    ▼
             SQS: Queue heavy analysis job
                    │
                    ▼
             Lambda: Ingestion Worker
                    │
                    ▼
             Process modules ONE BY ONE:
                    │
                    ├──► Module 1: Executive Summary
                    │           │
                    │           ▼
                    │    WebSocket: Push "summary ready" to client
                    │    Sidebar updates: ✓ Summary
                    │
                    ├──► Module 2: Architecture Overview
                    │           │
                    │           ▼
                    │    WebSocket: Push "architecture ready" to client
                    │    Sidebar updates: ✓ Architecture
                    │
                    ├──► Module 3: File Explanations
                    │           │
                    │           ▼
                    │    WebSocket: Push "files ready" to client
                    │    Sidebar updates: ✓ Files
                    │
                    ├──► Module 4: Learning Path + Journey Levels
                    │           │
                    │           ▼
                    │    WebSocket: Push "learning-path ready" to client
                    │    Sidebar updates: ✓ Learning Path
                    │
                    ├──► Module 5: Codebase Glossary
                    │           │
                    │           ▼
                    │    WebSocket: Push "glossary ready" to client
                    │    Sidebar updates: ✓ Glossary
                    │
                    └──► Module 6: Setup Instructions
                                │
                                ▼
                         WebSocket: Push "setup ready" to client
                         Sidebar updates: ✓ Setup Guide
                                │
                                ▼
                         Save ALL results to Global Cache
                                │
                                ▼
                         Mark project as "fully ready"
```

### 3. Repository Ingestion Flow

```
User inputs GitHub URL
        │
        ▼
API Gateway receives request
        │
        ▼
Lambda: Orchestrator validates URL
        │
        ▼
SQS: Ingestion job queued
        │
        ▼
Lambda: Ingestion Service
        │
        ├──► GitHub API: Fetch repo metadata
        │
        ├──► GitHub API: Fetch file tree structure
        │
        ├──► GitHub API: Fetch README and key config files
        │
        ├──► GitHub API: Fetch package.json / requirements.txt / etc.
        │
        ▼
S3: Store raw data
        │
        ▼
Bedrock Knowledge Bases: 
        │
        ├──► Chunk code files
        │
        ├──► Generate embeddings
        │
        ├──► Index for retrieval
        │
        ▼
DynamoDB: Store project metadata
        │
        ▼
Return job ID to user
```

### 2. Analysis Flow

```
Ingestion complete (triggered via SQS)
        │
        ▼
Lambda: Analysis Service
        │
        ▼
Bedrock Agents: Multi-step analysis workflow
        │
        ├──► Step 1: Generate executive summary
        │           └──► Bedrock Claude: Analyze README + structure
        │
        ├──► Step 2: Detect architecture
        │           └──► Bedrock Claude: Analyze imports + dependencies
        │
        ├──► Step 3: Map file purposes
        │           └──► Bedrock Claude: Per-file analysis
        │
        ├──► Step 4: Build learning path (per role)
        │           └──► Bedrock Claude: Dependency ordering + role filtering
        │
        ├──► Step 5: Extract glossary terms
        │           └──► Bedrock Claude: Domain term extraction + definitions
        │
        ├──► Step 6: Parse setup instructions
        │           └──► Bedrock Claude: README parsing + step extraction
        │
        ▼
S3: Store analysis artifacts
        │
        ▼
DynamoDB: Update project status → "ready"
        │
        ▼
Notify user (WebSocket / polling)
```

### 3. Chat Query Flow

```
User asks: "How does authentication work in this codebase?"
        │
        ▼
API Gateway → Lambda: Chat Service
        │
        ▼
Bedrock Knowledge Bases: Retrieve relevant code chunks
        │
        ├──► Vector similarity search
        │
        ├──► Return top 10 relevant files/sections
        │
        ▼
Bedrock Claude: Generate answer
        │
        ├──► System prompt: "You are a codebase expert..."
        │
        ├──► Context: Retrieved code chunks
        │
        ├──► User query: "How does authentication work?"
        │
        ▼
Response with citations
        │
        ├──► Answer text
        │
        ├──► File references (clickable)
        │
        ├──► Line numbers
        │
        ▼
Return to user
```

---

## UML Diagrams

### Use Case Diagram (PlantUML)

```plantuml
@startuml Board The Code - Use Case Diagram

left to right direction
skinparam packageStyle rectangle
skinparam usecase {
  BackgroundColor White
  BorderColor Black
}

' ===== ACTORS =====
actor "Developer" as dev

' Secondary/External actors (right side)
actor "GitHub API" as github <<external>>
actor "Amazon Bedrock" as bedrock <<external>>

' ===== SYSTEM BOUNDARY =====
rectangle "Board The Code" as system {
  
  ' ----- Primary Use Cases (User Goals) -----
  usecase "Onboard to Repository" as UC_ONBOARD
  usecase "Get Project Running Locally" as UC_SETUP
  usecase "Learn Codebase Structure" as UC_LEARN
  usecase "Look Up Code Information" as UC_LOOKUP
  usecase "Ask Questions About Code" as UC_CHAT
  usecase "Track Learning Progress" as UC_PROGRESS
  
  ' ----- Secondary Use Cases -----
  usecase "Select Role" as UC_ROLE
  usecase "Choose Learning Level" as UC_LEVEL
  usecase "View Glossary Term" as UC_GLOSSARY
  
}

' ===== ASSOCIATIONS (Actor to Use Case) =====
dev --> UC_ONBOARD
dev --> UC_SETUP
dev --> UC_LEARN
dev --> UC_LOOKUP
dev --> UC_CHAT
dev --> UC_PROGRESS

' ===== INCLUDE RELATIONSHIPS =====
UC_ONBOARD ..> UC_ROLE : <<include>>
UC_LEARN ..> UC_LEVEL : <<include>>

' ===== EXTEND RELATIONSHIPS =====
UC_GLOSSARY ..> UC_LEARN : <<extend>>
UC_GLOSSARY ..> UC_LOOKUP : <<extend>>

' ===== EXTERNAL SYSTEM ASSOCIATIONS =====
UC_ONBOARD --> github : fetch repo
UC_LEARN --> bedrock : generate content
UC_CHAT --> bedrock : RAG query

@enduml
```

### Use Case Descriptions

| Use Case | User Goal |
|----------|-----------|
| Onboard to Repository | Start learning a new codebase |
| Get Project Running Locally | Setup and run the project |
| Learn Codebase Structure | Follow guided learning path |
| Look Up Code Information | Get quick answers |
| Ask Questions About Code | Chat with AI assistant |
| Track Learning Progress | Monitor and resume learning |

---

## Process Flow Diagrams (Mermaid)

### Main User Flow

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'primaryColor': '#0d9488',
    'primaryTextColor': '#ffffff',
    'primaryBorderColor': '#0f766e',
    'secondaryColor': '#cbd5e1',
    'tertiaryColor': '#e2e8f0',
    'lineColor': '#64748b',
    'textColor': '#1e293b'
  }
}}%%

flowchart TD
    subgraph INPUT["🚀 Start"]
        A[/"Paste GitHub URL"/]
    end

    subgraph CACHE["⚡ Cache Check"]
        A --> B{Repo in Cache?}
        B -->|Yes| C[Load Instant]
        B -->|No| D[Analyze Repo]
        C --> E
        D --> E
    end

    subgraph SETUP["🎯 Setup"]
        E[Select Role] --> F{Role?}
        F -->|Frontend| G1[Frontend Path]
        F -->|Backend| G2[Backend Path]
        F -->|DevOps| G3[DevOps Path]
        F -->|Full-Stack| G4[Full-Stack Path]
        
        G1 --> H
        G2 --> H
        G3 --> H
        G4 --> H
        
        H[Choose Level] --> I{Level?}
        I -->|L1| J1[5 min]
        I -->|L2| J2[30 min]
        I -->|L3| J3[2 hrs]
        I -->|L4| J4[1 day]
        I -->|L5| J5[3 days]
    end

    subgraph LEARN["📚 Learn"]
        J1 --> K
        J2 --> K
        J3 --> K
        J4 --> K
        J5 --> K
        
        K[View Content] --> L{Need Help?}
        L -->|Setup| M[🛠️ Setup Assistant]
        L -->|Term| N[📖 Glossary]
        L -->|Quick| O[🔍 Lookup]
        L -->|Chat| P[💬 Ask AI]
        L -->|No| Q
        
        M --> Q
        N --> Q
        O --> Q
        P --> Q
        
        Q[Mark Complete] --> R{Level Done?}
        R -->|No| K
        R -->|Yes| S{Next Level?}
        S -->|Yes| H
        S -->|No| T
    end

    subgraph END["✅ Complete"]
        T[Save Progress] --> U[/"Resume Anytime"/]
    end
```

### Simplified Linear Flow

```mermaid
flowchart LR
    A[/"📎 Paste URL"/] --> B["🎯 Select Role"]
    B --> C["📊 Choose Level"]
    C --> D["📚 Learn"]
    D --> E{Need Help?}
    E -->|Yes| F["🛠️ Tools"]
    E -->|No| G["✅ Complete"]
    F --> D
    G --> H{Done?}
    H -->|No| D
    H -->|Yes| I[/"💾 Save & Resume"/]
```

### Flow Summary

| Phase | Steps |
|-------|-------|
| **Start** | Paste URL → Cache check |
| **Setup** | Select Role → Choose Level (1-5) |
| **Learn** | View Content → Get Help (optional) → Mark Complete |
| **Progress** | Save → Resume anytime |

---

## Architecture Diagrams (Mermaid)

### Full AWS Architecture

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'primaryColor': '#0d9488',
    'primaryTextColor': '#ffffff',
    'primaryBorderColor': '#0f766e',
    'secondaryColor': '#f0fdfa',
    'tertiaryColor': '#ccfbf1',
    'lineColor': '#64748b',
    'textColor': '#1e293b',
    'background': '#ffffff'
  }
}}%%

flowchart TB
    subgraph CLIENT["👤 Client Layer"]
        USER[User Browser]
        NEXT[Next.js Frontend]
    end

    subgraph AWS["☁️ AWS Cloud"]
        
        subgraph GATEWAY["🔐 API Layer"]
            APIGW[API Gateway<br/>REST + WebSocket]
            COGNITO[Amazon Cognito<br/>Auth + GitHub OAuth]
        end

        subgraph COMPUTE["⚡ Compute Layer"]
            ORCH[Lambda: Orchestrator<br/>Request Routing]
            INGEST[Lambda: Ingestion<br/>Clone & Parse]
            ANALYSIS[Lambda: Analysis<br/>Generate Content]
            CHAT_SVC[Lambda: Chat<br/>RAG Queries]
        end

        subgraph QUEUE["📬 Queue Layer"]
            SQS[Amazon SQS<br/>Async Job Queue]
        end

        subgraph AI["🧠 AI Layer - Amazon Bedrock"]
            FM[Foundation Models<br/>Claude 3 Sonnet]
            KB[Knowledge Bases<br/>RAG + Vectors]
            AGENTS[Bedrock Agents<br/>Workflows]
        end

        subgraph STORAGE["💾 Storage Layer"]
            S3[Amazon S3<br/>Code + Artifacts]
            DYNAMO[DynamoDB<br/>Metadata + Progress]
        end

    end

    subgraph EXTERNAL["🌐 External"]
        GITHUB[GitHub API]
    end

    %% Client Flow
    USER --> NEXT
    NEXT --> APIGW
    
    %% Auth Flow
    APIGW --> COGNITO
    COGNITO --> APIGW
    
    %% API to Compute
    APIGW --> ORCH
    
    %% Orchestrator routing
    ORCH --> INGEST
    ORCH --> ANALYSIS
    ORCH --> CHAT_SVC
    
    %% Queue for heavy jobs
    INGEST --> SQS
    SQS --> ANALYSIS
    
    %% GitHub Integration
    INGEST --> GITHUB
    
    %% AI Layer connections
    ANALYSIS --> FM
    ANALYSIS --> KB
    ANALYSIS --> AGENTS
    CHAT_SVC --> KB
    CHAT_SVC --> FM
    
    %% Storage connections
    INGEST --> S3
    ANALYSIS --> S3
    KB --> S3
    ORCH --> DYNAMO
    ANALYSIS --> DYNAMO
```

### Simplified Architecture

```mermaid
flowchart LR
    subgraph INPUT
        A[/"GitHub URL"/]
    end

    subgraph PROCESS["AWS Cloud"]
        B[API Gateway] --> C[Lambda Functions]
        C --> D[Amazon Bedrock<br/>AI Analysis]
        C --> E[S3 + DynamoDB<br/>Storage]
    end

    subgraph OUTPUT
        F[/"Onboarding<br/>Experience"/]
    end

    A --> B
    D --> F
    E --> F
```

### Data Flow Diagram

```mermaid
flowchart TD
    subgraph INGEST["1️⃣ Ingestion"]
        A[GitHub URL] --> B{Cache Check}
        B -->|Hit| C[Load from S3]
        B -->|Miss| D[Clone Repo]
        D --> E[Parse Files]
        E --> F[Store in S3]
    end

    subgraph ANALYZE["2️⃣ Analysis"]
        F --> G[Chunk Code]
        G --> H[Generate Embeddings]
        H --> I[Store in Knowledge Base]
        I --> J[Generate Content via Bedrock]
    end

    subgraph GENERATE["3️⃣ Content Generation"]
        J --> K[Executive Summary]
        J --> L[Architecture Diagram]
        J --> M[Learning Paths]
        J --> N[Glossary]
        J --> O[Setup Instructions]
    end

    subgraph SERVE["4️⃣ Serve"]
        K --> P[Store in DynamoDB]
        L --> P
        M --> P
        N --> P
        O --> P
        P --> Q[API Response]
        Q --> R[User Dashboard]
    end
```

### Key Architecture Decisions

| Decision | Reasoning |
|----------|-----------|
| **Bedrock over OpenAI** | AWS-native, no data leaves AWS, managed infrastructure |
| **Lambda over EC2** | Pay-per-use, auto-scaling, no server management |
| **DynamoDB over RDS** | Serverless, fast reads for cache lookups |
| **SQS for async** | Decouples heavy analysis from user requests |
| **Cognito + GitHub OAuth** | Seamless private repo access |

### Screen 1: Landing Page

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│                      Board The Code                              │
│         Understand any codebase in minutes                  │
│                                                             │
│    ┌─────────────────────────────────────────────────┐     │
│    │  https://github.com/vercel/next.js              │     │
│    └─────────────────────────────────────────────────┘     │
│                                                             │
│                   [ Analyze Repository ]                    │
│                                                             │
│    ─── OR ───                                              │
│                                                             │
│    [ 🔐 Login with GitHub for Private Repos ]              │
│                                                             │
│    Popular: next.js • react • tensorflow • kubernetes      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Screen 2: Role Selection

```
┌─────────────────────────────────────────────────────────────┐
│  Board The Code                               vercel/next.js     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│    🎯 SELECT YOUR ROLE                                      │
│                                                             │
│    This helps us personalize your learning journey.        │
│    You can change this anytime.                            │
│                                                             │
│    ┌─────────────────────────────────────────────────┐     │
│    │  💻  Frontend Developer                          │     │
│    │      UI components, state, routing, styling     │     │
│    └─────────────────────────────────────────────────┘     │
│                                                             │
│    ┌─────────────────────────────────────────────────┐     │
│    │  ⚙️  Backend Developer                           │     │
│    │      APIs, database, services, authentication   │     │
│    └─────────────────────────────────────────────────┘     │
│                                                             │
│    ┌─────────────────────────────────────────────────┐     │
│    │  🚀  DevOps Engineer                             │     │
│    │      CI/CD, deployment, infrastructure          │     │
│    └─────────────────────────────────────────────────┘     │
│                                                             │
│    ┌─────────────────────────────────────────────────┐     │
│    │  🔄  Full-Stack Developer                        │     │
│    │      Comprehensive path covering all areas      │     │
│    └─────────────────────────────────────────────────┘     │
│                                                             │
│    [ Skip for now → ]                                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Screen 2: Progressive Loading (Instant Feedback)

```
┌─────────────────────────────────────────────────────────────┐
│  Board The Code                               vercel/next.js     │
├─────────────┬───────────────────────────────────────────────┤
│             │                                               │
│  MODULES    │   ⚡ INSTANT PREVIEW                          │
│  ─────────  │                                               │
│             │   Next.js                                     │
│  ✓ Intro    │   ⭐ 124K  |  TypeScript  |  MIT License      │
│             │                                               │
│  ● Summary  │   The React Framework for the Web.            │
│    (loading)│   Used by some of the world's largest         │
│             │   companies, Next.js enables you to create    │
│  ○ Architec │   high-quality web applications with the      │
│    (queued) │   power of React components.                  │
│             │                                               │
│  ○ Files    │   ─────────────────────────────────────────   │
│    (queued) │                                               │
│             │   📁 Quick Structure                          │
│  ○ Learning │   ├── 📁 packages/next (core framework)       │
│    (queued) │   ├── 📁 packages/create-next-app (CLI)       │
│             │   ├── 📁 examples (starter templates)         │
│  ○ History  │   └── 📁 docs (documentation)                 │
│    (queued) │                                               │
│             │   ─────────────────────────────────────────   │
│  ○ Chat     │                                               │
│    (queued) │   ⏳ Full analysis in progress...             │
│             │      Estimated time: 2 minutes                │
│             │                                               │
│             │   [Start Reading Introduction →]              │
│             │                                               │
└─────────────┴───────────────────────────────────────────────┘
```

### Screen 3: Analysis Progress (Background Worker)

```
┌─────────────────────────────────────────────────────────────┐
│  Board The Code                               vercel/next.js     │
├─────────────┬───────────────────────────────────────────────┤
│             │                                               │
│  MODULES    │   EXECUTIVE SUMMARY                           │
│  ─────────  │                                               │
│             │   Next.js is a React framework for            │
│  ✓ Intro    │   production-grade web applications...        │
│             │                                               │
│  ✓ Summary  │   [Full summary content here]                 │
│    (ready!) │                                               │
│             │   ─────────────────────────────────────────   │
│  ● Architec │                                               │
│    (82%)    │   ┌─────────────────────────────────────┐     │
│             │   │ ✓ Introduction         Complete     │     │
│  ○ Files    │   │ ✓ Executive Summary    Complete     │     │
│    (queued) │   │ ● Architecture         ████████░░   │     │
│             │   │ ○ File Explanations    Queued       │     │
│  ○ Learning │   │ ○ Learning Path        Queued       │     │
│    (queued) │   │ ○ Commit Narrative     Queued       │     │
│             │   └─────────────────────────────────────┘     │
│  ○ History  │                                               │
│    (queued) │   💡 You can start reading completed          │
│             │      sections while others are processing     │
│  ○ Chat     │                                               │
│    (queued) │                                               │
└─────────────┴───────────────────────────────────────────────┘
```

### Screen 4: Journey Tracker

```
┌─────────────────────────────────────────────────────────────┐
│  Board The Code                               vercel/next.js     │
├─────────────┬───────────────────────────────────────────────┤
│             │                                               │
│  MODULES    │   🎯 YOUR LEARNING JOURNEY                    │
│  ─────────  │                                               │
│  ✓ Intro    │   Choose your depth:                         │
│  ✓ Summary  │                                               │
│  ✓ Architec │   ┌─────────────────────────────────────────┐ │
│  ✓ Files    │   │ LEVEL 1: Quick Overview         5 min  │ │
│  ✓ Learning │   │ ████████████████████████████░░░  90%   │ │
│  ✓ Glossary │   │ "What does this project do?"            │ │
│  ✓ Chat     │   │ [Continue →]                            │ │
│             │   └─────────────────────────────────────────┘ │
│  ─────────  │                                               │
│             │   ┌─────────────────────────────────────────┐ │
│  JOURNEY    │   │ LEVEL 2: Basic Understanding    30 min │ │
│  ─────────  │   │ ████████████░░░░░░░░░░░░░░░░░░░  40%   │ │
│  ● Level 1  │   │ "Core architecture & entry points"      │ │
│    (90%)    │   │ [Continue →]                            │ │
│             │   └─────────────────────────────────────────┘ │
│  ○ Level 2  │                                               │
│    (40%)    │   ┌─────────────────────────────────────────┐ │
│             │   │ LEVEL 3: Working Knowledge       2 hrs │ │
│  ○ Level 3  │   │ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   0%   │ │
│    (0%)     │   │ "Enough to make small changes"          │ │
│             │   │ [Start →]                               │ │
│  ○ Level 4  │   └─────────────────────────────────────────┘ │
│    (locked) │                                               │
│             │   ┌─────────────────────────────────────────┐ │
│  ○ Level 5  │   │ LEVEL 4: Deep Understanding      1 day │ │
│    (locked) │   │ 🔒 Complete Level 3 to unlock           │ │
│             │   └─────────────────────────────────────────┘ │
│             │                                               │
│             │   ┌─────────────────────────────────────────┐ │
│             │   │ LEVEL 5: Expert (Current Commit) 3 days│ │
│             │   │ 🔒 Complete Level 4 to unlock           │ │
│             │   └─────────────────────────────────────────┘ │
│             │                                               │
└─────────────┴───────────────────────────────────────────────┘
```

### Screen 5: Level Detail View

```
┌─────────────────────────────────────────────────────────────┐
│  Board The Code                               vercel/next.js     │
├─────────────┬───────────────────────────────────────────────┤
│             │                                               │
│  LEVEL 2    │   LEVEL 2: Basic Understanding               │
│  ─────────  │   Progress: 40% | Est. remaining: 18 min     │
│             │                                               │
│  ✓ 2.1 Core │   ─────────────────────────────────────────   │
│    Concepts │                                               │
│             │   SECTION 2.3: Data Fetching                  │
│  ✓ 2.2 File │                                               │
│    Structure│   Next.js provides multiple ways to fetch     │
│             │   data for your pages:                        │
│  ● 2.3 Data │                                               │
│    Fetching │   📁 Key Files:                               │
│             │   • packages/next/src/server/render.tsx       │
│  ○ 2.4 Rout │   • packages/next/src/client/data-client.ts  │
│    System   │                                               │
│             │   🎯 Key Concepts:                            │
│  ○ 2.5 Build│   • getStaticProps — Build-time fetching     │
│    Process  │   • getServerSideProps — Request-time        │
│             │   • Client-side fetching with SWR            │
│  ○ 2.6 Quiz │                                               │
│             │   WHY THIS MATTERS:                           │
│             │   Understanding data fetching is essential    │
│             │   because it determines your app's            │
│             │   performance and SEO characteristics...      │
│             │                                               │
│             │   [Mark as Understood ✓]    [Ask Question]    │
│             │                                               │
└─────────────┴───────────────────────────────────────────────┘
```

### Screen 6: Smart Setup Assistant

```
┌─────────────────────────────────────────────────────────────┐
│  Board The Code                               vercel/next.js     │
├─────────────┬───────────────────────────────────────────────┤
│             │                                               │
│  MODULES    │   🛠️ SETUP ASSISTANT                          │
│  ─────────  │                                               │
│  ✓ Intro    │   Get this project running locally.          │
│  ✓ Summary  │                                               │
│  ● Setup    │   ─────────────────────────────────────────   │
│  ○ Architec │                                               │
│  ○ Files    │   PREREQUISITES CHECK                         │
│  ○ Learning │                                               │
│  ○ Glossary │   ✓ Node.js    Required: 18+  You have: 20.1 │
│  ○ Chat     │   ✓ pnpm       Required: 8+   You have: 8.6  │
│             │   ⚠️ Rust       Required: any  Not installed  │
│             │                 [How to install →]            │
│             │   ✓ Git        Required: any  You have: 2.39 │
│             │                                               │
│             │   ─────────────────────────────────────────   │
│             │                                               │
│             │   SETUP STEPS                                 │
│             │                                               │
│             │   ✓ Step 1: Clone repository                  │
│             │     git clone https://github.com/vercel/next  │
│             │                                               │
│             │   ● Step 2: Install dependencies              │
│             │     pnpm install                              │
│             │     [Run Command]  [Copy]                     │
│             │                                               │
│             │   ○ Step 3: Build packages                    │
│             │     pnpm build                                │
│             │                                               │
│             │   ○ Step 4: Run development server            │
│             │     pnpm dev                                  │
│             │                                               │
│             │   ─────────────────────────────────────────   │
│             │                                               │
│             │   ⚠️ COMMON ISSUES                             │
│             │   • Port 3000 in use? [See fix]               │
│             │   • Node version mismatch? [See fix]          │
│             │                                               │
└─────────────┴───────────────────────────────────────────────┘
```

### Screen 7: Codebase Glossary

```
┌─────────────────────────────────────────────────────────────┐
│  Board The Code                               vercel/next.js     │
├─────────────┬───────────────────────────────────────────────┤
│             │                                               │
│  MODULES    │   📖 CODEBASE GLOSSARY                        │
│  ─────────  │                                               │
│  ✓ Intro    │   ┌─────────────────────────────────────┐     │
│  ✓ Summary  │   │ 🔍 Search terms...                   │     │
│  ✓ Setup    │   └─────────────────────────────────────┘     │
│  ✓ Architec │                                               │
│  ✓ Files    │   Found 47 domain-specific terms              │
│  ✓ Learning │                                               │
│  ● Glossary │   ─────────────────────────────────────────   │
│  ○ Chat     │                                               │
│             │   ARCHITECTURE (12 terms)                     │
│  ─────────  │                                               │
│             │   ▼ turbopack                                 │
│  CATEGORIES │     Next.js's Rust-based bundler that        │
│  ─────────  │     replaces Webpack for faster builds.      │
│  Architectu │     Used in: packages/next/src/build/         │
│  Domain     │     Related: webpack, swc, compiler           │
│  Libraries  │                                               │
│  Patterns   │   ▶ hydration                                 │
│             │   ▶ reconciler                                │
│             │   ▶ fiber                                     │
│             │                                               │
│             │   DOMAIN (18 terms)                           │
│             │                                               │
│             │   ▶ ISR (Incremental Static Regeneration)     │
│             │   ▶ SSG (Static Site Generation)              │
│             │   ▶ SSR (Server-Side Rendering)               │
│             │   ▶ middleware                                │
│             │                                               │
│             │   [+ Add Custom Term]                         │
│             │                                               │
└─────────────┴───────────────────────────────────────────────┘
```

### Screen 8: Quick Lookup Mode

```
┌─────────────────────────────────────────────────────────────┐
│  Board The Code                               vercel/next.js     │
├─────────────┬───────────────────────────────────────────────┤
│             │                                               │
│  MODULES    │   ⚡ QUICK LOOKUP                              │
│  ─────────  │                                               │
│  ✓ Intro    │   One-click answers for common questions.    │
│  ✓ Summary  │                                               │
│  ✓ Setup    │   ─────────────────────────────────────────   │
│  ✓ Architec │                                               │
│  ✓ Files    │   COMMON LOOKUPS                              │
│  ✓ Learning │                                               │
│  ✓ Glossary │   ┌─────────────────────────────────────┐     │
│  ● Lookup   │   │ 🔐 Where is authentication?          │ →   │
│  ○ Chat     │   └─────────────────────────────────────┘     │
│             │   ┌─────────────────────────────────────┐     │
│             │   │ 🛣️ Where are API routes?             │ →   │
│             │   └─────────────────────────────────────┘     │
│             │   ┌─────────────────────────────────────┐     │
│             │   │ 🗄️ Where is the database schema?     │ →   │
│             │   └─────────────────────────────────────┘     │
│             │   ┌─────────────────────────────────────┐     │
│             │   │ ⚙️ Where are environment variables?  │ →   │
│             │   └─────────────────────────────────────┘     │
│             │   ┌─────────────────────────────────────┐     │
│             │   │ 🧪 Where are the tests?              │ →   │
│             │   └─────────────────────────────────────┘     │
│             │                                               │
│             │   ─────────────────────────────────────────   │
│             │                                               │
│             │   CUSTOM SEARCH                               │
│             │   ┌─────────────────────────────────────┐     │
│             │   │ Where is ________________ handled?   │     │
│             │   └─────────────────────────────────────┘     │
│             │                                               │
│             │   Recent: "error handling" → 3 files          │
│             │           "logging" → 5 files                 │
│             │                                               │
└─────────────┴───────────────────────────────────────────────┘
```

### Screen 9: Onboarding Dashboard

```
┌─────────────────────────────────────────────────────────────┐
│  Board The Code                               vercel/next.js     │
├─────────────┬───────────────────────────────────────────────┤
│             │                                               │
│  Overview   │   EXECUTIVE SUMMARY                           │
│             │                                               │
│  Architectu │   Next.js is a React framework for            │
│             │   production-grade web applications.          │
│  Files      │   It provides hybrid static & server          │
│             │   rendering, TypeScript support, smart        │
│  Learning   │   bundling, and route pre-fetching.           │
│  Path       │                                               │
│             │   Tech Stack:                                 │
│  History    │   • React 18 (UI library)                     │
│             │   • SWC (Rust-based compiler)                 │
│  Chat       │   • Turbopack (bundler)                       │
│             │                                               │
│             │   Key Entry Points:                           │
│             │   • packages/next/src/server/                 │
│             │   • packages/next/src/client/                 │
│             │                                               │
│             │   [View Architecture Diagram →]               │
│             │                                               │
└─────────────┴───────────────────────────────────────────────┘
```

### Screen 4: File Explorer with Explanations

```
┌─────────────────────────────────────────────────────────────┐
│  Board The Code                               vercel/next.js     │
├─────────────┬───────────────────────────────────────────────┤
│             │                                               │
│  📁 packages│   WHY DOES THIS FILE EXIST?                   │
│    📁 next  │                                               │
│      📁 src │   File: packages/next/src/server/render.tsx   │
│        📁 se│                                               │
│          📄 │   PURPOSE:                                    │
│   [render.t]│   This is the core server-side rendering      │
│          📄 │   engine. It takes React components and       │
│          📄 │   produces HTML strings for initial page      │
│             │   loads.                                      │
│             │                                               │
│             │   INTRODUCED:                                 │
│             │   Commit abc123 (Mar 2020) by @timneutkens    │
│             │   "Add streaming SSR support"                 │
│             │                                               │
│             │   RELATED:                                    │
│             │   • Issue #1234: SSR performance              │
│             │   • PR #5678: Streaming implementation        │
│             │                                               │
│             │   DEPENDS ON:                                 │
│             │   • react-dom/server                          │
│             │   • ./render-result.ts                        │
│             │                                               │
└─────────────┴───────────────────────────────────────────────┘
```

### Screen 5: Interactive Chat

```
┌─────────────────────────────────────────────────────────────┐
│  Board The Code                               vercel/next.js     │
├─────────────┬───────────────────────────────────────────────┤
│             │                                               │
│  Overview   │   CODEBASE CHAT                               │
│             │                                               │
│  Architectu │   You: How does the routing system work?      │
│             │                                               │
│  Files      │   ─────────────────────────────────────────   │
│             │                                               │
│  Learning   │   Board The Code:                                  │
│  Path       │                                               │
│             │   Next.js uses a file-system based router.    │
│  History    │   The core logic lives in:                    │
│             │                                               │
│  [Chat]     │   📁 packages/next/src/server/router.ts       │
│             │                                               │
│             │   When a request comes in:                    │
│             │   1. The router parses the URL                │
│             │   2. Matches against the pages/ directory     │
│             │   3. Loads the corresponding component        │
│             │                                               │
│             │   For dynamic routes like [id].tsx:           │
│             │   See: packages/next/src/shared/lib/router/   │
│             │                                               │
│             │   ─────────────────────────────────────────   │
│             │                                               │
│    ┌─────────────────────────────────────────────────┐     │
│    │  Ask a question about this codebase...          │     │
│    └─────────────────────────────────────────────────┘     │
│                                                             │
└─────────────┴───────────────────────────────────────────────┘
```

---

## API Endpoints

### REST API

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/projects` | Create new project (submit repo URL) |
| GET | `/api/projects/:id` | Get project status and metadata |
| GET | `/api/projects/:id/summary` | Get executive summary |
| GET | `/api/projects/:id/architecture` | Get architecture diagram |
| GET | `/api/projects/:id/files` | List all files with explanations |
| GET | `/api/projects/:id/files/:path` | Get specific file explanation |
| GET | `/api/projects/:id/learning-path` | Get ordered learning path |
| GET | `/api/projects/:id/learning-path/:role` | Get role-specific learning path |
| POST | `/api/projects/:id/chat` | Send chat message |
| GET | `/api/projects/:id/chat/history` | Get chat history |

#### Glossary Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/projects/:id/glossary` | Get all glossary terms |
| GET | `/api/projects/:id/glossary/:term` | Get specific term definition |
| GET | `/api/projects/:id/glossary/search?q=` | Search glossary terms |

#### Setup Assistant Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/projects/:id/setup` | Get parsed setup instructions |
| GET | `/api/projects/:id/setup/steps` | Get step-by-step setup guide |
| POST | `/api/projects/:id/setup/verify` | Verify setup completion |
| GET | `/api/projects/:id/setup/troubleshoot/:error` | Get troubleshooting for common errors |

#### Quick Lookup Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/projects/:id/lookup/auth` | Where is authentication handled? |
| GET | `/api/projects/:id/lookup/routes` | Where are API routes defined? |
| GET | `/api/projects/:id/lookup/database` | Where is database schema? |
| GET | `/api/projects/:id/lookup/env` | Where are environment variables? |
| GET | `/api/projects/:id/lookup/search?q=` | Search for any pattern |

#### Journey Tracker Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/projects/:id/journey` | Get user's journey progress for this repo |
| GET | `/api/projects/:id/journey/levels` | Get all 5 levels with their content structure |
| GET | `/api/projects/:id/journey/level/:levelId` | Get specific level content |
| GET | `/api/projects/:id/journey/level/:levelId/:role` | Get role-specific level content |
| POST | `/api/projects/:id/journey/progress` | Update progress (mark section complete) |
| GET | `/api/projects/:id/journey/resume` | Get resume point (where user left off) |
| POST | `/api/projects/:id/journey/reset` | Reset journey progress |
| POST | `/api/projects/:id/journey/role` | Set/change user's role |

#### Cache & Instant Load Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/repos/:owner/:name/check` | Check if repo exists in cache |
| GET | `/api/repos/:owner/:name/intro` | Get instant intro (always fast) |
| GET | `/api/repos/:owner/:name/status` | Get which modules are ready |
| GET | `/api/cache/popular` | Get list of pre-cached popular repos |

#### Private Repository Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/auth/github` | Initiate GitHub OAuth flow |
| GET | `/api/auth/github/callback` | GitHub OAuth callback |
| GET | `/api/user/repos` | List user's accessible repos |
| POST | `/api/projects/private` | Create project from private repo |

### WebSocket API

| Event | Direction | Description |
|-------|-----------|-------------|
| `analysis:progress` | Server → Client | Real-time analysis progress updates |
| `analysis:complete` | Server → Client | Analysis finished notification |
| `module:ready` | Server → Client | Specific module completed (summary, architecture, glossary, etc.) |
| `module:progress` | Server → Client | Module processing percentage (e.g., "architecture: 45%") |
| `chat:message` | Client → Server | Send chat message |
| `chat:response` | Server → Client | Streaming chat response |
| `journey:update` | Server → Client | Journey progress synced across devices |
| `setup:step` | Server → Client | Setup step completion status |
| `glossary:term` | Server → Client | New glossary term extracted |

---

## Database Schema

### DynamoDB Tables

#### Projects Table

```
PK: PROJECT#{projectId}
SK: METADATA

Attributes:
- projectId (string)
- repoUrl (string)
- repoOwner (string)
- repoName (string)
- defaultBranch (string)
- status (enum: pending, ingesting, analyzing, ready, failed)
- createdAt (timestamp)
- updatedAt (timestamp)
- userId (string)
- fileCount (number)
- commitCount (number)
- analysisVersion (string)
```

#### Analysis Results Table

```
PK: PROJECT#{projectId}
SK: ANALYSIS#{type}  (type: summary, architecture, learning-path, glossary, setup)

Attributes:
- content (string/JSON)
- generatedAt (timestamp)
- modelUsed (string)
- tokensUsed (number)
```

#### File Explanations Table

```
PK: PROJECT#{projectId}
SK: FILE#{filePath}

Attributes:
- filePath (string)
- explanation (string)
- purpose (string)
- dependencies (list) — files this depends on
- dependents (list) — files that depend on this
- keyFunctions (list) — important functions/classes to understand
- relevantRoles (list) — [frontend, backend, devops, fullstack]
- complexity (enum: beginner, intermediate, advanced)
- estimatedReadTime (number, in minutes)
```

#### Glossary Table

```
PK: PROJECT#{projectId}
SK: TERM#{termSlug}

Attributes:
- term (string) — e.g., "hydrator"
- definition (string) — context-specific definition
- usageExamples (list of {file, line, snippet})
- relatedTerms (list)
- category (enum: architecture, domain, library, pattern)
- addedBy (enum: ai-generated, user-added)
- confidence (number)
```

#### Setup Instructions Table

```
PK: PROJECT#{projectId}
SK: SETUP#MAIN

Attributes:
- prerequisites (list of {name, version, required, installCommand})
- environmentVariables (list of {name, description, required, example})
- setupSteps (list of {order, title, command, description, verification})
- commonErrors (list of {error, cause, solution})
- estimatedTime (number, in minutes)
- lastVerified (timestamp)
```

#### Chat History Table

```
PK: PROJECT#{projectId}#USER#{userId}
SK: CHAT#{timestamp}

Attributes:
- messageId (string)
- role (enum: user, assistant)
- content (string)
- citations (list)
- timestamp (timestamp)
```

#### Global Repository Cache Table

```
PK: REPO#{repoOwner}#{repoName}
SK: CACHE#{type}  (type: intro, summary, architecture, files, learning-path, history)

Attributes:
- repoOwner (string)
- repoName (string)
- cacheType (string)
- content (string/JSON)
- generatedAt (timestamp)
- lastCommitHash (string)
- hitCount (number)
- lastAccessedAt (timestamp)
- ttl (number) — for DynamoDB TTL expiration
```

#### User Journey Progress Table

```
PK: USER#{userId}
SK: JOURNEY#{repoOwner}#{repoName}

Attributes:
- userId (string)
- repoOwner (string)
- repoName (string)
- selectedRole (enum: frontend, backend, devops, fullstack)
- currentLevel (number: 1-5)
- levelProgress (map):
    - level1: { completed: 90, total: 100, sections: [...] }
    - level2: { completed: 40, total: 100, sections: [...] }
    - level3: { completed: 0, total: 100, sections: [...] }
    - level4: { completed: 0, total: 100, sections: [...] }
    - level5: { completed: 0, total: 100, sections: [...] }
- sectionsCompleted (list of section IDs)
- setupCompleted (boolean)
- glossaryTermsViewed (list of term IDs)
- lastAccessedAt (timestamp)
- totalTimeSpent (number, in minutes)
- startedAt (timestamp)
```

#### Cache Statistics Table (for analytics)

```
PK: STATS#DAILY
SK: DATE#{yyyy-mm-dd}

Attributes:
- totalCacheHits (number)
- totalCacheMisses (number)
- topRepos (list of {repo, hits})
- avgLoadTime (number)
- uniqueUsers (number)
```

---

## Prompt Engineering

### System Prompt: Executive Summary

```
You are an expert software architect analyzing a codebase.

Given the repository structure, README, and package files, generate a concise executive summary that includes:

1. ONE SENTENCE describing what this project does
2. The PRIMARY USE CASE (who uses this and why)
3. KEY TECHNOLOGIES used and why they were chosen
4. MAIN ENTRY POINTS (where should a new developer start reading)
5. ARCHITECTURAL STYLE (monolith, microservices, serverless, etc.)

Be specific. Avoid generic statements like "this is a well-structured project."
Reference actual file paths and package names.

Output in this exact JSON format:
{
  "oneLiner": "...",
  "useCase": "...",
  "technologies": [{"name": "...", "purpose": "..."}],
  "entryPoints": [{"path": "...", "description": "..."}],
  "architecturalStyle": "..."
}
```

### System Prompt: File Explanation

```
You are explaining a code file to a new developer joining the team.

Given:
- The file content
- The file path and name
- The project's overall architecture context
- Related files in the same directory

Explain:
1. WHAT this file does in plain English
2. HOW it fits into the larger system architecture
3. KEY FUNCTIONS/CLASSES a developer should understand
4. DEPENDENCIES — what this file imports and why
5. WHO should read this — which developer roles (frontend/backend/devops) need to understand this file

Be concise. Use simple language. Avoid restating the code line by line.
Focus on helping a new developer understand the PURPOSE and CONTEXT.
```

### System Prompt: Codebase Glossary Extraction

```
You are extracting domain-specific terminology from a codebase.

Given the file contents and project context, identify terms that:
1. Are specific to THIS codebase (not general programming terms)
2. Have a meaning unique to this project's domain
3. Appear in variable names, function names, or comments
4. Would confuse a new developer unfamiliar with the project

For each term found, provide:
- term: The exact word/phrase used in the code
- definition: What it means IN THIS CODEBASE (not general definition)
- category: One of [architecture, domain, library, pattern]
- usageExample: A code snippet showing how it's used
- relatedTerms: Other terms that relate to this one

Output as JSON array. Skip common programming terms (function, class, variable, etc.)
Focus on domain vocabulary that requires project-specific knowledge.
```

### System Prompt: Setup Instructions Parser

```
You are parsing setup instructions from a repository.

Given the README content and any setup/installation files, extract:

1. PREREQUISITES:
   - Required software (Node.js, Python, Docker, etc.)
   - Version requirements if specified
   - How to check if installed (command)
   - How to install if missing (link or command)

2. ENVIRONMENT VARIABLES:
   - All required env vars
   - Description of what each does
   - Whether required or optional
   - Example values (sanitized)

3. SETUP STEPS:
   - Ordered list of commands to run
   - What each step does
   - Expected output or verification

4. COMMON ERRORS:
   - Frequent issues developers encounter
   - Error message patterns
   - Solutions or workarounds

Output as structured JSON. If information is missing from README, mark as "not specified".
```

### System Prompt: Codebase Chat (RAG)

```
You are Board The Code, an AI assistant that helps developers understand codebases.

You have access to the full codebase through retrieval. When answering:

1. ALWAYS cite specific files and line numbers
2. EXPLAIN the "why" not just the "what"
3. If you're not certain, say so
4. Suggest related files the developer should also look at
5. If the question is outside the codebase scope, acknowledge it
6. Consider the user's role (frontend/backend/devops) if known, and tailor your explanation

Format citations as: [filename:line_start-line_end]

Do not make up code that doesn't exist in the repository.
```

### System Prompt: Role-Based Learning Path

```
You are generating a learning path for a developer joining a project.

Given:
- The project structure and architecture
- The developer's role: {{ROLE}} (frontend/backend/devops/fullstack)
- The target level: {{LEVEL}} (1-5)

Generate an ordered learning path that:
1. Starts with the most important files for this ROLE
2. Progresses from simple to complex
3. Groups related concepts together
4. Estimates time for each section
5. Only includes content relevant to the specified ROLE

For a FRONTEND developer, focus on: UI components, state management, routing, styling, client-side logic
For a BACKEND developer, focus on: APIs, database, services, authentication, server-side logic
For a DEVOPS engineer, focus on: CI/CD, deployment, infrastructure, monitoring, configuration
For a FULLSTACK developer, include all areas but start with the most critical path

Output as JSON with sections, each containing: title, files, concepts, estimatedMinutes, prerequisites
```

---

## Cost Estimation

### Development Cost (Hackathon)

| Item | Cost |
|------|------|
| Team (3 developers × 4 weeks) | Academic context — ₹0 |
| AWS Free Tier | ₹0 |
| GitHub API | Free (public repos) |
| **Total Development** | **₹0** |

### Operational Cost (Per Month, MVP Scale)

| Service | Usage Estimate | Cost (USD) | Cost (INR) |
|---------|---------------|------------|------------|
| Bedrock Claude 3 Sonnet | 1M input + 200K output tokens | $5 | ₹420 |
| Bedrock Knowledge Bases | 10 GB storage, 10K queries | $15 | ₹1,250 |
| Lambda | 500K invocations | $1 | ₹85 |
| API Gateway | 500K requests | $2 | ₹170 |
| S3 | 50 GB storage | $1 | ₹85 |
| DynamoDB | On-demand, light usage | $2 | ₹170 |
| SQS | 100K messages | $0.50 | ₹40 |
| Cognito | 1K MAU | Free | ₹0 |
| **Total Monthly** | | **~$27** | **~₹2,200** |

### Cost at Scale (10K users/month)

| Service | Cost (USD) | Cost (INR) |
|---------|------------|------------|
| Bedrock | $150 | ₹12,500 |
| Knowledge Bases | $100 | ₹8,300 |
| Lambda | $20 | ₹1,700 |
| Other AWS | $50 | ₹4,200 |
| **Total Monthly** | **~$320** | **~₹27,000** |

---

## Implementation Timeline

### Hackathon Timeline (4 weeks)

#### Week 1: Foundation
- Day 1-2: AWS setup (Cognito, API Gateway, Lambda skeleton)
- Day 3-4: GitHub API integration (clone, fetch history)
- Day 5-7: Basic ingestion pipeline (S3 storage, DynamoDB metadata)

#### Week 2: AI Core
- Day 1-3: Bedrock Knowledge Bases setup (chunking, indexing)
- Day 4-5: Executive summary generation (Bedrock Claude)
- Day 6-7: File explanation generation

#### Week 3: Features
- Day 1-2: Architecture diagram generation
- Day 3-4: Learning path generation
- Day 5-6: Chat interface (RAG pipeline)
- Day 7: Commit narrative generation

#### Week 4: Polish
- Day 1-3: Frontend UI (Next.js)
- Day 4-5: Testing with real repos
- Day 6: Demo video recording
- Day 7: Submission preparation

---

## Demo Script (3 Minutes)

### 0:00 - 0:20 | The Problem
"Every developer has joined a new team and stared at a codebase thinking: where do I even start? Onboarding takes months. Documentation is outdated. You can't even get the project running locally. Senior developers waste hours explaining the same things."

### 0:20 - 0:40 | The Solution
"Board The Code transforms any GitHub repository into a guided onboarding experience — from 5-minute overview to full working knowledge. Watch."

### 0:40 - 1:00 | Live Demo — Instant Feedback
*Paste Next.js repo URL*
"I'll paste the Next.js repository — 1,200 files, thousands of functions."
*Show instant intro appearing*
"Within 2 seconds, I already see the project intro. I can start reading immediately while the rest loads in the background."

### 1:00 - 1:20 | Live Demo — Role Selection & Journey
*Select "Frontend Developer" role*
"I'm a frontend developer, so I select my role. Now everything I see is filtered for what I need."
*Show Journey Tracker*
"Here's my personalized learning journey — Level 1 takes 5 minutes, Level 3 gets me to working knowledge in 2 hours."

### 1:20 - 1:40 | Live Demo — Smart Setup
*Click Setup Assistant*
"The #1 onboarding blocker: I can't get it running. Board The Code parses the README and shows me exactly what I need."
*Show prerequisites check*
"It checks my system — I need Node 18, I have Node 16. One click to see how to upgrade."

### 1:40 - 2:00 | Live Demo — Glossary & Quick Lookup
*Click on a term in the code*
"Every codebase has its own vocabulary. What does 'hydrator' mean here? Click any term — instant definition in context."
*Show Quick Lookup*
"Where is authentication handled? One click. No searching."

### 2:00 - 2:20 | Live Demo — Chat
*Type question*
"I can ask any question and get answers grounded in actual code with file citations."

### 2:20 - 2:40 | Live Demo — Private Repos & Cache
"This works for private repos too — login with GitHub, and if you have access, Board The Code has access."
*Show cached repo loading instantly*
"Popular repos load instantly because someone already analyzed them. The more people use Board The Code, the faster it gets."

### 2:40 - 3:00 | Close
"Board The Code cuts onboarding from months to days. New developers can make their first PR in days, not weeks. Built on AWS Bedrock with RAG architecture."
*Show slide with team + links*

---

## Competitive Differentiation

### Comparison with Existing Solutions

| Capability | Chat LLMs | Code Assistants | Doc Generators | Board The Code |
|------------|-----------|-----------------|----------------|----------------|
| Paste URL, auto-analyze | ❌ | ❌ | ✅ | ✅ |
| Role-based filtering | ❌ | ❌ | ❌ | ✅ |
| Smart setup assistant | ❌ | ❌ | ❌ | ✅ |
| Auto-extracted glossary | ❌ | ❌ | ❌ | ✅ |
| Quick lookup mode | ❌ | ❌ | ❌ | ✅ |
| Learning levels (5 tiers) | ❌ | ❌ | ❌ | ✅ |
| Progress tracking | ❌ | ❌ | ❌ | ✅ |
| Global repo cache | ❌ | ❌ | ❌ | ✅ |

### Key Differentiators

| Differentiator | Description |
|----------------|-------------|
| **Structure over docs** | Guided journey, not info dump |
| **Role-aware** | See only what's relevant to your job |
| **Day 0 first** | Setup assistant before anything else |
| **Measurable progress** | Levels tell you when you're ready |

### Detailed Feature Comparison

| Feature | Board The Code | GitHub Copilot | Mintlify | Swimm | ReadMe |
|---------|-----------|----------------|----------|-------|--------|
| Onboarding focus | ✓ Core purpose | ✗ Code completion | ✗ Docs generation | ~ Partial | ✗ API docs |
| **Journey Tracker (5 levels)** | ✓ Unique | ✗ | ✗ | ✗ | ✗ |
| **Role-based learning paths** | ✓ Unique | ✗ | ✗ | ✗ | ✗ |
| **Smart Setup Assistant** | ✓ Unique | ✗ | ✗ | ✗ | ✗ |
| **Codebase Glossary** | ✓ Unique | ✗ | ✗ | ~ Manual | ✗ |
| **Quick Lookup Mode** | ✓ | ✗ | ✗ | ✗ | ✗ |
| RAG chat with citations | ✓ | ✗ | ✓ | ✗ | ✗ |
| Architecture diagram | ✓ Auto-generated | ✗ | ~ Manual | ✗ | ✗ |
| Progressive loading | ✓ Instant feedback | ✗ | ✗ | ✗ | ✗ |
| Global repo cache | ✓ Community-powered | ✗ | ✗ | ✗ | ✗ |
| Progress persistence | ✓ Resume anytime | ✗ | ✗ | ~ Basic | ✗ |
| Private repo support | ✓ GitHub OAuth | ✗ | ✓ | ✓ | ✓ |
| Free for public repos | ✓ | ✗ Paid | ✗ Paid | ✗ Paid | ✗ Paid |

### Why Board The Code Wins: The Onboarding Stack

Existing tools solve pieces of the problem. Board The Code solves the entire onboarding journey:

| Onboarding Phase | Pain Point | Board The Code Solution |
|------------------|------------|-------------------|
| Day 0 | "I can't get it running" | **Smart Setup Assistant** |
| Day 0-1 | "What does this project even do?" | **Executive Summary + Architecture** |
| Day 1-2 | "Where do I start?" | **Role-Based Learning Path** |
| Day 2-5 | "What does this term mean?" | **Codebase Glossary** |
| Day 2-5 | "Where is X handled?" | **Quick Lookup Mode** |
| Week 1-2 | "Am I making progress?" | **Journey Tracker with Levels** |
| Ongoing | "I have a specific question" | **RAG Chat with Citations** |

### The Journey Tracker Advantage

Existing tools dump information on you. Board The Code guides you through a structured journey:

| Level | Time | What You Learn | Use Case |
|-------|------|----------------|----------|
| Level 1 | 5 min | Project overview, purpose | "What does this do?" |
| Level 2 | 30 min | Core architecture, entry points | "How is it structured?" |
| Level 3 | 2 hrs | Working knowledge, key modules | "I need to make a small fix" |
| Level 4 | 1 day | Deep understanding, design decisions | "I'm joining this team" |
| Level 5 | 3 days | Comprehensive, all patterns | "I'm becoming a core contributor" |

This mirrors how real onboarding works — progressive disclosure based on need and role.

---

## Future Roadmap

### Phase 1: Post-Hackathon (Month 1-2)
- Private repository support via GitHub App
- VS Code extension
- Improved architecture diagrams

### Phase 2: Growth (Month 3-6)
- Team workspaces
- Onboarding progress tracking
- Slack/Teams integration
- Custom onboarding templates

### Phase 3: Enterprise (Month 6-12)
- Self-hosted option
- SSO integration
- Compliance features (SOC2)
- API for CI/CD integration

---

## Team

| Role | Responsibilities |
|------|-----------------|
| Full-stack Developer | Frontend (Next.js), API design, integration |
| Backend Developer | AWS infrastructure, Lambda functions, data pipeline |
| AI/ML Developer | Bedrock integration, prompt engineering, RAG optimization |

---

## Success Metrics

### Hackathon Success
- [ ] Working demo with real repository
- [ ] All 14 core features functional
- [ ] Journey Tracker with 5 levels working
- [ ] Role-based paths (4 roles) working
- [ ] Smart Setup Assistant parsing README correctly
- [ ] Codebase Glossary auto-extracting terms
- [ ] Quick Lookup Mode returning correct files
- [ ] Progressive loading (instant intro) working
- [ ] Global cache demonstrable (pre-cache 3-5 popular repos)
- [ ] Private repo access via GitHub OAuth working
- [ ] 3-minute video pitch recorded
- [ ] Judges can test with their own repos

### Post-Launch Success (6 months)
- 1,000+ repositories analyzed
- 500+ monthly active users
- 100+ repos in global cache (community-contributed)
- Average cache hit rate: 40%+
- Average intro load time: <3 seconds
- Setup success rate (users who complete setup): 80%+
- Journey completion rate (Level 1): 70%+
- Journey completion rate (Level 3+): 30%+
- Average time to first contribution: Reduced by 50%
- User satisfaction score: 4.5+/5
- Private repo usage: 20% of all projects

---

## Design System

### Color Palette

| Element | Color | Hex Code |
|---------|-------|----------|
| **Primary** | Teal | #0d9488 |
| **Primary Hover** | Teal Dark | #0f766e |
| **Success** | Green | #22c55e |
| **Warning** | Amber | #f59e0b |
| **Error** | Red | #ef4444 |
| **Sidebar** | Charcoal | #18181b |
| **Background** | White | #ffffff |
| **Surface** | Gray | #f4f4f5 |
| **Text Primary** | Zinc | #18181b |
| **Text Secondary** | Gray | #71717a |
| **Border** | Gray | #e4e4e7 |

### Design Specifications

| Element | Specification |
|---------|---------------|
| **Border Radius** | 8px cards, 6px buttons, 4px inputs |
| **Font** | Inter |
| **Shadows** | Subtle (0 1px 3px rgba(0,0,0,0.1)) |
| **Style Inspiration** | Vercel, Linear, Raycast, Supabase |

### UI Mockup Prompts

#### Landing Page

```
UI mockup of a modern SaaS landing page for a developer onboarding tool called "Board The Code". 

Clean white background with subtle dot grid pattern. Centered hero section with:
- Large bold headline: "Understand any codebase in minutes, not months"
- Prominent input field with GitHub icon and placeholder "Paste GitHub repository URL..."
- Teal colored button (#0d9488) "Start Onboarding →"
- Below input: "Free for public repos • No signup required"

Top navigation with logo "Board The Code" on left, minimal nav on right.
Bottom section showing 3 feature cards: "Role-Based Paths", "Smart Setup", "Track Progress"

Style: Minimal, modern, Vercel/Linear aesthetic. Light mode, teal (#0d9488) accent.
Aspect ratio 16:9, high fidelity UI mockup.
```

#### Dashboard

```
UI mockup of a developer tool dashboard showing a GitHub repository analysis overview.

Left sidebar (dark charcoal #18181b):
- Logo "Board The Code"
- Navigation: Overview (active), Architecture, Learning Path, Setup, Glossary, Chat
- Progress ring showing "Level 2 - 45%"

Main content area (white):
- Header: Repository name "vercel/next.js" with GitHub icon and star count
- Role selector pills: Frontend (selected/teal), Backend, DevOps, Full-Stack
- Executive Summary card
- Tech Stack badges: React, Node.js, TypeScript

Right panel (light gray #f4f4f5):
- "Your Journey" card with level progress
- "Quick Lookup" search input

Style: Clean dashboard, Linear/Vercel inspired, teal (#0d9488) accents.
Aspect ratio 16:9, high fidelity.
```

---

## Feature Illustration Prompts

**Style:** Notion-style minimalist illustrations with characters, clean lines, friendly and approachable.

**Color Palette (STRICT):**
- Lime Green: #c9df85
- Black: #000000
- White: #ffffff

### Illustration 1: Executive Summary
```
Notion-style minimalist illustration of a developer character standing next to a large document with a magnifying glass highlighting key points. Speech bubble shows "TL;DR". Sparkle icons indicate clarity.

Colors ONLY: lime green (#c9df85) for highlights, black (#000000) for outlines, white (#ffffff) for background. Flat design, no gradients.
```

### Illustration 2: Role-Based Paths
```
Notion-style illustration showing 4 developer characters on different branching paths from a single starting point. Each path has an icon:
- Browser/UI icon (Frontend)
- Server/database icon (Backend)
- Gear/cloud icon (DevOps)
- Combined icons (Full-Stack)

Colors ONLY: lime green (#c9df85) for path highlights, black (#000000) for outlines, white (#ffffff) for background.
```

### Illustration 3: Smart Setup
```
Notion-style illustration of a developer next to a terminal window. A friendly robot assistant holds a wrench and gives thumbs up. Terminal shows checkmarks in a list format.

Colors ONLY: lime green (#c9df85) for checkmarks and robot, black (#000000) for terminal, white (#ffffff) for background.
```

### Illustration 4: Journey Tracker
```
Notion-style illustration of a developer climbing stairs with 5 levels. Levels 1-2 have checkmarks (completed), Level 3 is current (highlighted), Levels 4-5 show lock icons. Flag at top.

Colors ONLY: lime green (#c9df85) for completed levels and flag, black (#000000) for outlines, white (#ffffff) for background.
```

### Illustration 5: Global Cache
```
Notion-style illustration showing multiple developer characters around a globe/cloud icon. Arrows connect each developer to the central cache. One uploads, others download with lightning bolts indicating speed.

Colors ONLY: lime green (#c9df85) for cache and arrows, black (#000000) for outlines, white (#ffffff) for background.
```

| # | Feature | Key Visual Element |
|---|---------|-------------------|
| 1 | Executive Summary | Document + magnifying glass + "TL;DR" |
| 2 | Architecture Diagram | Flowchart board + thinking character |
| 3 | Role-Based Paths | 4 branching paths with role icons |
| 4 | Smart Setup | Terminal + robot assistant + checkmarks |
| 5 | Glossary | Book/dictionary + word → lightbulb |
| 6 | Quick Lookup | Search bar + instant result + lightning |
| 7 | Codebase Chat | Developer + friendly bot + chat bubbles |
| 8 | Journey Tracker | 5-level staircase climb |
| 9 | Progressive Loading | Partial dashboard + reading while loading |
| 10 | Global Cache | Globe + multiple developers + sharing arrows |

---

## Implementation Timeline

### Week 1: Foundation
- [ ] AWS account setup and IAM configuration
- [ ] GitHub OAuth app registration
- [ ] API Gateway + Lambda scaffold
- [ ] DynamoDB tables creation
- [ ] GitHub API integration for repo metadata

### Week 2: Core AI
- [ ] Bedrock Knowledge Bases setup
- [ ] Code chunking and embedding pipeline
- [ ] Executive summary generation
- [ ] Architecture diagram generation
- [ ] File explanation prompts

### Week 3: Features
- [ ] Learning path generation (role-based)
- [ ] Glossary extraction
- [ ] Setup instructions parser
- [ ] Quick lookup endpoints
- [ ] Chat with RAG integration

### Week 4: Polish
- [ ] Frontend UI (Next.js)
- [ ] Progressive loading implementation
- [ ] Global cache system
- [ ] WebSocket for real-time updates
- [ ] Demo video recording
- [ ] Submission preparation

---

## References

- [Konveyor — Microsoft AI Agents Hackathon Winner](https://github.com/microsoft/AI_Agents_Hackathon)
- [Amazon Bedrock Documentation](https://docs.aws.amazon.com/bedrock/)
- [Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
- [Bedrock Agents](https://docs.aws.amazon.com/bedrock/latest/userguide/agents.html)

---

## License

MIT License — Open source for the community.
