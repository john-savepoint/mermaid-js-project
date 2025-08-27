# MCP Update Version 1 - Comprehensive Mermaid Test Suite

**Version**: 1.0  
**Date Created**: 2025-01-15  
**Date Modified**: 2025-01-15  
**Purpose**: Stress-test all 10 validated Mermaid rules across multiple diagram types and complex scenarios

## Test Suite 1: Complex Software Architecture Diagram

### 1.1 Microservices Architecture with URLs, Emails, and Code

```mermaid
graph TB
    subgraph "Production Environment"
        API["`**API Gateway**
        Endpoint: https://api.prod.example.com/v2
        Admin: devops@company.com
        <code>curl -X POST https://api.prod.example.com/auth</code>
        Rate Limit: 10,000 req/min`"]
        
        AUTH["`**Authentication Service**
        - OAuth2: https://auth.example.com/oauth2/token
        - SAML: https://auth.example.com/saml/sso
        * JWT expiry: 3600s
        + Refresh tokens enabled
        <code>{"token": "eyJhbGc...", "expires": 3600}</code>`"]
        
        DB["`**Database Cluster**
        Primary: postgres://db-master.internal:5432/prod
        Replicas: 
        1. postgres://db-replica-1.internal:5432/prod
        2. postgres://db-replica-2.internal:5432/prod
        <code>SELECT * FROM users WHERE email LIKE '%@example.com';</code>
        Backup: admin@dbteam.com`"]
    end
    
    subgraph "Development Environment"
        DEV["`**Dev Server**
        # Local Setup
        ## Docker Config
        ### Container Details
        URL: http://localhost:8080/api
        <code>docker run -p 8080:8080 --env DB_URL="postgres://localhost:5432"</code>
        Contact: dev-team@company.com`"]
        
        TEST["`**Test Harness**
        <s>Old endpoint: http://test.old.com</s>
        <u>New endpoint: https://test.new.com</u>
        <code>npm test -- --coverage --json > results.json</code>
        Coverage: 85% | Pass: 1247 | Fail: 3`"]
    end
    
    API --> AUTH
    AUTH --> DB
    DEV --> TEST
    TEST -.-> API
```

### 1.2 CI/CD Pipeline with Special Characters and Complex Formatting

```mermaid
flowchart LR
    subgraph "CI/CD Pipeline"
        GIT["`**Git Repository**
        Remote: git@github.com:company/project.git
        Webhook: https://ci.company.com/hooks/github?token=$SECRET_TOKEN
        Branch protection: main|develop|release/*
        <code>git push origin main:main --force</code>`"]
        
        CI["`**Jenkins CI**
        URL: https://ci.company.com:8443/job/main-pipeline
        Credentials: jenkins-bot@company.com
        <code>pipeline {
            agent { docker 'node:14' }
            stages {
                stage('Test') {
                    steps {
                        sh 'npm test'
                    }
                }
            }
        }</code>`"]
        
        DEPLOY["`**Deployment**
        - Production: https://prod.example.com
        * Staging: https://staging.example.com
        + Development: http://dev.local:3000
        Config: <code>/etc/nginx/sites-enabled/prod.conf</code>
        SSL: *.example.com
        Cost: $1,299.99/month (25% discount!)`"]
    end
    
    GIT -->|"Webhook: POST /build"| CI
    CI -->|"Deploy if tests pass"| DEPLOY
```

## Test Suite 2: State Diagrams with Complex Content

### 2.1 User Authentication State Machine

```mermaid
stateDiagram-v2
    [*] --> Unauthenticated: Start
    
    Unauthenticated --> Authenticating: Submit credentials
    note right of Authenticating
        POST https://api.example.com/auth/login
        Body: {"email": "user@example.com", "password": "***"}
        Headers: {"Content-Type": "application/json"}
    end note
    
    Authenticating --> Authenticated: Success (200 OK)
    Authenticating --> Failed: Error (401|403|500)
    
    state Authenticated {
        [*] --> Active
        Active --> RefreshingToken: Token expiry < 5min
        RefreshingToken --> Active: New token
        
        note right of RefreshingToken
            GET https://api.example.com/auth/refresh
            Header: "Authorization: Bearer $REFRESH_TOKEN"
        end note
    }
    
    Failed --> Unauthenticated: Retry
    Authenticated --> Unauthenticated: Logout
```

## Test Suite 3: Sequence Diagrams with URLs and Code

### 3.1 OAuth2 Flow with Complex Interactions

```mermaid
sequenceDiagram
    participant User as User<br/>email: user@client.com
    participant Browser as Browser<br/>Chrome 120.0.0.0
    participant App as App<br/>https://app.example.com
    participant Auth as Auth Server<br/>https://oauth.provider.com
    participant API as API<br/>https://api.example.com/v2
    
    User->>Browser: Click "Login with OAuth"
    Browser->>App: GET /auth/login
    App->>Browser: Redirect to https://oauth.provider.com/authorize?client_id=$CLIENT_ID&redirect_uri=https://app.example.com/callback
    Browser->>Auth: GET /authorize
    Auth->>Browser: Show login form
    User->>Auth: Enter credentials<br/>user@client.com / ********
    Auth->>Browser: Set cookie: session=abc123; HttpOnly; Secure; SameSite=Strict
    Browser->>App: GET /callback?code=AUTH_CODE_123&state=xyz789
    App->>Auth: POST /token<br/>{"code": "AUTH_CODE_123", "client_secret": "$SECRET"}
    Auth->>App: {"access_token": "eyJhbGc...", "expires_in": 3600}
    App->>API: GET /user/profile<br/>Authorization: Bearer eyJhbGc...
    API->>App: {"email": "user@client.com", "name": "John Doe"}
```

## Test Suite 4: Class Diagrams with Special Characters

### 4.1 Complex System Design with Annotations

```mermaid
classDiagram
    class APIGateway {
        -String baseUrl = "https://api.gateway.com"
        -String adminEmail = "admin@gateway.com"
        -Map~String,String~ headers
        +authenticate(email: String, password: String) Token
        +refreshToken(token: String) Token
        #validateRequest(request: Request) boolean
        -logRequest(ip: String, endpoint: String) void
    }
    
    class Database {
        <<interface>>
        +connect(url: String) Connection
        +execute(query: String) ResultSet
        +close() void
    }
    
    class PostgreSQL {
        -String connectionUrl = "postgres://localhost:5432/db"
        -String adminContact = "dba@company.com"
        -int maxConnections = 100
        -double queryTimeout = 30.5
        +connect(url: String) Connection
        +execute(query: String) ResultSet
        +executeRaw(sql: String) ResultSet
        +close() void
    }
    
    class SecurityConfig {
        <<enumeration>>
        OAUTH2_ENABLED = true
        JWT_SECRET = "$2b$10$..."
        CORS_ORIGINS = "https://*.example.com"
        RATE_LIMIT = "1000/hour"
        SSL_REQUIRED = true
    }
    
    APIGateway --> Database : uses
    PostgreSQL ..|> Database : implements
    APIGateway ..> SecurityConfig : configures
    
    note for APIGateway "Handles all incoming HTTP/HTTPS requests\nRate limit: 10,000 req/min\nSupports: GET|POST|PUT|DELETE"
```

## Test Suite 5: Entity Relationship Diagram

### 5.1 E-commerce Database Schema

```mermaid
erDiagram
    CUSTOMER {
        string customer_id PK "UUID v4"
        string email UK "user@example.com"
        string name "John|Jane Doe"
        decimal balance "default: $0.00"
        timestamp created_at "2024-01-01T00:00:00Z"
        string webhook_url "https://customer.app/webhook"
    }
    
    ORDER {
        string order_id PK "ORD-YYYY-MM-DD-######"
        string customer_id FK "references CUSTOMER"
        decimal total_amount "$1,234.56"
        string status "pending|processing|shipped|delivered"
        json metadata "{'tracking': 'https://track.shipper.com/123'}"
    }
    
    PRODUCT {
        string product_id PK "PRD-######"
        string name "Product name (max 255 chars)"
        decimal price "$99.99"
        string image_url "https://cdn.example.com/images/*.jpg"
        text description "HTML allowed: <b>bold</b> <i>italic</i>"
    }
    
    ORDER_ITEM {
        string order_id FK
        string product_id FK
        integer quantity "min: 1, max: 999"
        decimal unit_price "$##.##"
        decimal discount_percent "0.00 - 100.00%"
    }
    
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : "appears in"
```

## Test Suite 6: Gantt Chart with Special Characters

### 6.1 Project Timeline with URLs and Contacts

```mermaid
gantt
    title "Project: API Migration to https://api.v2.example.com"
    dateFormat YYYY-MM-DD
    
    section "Phase 1: Planning"
    Requirements gathering           :done,    p1_1, 2024-01-01, 14d
    Architecture design              :done,    p1_2, after p1_1, 21d
    Security audit                   :done,    p1_3, after p1_2, 7d
    
    section "Phase 2: Development"
    API endpoints (/user/*, /auth/*) :active,  p2_1, 2024-02-01, 30d
    Database migration (postgres://) :active,  p2_2, after p2_1, 14d
    Testing harness                  :         p2_3, after p2_2, 14d
    
    section "Phase 3: Deployment"
    Staging (https://staging.api)    :         p3_1, after p2_3, 7d
    Production (https://api.v2)      :         p3_2, after p3_1, 3d
    Monitoring setup                 :         p3_3, after p3_2, 7d
```

## Test Suite 7: Pie Chart with Complex Labels

### 7.1 System Resource Allocation

```mermaid
pie title "Resource Usage: $10,000/month budget"
    "AWS EC2 (https://aws.amazon.com)" : 35
    "Database (postgres://rds.amazonaws.com)" : 25
    "CDN (CloudFlare @ $299/month)" : 15
    "Monitoring (datadog@company.com)" : 10
    "Backup & Storage (S3://backups)" : 10
    "Other (<5% each)" : 5
```

## Test Suite 8: Git Graph with Complex Commit Messages

### 8.1 Feature Branch Workflow

```mermaid
gitGraph
    commit id: "Initial commit"
    commit id: "Setup: https://docs.example.com/setup"
    branch feature/oauth2
    checkout feature/oauth2
    commit id: "Add OAuth2 config: client_id=$CLIENT_ID"
    commit id: "Implement token exchange: POST /oauth/token"
    commit id: "Fix: email validation for user@domain.com"
    checkout main
    commit id: "Hotfix: SQL injection in WHERE email = '...'"
    merge feature/oauth2 tag: "v2.0.0-oauth"
    commit id: "Update docs: https://api.docs.example.com"
    branch feature/webhooks
    checkout feature/webhooks
    commit id: "Add webhook: POST https://customer.app/hook"
    commit id: "Add retry logic: max_retries=3, timeout=30s"
    checkout main
    merge feature/webhooks tag: "v2.1.0"
```

## Test Suite 9: Mind Map with Nested Complexity

### 9.1 System Architecture Overview

```mermaid
mindmap
  root((API Platform))
    Authentication
      OAuth2
        Google: https://accounts.google.com
        GitHub: https://github.com/login/oauth
        Custom: https://auth.internal.com
      JWT
        Secret: $JWT_SECRET_KEY
        Expiry: 3600s
        Refresh: enabled
      SAML
        IdP: https://saml.provider.com
        Metadata: XML configuration
    Endpoints
      REST API
        Base: https://api.example.com/v2
        Format: JSON|XML|CSV
        Rate limit: 1000/hour
      GraphQL
        Endpoint: https://api.example.com/graphql
        Playground: enabled (dev only)
      WebSocket
        URL: wss://api.example.com/ws
        Protocols: STOMP|Socket.IO
    Database
      Primary
        PostgreSQL: postgres://master:5432
        Replicas: 3 instances
      Cache
        Redis: redis://cache:6379
        TTL: 300s
      Search
        Elasticsearch: https://search:9200
        Indices: users|products|orders
```

## Test Suite 10: Journey Map with Special Cases

### 10.1 User Onboarding Flow

```mermaid
journey
    title "User Onboarding: From signup@example.com to active user"
    section Registration
      Visit https://app.example.com         : 5: User
      Click "Sign Up"                        : 5: User
      Enter email: user@example.com          : 3: User
      Verify captcha                         : 2: User
      Submit form                            : 4: User
    section Email Verification  
      Check inbox for noreply@example.com    : 3: User
      Click verification link                : 4: User
      Land on https://app.example.com/verify : 5: User
    section Profile Setup
      Enter name (John|Jane Doe)             : 5: User
      Upload avatar (max: 5MB)               : 3: User
      Set preferences                        : 4: User
      Connect OAuth (optional)               : 3: User
    section First Use
      View dashboard                         : 5: User
      Complete tutorial (5 steps)            : 4: User
      Create first project                   : 4: User
      Invite team: colleague@company.com     : 3: User
```

## Test Suite 11: Quadrant Chart with Complex Labels

### 11.1 Technology Evaluation Matrix

```mermaid
quadrantChart
    title "Tech Stack Evaluation: Cost vs Performance"
    x-axis "Low Cost ($0-$1000)" --> "High Cost ($10000+)"
    y-axis "Low Performance (<100 req/s)" --> "High Performance (>10000 req/s)"
    
    quadrant-1 "Investigate: High cost, low benefit"
    quadrant-2 "Adopt: Worth the investment"
    quadrant-3 "Avoid: Not worth it"
    quadrant-4 "Quick wins: Cheap & effective"
    
    "PostgreSQL (postgres://db)": [0.3, 0.7]
    "Redis (redis://cache:6379)": [0.2, 0.8]
    "Oracle DB ($50k/year)": [0.9, 0.6]
    "MySQL (mysql://localhost)": [0.2, 0.6]
    "DynamoDB (https://aws)": [0.6, 0.9]
    "SQLite (file://data.db)": [0.1, 0.3]
    "MongoDB (mongodb://cluster)": [0.4, 0.5]
    "Cassandra (cassandra@nodes)": [0.7, 0.8]
```

## Test Suite 12: Timeline Diagram

### 12.1 Incident Response Timeline

```mermaid
timeline
    title "Security Incident: SQL Injection @ https://api.example.com/users"
    
    2024-01-15 : Attack detected
                : WAF alerts triggered
                : Email sent to security@company.com
    
    2024-01-15 : Investigation started
                : Logs analyzed: /var/log/nginx/access.log
                : SQL queries reviewed: SELECT * FROM users WHERE email = '...'
    
    2024-01-16 : Vulnerability patched
                : Code fix deployed: git commit -m "Fix: SQL injection"
                : Prepared statements implemented
    
    2024-01-17 : Post-mortem completed
                : Report sent to: ciso@company.com, cto@company.com
                : Documentation updated: https://wiki.internal/incidents/2024-001
```

## Test Suite 13: Requirement Diagram with Complex Content

### 13.1 System Requirements Specification

```mermaid
requirementDiagram
    requirement api_gateway {
        id: 1
        text: API Gateway must support HTTPS only
        risk: high
        verifymethod: test
    }
    
    requirement rate_limiting {
        id: 2
        text: Implement rate limiting: 1000 req/hour per user@email.com
        risk: medium
        verifymethod: analysis
    }
    
    requirement oauth_support {
        id: 3
        text: Support OAuth2: https://oauth.provider.com
        risk: low
        verifymethod: demonstration
    }
    
    requirement data_encryption {
        id: 4
        text: Encrypt PII data with AES-256: $ENCRYPTION_KEY
        risk: high
        verifymethod: inspection
    }
    
    functionalRequirement performance {
        id: 5
        text: Handle >10,000 req/min @ 99.9% uptime
    }
    
    performanceRequirement response_time {
        id: 6
        text: API response <200ms for 95% of requests
    }
    
    interfaceRequirement rest_api {
        id: 7
        text: RESTful API: GET|POST|PUT|DELETE https://api.example.com/*
    }
    
    element api_server {
        type: system
        docref: https://docs.api.example.com/architecture
    }
    
    element database {
        type: database
        docref: postgres://documentation.internal/schema
    }
    
    api_server - satisfies -> api_gateway
    api_server - satisfies -> rate_limiting
    api_server - satisfies -> oauth_support
    database - satisfies -> data_encryption
    api_gateway - contains -> performance
    performance - contains -> response_time
    api_gateway - contains -> rest_api
```

## Test Suite 14: Block Diagram with Edge Cases

### 14.1 Nested Architecture Components

```mermaid
block-beta
    columns 3
    
    Frontend["**Frontend**<br/>URL: https://app.example.com<br/>Framework: React 18.0<br/>Contact: frontend@team.com"]:3
    
    space
    API["**API Layer**<br/>https://api.example.com/v2<br/>Rate: 10k req/min<br/>Auth: JWT|OAuth2"]
    space
    
    Services["**Microservices**"]:3
    
    Auth["Auth Service<br/>https://auth.internal<br/>admin@auth.team"]:1
    User["User Service<br/>https://user.internal<br/>user@service.team"]:1
    Payment["Payment Service<br/>https://payment.internal<br/>billing@company.com"]:1
    
    Database[("**Database Cluster**<br/>postgres://master:5432<br/>Replicas: 3<br/>Backup: s3://backups")]:3
    
    Frontend --> API
    API --> Auth
    API --> User
    API --> Payment
    Auth --> Database
    User --> Database
    Payment --> Database
```

## Test Suite 15: Ultimate Stress Test - Everything Combined

### 15.1 The Kitchen Sink Diagram

```mermaid
graph TB
    subgraph "🚀 Ultimate Complexity Test"
        NODE1["`**Node with EVERYTHING**
        # Header becomes bold
        ## Subheader becomes italic
        ### Triple header becomes bold-italic
        
        **URLs & Emails:**
        - API: https://api.example.com/v2/users?filter=active&limit=100
        - Webhook: https://webhooks.app.com/events/user.created
        - Admin: super-admin@company.com
        - Support: help@support.zendesk.com
        
        **Special Characters:**
        * Price: $1,299.99 (25% off!)
        + Tax: $129.99 @ 10% rate
        - Discount: -$324.99
        1. First item with https://link.com
        2. Second item with user@email.com
        
        **Code Blocks with URLs:**
        <code>curl -X POST https://api.example.com/auth \
          -H "Authorization: Bearer $TOKEN" \
          -d '{"email": "user@test.com", "password": "p@$$w0rd!"}'</code>
        
        <code>postgres://user:pass@localhost:5432/db?ssl=true&timeout=30</code>
        
        <code>{"webhook": "https://my.app/hook", "events": ["user.*", "order.*"]}</code>
        
        **File Paths:**
        /etc/nginx/sites-enabled/api.conf
        C:\\Program Files\\Application\\config.json
        ~/Documents/project/src/**/*.ts
        
        **HTML & Tables:**
        Name | Email | Status | Action
        John | john@example.com | Active | <a href='https://admin.app/users/123'>Edit</a>
        Jane | jane@example.com | Pending | <a href='mailto:jane@example.com'>Contact</a>
        
        **Formatted Text:**
        <b>Bold text</b> and <i>italic text</i>
        <u>Underlined text</u> and <s>strikethrough text</s>
        <blockquote>This is a quote with an email: quote@author.com</blockquote>
        
        **Scripts & HTML Tags:**
        <script>console.log('https://xss.test');</script>
        <div class="container" data-url="https://data.source.com">Content</div>
        <!-- Comment with URL: https://comment.url.com -->
        
        **Edge Cases:**
        Pipe character: value1 | value2 | value3
        Quotes in attributes: class="my-class" id='my-id'
        Brackets: [text] (parentheses) {braces} <angles>
        Math: 2 + 2 = 4, 10 * 5 = 50, 100 / 4 = 25
        Symbols: & % ! ? : ; @ # $ ^ * ~ ` _ = \
        Unicode: © ® ™ € £ ¥ § ¶ † ‡ • … ° ±
        `"]
    end
    
    NODE1 --> NODE2["`**Connected Node**
    This node connects to the complex one above
    It also has a URL: https://connected.node.com
    And an email: node2@example.com`"]
```

## Summary

This comprehensive test suite covers:

1. ✅ **All 10 validation rules** from Mermaid Rules.md
2. ✅ **Multiple diagram types**: flowchart, state, sequence, class, ER, gantt, pie, git, mindmap, journey, quadrant, timeline, requirement, block
3. ✅ **Complex nested structures**: Subgraphs, nested states, complex formatting
4. ✅ **Edge cases**: Special characters in code blocks, URLs in various contexts, complex HTML
5. ✅ **Real-world scenarios**: API documentation, system architecture, database schemas
6. ✅ **Stress testing**: The "Kitchen Sink" diagram with everything combined

Each test is designed to push the limits of the Mermaid parser and verify that our preprocessing rules handle all edge cases correctly. The MCP server should now handle all of these without errors!

---

**Testing Instructions:**
1. Use the mcp-mermaid tool with any of these diagrams
2. The preprocessor will automatically apply all rules
3. The output should render without parse errors
4. All special characters, URLs, and formatting should display correctly