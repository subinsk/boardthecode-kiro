# Design Document: Board The Code

## Overview

Board The Code is a serverless, AI-powered platform built on AWS that transforms GitHub repositories into structured onboarding experiences. The system follows a progressive loading architecture where users receive instant feedback while heavy AI analysis happens asynchronously in the background.

The platform uses Amazon Bedrock (Claude 3) for AI generation, Bedrock Knowledge Bases for RAG-powered chat, and a serverless compute model with Lambda functions orchestrated through API Gateway. A global cache layer ensures that previously analyzed repositories benefit all users, while private repository support maintains data isolation through user-scoped access controls.

### Key Design Principles

1. **Progressive Loading**: Show instant results, process heavy tasks asynchronously
2. **Cache-First**: Check global cache before triggering new analysis
3. **Serverless-Native**: Leverage AWS managed services for scalability
4. **Role-Aware**: Filter and prioritize content based on user role
5. **Privacy-Conscious**: Isolate private repository data per user

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        UI[Next.js Frontend]
    end
    
    subgraph "API Layer"
        APIGW[API Gateway REST]
        WS[API Gateway WebSocket]
    end
    
    subgraph "Compute Layer"
        L1[Ingestion Lambda]
        L2[Analysis Lambda]
        L3[Chat Lambda]
        L4[Cache Lambda]
        L5[Auth Lambda]
    end
    
    subgraph "AI Layer"
        BR[Amazon Bedrock<br/>Claude 3]
        KB[Bedrock Knowledge Base]
    end
    
    subgraph "Storage Layer"
        S3[S3 Buckets]
        DDB[DynamoDB Tables]
        SQS[SQS Queues]
    end
    
    subgraph "Auth Layer"
        COG[Amazon Cognito]
        GH[GitHub OAuth]
    end
    
    UI -->|HTTPS| APIGW
    UI -->|WSS| WS
    APIGW --> L1
    APIGW --> L3
    APIGW --> L4
    APIGW --> L5
    WS --> L2
    
    L1 --> SQS
    SQS --> L2
    L2 --> BR
    L2 --> KB
    L3 --> KB
    L3 --> BR
    
    L1 --> S3
    L2 --> S3
    L1 --> DDB
    L2 --> DDB
    L4 --> DDB
    L4 --> S3
    
    L5 --> COG
    COG --> GH
    
    L2 -.->|Progress Updates| WS
```

### Data Flow: Repository Analysis

```mermaid
sequenceDiagram
    participant U as User
    participant UI as Frontend
    participant API as API Gateway
    participant IL as Ingestion Lambda
    participant CL as Cache Lambda
    participant SQ as SQS Queue
    participant AL as Analysis Lambda
    participant BR as Bedrock
    participant S3 as S3 Storage
    participant DDB as DynamoDB
    participant WS as WebSocket
    
    U->>UI: Submit repo URL
    UI->>API: POST /analyze
    API->>IL: Invoke
    IL->>CL: Check cache
    CL->>DDB: Query cache index
    
    alt Cache Hit
        DDB-->>CL: Return cached data
        CL-->>IL: Cached results
        IL-->>UI: Instant response
    else Cache Miss
        IL->>DDB: Store repo metadata
        IL->>SQ: Queue analysis job
        IL-->>UI: Acknowledgment (2s)
        
        SQ->>AL: Trigger analysis
        AL->>S3: Fetch repo files
        AL->>BR: Generate summary
        BR-->>AL: Summary
        AL->>BR: Generate architecture
        BR-->>AL: Architecture diagram
        AL->>BR: Generate explanations
        BR-->>AL: File explanations
        AL->>DDB: Store results
        AL->>S3: Store artifacts
        AL->>WS: Send progress update
        WS-->>UI: Update UI
    end
```

## Components and Interfaces

### Frontend Components

#### 1. Repository Input Component
**Purpose**: Capture and validate GitHub repository URLs

**Interface**:
```typescript
interface RepositoryInputProps {
  onSubmit: (url: string) => Promise<void>;
  isLoading: boolean;
}

interface RepositoryInputState {
  url: string;
  error: string | null;
  validationStatus: 'idle' | 'validating' | 'valid' | 'invalid';
}
```

**Behavior**:
- Validates GitHub URL format
- Checks repository accessibility
- Handles both public and private repositories
- Shows authentication prompt for private repos

#### 2. Dashboard Component
**Purpose**: Display repository overview and navigation

**Interface**:
```typescript
interface DashboardProps {
  repository: Repository;
  userRole: UserRole;
  currentLevel: JourneyLevel;
  onRoleChange: (role: UserRole) => void;
  onLevelChange: (level: JourneyLevel) => void;
}

interface Repository {
  id: string;
  name: string;
  owner: string;
  url: string;
  isPrivate: boolean;
  summary: ExecutiveSummary;
  architecture: ArchitectureDiagram;
  analysisStatus: AnalysisStatus;
}

type UserRole = 'frontend' | 'backend' | 'devops' | 'fullstack';
type JourneyLevel = 1 | 2 | 3 | 4 | 5;
type AnalysisStatus = 'pending' | 'processing' | 'complete' | 'error';
```

#### 3. Learning Path Component
**Purpose**: Display role-filtered learning content

**Interface**:
```typescript
interface LearningPathProps {
  repository: Repository;
  role: UserRole;
  level: JourneyLevel;
  content: LearningContent[];
}

interface LearningContent {
  id: string;
  title: string;
  description: string;
  type: 'file' | 'concept' | 'pattern';
  relevanceScore: number;
  estimatedTime: number;
  files: string[];
}
```

#### 4. Chat Interface Component
**Purpose**: Interactive RAG-powered codebase chat

**Interface**:
```typescript
interface ChatInterfaceProps {
  repository: Repository;
  onSendMessage: (message: string) => Promise<ChatResponse>;
}

interface ChatMessage {
  id: string;
  role: 'user' | 'assistant';
  content: string;
  timestamp: Date;
  sources?: CodeReference[];
}

interface ChatResponse {
  message: string;
  sources: CodeReference[];
  confidence: number;
}

interface CodeReference {
  file: string;
  lineStart: number;
  lineEnd: number;
  snippet: string;
}
```

#### 5. Setup Assistant Component
**Purpose**: Guide users through local setup

**Interface**:
```typescript
interface SetupAssistantProps {
  repository: Repository;
  userOS: 'windows' | 'macos' | 'linux';
}

interface SetupStep {
  id: string;
  title: string;
  description: string;
  commands: string[];
  completed: boolean;
  troubleshooting: string[];
}
```

### Backend Lambda Functions

#### 1. Ingestion Lambda
**Purpose**: Handle repository ingestion and cache checking

**Input**:
```typescript
interface IngestionRequest {
  repositoryUrl: string;
  userId: string;
  accessToken?: string; // For private repos
}
```

**Output**:
```typescript
interface IngestionResponse {
  repositoryId: string;
  status: 'cached' | 'queued';
  cacheData?: CachedRepository;
  estimatedTime?: number;
}
```

**Operations**:
1. Parse and validate repository URL
2. Check global cache for existing analysis
3. If cached: return immediately
4. If not cached: fetch repo metadata from GitHub API
5. Queue analysis job in SQS
6. Return acknowledgment

#### 2. Analysis Lambda
**Purpose**: Perform AI-powered repository analysis

**Input** (from SQS):
```typescript
interface AnalysisJob {
  repositoryId: string;
  repositoryUrl: string;
  userId: string;
  accessToken?: string;
  priority: 'high' | 'normal';
}
```

**Operations**:
1. Fetch repository files from GitHub API
2. Store raw files in S3
3. Generate executive summary via Bedrock
4. Generate architecture diagram via Bedrock
5. Generate file/folder explanations via Bedrock
6. Extract glossary terms via Bedrock
7. Generate role-based learning paths
8. Store all results in DynamoDB and S3
9. Send progress updates via WebSocket
10. Mark analysis as complete

**Bedrock Prompts**:
- **Executive Summary**: "Analyze this repository and provide a concise executive summary including: project purpose, key technologies, primary use cases, and target users. Repository: {repo_name}, README: {readme_content}, Package files: {package_content}"
- **Architecture Diagram**: "Generate a Mermaid diagram showing the architecture of this codebase. Identify major components, modules, and their relationships. File structure: {file_tree}, Main files: {main_files}"
- **File Explanation**: "Explain the purpose of this file in the context of the codebase. File: {file_path}, Content: {file_content}, Context: {surrounding_files}"

#### 3. Chat Lambda
**Purpose**: Handle RAG-powered chat interactions

**Input**:
```typescript
interface ChatRequest {
  repositoryId: string;
  userId: string;
  message: string;
  conversationHistory: ChatMessage[];
}
```

**Output**:
```typescript
interface ChatResponse {
  message: string;
  sources: CodeReference[];
  confidence: number;
}
```

**Operations**:
1. Query Bedrock Knowledge Base with user message
2. Retrieve relevant code chunks (top 5)
3. Construct prompt with retrieved context
4. Generate response via Bedrock
5. Extract source references
6. Return response with sources

#### 4. Cache Lambda
**Purpose**: Manage global cache operations

**Input**:
```typescript
interface CacheQuery {
  repositoryUrl: string;
  commitHash?: string;
}
```

**Output**:
```typescript
interface CacheResult {
  hit: boolean;
  data?: CachedRepository;
  needsUpdate: boolean;
}
```

**Operations**:
1. Query DynamoDB cache index by repository URL
2. Check commit hash for staleness
3. If stale: mark for incremental update
4. Return cached data or cache miss

#### 5. Auth Lambda
**Purpose**: Handle GitHub OAuth flow

**Input**:
```typescript
interface AuthRequest {
  code: string; // OAuth code from GitHub
  state: string; // CSRF token
}
```

**Output**:
```typescript
interface AuthResponse {
  accessToken: string;
  refreshToken: string;
  expiresIn: number;
  user: GitHubUser;
}
```

**Operations**:
1. Exchange OAuth code for GitHub access token
2. Fetch user profile from GitHub API
3. Create or update user in Cognito
4. Store GitHub token in Cognito user attributes
5. Return session tokens

### Data Models

#### DynamoDB Tables

**1. Repositories Table**
```typescript
interface RepositoryRecord {
  PK: string; // "REPO#{repositoryId}"
  SK: string; // "METADATA"
  repositoryId: string;
  repositoryUrl: string;
  owner: string;
  name: string;
  isPrivate: boolean;
  commitHash: string;
  analysisStatus: AnalysisStatus;
  createdAt: string;
  updatedAt: string;
  s3Prefix: string; // S3 location for files
}
```

**2. Cache Index Table**
```typescript
interface CacheIndexRecord {
  PK: string; // "CACHE#{repositoryUrl}"
  SK: string; // "LATEST"
  repositoryId: string;
  commitHash: string;
  analysisComplete: boolean;
  lastAccessed: string;
  accessCount: number;
  ttl: number; // For automatic expiration
}
```

**3. Analysis Results Table**
```typescript
interface AnalysisResultRecord {
  PK: string; // "REPO#{repositoryId}"
  SK: string; // "RESULT#{type}#{id}"
  type: 'summary' | 'architecture' | 'explanation' | 'glossary' | 'learning_path';
  content: string | object;
  role?: UserRole; // For learning paths
  level?: JourneyLevel; // For learning paths
  createdAt: string;
}
```

**4. User Progress Table**
```typescript
interface UserProgressRecord {
  PK: string; // "USER#{userId}"
  SK: string; // "REPO#{repositoryId}"
  currentLevel: JourneyLevel;
  currentRole: UserRole;
  completedContent: string[]; // Array of content IDs
  lastAccessed: string;
  bookmarks: string[]; // Array of file paths
}
```

**5. Chat History Table**
```typescript
interface ChatHistoryRecord {
  PK: string; // "USER#{userId}#REPO#{repositoryId}"
  SK: string; // "MSG#{timestamp}"
  messageId: string;
  role: 'user' | 'assistant';
  content: string;
  sources?: CodeReference[];
  timestamp: string;
}
```

#### S3 Bucket Structure

```
board-the-code-repositories/
├── {repositoryId}/
│   ├── raw/
│   │   └── {file_path} (original files)
│   ├── artifacts/
│   │   ├── summary.json
│   │   ├── architecture.mmd
│   │   ├── glossary.json
│   │   └── learning_paths/
│   │       ├── frontend.json
│   │       ├── backend.json
│   │       ├── devops.json
│   │       └── fullstack.json
│   └── embeddings/
│       └── chunks/ (for Knowledge Base)
```

### Amazon Bedrock Knowledge Base Integration

**Setup**:
1. Create Knowledge Base with OpenSearch Serverless as vector store
2. Configure S3 data source pointing to `{repositoryId}/embeddings/chunks/`
3. Use Titan Embeddings model for vectorization
4. Set chunk size to 1000 tokens with 200 token overlap

**Chunk Format**:
```json
{
  "file_path": "src/components/Dashboard.tsx",
  "chunk_index": 0,
  "content": "...",
  "metadata": {
    "repository_id": "...",
    "file_type": "typescript",
    "role_relevance": ["frontend", "fullstack"],
    "level": 3
  }
}
```

**Query Process**:
1. User sends chat message
2. Chat Lambda queries Knowledge Base with message
3. Knowledge Base returns top 5 relevant chunks
4. Lambda constructs prompt with chunks as context
5. Bedrock generates response
6. Lambda extracts source references from chunks
7. Response returned to user

### API Endpoints

**REST API (API Gateway)**:

```
POST /api/repositories/analyze
  - Body: { repositoryUrl, accessToken? }
  - Response: { repositoryId, status, cacheData?, estimatedTime? }

GET /api/repositories/{repositoryId}
  - Response: { repository, analysisStatus }

GET /api/repositories/{repositoryId}/summary
  - Response: { summary }

GET /api/repositories/{repositoryId}/architecture
  - Response: { diagram }

GET /api/repositories/{repositoryId}/learning-path
  - Query: role, level
  - Response: { content[] }

GET /api/repositories/{repositoryId}/glossary
  - Response: { terms[] }

POST /api/repositories/{repositoryId}/chat
  - Body: { message, conversationHistory }
  - Response: { message, sources, confidence }

GET /api/repositories/{repositoryId}/setup
  - Query: os
  - Response: { steps[] }

POST /api/auth/github
  - Body: { code, state }
  - Response: { accessToken, refreshToken, user }

GET /api/user/progress/{repositoryId}
  - Response: { currentLevel, currentRole, completedContent }

PUT /api/user/progress/{repositoryId}
  - Body: { currentLevel?, currentRole?, completedContent? }
  - Response: { success }
```

**WebSocket API**:

```
Connection: wss://api.boardthecode.com/ws
  - On connect: authenticate via query param token
  - Subscribe to repository updates: { action: "subscribe", repositoryId }
  - Receive updates: { type: "progress", repositoryId, stage, percentage }
```

## Error Handling

### Error Categories

1. **Client Errors (4xx)**:
   - Invalid repository URL
   - Unauthorized access to private repository
   - Rate limit exceeded
   - Invalid request parameters

2. **Server Errors (5xx)**:
   - Bedrock API failures
   - DynamoDB throttling
   - S3 access errors
   - Lambda timeout

3. **External Service Errors**:
   - GitHub API rate limits
   - GitHub repository not found
   - GitHub authentication failures

### Error Handling Strategy

**Frontend**:
- Display user-friendly error messages
- Provide retry mechanisms for transient failures
- Show fallback content when AI generation fails
- Log errors to monitoring service

**Backend**:
- Implement exponential backoff for retries
- Use dead-letter queues for failed SQS messages
- Log all errors to CloudWatch with context
- Return structured error responses

**Error Response Format**:
```typescript
interface ErrorResponse {
  error: {
    code: string;
    message: string;
    details?: object;
    retryable: boolean;
  };
}
```

### Specific Error Scenarios

**Scenario 1: Bedrock API Failure**
- Retry up to 3 times with exponential backoff
- If all retries fail, store job for manual review
- Return cached content if available
- Notify user of degraded functionality

**Scenario 2: GitHub Rate Limit**
- Check rate limit headers before requests
- Queue requests when approaching limit
- Use authenticated requests for higher limits
- Display wait time to user

**Scenario 3: Private Repository Access Denied**
- Verify OAuth token validity
- Prompt user to re-authenticate
- Check repository permissions
- Provide clear error message

**Scenario 4: Lambda Timeout**
- Set appropriate timeout values (max 15 min for analysis)
- Break large jobs into smaller chunks
- Use Step Functions for long-running workflows
- Store partial results for resume capability

## Testing Strategy

### Unit Testing

**Frontend**:
- Test component rendering with various props
- Test user interactions and state changes
- Test API client error handling
- Test utility functions

**Backend**:
- Test Lambda handler functions with mock events
- Test data transformation logic
- Test cache lookup logic
- Test error handling paths

**Tools**: Jest, React Testing Library, AWS SDK mocks

### Property-Based Testing

Property-based tests will validate universal correctness properties across randomized inputs. Each test will run a minimum of 100 iterations and reference its corresponding design property.

**Configuration**:
- Library: fast-check (TypeScript/JavaScript)
- Minimum iterations: 100 per property
- Tag format: `// Feature: board-the-code, Property {N}: {property_text}`

### Integration Testing

- Test API Gateway → Lambda → DynamoDB flows
- Test SQS → Lambda → S3 workflows
- Test WebSocket connection and message delivery
- Test GitHub OAuth flow end-to-end
- Test Bedrock Knowledge Base queries

**Tools**: AWS SAM Local, LocalStack

### End-to-End Testing

- Test complete repository analysis workflow
- Test user authentication and authorization
- Test role switching and content filtering
- Test chat interactions with real Knowledge Base
- Test progressive loading experience

**Tools**: Playwright, Cypress

### Performance Testing

- Test Lambda cold start times
- Test API response times under load
- Test concurrent user scenarios
- Test cache hit rates
- Test WebSocket connection limits

**Tools**: Artillery, k6



## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property Reflection

After analyzing all acceptance criteria, I identified several areas of redundancy:

1. **Cache behavior properties** (1.6, 12.1, 12.3) can be consolidated into comprehensive cache properties
2. **Performance properties** (1.4, 2.4, 4.5, 5.5, 9.3, 11.1) share similar patterns and can be grouped
3. **Storage properties** (1.5, 3.5, 4.4, 8.5, 12.1) test similar persistence behavior
4. **Error handling properties** (1.3, 2.5, 3.4) follow similar patterns
5. **Authentication properties** (13.2, 13.4, 13.6) can be consolidated

The following properties represent the unique, non-redundant validation requirements.

### Core Functionality Properties

**Property 1: Valid public repository ingestion succeeds**
*For any* valid public GitHub repository URL, the Platform should successfully fetch and store the repository metadata and file structure.
**Validates: Requirements 1.1**

**Property 2: Authenticated private repository access succeeds**
*For any* valid private GitHub repository URL with a valid OAuth token, the Platform should successfully fetch and store the repository metadata and file structure.
**Validates: Requirements 1.2**

**Property 3: Invalid repository URLs return errors**
*For any* invalid GitHub repository URL format, the Platform should return a descriptive error message without attempting to fetch data.
**Validates: Requirements 1.3**

**Property 4: Repository ingestion response time**
*For any* repository ingestion request, the Platform should return an acknowledgment within 2 seconds.
**Validates: Requirements 1.4**

**Property 5: Cache-first retrieval**
*For any* repository that has been previously analyzed, requesting it again should retrieve data from the Global_Cache without triggering re-analysis.
**Validates: Requirements 1.6, 12.3**

**Property 6: Executive summary generation**
*For any* ingested repository, the Platform should generate an Executive_Summary that includes project purpose, key technologies, and primary use cases.
**Validates: Requirements 2.1, 2.3**

**Property 7: Summary generation uses correct inputs**
*For any* repository being analyzed, the Executive_Summary generation should read and analyze the README, package files, and main entry points.
**Validates: Requirements 2.2**

**Property 8: Summary display performance**
*For any* repository ingestion, the Executive_Summary should be available for display within 5 seconds.
**Validates: Requirements 2.4**

**Property 9: Architecture diagram generation**
*For any* analyzed repository, the Platform should generate an architecture diagram in valid Mermaid format and render it as SVG.
**Validates: Requirements 3.1, 3.3**

**Property 10: File explanation availability**
*For any* file or folder in an analyzed repository, the Platform should provide an AI-generated explanation when requested.
**Validates: Requirements 4.1**

**Property 11: Explanation generation inputs**
*For any* file explanation being generated, the Platform should consider the file name, directory structure, and code content as inputs.
**Validates: Requirements 4.3**

**Property 12: Uncached explanation performance**
*For any* file explanation that is not cached, the Platform should generate it within 3 seconds.
**Validates: Requirements 4.5**

### Role-Based Learning Properties

**Property 13: Role-based content filtering**
*For any* repository and any supported role (frontend, backend, devops, fullstack), selecting that role should filter and prioritize content relevant to that role.
**Validates: Requirements 5.2**

**Property 14: Learning path organization by level**
*For any* generated Learning_Path, all content should be organized and tagged with a Journey_Level (1-5).
**Validates: Requirements 5.4**

**Property 15: Role switching performance**
*For any* role switch operation, the displayed content should update within 1 second.
**Validates: Requirements 5.5**

**Property 16: Progress persistence**
*For any* user progress through Journey_Levels, the progress should be stored in DynamoDB and correctly retrieved on subsequent sessions.
**Validates: Requirements 6.7**

### Setup and Documentation Properties

**Property 17: Setup assistant configuration analysis**
*For any* repository with configuration files, the Setup_Assistant should analyze those files when generating setup instructions.
**Validates: Requirements 7.1**

**Property 18: OS-specific setup instructions**
*For any* repository and any operating system (Windows, macOS, Linux), the Setup_Assistant should generate instructions tailored to that OS.
**Validates: Requirements 7.3**

**Property 19: Setup instructions format**
*For any* generated setup instructions, they should be formatted as an interactive checklist structure.
**Validates: Requirements 7.4**

**Property 20: Glossary generation**
*For any* analyzed repository, the Platform should extract domain-specific terms from code comments, documentation, and naming patterns, and generate definitions for each term.
**Validates: Requirements 8.1, 8.2, 8.3**

**Property 21: Glossary alphabetical ordering**
*For any* generated Glossary, terms should be displayed in alphabetical order with functional search filtering.
**Validates: Requirements 8.4**

### Search and Chat Properties

**Property 22: Quick lookup cache search**
*For any* user query in Quick Lookup mode, the Platform should first search cached explanations and documentation before generating new content.
**Validates: Requirements 9.2**

**Property 23: Quick lookup performance**
*For any* Quick Lookup query, the Platform should return results within 2 seconds.
**Validates: Requirements 9.3**

**Property 24: Quick lookup fallback generation**
*For any* Quick Lookup query with no cached results, the Platform should use Amazon Bedrock to generate an answer.
**Validates: Requirements 9.4**

**Property 25: Quick lookup result structure**
*For any* Quick Lookup result, it should include source file references and a confidence indicator.
**Validates: Requirements 9.5**

**Property 26: RAG system retrieval**
*For any* chat message sent by a user, the RAG_System should retrieve relevant code context from the Knowledge_Base before generating a response.
**Validates: Requirements 10.2**

**Property 27: Chat response structure**
*For any* chat response generated, it should include code snippets and file references from the retrieved context.
**Validates: Requirements 10.4**

**Property 28: Chat history persistence**
*For any* chat conversation, the Platform should maintain and use conversation history for context continuity across messages.
**Validates: Requirements 10.5**

**Property 29: Low confidence uncertainty indication**
*For any* chat response where the RAG_System confidence is below threshold, the Platform should indicate uncertainty and suggest alternative resources.
**Validates: Requirements 10.6**

### Progressive Loading Properties

**Property 30: Initial content display performance**
*For any* repository analysis initiation, the Platform should display initial content within 2 seconds.
**Validates: Requirements 11.1**

**Property 31: Loading indicator display**
*For any* content that is still being processed, the Platform should show a loading indicator in the UI.
**Validates: Requirements 11.2**

**Property 32: Background task queuing**
*For any* heavy analysis task, the Platform should queue it in Amazon SQS for background processing.
**Validates: Requirements 11.3**

**Property 33: WebSocket progress updates**
*For any* background processing completion, the Platform should send an update to the UI via WebSocket connection.
**Validates: Requirements 11.4**

**Property 34: Level 1 content prioritization**
*For any* repository analysis, Level 1 content should be generated and available before deeper analysis levels.
**Validates: Requirements 11.5**

### Caching Properties

**Property 35: Complete cache storage**
*For any* repository analysis completion, all generated content (summary, architecture, explanations, glossary, learning paths) should be stored in the Global_Cache.
**Validates: Requirements 12.1**

**Property 36: Cache storage implementation**
*For any* cached data, files should be stored in Amazon S3 and metadata should be indexed in DynamoDB.
**Validates: Requirements 12.2**

**Property 37: Cache invalidation on commits**
*For any* cached repository, when new commits are detected, the cache should be marked for invalidation.
**Validates: Requirements 12.4**

**Property 38: Incremental analysis for updates**
*For any* cached repository with new commits, only the changed files should be re-analyzed, not the entire repository.
**Validates: Requirements 12.5**

### Authentication and Authorization Properties

**Property 39: GitHub OAuth permission scopes**
*For any* user authentication, the Platform should request the appropriate GitHub permission scopes for repository access.
**Validates: Requirements 13.2**

**Property 40: Cognito session management**
*For any* authenticated user, the Platform should use Amazon Cognito to manage user sessions and store GitHub tokens.
**Validates: Requirements 13.3**

**Property 41: Private repository token usage**
*For any* private repository access, the Platform should use the user's GitHub token to authenticate API requests.
**Validates: Requirements 13.4**

**Property 42: Private repository data isolation**
*For any* private repository data, it should be isolated per user and not accessible to other users or stored in the shared Global_Cache.
**Validates: Requirements 13.5**

**Property 43: Token expiration re-authentication**
*For any* expired GitHub token, the Platform should detect the expiration and prompt the user for re-authentication.
**Validates: Requirements 13.6**

### API and Infrastructure Properties

**Property 44: Lambda function routing**
*For any* API request received by API Gateway, it should be routed to the appropriate AWS Lambda function based on the endpoint.
**Validates: Requirements 14.3**

**Property 45: Rate limiting enforcement**
*For any* user making excessive API requests, the Platform should enforce rate limiting and return appropriate throttling responses.
**Validates: Requirements 14.4**

**Property 46: HTTP status code correctness**
*For any* API response (success or error), the Platform should return the appropriate HTTP status code and error message.
**Validates: Requirements 14.5**

**Property 47: Lambda cold start handling**
*For any* Lambda function invocation (including cold starts), the function should complete within its configured timeout without failing.
**Validates: Requirements 15.3**

**Property 48: Environment variable configuration**
*For any* Lambda function requiring configuration, it should read values from environment variables rather than hardcoded values.
**Validates: Requirements 15.4**

**Property 49: Lambda error handling and logging**
*For any* error occurring in a Lambda function, it should be caught, logged to CloudWatch, and return a structured error response.
**Validates: Requirements 15.5**

### Storage and Data Properties

**Property 50: S3 storage usage**
*For any* repository files and generated artifacts, they should be stored in Amazon S3 with appropriate organization by repository and analysis type.
**Validates: Requirements 16.1, 16.3**

**Property 51: DynamoDB metadata storage**
*For any* metadata, user progress, or cache index, it should be stored in Amazon DynamoDB with appropriate partition keys.
**Validates: Requirements 16.2, 16.4**

**Property 52: Data retention policy enforcement**
*For any* stored data exceeding the retention period, the Platform should automatically clean it up to manage storage costs.
**Validates: Requirements 16.5**

### Frontend Properties

**Property 53: Responsive design support**
*For any* viewport size (desktop or tablet), the Platform UI should render correctly and remain functional.
**Validates: Requirements 17.4**

**Property 54: Error boundary protection**
*For any* UI error that occurs during rendering, it should be caught by an error boundary and display a graceful error message.
**Validates: Requirements 17.5**

**Property 55: Code snippet features**
*For any* code snippet displayed in the UI, it should include syntax highlighting and a copy-to-clipboard button.
**Validates: Requirements 17.6**
