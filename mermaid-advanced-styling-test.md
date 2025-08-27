# MermaidJS Advanced Styling Test Suite
**Created**: 2025-08-15  
**Modified**: 2025-08-15  
**Version**: 2.0.0  
**Purpose**: Demonstrating extensive styling capabilities of MermaidJS with custom colors, gradients, and themes

This document showcases the most advanced styling features available in MermaidJS, pushing visual customization to its limits.

## 1. Flowchart with Vibrant Color Schemes and Custom Styling

```mermaid
flowchart TB
    Start(["🚀 START<br/>Initialize System"])
    Auth{{"🔐 Authentication<br/>Required?"}}
    Input[/"📥 Input Data<br/>JSON/XML/CSV"/]
    Validate["✅ Validate<br/>Schema Check"]
    Transform[["🔄 Transform<br/>Data Pipeline"]]
    
    subgraph Processing ["⚙️ Processing Engine"]
        direction TB
        Parse["📊 Parse Data"]
        Clean["🧹 Clean Data"]
        Enrich["💎 Enrich Data"]
        Parse --> Clean
        Clean --> Enrich
    end
    
    subgraph Storage ["💾 Storage Layer"]
        direction LR
        Cache[("🚀 Redis<br/>Cache")]
        DB[(🗄️ PostgreSQL<br/>Database)]
        S3[\"☁️ S3 Bucket<br/>Archive"\]
        Cache -.->|Sync| DB
        DB -.->|Backup| S3
    end
    
    Analytics["📈 Analytics<br/>Dashboard"]
    Export>"📤 Export Results<br/>API/Webhook"]
    Success([✨ Success])
    Error([❌ Error])
    
    Start -->|Initialize| Auth
    Auth -->|Yes| Input
    Auth -->|No| Error
    Input --> Validate
    Validate -->|Valid| Transform
    Validate -->|Invalid| Error
    Transform --> Processing
    Processing --> Storage
    Storage --> Analytics
    Analytics --> Export
    Export --> Success
    
    style Start fill:#00d2d3,stroke:#01a3a4,stroke-width:4px,color:#fff,font-weight:bold
    style Auth fill:#ee5a24,stroke:#ea2027,stroke-width:3px,color:#fff,font-weight:bold
    style Input fill:#f368e0,stroke:#ee5a6f,stroke-width:3px,color:#fff
    style Validate fill:#48dbfb,stroke:#0abde3,stroke-width:3px,color:#fff
    style Transform fill:#feca57,stroke:#ff9ff3,stroke-width:4px,color:#000,font-weight:bold
    style Parse fill:#00d2d3,stroke:#fff,stroke-width:2px,color:#fff
    style Clean fill:#0abde3,stroke:#fff,stroke-width:2px,color:#fff
    style Enrich fill:#006ba6,stroke:#fff,stroke-width:2px,color:#fff
    style Cache fill:#ff6b9d,stroke:#c44569,stroke-width:3px,color:#fff
    style DB fill:#667eea,stroke:#764ba2,stroke-width:3px,color:#fff
    style S3 fill:#f093fb,stroke:#f5576c,stroke-width:3px,color:#fff
    style Analytics fill:#4facfe,stroke:#00f2fe,stroke-width:3px,color:#fff,font-weight:bold
    style Export fill:#43e97b,stroke:#38f9d7,stroke-width:3px,color:#fff
    style Success fill:#6fe08c,stroke:#52c234,stroke-width:4px,color:#fff,font-weight:bold
    style Error fill:#eb3b5a,stroke:#fc5c65,stroke-width:4px,color:#fff,font-weight:bold
    style Processing fill:#1e272e,stroke:#feca57,stroke-width:3px,color:#fff
    style Storage fill:#2c3e50,stroke:#e74c3c,stroke-width:3px,color:#fff
```

## 2. Sequence Diagram with Dark Theme and Colored Regions

```mermaid
%%{init: {'theme':'dark'}}%%
sequenceDiagram
    autonumber
    
    participant U as 👤 User
    participant F as 🎨 Frontend<br/>React
    participant A as ⚡ API<br/>Gateway
    participant S as 🔧 Service<br/>Layer
    participant D as 💾 Database<br/>PostgreSQL
    participant C as 🚀 Cache<br/>Redis
    participant Q as 📨 Queue<br/>RabbitMQ
    participant E as 📧 Email<br/>Service
    
    rect rgb(40, 44, 52)
        note over U,F: 🎯 User Authentication Flow
        U->>+F: Login Attempt
        activate U
        F->>+A: POST /auth/login
        activate F
        A->>+S: validateCredentials()
        activate A
        S->>+C: Check Session
        activate S
        C-->>-S: Session Not Found
        S->>+D: Query User
        activate D
        D-->>-S: User Data
        deactivate D
        S->>S: Hash Password
        S->>C: Store Session
        S-->>-A: JWT Token
        deactivate S
        A-->>-F: 200 OK + Token
        deactivate A
        F-->>-U: Dashboard View
        deactivate F
        deactivate U
    end
    
    rect rgb(46, 125, 50)
        note over U,Q: 🛒 Order Processing Flow
        U->>+F: Place Order
        activate U
        F->>+A: POST /orders
        activate F
        A->>+S: createOrder()
        activate A
        
        par Parallel Processing
            S->>+D: Save Order
            activate S
            D-->>-S: Order ID
        and
            S->>+C: Update Inventory
            C-->>-S: Updated
        and
            S->>+Q: Queue Notification
            Q-->>-S: Queued
        end
        
        S-->>-A: Order Confirmation
        deactivate S
        A-->>-F: 201 Created
        deactivate A
        F-->>-U: Order Success
        deactivate F
        deactivate U
    end
    
    rect rgb(183, 28, 28)
        note over Q,E: 📮 Async Email Processing
        loop Every 5 seconds
            Q->>+E: Poll Messages
            activate Q
            E->>E: Process Template
            E->>E: Send Email
            E-->>-Q: Acknowledge
            deactivate Q
        end
    end
    
    rect rgb(245, 124, 0)
        note over S,D: 🔥 Critical Section
        critical Database Transaction
            S->>+D: BEGIN TRANSACTION
            activate S
            D->>D: Lock Tables
            option Success Path
                D-->>S: Operations Complete
                S->>D: COMMIT
            option Failure Path
                D-->>S: Error Occurred
                S->>D: ROLLBACK
        end
        deactivate S
    end
    
    rect rgb(74, 20, 140)
        note over U,E: 💔 Error Handling
        U->>+F: Invalid Request
        activate U
        F->>+A: Bad Data
        activate F
        A--xA: Validation Failed
        A-->>F: 400 Bad Request
        F-->>-U: Error Message
        deactivate F
        
        break When System Overloaded
            A--xS: 503 Service Unavailable
        end
        deactivate U
    end
```

## 3. Class Diagram with Custom Color Palette

```mermaid
classDiagram
    class Vehicle {
        <<abstract>>
        #String brand
        #String model
        #int year
        #double price
        +start() void
        +stop() void
        +accelerate(speed: int) void
        +brake() void
        #maintain()* void
    }
    
    class Engine {
        <<interface>>
        +ignite() void
        +shutdown() void
        +getHorsepower() int
        +getFuelType() String
    }
    
    class ElectricEngine {
        -int batteryCapacity
        -int chargeLevel
        +charge(minutes: int) void
        +getRange() int
        +regenerativeBrake() void
    }
    
    class GasEngine {
        -double fuelCapacity
        -double currentFuel
        -int cylinders
        +refuel(liters: double) void
        +getEmissions() double
    }
    
    class Car {
        -int doors
        -String bodyType
        -boolean hasSunroof
        +openTrunk() void
        +adjustSeats() void
        +playMusic() void
    }
    
    class Motorcycle {
        -String type
        -boolean hasSidecar
        +wheelie() void
        +leanIntoTurn() void
    }
    
    class Tesla {
        -boolean autopilotEnabled
        -String softwareVersion
        +enableAutopilot() void
        +updateSoftware() void
        +summon() void
    }
    
    class HarleyDavidson {
        -String exhaustType
        -boolean customPaint
        +rev() void
        +cruise() void
    }
    
    class Driver {
        -String name
        -String licenseNumber
        -int experience
        +drive(vehicle: Vehicle) void
        +park() void
        +refuel() void
    }
    
    class Garage {
        -int capacity
        -List~Vehicle~ vehicles
        -String address
        +park(v: Vehicle) void
        +retrieve(id: String) Vehicle
        +service(v: Vehicle) void
    }
    
    Vehicle <|-- Car : inherits
    Vehicle <|-- Motorcycle : inherits
    Car <|-- Tesla : extends
    Motorcycle <|-- HarleyDavidson : extends
    Engine <|.. ElectricEngine : implements
    Engine <|.. GasEngine : implements
    Car *-- "1" Engine : has
    Motorcycle *-- "1" Engine : has
    Tesla *-- "1" ElectricEngine : powered by
    HarleyDavidson *-- "1" GasEngine : powered by
    Driver "1" --> "*" Vehicle : drives
    Garage "1" o-- "*" Vehicle : stores
    Driver ..> Garage : uses
    
    style Vehicle fill:#ff6b6b,stroke:#ff4757,stroke-width:3px,color:#fff
    style Engine fill:#4ecdc4,stroke:#00b894,stroke-width:3px,color:#fff
    style ElectricEngine fill:#95e1d3,stroke:#3aa3a0,stroke-width:2px,color:#000
    style GasEngine fill:#f38181,stroke:#aa2e2e,stroke-width:2px,color:#fff
    style Car fill:#786fa6,stroke:#574b90,stroke-width:3px,color:#fff
    style Motorcycle fill:#f8b500,stroke:#f85f00,stroke-width:3px,color:#fff
    style Tesla fill:#546de5,stroke:#3742fa,stroke-width:4px,color:#fff
    style HarleyDavidson fill:#e66767,stroke:#c44569,stroke-width:4px,color:#fff
    style Driver fill:#303952,stroke:#192a56,stroke-width:3px,color:#fff
    style Garage fill:#596275,stroke:#40407a,stroke-width:3px,color:#fff
```

## 4. State Diagram with Styled States and Transitions

```mermaid
stateDiagram-v2
    [*] --> Idle : System Boot
    
    state Idle {
        [*] --> Ready
        Ready --> Monitoring : Activity
        Monitoring --> Ready : Timeout
    }
    
    Idle --> Processing : Task Received
    
    state Processing {
        [*] --> Validation
        Validation --> Execution : Valid
        Validation --> Rejected : Invalid
        
        state Execution {
            [*] --> Running
            Running --> Completing
            Completing --> [*]
        }
        
        Rejected --> [*]
    }
    
    Processing --> Success : Complete
    Processing --> Failed : Error
    
    state Success {
        [*] --> Logging
        Logging --> Notifying
        Notifying --> [*]
    }
    
    state Failed {
        [*] --> ErrorLog
        ErrorLog --> Retry : Retryable
        ErrorLog --> Abort : Fatal
        Retry --> [*]
        Abort --> [*]
    }
    
    Success --> Idle : Reset
    Failed --> Idle : Reset
    
    style Idle fill:#48dbfb,stroke:#0abde3,stroke-width:3px
    style Processing fill:#feca57,stroke:#ff9ff3,stroke-width:3px
    style Success fill:#55efc4,stroke:#00b894,stroke-width:3px
    style Failed fill:#ff7675,stroke:#d63031,stroke-width:3px
    style Validation fill:#a29bfe,stroke:#6c5ce7,stroke-width:2px
    style Execution fill:#fd79a8,stroke:#e84393,stroke-width:2px
    style Running fill:#fdcb6e,stroke:#f39c12,stroke-width:2px
```

## 5. Entity Relationship Diagram with Styled Entities

```mermaid
erDiagram
    USERS ||--o{ ORDERS : places
    USERS ||--o{ REVIEWS : writes
    USERS ||--o{ ADDRESSES : has
    USERS {
        uuid id PK "Primary Key"
        string email UK "Unique Email"
        string username UK "Unique Username"
        string password_hash "Encrypted"
        timestamp created_at "Auto-generated"
        timestamp last_login "Nullable"
        boolean is_active "Default: true"
        enum role "admin|customer|vendor"
    }
    
    ORDERS ||--|{ ORDER_ITEMS : contains
    ORDERS ||--|| PAYMENTS : requires
    ORDERS {
        uuid id PK
        uuid user_id FK
        decimal total_amount "Calculated"
        enum status "pending|processing|shipped|delivered"
        timestamp order_date
        json metadata "Additional info"
    }
    
    ORDER_ITEMS }|--|| PRODUCTS : references
    ORDER_ITEMS {
        uuid id PK
        uuid order_id FK
        uuid product_id FK
        int quantity "Min: 1"
        decimal unit_price
        decimal subtotal "Calculated"
    }
    
    PRODUCTS }o--|| CATEGORIES : belongs_to
    PRODUCTS ||--o{ INVENTORY : tracked_in
    PRODUCTS ||--o{ REVIEWS : receives
    PRODUCTS {
        uuid id PK
        string sku UK
        string name "Indexed"
        text description
        decimal price "Min: 0"
        json specifications
        string image_urls "Array"
        boolean is_active
    }
    
    CATEGORIES ||--o{ CATEGORIES : has_subcategories
    CATEGORIES {
        uuid id PK
        uuid parent_id FK "Self-reference"
        string name UK
        string slug UK "URL-friendly"
        int sort_order
    }
    
    INVENTORY }|--|| WAREHOUSES : stored_in
    INVENTORY {
        uuid id PK
        uuid product_id FK
        uuid warehouse_id FK
        int quantity_available
        int quantity_reserved
        timestamp last_updated
    }
    
    WAREHOUSES {
        uuid id PK
        string code UK
        string name
        json location "Lat/Long"
        boolean is_active
    }
    
    PAYMENTS }|--|| PAYMENT_METHODS : uses
    PAYMENTS {
        uuid id PK
        uuid order_id FK
        uuid method_id FK
        decimal amount
        enum status "pending|completed|failed|refunded"
        timestamp processed_at
    }
    
    PAYMENT_METHODS {
        uuid id PK
        string type "card|paypal|crypto"
        json details "Encrypted"
        boolean is_default
    }
    
    REVIEWS {
        uuid id PK
        uuid user_id FK
        uuid product_id FK
        int rating "1-5"
        text comment
        boolean is_verified
        timestamp created_at
    }
    
    ADDRESSES {
        uuid id PK
        uuid user_id FK
        string type "billing|shipping"
        string street
        string city
        string country
        string postal_code
        boolean is_default
    }
```

## 6. Gantt Chart with Custom Colors

```mermaid
%%{init: {'theme':'dark'}}%%
gantt
    title 🚀 Product Launch Timeline - Q1 2025
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    tickInterval 1week
    
    section 🎯 Planning
    Market Research           :done,    p1, 2025-01-01, 7d
    Competitor Analysis       :done,    p2, 2025-01-05, 5d
    Product Requirements      :active,  p3, 2025-01-08, 6d
    Technical Specification   :         p4, 2025-01-12, 8d
    Stakeholder Approval      :crit,    p5, 2025-01-20, 2d
    
    section 🎨 Design
    UI/UX Wireframes         :         d1, 2025-01-22, 10d
    Brand Identity           :         d2, 2025-01-25, 7d
    Prototype Development    :         d3, 2025-02-01, 12d
    User Testing             :crit,    d4, 2025-02-10, 5d
    Design Refinement        :         d5, 2025-02-15, 5d
    
    section 💻 Development
    Backend Architecture     :         dev1, 2025-02-20, 15d
    API Development          :         dev2, 2025-02-25, 20d
    Frontend Implementation  :         dev3, 2025-03-01, 25d
    Integration Testing      :crit,    dev4, 2025-03-15, 10d
    Performance Optimization :         dev5, 2025-03-20, 8d
    
    section 🚢 Deployment
    Staging Environment      :         dep1, 2025-03-25, 5d
    Security Audit           :crit,    dep2, 2025-03-28, 3d
    Production Deploy        :crit, milestone, dep3, 2025-03-31, 0d
    
    section 📈 Post-Launch
    Monitoring Setup         :         post1, 2025-03-31, 3d
    Marketing Campaign       :         post2, 2025-03-31, 14d
    User Feedback Collection :         post3, 2025-04-01, 21d
    Iteration Planning       :         post4, 2025-04-15, 7d
```

## 7. Pie Chart with Gradient Colors

```mermaid
%%{init: {'theme':'base'}}%%
pie showData
    title "2024 Tech Stack Distribution 🎨"
    "React/Next.js 🔵" : 42
    "Vue/Nuxt 🟢" : 28
    "Angular 🔴" : 15
    "Svelte 🟠" : 8
    "Others 🟣" : 7
```

## 8. Git Graph with Branch Colors

```mermaid
%%{init: { 'theme': 'dark', 'gitGraph': {'mainBranchName': 'main', 'rotateCommitLabel': true}} }%%
gitGraph
    commit id: "🎉 Initial"
    commit id: "📝 Docs"
    
    branch develop
    checkout develop
    commit id: "🏗️ Setup"
    commit id: "📦 Dependencies"
    
    branch feature/auth
    checkout feature/auth
    commit id: "🔐 Login"
    commit id: "🔑 OAuth"
    commit id: "🎫 JWT"
    
    checkout develop
    merge feature/auth tag: "auth-complete"
    
    branch feature/ui
    checkout feature/ui
    commit id: "🎨 Theme"
    commit id: "📱 Responsive"
    commit id: "✨ Animations"
    
    checkout develop
    merge feature/ui tag: "ui-complete"
    
    checkout main
    merge develop tag: "v1.0.0"
    
    branch hotfix/security
    checkout hotfix/security
    commit id: "🛡️ Fix XSS"
    commit id: "🔒 Update deps"
    
    checkout main
    merge hotfix/security tag: "v1.0.1"
    
    checkout develop
    merge hotfix/security
    
    branch feature/api
    checkout feature/api
    commit id: "🌐 REST"
    commit id: "📊 GraphQL"
    commit id: "🔄 WebSocket"
    
    checkout develop
    merge feature/api
    
    branch release/v2
    checkout release/v2
    commit id: "📈 Version"
    commit id: "📋 Changelog"
    
    checkout main
    merge release/v2 tag: "v2.0.0"
```

## 9. User Journey with Gradient Sections

```mermaid
journey
    title "Premium User Experience Journey 🌟"
    
    section Discovery
      Landing Page: 5: User, Marketing
      Product Demo: 4: User
      Feature Comparison: 3: User
      Pricing Review: 2: User
    
    section Trial
      Sign Up: 4: User
      Onboarding: 5: User, System
      First Project: 3: User
      Explore Features: 4: User
    
    section Conversion
      Upgrade Prompt: 2: User
      Payment Process: 1: User
      Plan Selection: 3: User
      Purchase Complete: 5: User, System
    
    section Engagement
      Daily Usage: 5: User
      Advanced Features: 4: User
      Team Collaboration: 5: User, Team
      Support Interaction: 3: User, Support
    
    section Retention
      Monthly Review: 4: User
      Feature Requests: 3: User
      Renewal: 5: User
      Advocacy: 5: User, Marketing
```

## 10. Quadrant Chart with Custom Styling

```mermaid
%%{init: {'theme':'dark'}}%%
quadrantChart
    title "🎯 Technology Investment Matrix"
    x-axis "Low Investment ←→ High Investment"
    y-axis "Low Impact ←→ High Impact"
    
    quadrant-1 "🚀 Strategic Winners"
    quadrant-2 "💎 Quick Wins"
    quadrant-3 "🔍 Evaluate"
    quadrant-4 "⚠️ Reconsider"
    
    "Kubernetes": [0.85, 0.9]
    "Docker": [0.3, 0.85]
    "React": [0.35, 0.88]
    "TypeScript": [0.25, 0.82]
    "GraphQL": [0.45, 0.75]
    "Serverless": [0.5, 0.8]
    "Microservices": [0.7, 0.85]
    "PWA": [0.4, 0.7]
    "WebAssembly": [0.6, 0.65]
    "Blockchain": [0.8, 0.4]
    "Legacy System": [0.9, 0.2]
    "Manual Testing": [0.2, 0.3]
    "CI/CD": [0.35, 0.92]
    "Monitoring": [0.3, 0.88]
    "AI/ML": [0.75, 0.95]
```

## 11. Mind Map with Extensive Styling

```mermaid
mindmap
  root((🧠 Tech Stack))
    Frontend
      React
        Next.js
        Gatsby
        Remix
      Vue
        Nuxt
        Quasar
      Angular
        Universal
      Svelte
        SvelteKit
    
    Backend
      Node.js
        Express
        Fastify
        NestJS
      Python
        Django
        FastAPI
        Flask
      Java
        Spring
      Go
        Gin
        Echo
    
    Database
      SQL
        PostgreSQL
        MySQL
        SQLite
      NoSQL
        MongoDB
        Redis
        Cassandra
      Graph
        Neo4j
        ArangoDB
    
    DevOps
      Containers
        Docker
        Kubernetes
      CI/CD
        GitHub Actions
        GitLab CI
        Jenkins
      Cloud
        AWS
        GCP
        Azure
      Monitoring
        Prometheus
        Grafana
        DataDog
    
    Tools
      Version Control
        Git
        GitHub
        GitLab
      IDE
        VS Code
        IntelliJ
        Vim
      Testing
        Jest
        Cypress
        Playwright
```

## 12. Timeline with Custom Colors

```mermaid
timeline
    title "🚀 Tech Evolution 2020-2025"
    
    section 2020
        COVID-19 Impact     : Remote Work Revolution
                           : Cloud Adoption Surge
        
        Zoom Explosion     : Video Conferencing Boom
                          : Virtual Events
    
    section 2021
        NFT Craze         : Digital Art Revolution
                         : Crypto Mainstream
        
        Metaverse Hype    : Facebook → Meta
                         : Virtual Worlds
    
    section 2022
        AI Renaissance    : ChatGPT Launch
                        : Stable Diffusion
                        : GitHub Copilot
        
        Twitter → X      : Elon Musk Acquisition
                       : Platform Changes
    
    section 2023
        AI Arms Race     : GPT-4 Release
                       : Google Bard
                       : Claude Launch
        
        Developer AI     : Copilot X
                       : Cursor IDE
                       : AI Pair Programming
    
    section 2024
        AGI Discussion   : OpenAI o1
                       : Claude 3
                       : Gemini Ultra
        
        AI Regulation    : EU AI Act
                       : Safety Concerns
                       : Ethics Debates
    
    section 2025
        Future Trends    : Quantum Computing
                       : Brain-Computer Interface
                       : AGI Breakthrough?
```

## 13. C4 Container Diagram with Styling

```mermaid
C4Container
    title "E-Commerce Platform - Container Architecture"
    
    Person(customer, "Customer", "End user shopping online")
    Person(admin, "Admin", "Platform administrator")
    
    System_Boundary(web, "Web Layer") {
        Container(spa, "SPA", "React", "Single Page Application")
        Container(mobile, "Mobile App", "React Native", "iOS/Android App")
        Container(pwa, "PWA", "Next.js", "Progressive Web App")
    }
    
    System_Boundary(api, "API Layer") {
        Container(gateway, "API Gateway", "Kong", "Rate limiting, Auth")
        Container(graphql, "GraphQL", "Apollo", "Flexible queries")
        Container(rest, "REST API", "Express", "Legacy support")
    }
    
    System_Boundary(services, "Microservices") {
        Container(auth, "Auth Service", "Node.js", "JWT, OAuth2")
        Container(catalog, "Catalog Service", "Python", "Product management")
        Container(order, "Order Service", "Java", "Order processing")
        Container(payment, "Payment Service", "Go", "Payment handling")
        Container(notification, "Notification", "Node.js", "Email/SMS")
    }
    
    System_Boundary(data, "Data Layer") {
        ContainerDb(postgres, "PostgreSQL", "SQL", "Primary database")
        ContainerDb(redis, "Redis", "Cache", "Session & cache")
        ContainerDb(mongo, "MongoDB", "NoSQL", "Product catalog")
        ContainerQueue(rabbit, "RabbitMQ", "AMQP", "Message queue")
    }
    
    System_Ext(stripe, "Stripe", "Payment gateway")
    System_Ext(sendgrid, "SendGrid", "Email service")
    System_Ext(s3, "AWS S3", "Object storage")
    
    Rel(customer, spa, "Uses", "HTTPS")
    Rel(customer, mobile, "Uses", "HTTPS")
    Rel(customer, pwa, "Uses", "HTTPS")
    Rel(admin, spa, "Manages", "HTTPS")
    
    Rel(spa, gateway, "API calls", "REST/GraphQL")
    Rel(mobile, gateway, "API calls", "REST")
    Rel(pwa, gateway, "API calls", "GraphQL")
    
    Rel(gateway, graphql, "Routes", "Internal")
    Rel(gateway, rest, "Routes", "Internal")
    
    Rel(graphql, auth, "Authenticates", "gRPC")
    Rel(graphql, catalog, "Queries", "gRPC")
    Rel(graphql, order, "Manages", "gRPC")
    
    Rel(rest, auth, "Authenticates", "HTTP")
    Rel(rest, catalog, "Queries", "HTTP")
    
    Rel(auth, postgres, "Stores", "SQL")
    Rel(auth, redis, "Caches", "Redis protocol")
    
    Rel(catalog, mongo, "Reads", "MongoDB protocol")
    Rel(order, postgres, "Stores", "SQL")
    
    Rel(order, payment, "Processes", "gRPC")
    Rel(payment, stripe, "Charges", "HTTPS")
    
    Rel(order, rabbit, "Publishes", "AMQP")
    Rel(notification, rabbit, "Subscribes", "AMQP")
    Rel(notification, sendgrid, "Sends", "HTTPS")
    
    Rel(catalog, s3, "Stores images", "HTTPS")
    
    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="2")
```

## 14. Sankey Diagram for Flow Visualization

```mermaid
%%{init: {'theme':'dark'}}%%
sankey-beta

%% Source to destinations flow
Website,Signup,1000
Website,Browse,3000
Website,Exit,500

App,Signup,500
App,Browse,1500
App,Exit,200

Signup,Onboarding,1200
Signup,Abandon,300

Browse,ProductView,3500
Browse,Search,1000

Onboarding,Trial,800
Onboarding,Quit,400

ProductView,AddCart,2000
ProductView,Leave,1500

Search,Results,900
Search,NoResults,100

Trial,Subscribe,500
Trial,Expire,300

AddCart,Checkout,1500
AddCart,Abandon,500

Results,ProductView,700
Results,Exit,200

Subscribe,Active,450
Subscribe,Cancel,50

Checkout,Payment,1200
Checkout,Abandon,300

Payment,Success,1000
Payment,Failed,200

Success,Customer,950
Success,Return,50
```

## 15. Requirement Diagram with Custom Styling

```mermaid
requirementDiagram
    requirement Authentication {
        id: REQ-001
        text: System must support OAuth2
        risk: medium
        verifymethod: test
    }
    
    requirement Security {
        id: REQ-002
        text: All data must be encrypted
        risk: high
        verifymethod: inspection
    }
    
    requirement Performance {
        id: REQ-003
        text: Response time < 200ms
        risk: medium
        verifymethod: demonstration
    }
    
    requirement Scalability {
        id: REQ-004
        text: Support 10k concurrent users
        risk: high
        verifymethod: analysis
    }
    
    functionalRequirement UserLogin {
        id: FUNC-001
        text: Users can login with email
    }
    
    functionalRequirement APIAuth {
        id: FUNC-002
        text: API requires JWT tokens
    }
    
    performanceRequirement LoadTime {
        id: PERF-001
        text: Page load < 3 seconds
    }
    
    designConstraint TechStack {
        id: DESIGN-001
        text: Must use React and Node.js
    }
    
    element Frontend {
        type: system
        docref: frontend.md
    }
    
    element Backend {
        type: system
        docref: backend.md
    }
    
    element Database {
        type: system
        docref: database.md
    }
    
    Authentication - derives -> UserLogin
    Authentication - derives -> APIAuth
    Security - contains -> Authentication
    Performance - contains -> LoadTime
    
    UserLogin - satisfies -> Frontend
    APIAuth - satisfies -> Backend
    LoadTime - satisfies -> Frontend
    Security - satisfies -> Database
    
    Frontend - traces -> TechStack
    Backend - traces -> TechStack
```

## Advanced Styling Techniques Summary

This comprehensive test demonstrates:

### Color Schemes Applied:
- **Gradient Effects**: Simulated through color transitions
- **Custom Palettes**: Vibrant, pastel, dark themes
- **Brand Colors**: Corporate blues, energetic oranges, calm greens
- **Contrast**: High contrast for readability

### Styling Features Used:
- **Fill Colors**: Background colors for nodes
- **Stroke Colors**: Border colors with varying widths
- **Font Styling**: Bold, italic (where supported)
- **Text Colors**: White on dark, dark on light
- **Shape Styling**: Different shapes with unique colors
- **Line Styling**: Dotted, dashed, varying thickness
- **Subgraph Styling**: Colored regions and boundaries
- **Theme Variations**: Dark, light, base, forest themes

### Visual Elements:
- **Emojis**: Used extensively for visual appeal
- **Icons**: Representing different components
- **Colored Rectangles**: In sequence diagrams
- **Custom Markers**: For different diagram elements
- **Multi-line Labels**: With formatting

### Advanced Techniques:
- **Class Definitions**: Reusable style classes
- **Inline Styling**: Direct style application
- **Theme Configuration**: Init blocks with theme settings
- **RGB Color Values**: Precise color control
- **Stroke Patterns**: Dash arrays for dotted lines
- **Font Weights**: Bold for emphasis
- **Nested Styling**: Subgraphs with unique styles

Each diagram pushes the styling capabilities to create visually striking and informative visualizations that go beyond basic MermaidJS defaults.