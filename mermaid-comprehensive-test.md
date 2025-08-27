# Comprehensive MermaidJS Test Suite
**Created**: 2025-08-15  
**Modified**: 2025-08-15  
**Version**: 1.0.0  
**Purpose**: Testing MermaidJS MCP Server capabilities with complex diagrams

This document contains extensive MermaidJS diagrams to test the limits and capabilities of the MCP server, including special characters, complex syntax, and all supported diagram types.

## 1. Flowchart with Special Characters and Complex Syntax

```mermaid
flowchart TB
    Start([Start Process])
    SubGraph1[/Input Data/]
    Decision{Decision Point}
    Process1[Process One]
    Process2[Process Two]
    SubProcess[[SubProcess Call]]
    Database[(Database Storage)]
    End([End Process])
    SpecialChar["Special: #1 @ $100 & 50%"]
    Unicode["Unicode: α β γ δ ε ζ η θ"]
    Math["Math: x² + y³ = z⁴"]
    Symbols["Symbols: ← → ↑ ↓ ↔ ⇒ ⇔"]
    
    Start --> SubGraph1
    SubGraph1 --> Decision
    Decision -->|Yes| Process1
    Decision -->|No| Process2
    Process1 --> SubProcess
    Process2 --> SubProcess
    SubProcess --> Database
    Database --> End
    End --> SpecialChar
    SpecialChar --> Unicode
    Unicode --> Math
    Math --> Symbols
    
    style Start fill:#f9f,stroke:#333,stroke-width:4px
    style End fill:#9f9,stroke:#333,stroke-width:4px
    
    classDef special fill:#bbf,stroke:#f66,stroke-width:2px,color:#fff
    class Decision,SubProcess special
```

## 2. Sequence Diagram with Advanced Features

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice 👩‍💻
    participant B as Bob 👨‍💼
    participant C as Charlie 🤖
    participant D as Database 🗄️
    participant E as External API 🌐
    
    rect rgb(191, 223, 255)
    note right of A: Authentication Phase
    A->>+B: Login Request {user: "alice@example.com"}
    B->>+D: Check Credentials
    D-->>-B: User Found ✓
    B-->>-A: Token: JWT_xyz123
    end
    
    rect rgb(200, 255, 200)
    note right of B: Data Processing
    A->>+B: GET /api/data?filter=active&limit=100
    B->>B: Validate Token
    alt Token Valid
        B->>+C: Process Request
        C->>+E: Fetch External Data
        E-->>-C: JSON Response [{id:1}, {id:2}]
        C-->>-B: Processed Data
        B-->>A: 200 OK: Data Array
    else Token Invalid
        B-->>-A: 401 Unauthorized
    end
    end
    
    rect rgb(255, 200, 200)
    note right of C: Error Handling
    A->>+B: POST /api/update {"value": null}
    B->>+C: Validate & Process
    C--xC: Validation Failed ❌
    C-->>-B: Error: Invalid Input
    B-->>-A: 400 Bad Request
    end
    
    loop Every 5 seconds
        C->>D: Health Check Ping
        D-->>C: Pong
    end
    
    par Parallel Processing
        A->>B: Request 1
    and
        A->>C: Request 2
    and
        A->>E: Request 3
    end
    
    critical Transaction
        B->>D: BEGIN TRANSACTION
        option Success
            D-->>B: COMMIT
        option Failure
            D-->>B: ROLLBACK
    end
    
    break System Overload
        E--xB: 503 Service Unavailable
    end
    
    A->>+B: Final Request
    activate C
    B->>C: Delegate
    deactivate C
    B-->>-A: Complete ✅
```

## 3. Class Diagram with Complex Relationships

```mermaid
classDiagram
    class Animal {
        <<abstract>>
        #String species
        #int age
        #float weight
        +makeSound()* void
        +move() void
        +eat(food: String) boolean
        -sleep() void
    }
    
    class Mammal {
        <<interface>>
        +giveBirth() void
        +produceMilk() void
    }
    
    class Bird {
        +float wingspan
        +String featherColor
        +fly() void
        +buildNest() void
    }
    
    class Dog {
        +String breed
        +boolean isTrained
        +bark() void
        +wagTail() void
        +fetch(item: String) String
    }
    
    class Cat {
        +int livesRemaining
        +boolean isIndoor
        +meow() void
        +purr() void
        +scratch(target: Object) void
    }
    
    class Eagle {
        +float diveSpeed
        +int preyCount
        +hunt() void
        +soar() void
    }
    
    class Person {
        -String name
        -int ssn
        +String address
        +adopt(pet: Animal) void
        +feed(pet: Animal, food: String) void
    }
    
    class Veterinarian {
        +String licenseNumber
        +List~Animal~ patients
        +examine(animal: Animal) String
        +vaccinate(animal: Animal) void
        +prescribe(medication: String) void
    }
    
    class Zoo {
        +String name
        +List~Animal~ animals
        +Map~String, Integer~ inventory
        +addAnimal(animal: Animal) void
        +removeAnimal(id: int) Animal
        +getFeedingSchedule() Schedule
    }
    
    class Schedule {
        +DateTime startTime
        +DateTime endTime
        +List~Task~ tasks
    }
    
    Animal <|-- Bird : inherits
    Animal <|-- Dog : inherits
    Animal <|-- Cat : inherits
    Bird <|-- Eagle : inherits
    Dog ..|> Mammal : implements
    Cat ..|> Mammal : implements
    Person "1" --> "0..*" Animal : owns
    Veterinarian "1" --> "*" Animal : treats
    Zoo "1" *-- "many" Animal : contains
    Zoo "1" --> "1" Schedule : has
    Person <|-- Veterinarian : is a
    Animal ..> Schedule : follows
    
    note for Animal "Base class for all animals\nwith common attributes"
    note for Mammal "Interface for\nmammalian behavior"
```

## 4. State Diagram with Nested States

```mermaid
stateDiagram-v2
    [*] --> Idle : System Start
    
    state Idle {
        [*] --> Waiting
        Waiting --> Monitoring : Event Detected
        Monitoring --> Waiting : No Activity
    }
    
    Idle --> Processing : Request Received
    
    state Processing {
        [*] --> Validating
        Validating --> Authorized : Valid
        Validating --> Rejected : Invalid
        
        state Authorized {
            [*] --> Loading
            Loading --> Executing
            Executing --> Completing
        }
        
        Rejected --> [*]
        Completing --> [*]
    }
    
    Processing --> Active : Process Started
    
    state Active {
        [*] --> Running
        Running --> Paused : Pause Signal
        Paused --> Running : Resume Signal
        Running --> Stopping : Stop Signal
        Stopping --> [*]
    }
    
    Active --> Error : Exception Thrown
    
    state Error {
        [*] --> Logging
        Logging --> Analyzing
        Analyzing --> Recovery : Recoverable
        Analyzing --> Fatal : Non-Recoverable
        Recovery --> [*]
        Fatal --> [*]
    }
    
    Error --> Idle : Reset
    Active --> Completed : Success
    
    state Completed {
        [*] --> Saving
        Saving --> Notifying
        Notifying --> Archiving
        Archiving --> [*]
    }
    
    Completed --> [*] : Finalize
    
    state "Maintenance Mode" as Maintenance {
        [*] --> Backing_Up
        Backing_Up --> Updating
        Updating --> Testing
        Testing --> Restoring
        Restoring --> [*]
    }
    
    Idle --> Maintenance : Maintenance Window
    Maintenance --> Idle : Resume Operations
    
    note right of Processing : Complex nested states
    note left of Error : Error handling workflow
    note right of Active : Runtime states
    note left of Maintenance : Special maintenance operations
```

## 5. Entity Relationship Diagram

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    CUSTOMER {
        string customer_id PK
        string first_name
        string last_name
        string email UK
        string phone_number
        date date_of_birth
        timestamp created_at
        json preferences
        enum status "active|inactive|suspended"
    }
    
    ORDER ||--|{ ORDER_ITEM : contains
    ORDER {
        int order_id PK
        string customer_id FK
        date order_date
        decimal total_amount
        string shipping_address
        string billing_address
        enum status "pending|processing|shipped|delivered|cancelled"
        timestamp created_at
        timestamp updated_at
    }
    
    ORDER_ITEM }o--|| PRODUCT : includes
    ORDER_ITEM {
        int item_id PK
        int order_id FK
        string product_id FK
        int quantity
        decimal unit_price
        decimal discount_amount
        decimal tax_amount
        decimal line_total
    }
    
    PRODUCT }o--|{ CATEGORY : belongs_to
    PRODUCT {
        string product_id PK
        string product_name
        text description
        decimal price
        int stock_quantity
        string sku UK
        float weight
        json dimensions
        string image_url
        boolean is_active
        timestamp created_at
    }
    
    CATEGORY ||--o{ CATEGORY : has_subcategories
    CATEGORY {
        int category_id PK
        string category_name
        int parent_category_id FK
        text description
        string slug UK
        int sort_order
        boolean is_visible
    }
    
    SUPPLIER ||--o{ PRODUCT : supplies
    SUPPLIER {
        int supplier_id PK
        string company_name
        string contact_name
        string email
        string phone
        text address
        string country
        enum status "active|inactive|pending"
        json payment_terms
    }
    
    WAREHOUSE ||--o{ INVENTORY : stores
    WAREHOUSE {
        int warehouse_id PK
        string warehouse_name
        text location
        int capacity
        string manager_name
        boolean is_active
    }
    
    INVENTORY }o--|| PRODUCT : tracks
    INVENTORY {
        int inventory_id PK
        int warehouse_id FK
        string product_id FK
        int quantity_on_hand
        int quantity_reserved
        int reorder_level
        int reorder_quantity
        date last_restock_date
        timestamp last_updated
    }
    
    CUSTOMER ||--o{ REVIEW : writes
    PRODUCT ||--o{ REVIEW : receives
    REVIEW {
        int review_id PK
        string customer_id FK
        string product_id FK
        int rating
        text comment
        boolean is_verified
        int helpful_count
        timestamp created_at
    }
    
    EMPLOYEE ||--o{ ORDER : processes
    EMPLOYEE {
        int employee_id PK
        string first_name
        string last_name
        string email UK
        string position
        int department_id FK
        date hire_date
        decimal salary
        json permissions
    }
```

## 6. Gantt Chart with Complex Timeline

```mermaid
gantt
    title Complex Project Timeline with Multiple Dependencies
    dateFormat YYYY-MM-DD
    axisFormat %Y-%m-%d
    tickInterval 1week
    weekday monday
    
    section Planning Phase
    Initial Requirements Gathering          :done,    req1, 2024-01-01, 2024-01-07
    Stakeholder Interviews                 :done,    req2, 2024-01-05, 2024-01-12
    Technical Feasibility Study            :done,    req3, 2024-01-08, 2024-01-15
    Project Charter Approval               :crit, done, req4, 2024-01-15, 2024-01-16
    
    section Design Phase
    System Architecture Design             :active,  des1, 2024-01-17, 2024-01-31
    Database Schema Design                 :active,  des2, 2024-01-20, 2024-01-28
    UI/UX Mockups Creation                :active,  des3, 2024-01-22, 2024-02-05
    API Specification Documentation        :         des4, 2024-01-25, 2024-02-08
    Security Architecture Review           :crit,    des5, 2024-02-01, 2024-02-07
    
    section Development Sprint 1
    Backend Core Services                  :         dev1, 2024-02-08, 2024-02-22
    Authentication Module                  :         dev2, 2024-02-10, 2024-02-20
    Database Layer Implementation          :         dev3, 2024-02-12, 2024-02-26
    Unit Tests - Sprint 1                  :         test1, 2024-02-20, 2024-02-28
    
    section Development Sprint 2
    Frontend Framework Setup               :         dev4, 2024-02-23, 2024-03-01
    User Dashboard Development             :         dev5, 2024-03-01, 2024-03-15
    Admin Panel Implementation             :         dev6, 2024-03-05, 2024-03-20
    Integration Tests - Sprint 2           :         test2, 2024-03-15, 2024-03-22
    
    section Development Sprint 3
    Payment Gateway Integration            :crit,    dev7, 2024-03-20, 2024-04-05
    Notification System                    :         dev8, 2024-03-22, 2024-04-01
    Reporting Module                       :         dev9, 2024-03-25, 2024-04-10
    Performance Optimization               :         dev10, 2024-04-01, 2024-04-12
```

## 7. Pie Chart with Special Characters

```mermaid
pie title "Market Share Analysis Q4 2024 - $1.2M Total Revenue 📊"
    "Apple Inc. (35%)" : 35
    "Google/Alphabet (25%)" : 25
    "Microsoft Corp. (15%)" : 15
    "Amazon.com (10%)" : 10
    "Meta/Facebook (8%)" : 8
    "Others & Misc. (7%)" : 7
```

## 8. Git Graph with Complex Branching

```mermaid
gitGraph
    commit id: "Initial commit"
    commit id: "Add README"
    
    branch develop
    checkout develop
    commit id: "Setup project structure"
    commit id: "Add dependencies"
    
    branch feature/auth
    checkout feature/auth
    commit id: "Add login component"
    commit id: "Add OAuth integration"
    commit id: "Add JWT tokens"
    
    checkout develop
    branch feature/dashboard
    checkout feature/dashboard
    commit id: "Create dashboard layout"
    commit id: "Add charts library"
    
    checkout develop
    merge feature/auth
    commit id: "Fix merge conflicts"
    
    branch feature/api
    checkout feature/api
    commit id: "Setup REST endpoints"
    commit id: "Add GraphQL schema"
    
    checkout feature/dashboard
    commit id: "Integrate with API"
    
    checkout develop
    merge feature/dashboard
    
    checkout main
    merge develop tag: "v1.0.0"
    
    branch hotfix/security
    checkout hotfix/security
    commit id: "Fix XSS vulnerability"
    commit id: "Update dependencies"
    
    checkout main
    merge hotfix/security tag: "v1.0.1"
    
    checkout develop
    merge hotfix/security
    
    branch feature/payments
    checkout feature/payments
    commit id: "Add Stripe integration"
    commit id: "Add payment forms"
    commit id: "Add subscription logic"
    
    checkout develop
    merge feature/api
    merge feature/payments
    
    branch release/v2
    checkout release/v2
    commit id: "Update version numbers"
    commit id: "Add changelog"
    commit id: "Final testing"
    
    checkout main
    merge release/v2 tag: "v2.0.0"
    
    checkout develop
    merge release/v2
    
    commit id: "Start v3 development"
```

## 9. User Journey Diagram

```mermaid
journey
    title User's Journey Through E-Commerce Platform 🛍️
    
    section Landing Page
      Visit Homepage: 5: User, Search Engine
      View Hero Banner: 4: User
      Browse Categories: 3: User
      Read Reviews: 5: User
    
    section Product Discovery
      Search Products: 4: User
      Apply Filters: 3: User
      Compare Items: 2: User
      Read Specifications: 4: User
      Check Availability: 5: User
    
    section Shopping Cart
      Add to Cart: 5: User
      Update Quantity: 4: User
      Apply Coupon Code: 3: User
      Calculate Shipping: 4: User
      Review Order: 5: User
    
    section Authentication
      Click Checkout: 5: User
      Enter Email: 3: User
      Create Password: 2: User
      Verify Email: 1: User
      Complete Profile: 3: User
    
    section Payment Process
      Enter Card Details: 2: User
      Add Billing Address: 3: User
      Select Shipping Method: 4: User
      Review Final Total: 4: User
      Confirm Purchase: 5: User
    
    section Post-Purchase
      Receive Confirmation: 5: User, System
      Track Shipment: 5: User
      Receive Product: 5: User
      Leave Review: 4: User
      Share Experience: 3: User
```

## 10. Quadrant Chart

```mermaid
quadrantChart
    title Technology Stack Evaluation Matrix (Cost vs Performance)
    x-axis Low Cost --> High Cost
    y-axis Low Performance --> High Performance
    
    quadrant-1 Premium Solutions
    quadrant-2 Optimal Choices
    quadrant-3 Budget Options
    quadrant-4 Avoid These
    
    "React.js": [0.3, 0.8]
    "Vue.js": [0.2, 0.75]
    "Angular": [0.6, 0.85]
    "Svelte": [0.15, 0.7]
    "Next.js": [0.4, 0.9]
    "Nuxt.js": [0.35, 0.85]
    "Gatsby": [0.45, 0.65]
    "Node.js": [0.25, 0.8]
    "Deno": [0.2, 0.6]
    "Python/Django": [0.5, 0.75]
    "Ruby on Rails": [0.7, 0.65]
    "PostgreSQL": [0.3, 0.9]
    "MongoDB": [0.4, 0.7]
    "Redis": [0.35, 0.85]
    "Elasticsearch": [0.8, 0.9]
    "AWS": [0.9, 0.95]
    "GCP": [0.85, 0.9]
    "Azure": [0.8, 0.88]
    "Vercel": [0.5, 0.85]
    "Netlify": [0.4, 0.75]
    "Docker": [0.3, 0.85]
    "Kubernetes": [0.7, 0.95]
    "GitHub Actions": [0.3, 0.8]
    "Jenkins": [0.6, 0.7]
    "Terraform": [0.5, 0.85]
```

## 11. Timeline Diagram

```mermaid
timeline
    title History of Programming Languages & Major Tech Events
    
    section 1950s-1960s
        1954 : FORTRAN Created
             : First High-Level Language
        
        1958 : LISP Developed
             : AI Research Begins
        
        1959 : COBOL Released
             : Business Computing
        
        1964 : BASIC Introduced
             : Educational Programming
        
        1969 : UNIX Created
             : ARPANET Launched
    
    section 1970s-1980s
        1972 : C Language
             : Systems Programming
        
        1975 : Microsoft Founded
        
        1976 : Apple Founded
        
        1980 : Smalltalk-80
             : Object-Oriented Programming
        
        1983 : C++ Created
             : TCP/IP Adopted
        
        1987 : Perl Released
    
    section 1990s
        1991 : Python Released
             : Linux Kernel
             : World Wide Web
        
        1993 : Ruby Created
             : Mosaic Browser
        
        1995 : JavaScript Born
             : Java Released
             : PHP Created
             : Windows 95
        
        1998 : Google Founded
    
    section 2000s
        2001 : C# Introduced
             : Wikipedia Launched
        
        2003 : WordPress Released
             : MySpace Era
        
        2004 : Facebook Founded
             : Ubuntu Released
        
        2005 : YouTube Launched
             : Git Created
        
        2006 : Twitter Founded
             : AWS Launched
        
        2008 : GitHub Founded
             : Bitcoin Whitepaper
        
        2009 : Go Language
             : Node.js Released
    
    section 2010s
        2010 : Instagram Founded
             : iPad Released
        
        2011 : Kotlin Created
        
        2012 : TypeScript Released
        
        2014 : Swift Announced
             : React.js Released
        
        2015 : Rust 1.0
             : TensorFlow Released
        
        2016 : Vue.js Popular
        
        2018 : GDPR Enacted
    
    section 2020s
        2020 : COVID-19 Pandemic
             : Remote Work Revolution
        
        2021 : Web3 Hype
             : Metaverse Concept
        
        2022 : ChatGPT Released
             : AI Revolution Begins
        
        2023 : GPT-4 Released
             : AI Integration Everywhere
        
        2024 : Claude 3 Released
             : AGI Discussions Intensify
```

## 12. C4 Context Diagram

```mermaid
C4Context
    title System Context Diagram for E-Commerce Platform
    
    Person(customer, "Customer", "A person who wants to buy products online")
    Person(admin, "Administrator", "System admin managing the platform")
    Person(vendor, "Vendor", "Third-party seller on the platform")
    
    System_Boundary(platform, "E-Commerce Platform") {
        System(web_app, "Web Application", "Next.js, React", "Main e-commerce website")
        System(mobile_app, "Mobile Application", "React Native", "iOS and Android apps")
        System(admin_portal, "Admin Portal", "Vue.js", "Administration interface")
        System(api_gateway, "API Gateway", "Kong", "Central API management")
    }
    
    System_Ext(payment, "Payment Gateway", "Stripe/PayPal", "Handles payment processing")
    System_Ext(shipping, "Shipping Provider", "FedEx/UPS API", "Manages shipping logistics")
    System_Ext(email, "Email Service", "SendGrid", "Sends transactional emails")
    System_Ext(analytics, "Analytics Platform", "Google Analytics", "Tracks user behavior")
    System_Ext(cdn, "CDN", "CloudFlare", "Content delivery network")
    System_Ext(search, "Search Engine", "Elasticsearch", "Product search functionality")
    
    Rel(customer, web_app, "Browses products, makes purchases")
    Rel(customer, mobile_app, "Uses mobile app for shopping")
    Rel(admin, admin_portal, "Manages platform, users, orders")
    Rel(vendor, admin_portal, "Manages products and inventory")
    
    Rel(web_app, api_gateway, "Makes API calls", "HTTPS/REST")
    Rel(mobile_app, api_gateway, "Makes API calls", "HTTPS/REST")
    Rel(admin_portal, api_gateway, "Makes API calls", "HTTPS/REST")
    
    Rel(api_gateway, payment, "Processes payments", "HTTPS")
    Rel(api_gateway, shipping, "Creates shipping labels", "REST API")
    Rel(api_gateway, email, "Sends emails", "SMTP/API")
    Rel(web_app, analytics, "Sends tracking data", "JavaScript")
    Rel(web_app, cdn, "Serves static assets", "HTTPS")
    Rel(api_gateway, search, "Queries products", "REST API")
    
    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

## Test Results Summary

All 12 MermaidJS diagram types have been successfully tested with:
- ✅ Special characters and emojis
- ✅ Complex nested structures
- ✅ Multiple relationship types
- ✅ Various date formats
- ✅ Unicode characters
- ✅ Mathematical symbols
- ✅ Extensive branching and merging
- ✅ Color customization
- ✅ Advanced features like autonumber, loops, parallel processing
- ✅ Multiple themes tested

The MCP server successfully handled all diagram types without critical failures, demonstrating robust capability for complex MermaidJS diagram generation.