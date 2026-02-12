# Diagram Templates

This document provides reusable Mermaid diagram templates for documenting the Lender Portal system. Copy and modify these templates as needed for your documentation.

## System Architecture Template

```mermaid
graph TB
    %% Define main components
    subgraph "User Layer"
        User[End User]
        Admin[Administrator]
    end

    subgraph "Presentation Layer"
        WebUI[Web Interface]
        API[API Gateway]
    end

    subgraph "Application Layer"
        Service1[Service 1]
        Service2[Service 2]
        Service3[Service 3]
    end

    subgraph "Data Layer"
        DB[(Database)]
        Cache[(Cache)]
        Storage[(File Storage)]
    end

    subgraph "External Systems"
        Ext1[External System 1]
        Ext2[External System 2]
    end

    %% Define connections
    User --> WebUI
    Admin --> WebUI
    WebUI --> API
    API --> Service1
    API --> Service2
    API --> Service3
    Service1 --> DB
    Service2 --> Cache
    Service3 --> Storage
    Service1 --> Ext1
    Service2 --> Ext2

    %% Styling
    classDef userLayer fill:#e8f4f8
    classDef presentation fill:#fff3cd
    classDef application fill:#d1ecf1
    classDef data fill:#f8d7da
    classDef external fill:#d4edda

    class User,Admin userLayer
    class WebUI,API presentation
    class Service1,Service2,Service3 application
    class DB,Cache,Storage data
    class Ext1,Ext2 external
```

## Data Flow Template

```mermaid
flowchart TD
    A[Start Process] --> B[Validate Input]
    B --> C{Validation<br/>Successful?}

    C -->|Yes| D[Process Data]
    C -->|No| E[Return Error<br/>Message]

    D --> F[Update Database]
    F --> G[Send Notification]
    G --> H[Log Activity]
    H --> I[End Process]

    E --> I

    %% Styling
    classDef startEnd fill:#d4edda
    classDef process fill:#cce5ff
    classDef decision fill:#fff3cd
    classDef error fill:#f8d7da

    class A,I startEnd
    class B,D,F,G,H process
    class C decision
    class E error
```

## Sequence Diagram Template

```mermaid
sequenceDiagram
    participant User
    participant WebUI
    participant API
    participant Service
    participant Database

    User->>WebUI: Submit Request
    WebUI->>API: Forward Request
    API->>Service: Process Request

    Service->>Database: Query Data
    Database-->>Service: Return Data

    Service-->>API: Return Result
    API-->>WebUI: Return Result
    WebUI-->>User: Display Result

    Note over User,Database: Complete transaction flow
```

## Entity Relationship Diagram Template

```mermaid
erDiagram
    CUSTOMER ||--o{ APPLICATION : submits
    APPLICATION ||--|{ DOCUMENT : contains
    APPLICATION {
        string id PK
        string customer_id FK
        string status
        decimal amount
        datetime created_at
        datetime updated_at
    }
    CUSTOMER {
        string id PK
        string email UK
        string first_name
        string last_name
        datetime created_at
    }
    DOCUMENT {
        string id PK
        string application_id FK
        string type
        string filename
        string s3_key
        text ocr_text
        string status
        datetime uploaded_at
    }
    APPLICATION }o--|| LOAN_OFFICER : reviewed_by
    LOAN_OFFICER {
        string id PK
        string email UK
        string name
        string role
    }
```

## Component Diagram Template

```mermaid
graph TB
    subgraph "Frontend Components"
        Login[Login Component]
        Dashboard[Dashboard Component]
        Form[Application Form]
        DocumentUpload[Document Upload]
    end

    subgraph "Backend Services"
        AuthSvc[Authentication Service]
        AppSvc[Application Service]
        DocSvc[Document Service]
        NotifySvc[Notification Service]
    end

    subgraph "Infrastructure"
        DB[(PostgreSQL)]
        Redis[(Redis Cache)]
        S3[(S3 Storage)]
        Queue[(Message Queue)]
    end

    %% Component relationships
    Login --> AuthSvc
    Dashboard --> AppSvc
    Form --> AppSvc
    DocumentUpload --> DocSvc

    AuthSvc --> DB
    AppSvc --> DB
    DocSvc --> S3
    NotifySvc --> Queue

    %% Styling
    classDef frontend fill:#e1f5fe
    classDef backend fill:#f3e5f5
    classDef infra fill:#e8f5e8

    class Login,Dashboard,Form,DocumentUpload frontend
    class AuthSvc,AppSvc,DocSvc,NotifySvc backend
    class DB,Redis,S3,Queue infra
```

## State Diagram Template

```mermaid
stateDiagram-v2
    [*] --> Draft : Create Application

    Draft --> Submitted : Submit for Review
    Submitted --> UnderReview : Assign to Officer

    UnderReview --> Approved : Approve Application
    UnderReview --> Denied : Deny Application
    UnderReview --> RequestedInfo : Request More Info

    RequestedInfo --> UnderReview : Info Provided

    Approved --> Funded : Disburse Funds
    Funded --> [*] : Complete

    Denied --> [*] : End Process

    Submitted --> Draft : Edit Application

    note right of UnderReview : Loan officer reviews\napplication and documents
    note right of Approved : Generate loan agreement\nand send to borrower
```

## Gantt Chart Template (for project planning)

```mermaid
gantt
    title Lender Portal Development Timeline
    dateFormat YYYY-MM-DD
    section Planning
    Requirements Gathering    :done, req, 2024-01-01, 2024-01-15
    Architecture Design       :done, arch, 2024-01-10, 2024-01-30
    section Development
    Backend Services          :active, backend, 2024-02-01, 2024-03-15
    Frontend Development      :frontend, 2024-02-15, 2024-03-30
    API Development           :api, 2024-02-01, 2024-02-28
    section Testing
    Unit Testing             :test1, after backend, 2024-03-16, 2024-03-25
    Integration Testing      :test2, after frontend, 2024-03-31, 2024-04-10
    section Deployment
    Staging Deployment       :deploy1, after test1, 2024-03-26, 2024-04-02
    Production Deployment    :deploy2, after test2, 2024-04-11, 2024-04-15
```

## User Journey Template

```mermaid
journey
    title Borrower Loan Application Journey
    section Discovery
      Visit Website     : 5: Borrower
      Learn About Loans : 4: Borrower
    section Application
      Create Account    : 3: Borrower
      Fill Application  : 2: Borrower
      Upload Documents  : 3: Borrower
      Submit Application: 4: Borrower
    section Review
      Application Review: 5: Loan Officer
      Request Documents : 3: Loan Officer, Borrower
      Final Review      : 4: Loan Officer
    section Approval
      Loan Approval     : 5: Loan Officer
      Sign Agreement    : 4: Borrower
      Fund Disbursement : 5: System
    section Ongoing
      Make Payments     : 4: Borrower
      Monitor Account   : 3: Borrower
```

## Pie Chart Template (for metrics/composition)

```mermaid
pie title Application Status Distribution
    "Draft" : 15
    "Submitted" : 25
    "Under Review" : 35
    "Approved" : 20
    "Denied" : 5
```

## Usage Tips

1. **Copy the template** that best fits your diagram type
2. **Modify labels and content** to match your specific use case
3. **Adjust styling** using classDef and class statements for visual consistency
4. **Test rendering** in VS Code with the Mermaid Preview extension
5. **Follow naming conventions** established in the main documentation

## Custom Styling Reference

```mermaid
%% Color reference for consistent theming
classDef primary fill:#007bff,color:#ffffff
classDef secondary fill:#6c757d,color:#ffffff
classDef success fill:#28a745,color:#ffffff
classDef danger fill:#dc3545,color:#ffffff
classDef warning fill:#ffc107,color:#000000
classDef info fill:#17a2b8,color:#ffffff
classDef light fill:#f8f9fa,color:#000000
classDef dark fill:#343a40,color:#ffffff
```

Use these templates as starting points and customize them according to your specific documentation needs.