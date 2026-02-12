# Lender Portal - System Architecture Diagram

## High-Level System Architecture

```mermaid
graph TB
    %% User Types
    subgraph "Users"
        BankUser[Bank User<br/>Loan Officer/Admin]
    end

    %% Frontend Layer
    subgraph "Frontend Layer"
        FlutterFlow[FlutterFlow Web Portal<br/>Low-Code Interface]
    end

    %% Backend Layer
    subgraph "Backend Services"
        NetBackend[C# .NET Backend<br/>REST API<br/>EC2 + Lambda]
        PostgresDB[(PostgreSQL Database<br/>RDS)]
    end

    %% External Systems
    subgraph "External Systems"
        KunstruxBE[Kunstrux Mobile Backend<br/>REST API<br/>Project Data & Chat]
        JackHenry[Jack Henry jXchange<br/>SOAP API<br/>Account & Customer Data]
    end

    %% Connections
    BankUser --> FlutterFlow
    FlutterFlow --> NetBackend
    NetBackend --> PostgresDB

    NetBackend --> KunstruxBE
    NetBackend --> JackHenry

    %% Response flows
    KunstruxBE --> NetBackend
    JackHenry --> NetBackend

    %% Styling
    classDef frontend fill:#e1f5fe
    classDef backend fill:#f3e5f5
    classDef data fill:#e8f5e8
    classDef external fill:#fff3e0

    class FlutterFlow frontend
    class NetBackend,PostgresDB backend
    class KunstruxBE,JackHenry external
```

## Component Descriptions

### Frontend Layer
- **FlutterFlow Web Portal**: Low-code web interface for bank users
  - User authentication via JWT tokens
  - Dashboard for construction loan portfolio management
  - Draw request processing and approval workflows
  - Real-time chat interface with project stakeholders
  - Project information displays and progress tracking
  - Invitation system for loan account holders

### Backend Services
- **C# .NET Backend**: Core API and business logic layer
  - RESTful API endpoints serving FlutterFlow frontend
  - JWT token validation and session management
  - Business logic for loan processing workflows
  - Protocol transformation (REST to SOAP for Jack Henry)
  - Orchestration between Kunstrux and Jack Henry systems

### Data Layer
- **PostgreSQL Database**: Primary data storage via AWS RDS
  - User accounts, roles, and permissions
  - Portal-specific business data and configurations
  - Audit logs and session data
  - Cached external system data for performance

### External System Integrations
- **Kunstrux Mobile Backend**: Separate REST API system
  - Project data retrieval (construction loan details)
  - Draw request data (retrieval and status updates)
  - Chat/messaging functionality
  - JWT-based authentication for API calls

- **Jack Henry jXchange**: Banking system SOAP API
  - Account information retrieval
  - Customer data access
  - OAuth 2.0 system authentication
  - Read-only operations for initial launch

## Key Data Flow Patterns

### 1. User Authentication & Access
```
Bank User → FlutterFlow → .NET Backend (JWT validation) → PostgreSQL (user data)
```

### 2. Project Data Retrieval
```
FlutterFlow → .NET Backend → Kunstrux REST API → Project/Loan Data → .NET Backend → FlutterFlow
```

### 3. Bank Construction Loan Retrieval
```
FlutterFlow → .NET Backend → Jack Henry SOAP API (OAuth) → Loan account data retrieval → .NET Backend → FlutterFlow
```

### 4. Draw Request Processing
```
FlutterFlow → .NET Backend → Kunstrux REST API (status update) → Confirmation → .NET Backend → FlutterFlow
```

### 5. Chat/Messaging Flow
```
Bank User ↔ FlutterFlow ↔ .NET Backend ↔ Kunstrux Chat API ↔ Project Stakeholders
```

### 6. Invitation System
```
FlutterFlow → .NET Backend → Generate Invitation → Send to Loan Account Holder
```

## Security Architecture

- **Authentication Boundaries**:
  - Bank users authenticate via FlutterFlow with JWT tokens
  - External API calls use JWT forwarding (Kunstrux) or OAuth (Jack Henry)

- **Network Security**:
  - All communications encrypted with TLS 1.3
  - AWS security groups and VPC isolation
  - API Gateway for request validation and rate limiting

- **Data Protection**:
  - Sensitive data encrypted at rest in PostgreSQL
  - PCI DSS compliance for financial data handling
  - Audit logging for all user actions and API calls

## Integration Patterns

- **Kunstrux Mobile Backend**: REST API integration with JWT authentication
  - Primary read operations for project and loan data
  - Limited write operations for draw request status updates
  - Real-time chat data synchronization

- **Jack Henry jXchange**: SOAP API integration with OAuth 2.0
  - System-to-system authentication using OAuth client credentials
  - Read-only account and customer data retrieval
  - Structured XML request/response handling

- **Error Handling**: Circuit breaker patterns for external system resilience
- **Data Consistency**: Eventual consistency with external systems, transaction logging for critical operations
