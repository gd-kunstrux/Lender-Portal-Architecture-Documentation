# System Architecture Diagram

## High-Level System Architecture

```mermaid
graph TB
    %% User Types
    subgraph "Users"
        Borrower[Borrower<br/>Web/Mobile]
        Officer[Loan Officer<br/>Admin Portal]
        Admin[System Admin<br/>Admin Portal]
    end

    %% Frontend Layer
    subgraph "Frontend Layer"
        WebApp[Web Application<br/>React/TypeScript]
        MobileApp[Mobile App<br/>React Native]
    end

    %% API Gateway
    Gateway[API Gateway<br/>Load Balancer]

    %% Backend Services
    subgraph "Backend Services"
        Auth[Authentication Service<br/>JWT/OAuth]
        AppSvc[Application Service<br/>Loan Processing]
        DocSvc[Document Service<br/>File Management]
        NotifySvc[Notification Service<br/>Email/SMS]
        IntegrationSvc[Integration Service<br/>External APIs]
    end

    %% Data Layer
    subgraph "Data Layer"
        PrimaryDB[(Primary Database<br/>PostgreSQL)]
        DocStore[(Document Store<br/>AWS S3)]
        Cache[(Redis Cache<br/>Session/Data)]
        AuditDB[(Audit Database<br/>Immutable Log)]
    end

    %% External Systems
    subgraph "External Systems"
        CreditBureau[Credit Bureaus<br/>Experian/Equifax]
        Bank[Banking Systems<br/>Payment Processing]
        Email[Email/SMS Gateway]
        CRM[Internal CRM]
    end

    %% Connections
    Borrower --> WebApp
    Officer --> WebApp
    Admin --> WebApp

    WebApp --> Gateway
    MobileApp --> Gateway

    Gateway --> Auth
    Gateway --> AppSvc
    Gateway --> DocSvc
    Gateway --> NotifySvc

    AppSvc --> PrimaryDB
    AppSvc --> Cache
    DocSvc --> DocStore
    Auth --> PrimaryDB
    NotifySvc --> PrimaryDB

    AppSvc --> AuditDB
    DocSvc --> AuditDB
    Auth --> AuditDB

    IntegrationSvc --> CreditBureau
    IntegrationSvc --> Bank
    IntegrationSvc --> Email
    IntegrationSvc --> CRM

    AppSvc --> IntegrationSvc

    %% Styling
    classDef frontend fill:#e1f5fe
    classDef backend fill:#f3e5f5
    classDef data fill:#e8f5e8
    classDef external fill:#fff3e0

    class WebApp,MobileApp frontend
    class Auth,AppSvc,DocSvc,NotifySvc,IntegrationSvc,Gateway backend
    class PrimaryDB,DocStore,Cache,AuditDB data
    class CreditBureau,Bank,Email,CRM external
```

## Component Descriptions

### Frontend Layer
- **Web Application**: Main interface built with React/TypeScript
- **Mobile App**: Native mobile experience using React Native

### Backend Services
- **Authentication Service**: Handles user login, JWT tokens, and permissions
- **Application Service**: Core loan processing logic and workflow management
- **Document Service**: File upload, storage, OCR processing, and document management
- **Notification Service**: Email and SMS communications for status updates
- **Integration Service**: Interfaces with external credit bureaus, banks, and internal systems

### Data Layer
- **Primary Database**: PostgreSQL for transactional data (applications, users, loans)
- **Document Store**: AWS S3 for file storage with metadata in database
- **Redis Cache**: Session management and performance optimization
- **Audit Database**: Immutable log for compliance and audit trails

### External Integrations
- **Credit Bureaus**: Real-time credit score and report retrieval
- **Banking Systems**: Payment processing and fund disbursement
- **Email/SMS Gateway**: Communication delivery
- **Internal CRM**: Customer relationship management integration

## Data Flow Patterns

1. **Loan Application**: Borrower → Web App → API Gateway → Application Service → Database
2. **Document Upload**: Borrower → Web App → Document Service → S3 Storage
3. **Credit Check**: Application Service → Integration Service → Credit Bureau → Response
4. **Approval Notification**: Application Service → Notification Service → Email Gateway
5. **Fund Disbursement**: Application Service → Integration Service → Banking System

## Security Boundaries

- **DMZ**: API Gateway and authentication services in demilitarized zone
- **Internal Network**: Core business services behind firewall
- **Database Security**: Encrypted connections, role-based access
- **Audit Trail**: All actions logged to immutable audit database